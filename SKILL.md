---
name: clawd-mochi-build
description: >-
  End-to-end guide to build, flash, debug and customize the Clawd Mochi desk
  pet (a Claude Code mascot): an ESP32-C3 SuperMini driving a 1.54" ST7789
  240x240 SPI TFT. Use when a user wants to build/复刻 Clawd Mochi or 桌宠, or
  hits its known pitfalls: ST7789 屏点不亮 / 烧屏, ESP32-C3 的 softAP 搜不到 /
  AP invisible, arduino-cli compile fails on folder-name mismatch, CS1/CS2
  字库芯片 wiring confusion, USB-C 数据线/排针 买错, or wants to add custom
  表情/expressions and 卖萌 auto-idle animation. Built from a verified real
  build (2026-06-12). 中文操作手册 + 避坑指南.
---

# Clawd Mochi 桌宠 —— 制作 / 烧录 / 调试 / 改表情 全流程手册

这是一份**实测验证过**的 Clawd Mochi 桌宠制作手册（项目源：
github.com/yousifamanuel/clawd-mochi）。它存在的意义是：官方仓库**不会提醒**那几个
能坑掉你一整天的硬件/固件陷阱。带中文用户操作时，**优先照这里的配方走，别现场猜**——
每一条都在真机上验证过。

## 怎么用这份手册（给 Claude 的说明）
- 全程用**中文**带用户一步步做，每步做完先确认"检查点"通过再进下一步。
- 各阶段细节在 `references/` 和 `assets/` 里，**用到哪步再读哪个文件**，别一次性全读。
- 用户卡住时，先去下面的「避坑决策树」按症状定位。

## 硬件构成
- **主板：** ESP32-C3 SuperMini（USB-C 供电，无电池，需一直插电）
- **屏幕：** 1.54" ST7789 240x240 IPS SPI TFT（有 7 脚 / 带字库多脚两类，脚位不同）

## 前置准备（开工前确认齐了）
1. 一台 Mac（用 Homebrew 装工具链）。
2. 零件买对 —— **务必先看 `references/shopping.md`**（排针、屏幕版本、数据线三大买件坑）。
3. 一根**能传数据**的 USB-C 线（只能充电的线会卡在烧录，详见 shopping.md）。

## 主流程（每步带检查点）

**第 0 步 · 获取项目代码**（全新机器必做，老用户已克隆可跳过）
```bash
git clone https://github.com/yousifamanuel/clawd-mochi.git ~/clawd-mochi
```
本手册约定把项目克隆到 `~/clawd-mochi`，后续所有路径都以此为准（要克隆到别处，记得把后面
命令里的 `~/clawd-mochi` 一并替换）。克隆下来的是**原版**（自带 2 个表情）；自定义表情在
第 5 步按 `assets/add-expression.md` 自己加。
> ✅ 检查点：`ls ~/clawd-mochi/clawd_mochi.ino` 存在。

**第 1 步 · 装工具链** → 读 `references/flashing.md` 的「工具链」段。
装 arduino-cli + `esp32:esp32` core + 两个 Adafruit 库。
> ✅ 检查点：`arduino-cli core list` 能看到 `esp32:esp32`，`lib list` 有两个 Adafruit 库。
（这台 Mac 上多半已装好，可跳过。）

**第 2 步 · 接 8 根线** → 读 `references/wiring.md`。
⚠️ **VCC 接 3V3，绝不接 5V**（5V 会烧屏）。10 脚屏接 **CS1**，字库脚 CS2/FSO 空着。
> ✅ 检查点：8 根线逐一对照表确认；先别急着通电，下一步通电时再看屏。

**第 3 步 · 编译并烧录** → 读 `references/flashing.md` 的「编译/烧录」段。
注意**文件夹名与 .ino 名不一致**会编译失败，用 `/tmp` 软链接绕过。
> ✅ 检查点：上电后屏幕亮起，显示 WiFi 设置页（ClaWD-Mochi / 192.168.4.1）。
> 黑屏 → 回避坑决策树第 1 条。

**第 4 步 · 连 WiFi 进网页** → 读 `references/troubleshooting.md`。
AP 默认是**开放的（无密码）**，且天线很弱。
> ✅ 检查点：手机连上 `ClaWD-Mochi`，浏览器开 `192.168.4.1` 能看到控制页，点表情屏幕会变。
> 搜不到 AP → 回避坑决策树第 3 条。

**第 5 步 · 改表情 / 卖萌** → 读 `assets/add-expression.md`。
加自定义表情、开机自动卖萌。

## 避坑决策树（调试前先按症状对号入座）
- **屏幕全黑 / 没反应** → 确认 VCC 是 3V3 不是 5V（5V 可能已烧）；8 根线全部重插；
  确认 BLK 背光线接了。详见 `references/wiring.md`。
- **`arduino-cli compile` 报"不是 sketch"** → 文件夹名（`clawd-mochi/`）和 .ino 名
  （`clawd_mochi.ino`）连字符/下划线不一致。用 `references/flashing.md` 的软链接技巧。
- **手机/电脑搜不到 `ClaWD-Mochi` 这个 WiFi** → 这块 C3+core 上带密码的 softAP 信标会被
  客户端过滤掉。**把 AP 改成开放无密码**；再断电重插 + 手机贴着板子搜。详见
  `references/troubleshooting.md`。
- **"press any button to start" 但没有物理按钮能按** → 指的是**网页里**的按钮；
  AP 页会一直停到第一个网页请求到达。
- **电脑认不到串口 / `board list` 空** → 多半是 USB-C 线只能充电不能传数据，换数据线。
  详见 `references/shopping.md`。
- **要加新表情 / 新脸** → 照 `assets/add-expression.md` 的「五件套」模式。

## 要明确告诉用户的几件事
- 固件是**永久**的：烧一次后，插任何 USB 电源（充电头、充电宝都行）就自动跑，之后不再需要
  电脑或 arduino-cli。
- softAP 每次开机自启；只有**要换表情时**手机才需要连上去。
- 板子**没有电池**，要一直插 USB-C 供电。

## 项目代码 / 参考工程
- 上游项目：`https://github.com/yousifamanuel/clawd-mochi`（第 0 步克隆它）。
- 全新用户克隆下来是**原版**（2 个表情），照第 5 步加自定义即可。
- 在最初那台制作机上，`~/clawd-mochi/clawd_mochi.ino` 是**已定制版**（2 个表情扩到 8 个、
  开机自动卖萌、默认眨眼），代码模式可以它为准；别的机器上没有这份定制，属正常。
