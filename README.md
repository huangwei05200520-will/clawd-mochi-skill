# clawd-mochi-build —— Claude Code Skill

带中文用户从零做出 **Clawd Mochi 桌宠**(Claude Code 吉祥物)的一份实测操作手册 +
避坑指南,封装成一个 [Claude Code Skill](https://docs.claude.com/en/docs/claude-code)。

硬件:**ESP32-C3 SuperMini** 驱动 **1.54" ST7789 240x240 SPI TFT**。
上游硬件/固件项目:<https://github.com/yousifamanuel/clawd-mochi>。

## 这个 skill 解决什么
官方仓库不会提醒那几个能坑掉你一整天的陷阱。这份手册把每个坑和**验证过的配方**固化下来:

- 🛒 **买件避坑** —— 排针没焊、屏幕脚位选错、USB-C 线只能充电不能传数据
- 🔌 **接线** —— 8 线对照表;⚠️ VCC 接 3V3 不接 5V(否则烧屏);10 脚屏接 CS1 不接 CS2
- ⚙️ **编译/烧录** —— 文件夹名与 .ino 名不一致导致编译失败的 `/tmp` 软链接绕过法
- 📶 **WiFi 上线** —— 带密码的 softAP 信标被客户端过滤(搜不到)→ 改开放 AP;弱天线应对
- 😀 **改表情/卖萌** —— 加自定义表情的"五件套"模式 + 开机自动待机动画

## 安装
把整个目录放进你的 Claude Code skills 目录:

```bash
git clone https://github.com/<你的用户名>/clawd-mochi-skill.git \
  ~/.claude/skills/clawd-mochi-build
```

之后在 Claude Code 里说"帮我做 Clawd Mochi 桌宠"或撞上上面任一个坑时,这个 skill 会自动加载。

## 结构
```
SKILL.md                      门面:前置准备 + 主流程(每步带检查点) + 避坑决策树
references/shopping.md         购物清单 + 三大买件坑
references/wiring.md           接线表 + CS1/CS2 + 接错症状
references/flashing.md         获取代码 + 工具链 + symlink 坑 + 烧录配方
references/troubleshooting.md  AP 隐形 / 弱天线 / 假按钮 / 串口
assets/add-expression.md      表情五件套 + 卖萌 + 设计经验
```

## 来历
源自一次真实制作(2026-06),非纸上谈兵。欢迎 PR 补充别的板子/屏幕版本的经验。
