# ESP32 首次测试流程

更新时间：2026-05-29

目标：先证明 ESP32 能被电脑识别、能烧录、能运行。这个阶段不要接舵机、电源适配器、电容或任何外设。

## 1. 只插 ESP32

用 Type-C 数据线把 ESP32 插到电脑。

注意：必须是能传数据的数据线。有些 Type-C 线只能充电，电脑不会识别串口。

Windows 上打开：

`设备管理器` -> `端口 (COM 和 LPT)`

正常情况会看到类似：

`Silicon Labs CP210x USB to UART Bridge (COM3)`

如果没有 COM 口：

- 换一根数据线
- 换一个 USB 口
- 安装 CP210x USB 转串口驱动
- 确认板子通电指示灯亮

## 2. 安装 Arduino IDE

新手第一步建议用 Arduino IDE，不直接上 ESP-IDF。

安装后打开 Arduino IDE，进入：

`Boards Manager`

搜索并安装：

`esp32`

开发板包来源应为 Espressif。

## 3. 选择开发板和端口

Arduino IDE 中选择：

- Board：`ESP32 Dev Module`
- Port：设备管理器里看到的 `COMx`

例子：如果设备管理器显示 `COM5`，Arduino IDE 里也选 `COM5`。

## 4. 烧录串口测试程序

先用串口打印程序，不用 Blink。因为不同 ESP32 开发板的板载 LED 引脚不一定相同，串口测试更稳。

```cpp
void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("ESP32 is alive");
}

void loop() {
  Serial.println("hello auto mimi");
  delay(1000);
}
```

点击 Arduino IDE 的上传按钮。

## 5. 打开串口监视器

上传成功后，打开：

`Serial Monitor`

波特率选择：

`115200`

预期每秒看到：

```text
hello auto mimi
```

看到稳定输出后，ESP32 首次测试通过。

## 6. 常见问题

### 找不到 COM 口

- 换 Type-C 数据线
- 换 USB 口
- 安装 CP210x 驱动
- 重新插拔 ESP32

### 上传失败

- 确认 Board 选的是 `ESP32 Dev Module`
- 确认 Port 选的是 ESP32 对应的 COM 口
- 上传时按住 ESP32 上的 `BOOT` 键，看到开始上传后松开
- 先拔掉所有外设，只保留 USB

### 串口监视器乱码

- 波特率改成 `115200`
- 重新打开串口监视器
- 重新插拔 ESP32

## 7. 通过标准

- 电脑能识别 ESP32 的 COM 口
- Arduino IDE 能成功上传程序
- 串口监视器每秒打印 `hello auto mimi`

通过后，才进入舵机接线测试。

