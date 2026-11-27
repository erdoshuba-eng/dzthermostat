# Button responsiveness: optimization advice

## Problem

Button presses are detected unreliably: many clicks are lost.

`detectButtonPress()` only sees a press if the button is still held when
`loop()` reaches it. Anything that blocks `loop()` longer than a click
(~100–200 ms) swallows the click.

Temperature reading is **not** the bottleneck. `readTemperatures()` is already
non-blocking: it starts the conversion, polls `isConversionComplete()`, and
returns immediately.

## What blocks the loop

1. **`doCommunication()` every 5 s runs 3–4 blocking HTTP requests in a row,
   three of them HTTPS** (`USE_SSL` is defined):
   - `GET .../command/next`: a TLS handshake
   - `POST .../ack`: another TLS handshake (only when a command was returned)
   - `POST .../heartbeat`: another TLS handshake
   - `thermostat.getGate().publishStatus()` → `setRemoteOpen()`: a plain HTTP
     GET to `192.168.0.2`, sent every 5 s even when the relay state has not
     changed.

   A BearSSL handshake on the ESP8266 typically takes 1–3 s, even with
   `setInsecure()`. No timeout is set, so HTTPClient's default of 5 s applies
   to each request, and an unreachable server or relay costs even more. The
   loop can be blocked for 3–8 s out of every 5 s.
2. **`connectToWiFi()` blocks for up to 15 s** (30 × 500 ms). When WiFi is
   down it runs every 20 s, so the buttons are dead most of that time.
3. **Every accepted click writes to flash**: `adjustRefTemperature()` →
   `storeConfig()` rewrites `/_th.json` in LittleFS. That adds tens of ms per
   click and wears the flash.

## Suggested fixes, most effective first

### 1. Catch presses in hardware interrupts, not by polling

An interrupt fires even while an HTTP request is blocking `loop()`. The
interrupt handler only counts the press, and `loop()` applies it later:

```cpp
volatile uint8_t upClicks = 0, downClicks = 0;
volatile uint32_t lastUpMs = 0, lastDownMs = 0;

IRAM_ATTR void onBtnUp()   { uint32_t t = millis(); if (t - lastUpMs   > 200) { upClicks++;   lastUpMs = t; } }
IRAM_ATTR void onBtnDown() { uint32_t t = millis(); if (t - lastDownMs > 200) { downClicks++; lastDownMs = t; } }

// setup()
attachInterrupt(digitalPinToInterrupt(PIN_UP),   onBtnUp,   RISING);
attachInterrupt(digitalPinToInterrupt(PIN_DOWN), onBtnDown, RISING);

// detectButtonPress()
noInterrupts(); uint8_t up = upClicks, down = downClicks; upClicks = downClicks = 0; interrupts();
if (up || down) {
    while (up--)   thermostat.adjustRefTemperature(true);
    while (down--) thermostat.adjustRefTemperature(false);
    updateDisplay();
}
```

The 200 ms lockout also debounces the buttons, which the current code does not
do at all.

**Caveats:**
- **GPIO16 (D0) cannot trigger interrupts on the ESP8266**, and the `ENYEM`
  build uses it for `PIN_UP`. For that installation, either move the button to
  another pin (e.g. GPIO13/D7), or sample it every ~10 ms from a `Ticker` and
  count presses the same way.
- The pins are set to `INPUT` and a press reads as HIGH, so each button needs
  an external pull-down resistor. A floating input also causes random behaviour.

### 2. Make the network code lighter

- **Only call the relay when the state changes.** `setOpen()` already does
  this, so remove `thermostat.getGate().publishStatus()` from the 5 s
  `publishStatus()`, or run it every 60 s as a safety refresh.
- **Set short timeouts:** `http.setTimeout(1500)` and `client.setTimeout(1500)`
  in `httpGet`, `httpPost` and `httpGet_`.
- **Avoid repeated TLS handshakes.** Keep one global `WiFiClientSecure` with a
  `BearSSL::Session` (`client.setSession(&session)`) so later handshakes
  resume quickly. Add `http.setReuse(true)` to keep the connection open
  (keep-alive), and `client.setBufferSizes(1024, 512)` to save RAM. If the
  monitor server is on the LAN, plain HTTP is by far the cheapest option.
- **Fewer requests per cycle.** Send the heartbeat only when `getState()` has
  changes, or every 30–60 s. Ideally the server returns the next command in
  the heartbeat response, so each cycle needs one request instead of three.
- **One request per `loop()` pass.** A small state machine
  (command → ack → heartbeat) gives the buttons a turn between requests.
- **Pause the network while the user is pressing buttons.** Skip
  `doCommunication()` for about 3 s after the last click so a burst of presses
  is never interrupted.

### 3. Do not block on WiFi reconnects

Call `WiFi.begin()` once, set `WiFi.setAutoReconnect(true)`, and check
`WiFi.isConnected()` in `loop()` instead of the 15 s `while` loop.

### 4. Save the setting after the clicks stop

In `adjustRefTemperature()`, only mark the config as changed. Call
`storeConfig()` from `loop()` once no button has been pressed for about 5 s.

### 5. Temperature: 12-bit resolution is fine again

The conversion is asynchronous, so a longer conversion time does not hold up
`loop()`. Dropping to 11-bit bought almost nothing.

## Verifying the diagnosis

Before changing anything, enable `DEBUG` and log `millis()` before and after
`doCommunication()` and `readTemperatures()`. The expectation is that
`doCommunication()` takes seconds and `readTemperatures()` a few milliseconds.

## Recommended order

Start with #1 plus the first two items of #2; that should fix most of the
missed clicks.
