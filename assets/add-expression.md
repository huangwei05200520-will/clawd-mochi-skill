# 加一个新表情（"五件套"模式）+ 卖萌自动待机

所有改动都在 `~/clawd-mochi/clawd_mochi.ino` 里；通过 `/tmp/clawd_mochi` 软链接烧录
（见 `references/flashing.md`）。原版固件自带 2 个眼睛视图；参考版扩到了 8 个。**每加一个表情，
都要同时改这 5 个地方**，缺一不可 —— 漏掉某一件正是"按键/按钮没反应"的常见原因。

参考版新增的表情：爱心眼(`h`)、瞌睡/zzz(`z`)、生气(`g`)、眨眼(`k`)、晕(`y`)、加载转圈(`l`)。

## 五件套

**1. 一个 draw 函数** —— 画一帧静态画面。
```cpp
void drawAngryEyes(int16_t ox = 0) { /* 用 GFX 原语 tft.fill... */ }
```
可复用的现成 helper：`drawNormalEyes`、`drawChevron`、`drawHeart`、`drawSpiral`、`drawSpinner`。

**2. 一个 anim 函数** —— 触发/待机时调用的动画版。
```cpp
void animAngry() { /* 循环几帧，反复调用 drawAngryEyes(...) */ }
```

**3. 一个 `routeCmd` case** —— 把单字符命令映射到视图 + 动画。
```cpp
case 'g': currentView = VIEW_EYES_NORMAL; animAngry(); break;
```
若这个表情有自己的静止帧（像眨眼那样），就定义 `#define VIEW_EYES_WINK 4`，把 `currentView`
设成它而不是 `VIEW_EYES_NORMAL`，并在 `redraw()` 的 `switch(currentView)` 里加上对应分支。

**4. HTML 里一个网页按钮** —— `data-v` 必须等于槽位序号。
```html
<button class="vbtn" data-v="6" onclick="setView(6)">😠</button>
```
可选：加一条 `.active` 颜色规则 `.vbtn[data-v="6"].active{...}`。

**5. JS 的 `keys` 数组** —— 序号要和 `data-v` 对齐。
```js
const keys = ['w','s','d','','h','z','g','k','y','l'];
//             0   1   2  3   4   5   6   7   8   9
```
`setView(n)` 会把 `keys[n]` 发给板子，再由 `routeCmd` 分发。序号 3 是空的，因为槽位 3 是画板
开关，不是表情。

### 加一个新表情的核对清单
- [ ] 定义了 `drawXxx()`
- [ ] 定义了 `animXxx()`
- [ ] `routeCmd` 里加了 `case '<字符>':`
- [ ] 加了 `<button data-v="N">`（N = 下一个空槽位）
- [ ] `keys[N] = '<字符>'`（同一个 N）
- [ ] （若有静止帧）加 `#define VIEW_...`、设 `currentView`、在 `switch(currentView)` 重绘里加分支

## 卖萌 —— 没手机也自己动
让桌宠自己卖萌靠两部分：

1. **开机进入一个可爱视图。** `setup()` 把 WiFi 页停约 3.3 秒后，设默认视图并播放动画：
   ```cpp
   currentView = VIEW_EYES_WINK;   // 用户选的默认：一只眼睛眨
   ```
2. **待机时反复触发。** `loop()` 在停留于眼睛视图时每隔约 5 秒重跑当前视图的动画，让它无人值守
   也会眨眼/晃动：
   ```cpp
   if (resting_on_eye_view && now - lastIdle > 5000) {
     if      (currentView == VIEW_EYES_NORMAL) animNormalEyes();
     else if (currentView == VIEW_EYES_SQUISH) animSquishEyes();
     else if (currentView == VIEW_EYES_WINK)   animWink();
   }
   ```
   想让你的新视图也自己动，就把它加进这个待机判断里。

## 实测有效的设计经验
- 240x240 很小 —— 眼睛要大、对比要强；细线条会糊成一团看不见。
- 用"几帧 + 短延时"做动画，别做逐像素运算；C3 + SPI 整屏重绘才是瓶颈。
- 选一眼就能读成"脸"的表情（爱心眼、眨眼、zzz），别选太抽象的；眨眼当默认待机效果最好。
