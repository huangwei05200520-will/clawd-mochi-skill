# 工具链、编译与烧录

## 0. 获取项目代码（全新机器先做这步）
```bash
git clone https://github.com/yousifamanuel/clawd-mochi.git ~/clawd-mochi
```
本手册所有路径都以 `~/clawd-mochi` 为准。克隆下来是原版（2 个表情），自定义见
`assets/add-expression.md`。

## 1. 工具链安装（macOS / Homebrew）
```bash
export PATH="/opt/homebrew/bin:$PATH"      # arduino-cli 在 brew 目录里
brew install arduino-cli                    # 实测可用版本：1.5.1

# ESP32 core（注意：brew 升级 arduino-cli 有时会把 core 弄丢，丢了就重装）
arduino-cli config add board_manager.additional_urls \
  https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
arduino-cli core update-index
arduino-cli core install esp32:esp32        # 实测可用版本：3.3.10

# 库
arduino-cli lib install "Adafruit GFX Library"
arduino-cli lib install "Adafruit ST7735 and ST7789 Library"
```
> ✅ 检查点：`arduino-cli core list` 列出 `esp32:esp32`，`arduino-cli lib list` 有两个
> Adafruit 库。
（这台 Mac 上多半已装好。另：`~/.npm` 可能有 root 属主文件，**别 `sudo npm`**；和
arduino-cli 本身无关。）

## 2. 文件夹名 / .ino 名不一致的坑
Arduino 要求 sketch 文件夹名和 `.ino` 文件名一致。仓库里文件夹是 `clawd-mochi/`，文件却是
`clawd_mochi.ino`（连字符 vs 下划线），所以直接 `arduino-cli compile ~/clawd-mochi` 会报
"不是 sketch"。用软链接放进一个名字一致的文件夹绕过：
```bash
mkdir -p /tmp/clawd_mochi
ln -sf ~/clawd-mochi/clawd_mochi.ino /tmp/clawd_mochi/clawd_mochi.ino
```
以后改完 `~/clawd-mochi/clawd_mochi.ino`，都对 `/tmp/clawd_mochi` 编译/烧录。

## 3. 编译
```bash
arduino-cli compile --fqbn esp32:esp32:esp32c3 /tmp/clawd_mochi
```
干净编译大约占 81% flash —— 这是正常的，不是错误。

## 4. 找端口并烧录
```bash
arduino-cli board list           # 找出你的端口，形如 /dev/cu.usbmodem<XXX>
# 把下面的 <你的端口> 换成上一行查到的实际值（如 /dev/cu.usbmodemXXXX）
arduino-cli compile --upload -p <你的端口> \
  --fqbn esp32:esp32:esp32c3:CDCOnBoot=cdc,UploadSpeed=921600 \
  /tmp/clawd_mochi
```
`CDCOnBoot=cdc` 开启 USB-CDC 串口；`UploadSpeed=921600` 是实测可用速度。
> ✅ 检查点：`board list` 看不到设备 → 多半是 USB-C 线只能充电不能传数据，换数据线
> （见 `shopping.md`）。烧录成功后上电，屏幕应显示 WiFi 设置页。

## 5. 串口说明（USB CDC）
- 走 USB CDC 时，只能看到**固件自己**打印的内容（`Serial.printf`），看不到启动 ROM 日志。
- `stty -f <你的端口> 115200` 后 `cat <你的端口>` 可读，但跟不上复位时 USB 重新枚举的那一下。

## 烧录之后
固件永久保存，插任何 USB 电源都自动跑。除非改代码，否则不再需要电脑。
