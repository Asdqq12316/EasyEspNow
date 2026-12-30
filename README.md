**简体中文** · [English](README.en.md)

# EasyEspNow (EEN)

MicroPython 的 ESP-NOW 极简封装，支持 ESP32 与 ESP8266。字符串进、字符串出，核心调用 4 条，收到指定消息就执行对应函数，不阻塞主循环。

- 单文件 `een.py`，只依赖固件自带的 `network` 与 `espnow`
- 默认 ESP-NOW v1，兼容旧固件；需要时可切到 v2（仅较新的 ESP32）
- 发送前设置一次目标 MAC，之后直接 `send()`
- 收到就执行：`e.when('on', led.on)` 一行绑定回调
- ESP32 / ESP8266 同一套 API，区别只在 ESP8266 要在主循环里多调一行 `e.poll()`

## 安装

```bash
# 方式一：mip（推荐）
mpremote mip install github:Asdqq12316/EasyEspNow

# 方式二：手动上传 een.py
mpremote cp een.py :
```

| 工具 | 操作 |
| --- | --- |
| mpremote | `mpremote mip install github:Asdqq12316/EasyEspNow` 或 `mpremote cp een.py :` |
| Thonny | 文件 → 保存副本到设备 → 选择 `een.py` |
| ampy | `ampy put een.py` |

把 `een.py` 和 `main.py` 放在同一目录即可 `import een`。

## 快速开始

```python
import een

e = een.EEN()                    # 自动完成 WLAN 激活与 ESP-NOW 初始化
print(e.mac())                   # 本机 MAC（字符串）

e.to('aa:bb:cc:dd:ee:ff')        # 设置一次目标
e.send('hello')                  # 发送字符串
```

两块板互发消息的完整示例见 [`demo_A.py`](demo_A.py)（发送端）与 [`demo_B.py`](demo_B.py)（接收端，按 `sys.platform` 自动区分 ESP32 / ESP8266）。

## 和原生 espnow 的区别

| | 原生 `espnow` | EasyEspNow |
| --- | --- | --- |
| 收发数据类型 | `bytes`，收发都要自己编解码 | `str` |
| 初始化 | 手动激活 WLAN、创建 `ESPNow`、`add_peer` | `een.EEN()` 一步完成 |
| 绑定回调 | 自己写 `irq` 并解析消息 | `e.when('on', led.on)` |
| 平台差异 | 按固件分别处理 | 同一套 API，ESP8266 多一行 `poll()` |
| 版本切换 | 手动重建对象 | `e.ver(2)`，并自动恢复已添加的 peer |

## 平台差异

| 功能 | ESP32 | ESP8266 |
| --- | --- | --- |
| ESP-NOW 基础通信 | 支持 | 支持 |
| `irq()` 中断回调 | 支持 | 不支持 |
| `when()` 后是否需要 `poll()` | 不需要 | 需要 |
| 广播 MAC | 支持 | 不支持 |
| 主循环 | 可以空转 | 必须调用 `e.poll()` |

- ESP32：`when()` 自动启用中断，主循环可以 `while True: pass`
- ESP8266：主循环里必须写 `e.poll()`，否则 `when()` 绑定的函数不会被触发

## 接收

```python
# if 版（非阻塞）
if e.got():
    print(e.msg, '来自', e.src)     # 都是字符串

# while 版（阻塞）
while e.wait():
    print(e.msg)
    if e.msg == 'end':
        break

# 带超时（毫秒）
while True:
    if e.wait(1000):
        print(e.msg)
    else:
        print('1 秒内没有消息')
```

## 收到什么就干嘛

`when(消息, 函数)`：收到指定字符串就调用对应函数，不阻塞主循环。

> 函数名后面不要加括号：`e.when('on', led.on)` 传的是函数本身；写成 `e.when('on', led.on())` 会立刻执行并把 `None` 传进去。

### ESP32 写法

```python
# 型号：ESP32
import een
from machine import Pin

led = Pin(2, Pin.OUT)

e = een.EEN()
print('我的 MAC:', e.mac())

e.when('on',  led.on)
e.when('off', led.off)

while True:
    pass        # ESP32 用中断，主循环可以空转
```

### ESP8266 写法

```python
# 型号：ESP8266
import een
from machine import Pin

led = Pin(2, Pin.OUT)

e = een.EEN()
print('我的 MAC:', e.mac())

e.when('on',  led.on)
e.when('off', led.off)

while True:
    e.poll()    # ESP8266 必须写这一行
```

### 需要传参时，自己包一个小函数

```python
def set_led(level):
    led.value(level)

e.when('led on',  lambda: set_led(1))
e.when('led off', lambda: set_led(0))
```

### 收到就回复

```python
def pong():
    e.send('pong')

e.when('ping', pong)
```

没匹配到的消息会被直接忽略。

## OLED 显示屏示例

| 型号 | 默认 I2C 引脚 | 说明 |
| --- | --- | --- |
| ESP32 | `sda=21, scl=22` | 多数 ESP32 开发板 |
| ESP8266 | `sda=16, scl=5` | NodeMCU / Wemos D1 mini |

屏幕通常为 0.96 寸 I2C OLED，地址 `0x3C`（部分为 `0x3D`）。

### ESP32 版（中断回调）

```python
# 型号：ESP32
import een
from oled_draw import OLED

e = een.EEN()
print('我的 MAC:', e.mac())

oled = OLED(sda=21, scl=22, width=128, height=64,
            font_path='ziku.txt', addr=0x3C)

def show_black():
    oled.fill(1)
    oled.draw_text(0, 0, "你好", 0)
    oled.show()

def show_white():
    oled.fill(0)
    oled.draw_text(0, 0, "你好", 1)
    oled.show()

e.when('a', show_black)
e.when('b', show_white)

while True:
    pass        # ESP32 用中断
```

### ESP8266 版（轮询）

```python
# 型号：ESP8266
import een
from oled_draw import OLED

e = een.EEN()
print('我的 MAC:', e.mac())

oled = OLED(sda=16, scl=5, width=128, height=64,
            font_path='ziku.txt', addr=0x3C)

def show_black():
    oled.fill(1)
    oled.draw_text(0, 0, "你好", 0)
    oled.show()

def show_white():
    oled.fill(0)
    oled.draw_text(0, 0, "你好", 1)
    oled.show()

e.when('a', show_black)
e.when('b', show_white)

while True:
    e.poll()    # ESP8266 必须写
```

`oled_draw` 与字库见 [ssd1306-oled-cn](https://github.com/Asdqq12316/ssd1306-oled-cn)。

## 切换版本

```python
e.ver(2)     # 默认是 1
```

- v1：兼容 ESP8266 / ESP32，单包最多 250 字节
- v2：仅较新的 ESP32，单包最多 1470 字节

部分老固件不支持 `version=` 参数，`ver(2)` 会静默退回 v1。

## API 速查

| 命令 | 作用 |
| --- | --- |
| `e.mac()` | 本机 MAC（字符串） |
| `e.to('aa:bb:...')` | 设置发送目标，之后不用再管 |
| `e.send('hi')` | 发送字符串 |
| `e.got(ms=0)` | if 版接收，非阻塞 |
| `e.wait(ms=None)` | while 版接收，可带超时 |
| `e.when('x', 函数名)` | 收到 `'x'` 就执行那个函数（无参，不加括号） |
| `e.poll()` | ESP8266 主循环里必须调用 |
| `e.ver(1/2)` | 切换 ESP-NOW 版本，默认 v1 |
| `e.msg` / `e.src` | 最近一次的消息 / 来源（字符串） |

## 判断自己是哪种设备

```python
import sys
print(sys.platform)     # 'esp32' 或 'esp8266'

import een
e = een.EEN()
print(e._has_irq)       # True = 有 irq；False = 需要 poll
```

## 注意事项

- 所有设备必须在同一 Wi-Fi 信道。改信道：`e._wlan.config(channel=6)`
- ESP8266 不支持广播，目标必须填单播 MAC
- ESP8266 上运行前会自动 `disconnect()`，避免自动重连 AP
- 对外输出都是字符串，不用 `decode()`、不用处理 `bytes`
- 用 `when()` 时：ESP32 自动启用中断；ESP8266 需要在主循环调用 `poll()`
- 若 `got()` / `wait()` 抛 `ValueError` 卡死，可重置：
  ```python
  e._e.active(False)
  e._e.active(True)
  ```

## 支持范围

- ESP32：使用固件自带的 `espnow` 模块，`irq()` 可用
- ESP8266：使用固件自带的 `espnow` 模块（较新的 MicroPython 固件已包含），通过 `poll()` 接收

## 关键词

ESP-NOW、espnow、ESP32 ESP-NOW、ESP8266 ESP-NOW、MicroPython 无线通信、ESP32 点对点通信、字符串收发、接收回调、mip 安装

## 许可

MIT
