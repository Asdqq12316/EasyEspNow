[简体中文](README.md) · **English**

# EasyEspNow (EEN)

A minimal ESP-NOW wrapper for MicroPython on ESP32 and ESP8266. Strings in, strings out, four core calls, and "run this function when that message arrives" without blocking your main loop.

- Single file `een.py`, only uses the firmware's `network` and `espnow` modules
- ESP-NOW v1 by default for older firmware; switch to v2 (newer ESP32 only) when needed
- Set the target MAC once, then just call `send()`
- `e.when('on', led.on)` binds a callback to a message
- Same API on ESP32 and ESP8266; on ESP8266 you also call `e.poll()` in the main loop

## Install

```bash
# Option 1: mip
mpremote mip install github:Asdqq12316/EasyEspNow

# Option 2: upload een.py manually
mpremote cp een.py :
```

| Tool | How |
| --- | --- |
| mpremote | `mpremote mip install github:Asdqq12316/EasyEspNow` or `mpremote cp een.py :` |
| Thonny | File → Save copy to device → choose `een.py` |
| ampy | `ampy put een.py` |

Keep `een.py` in the same directory as `main.py` so `import een` works.

## Quick start

```python
import een

e = een.EEN()                    # activates WLAN and initialises ESP-NOW
print(e.mac())                   # local MAC as a string

e.to('aa:bb:cc:dd:ee:ff')        # set the target once
e.send('hello')                  # send a string
```

Two boards talking to each other: see [`demo_A.py`](demo_A.py) (sender) and [`demo_B.py`](demo_B.py) (receiver; picks ESP32 or ESP8266 behaviour from `sys.platform`).

## Compared with the built-in `espnow` module

| | Built-in `espnow` | EasyEspNow |
| --- | --- | --- |
| Data type | `bytes`; encode/decode yourself | `str` |
| Setup | Activate WLAN, create `ESPNow`, `add_peer` | `een.EEN()` does it |
| Callbacks | Write `irq` and parse messages | `e.when('on', led.on)` |
| Platform differences | Handle per firmware | One API; one extra `poll()` line on ESP8266 |
| Version switch | Recreate the object | `e.ver(2)`, existing peers are restored |

## Platform differences

| Feature | ESP32 | ESP8266 |
| --- | --- | --- |
| ESP-NOW communication | Yes | Yes |
| `irq()` callback | Yes | No |
| `poll()` needed after `when()` | No | Yes |
| Broadcast MAC | Yes | No |
| Main loop | Can idle | Must call `e.poll()` |

- ESP32: `when()` uses the interrupt; `while True: pass` is fine
- ESP8266: call `e.poll()` in the main loop or bound callbacks never run

## Receiving

```python
# Non-blocking
if e.got():
    print(e.msg, 'from', e.src)     # both are strings

# Blocking
while e.wait():
    print(e.msg)
    if e.msg == 'end':
        break

# With timeout in milliseconds
while True:
    if e.wait(1000):
        print(e.msg)
    else:
        print('no message within 1 s')
```

## Run a function when a message arrives

`when(message, function)` calls the function when the given string arrives; it does not block the main loop.

> Do not add parentheses after the function name: `e.when('on', led.on)` passes the function; `e.when('on', led.on())` calls it immediately and passes `None`.

### ESP32

```python
# Board: ESP32
import een
from machine import Pin

led = Pin(2, Pin.OUT)

e = een.EEN()
print('my MAC:', e.mac())

e.when('on',  led.on)
e.when('off', led.off)

while True:
    pass        # interrupt-driven on ESP32
```

### ESP8266

```python
# Board: ESP8266
import een
from machine import Pin

led = Pin(2, Pin.OUT)

e = een.EEN()
print('my MAC:', e.mac())

e.when('on',  led.on)
e.when('off', led.off)

while True:
    e.poll()    # required on ESP8266
```

### Passing arguments

```python
def set_led(level):
    led.value(level)

e.when('led on',  lambda: set_led(1))
e.when('led off', lambda: set_led(0))
```

### Replying

```python
def pong():
    e.send('pong')

e.when('ping', pong)
```

Unmatched messages are ignored.

## OLED example

| Board | Default I2C pins | Notes |
| --- | --- | --- |
| ESP32 | `sda=21, scl=22` | Most ESP32 boards |
| ESP8266 | `sda=16, scl=5` | NodeMCU / Wemos D1 mini |

Most 0.96" I2C OLED modules use address `0x3C` (some `0x3D`).

```python
# Board: ESP32
import een
from oled_draw import OLED

e = een.EEN()
print('my MAC:', e.mac())

oled = OLED(sda=21, scl=22, width=128, height=64,
            font_path='ziku.txt', addr=0x3C)

def show_black():
    oled.fill(1)
    oled.draw_text(0, 0, "Hello", 0)
    oled.show()

def show_white():
    oled.fill(0)
    oled.draw_text(0, 0, "Hello", 1)
    oled.show()

e.when('a', show_black)
e.when('b', show_white)

while True:
    pass
```

On ESP8266 use `OLED(sda=16, scl=5, ...)` and add `e.poll()` in the loop. `oled_draw` and the font table live in [ssd1306-oled-cn](https://github.com/Asdqq12316/ssd1306-oled-cn).

## Switching versions

```python
e.ver(2)     # default is 1
```

- v1: ESP8266 and ESP32, up to 250 bytes per packet
- v2: newer ESP32 only, up to 1470 bytes per packet

Older firmware without the `version=` argument silently falls back to v1.

## API

| Call | Description |
| --- | --- |
| `e.mac()` | Local MAC as a string |
| `e.to('aa:bb:...')` | Set the target MAC once |
| `e.send('hi')` | Send a string |
| `e.got(ms=0)` | Non-blocking receive |
| `e.wait(ms=None)` | Blocking receive, optional timeout |
| `e.when('x', func)` | Run `func` when `'x'` arrives (no arguments, no parentheses) |
| `e.poll()` | Must be called in the main loop on ESP8266 |
| `e.ver(1/2)` | Switch ESP-NOW version, default v1 |
| `e.msg` / `e.src` | Last message / source (strings) |

## Which mode am I on?

```python
import sys
print(sys.platform)     # 'esp32' or 'esp8266'

import een
e = een.EEN()
print(e._has_irq)       # True: interrupt available; False: call poll()
```

## Notes

- All devices must be on the same Wi-Fi channel. Change it with `e._wlan.config(channel=6)`
- ESP8266 does not support broadcast; use a unicast MAC
- On ESP8266 `EEN()` calls `disconnect()` to avoid reconnecting to an AP
- Everything crossing the API is a string
- With `when()`: ESP32 uses the interrupt; ESP8266 needs `poll()` in the main loop
- If `got()` / `wait()` gets stuck with `ValueError`, reset:
  ```python
  e._e.active(False)
  e._e.active(True)
  ```

## Support

- ESP32: firmware-provided `espnow` module, `irq()` available
- ESP8266: firmware-provided `espnow` module (included in recent MicroPython builds), receives via `poll()`

## Keywords

ESP-NOW, espnow, ESP32 ESP-NOW, ESP8266 ESP-NOW, MicroPython wireless, peer-to-peer, callback, mip

## License

MIT
