# 一键复刻提示词

把下面这段整段复制给 AI 编程助手（WorkBuddy / Claude / Cursor 均可），它会产出一个同款页面。若想快速起步，也可以直接让它以本仓库的 `index.html` 为模板改。

---

## 中文版

> 帮我做一个圣诞树网页，要求如下。输出为一个单独的 `index.html`（HTML/CSS/JS 全内联），只用 Three.js，不要构建步骤。
>
> **整体**：深黑蓝背景（#050d1a），金色调（#ffd966）的粒子圣诞树，高级感、不要卡通感。页面中间是 3D 树，标题「Merry Christmas」在顶部居中，金色渐变文字。
>
> **粒子树**：约 1500 个粒子组成圆锥形的树，高 24、底部半径 8。粒子类型混合：40% 深绿立方体（针叶）、30% 金色立方体（礼盒）、22% 金色球（灯球）、5% 红色球（装饰）、3% 糖果棒。金色用 metalness=1、roughness=0.1 的 PBR 材质并加环境贴图；后处理用 UnrealBloom（strength 1.5、radius 0.4、threshold 0.85）+ Reinhard 色调映射（exposure 2.2），只有金色高光发光。树顶一颗五角星，暖黄自发光。
>
> **入场动画（最重要）**：镜头贴着一条金色螺旋光带，从树根开始绕树 3.2 圈升到树顶，用时约 15 秒。
> - 光带是一条 3200 个点的金色螺旋（10 圈），半径比粒子壳大 30%，从头到尾按时间逐渐"画出来"（drawRange），跑在镜头前面一点。
> - 整棵树一开始以 42% 尺寸的暗点存在，光带扫过的高度才"点亮"并膨起成完整大小——点亮前沿随时间匀速上升（`front = t*1.45 + 0.05`，每个粒子在 0.16 的窗口内完成点亮）。
> - 镜头高度要跟着这条前沿走（略低于它），起步时在树根下方仰视，越往上越接近平视；转角缓动、高度线性，不要出现"镜头跑到树前面、上半屏是空的"。
> - 到顶后镜头拉远到 `(0, 2, 48)`，视线回到树心，定格露出完整的一棵树。
> - 树顶星星在最后 10% 点亮，页面标题和按钮在动画最后才淡入（之前全部隐藏）。
>
> **照片**：24 张照片沿树身分三层螺旋悬浮在树外侧（半径 = 树半径×(1-高度比例) + 3.5），带金属金色边框。点击或手势选中时，照片飞到镜头正前方放大，**其余照片和整棵树保持不动**，不要把树打散；放大时隐藏页面标题，避免压住照片。
>
> **手势**（MediaPipe HandLandmarker，本地模型）：握拳 → 粒子聚成树；张开五指 → 照片和粒子散开；拇指与食指捏合 → 选中离捏合点最近的照片放大，再捏一次切换。判定用「指尖到手腕的平均距离 / 手掌尺寸」的比值（<1.5 握拳，>1.7 张手；捏合距离比 <0.28），捏合要加 latch，避免连续触发。手势默认关闭，点按钮后再请求摄像头，加载失败要给出中文提示（权限被拒 / 需要 HTTPS）。
>
> **音乐**：用 Web Audio 实时合成一段圣诞旋律（triangle 波 + 指数包络，主音量 0.6），无缝循环，不要音频文件。首次点击页面自动开始，右上角有开关按钮。
>
> **设置面板**：右上角齿轮展开，可调粒子数量、树高、树半径、粒子大小、旋转速度、光晕颜色、标题、祝福语，改完即时应用（要同步重排粒子位置、照片布局、光带与星星高度）。
>
> **交互细节**：鼠标/单指拖拽旋转整棵树，双击切换散开；静止时树缓慢自转；移动端全屏自适应，桌面端必须完整显示整棵树（树顶星星和树底都不能被裁掉）。所有依赖走本地 `vendor/` 或用 importmap 指向本地文件，不要依赖境外 CDN。

---

## English version

> Build a single-file `index.html` (inline HTML/CSS/JS) of a black-and-gold particle Christmas tree using Three.js, no build step.
>
> Deep navy background (#050d1a), champagne gold (#ffd966) palette, luxury feel. A ~1500-particle cone tree (height 24, base radius 8) mixing dark-green cubes, gold cubes, gold spheres, a few red baubles and candy canes, with PBR metal (metalness 1, roughness 0.1) + environment map, UnrealBloom (1.5 / 0.4 / 0.85) and Reinhard tone mapping (exposure 2.2). A glowing star on top.
>
> Intro (the key part): a 15-second shot where the camera spirals up 3.2 turns around the tree, following a gold spiral ribbon (3200 points, 10 turns, radius 30% larger than the particle shell, progressively drawn via `drawRange`, slightly ahead of the camera). The tree exists from frame one as dim 42%-scale dots; the section the ribbon has passed lights up and swells to full size (`front = t*1.45 + 0.05`, per-particle window 0.16). Camera height follows that reveal front, slightly below it, starting low looking up and levelling out; ease the angle, keep the height linear. At the top, dolly back to `(0, 2, 48)` looking at the tree centre for a full-frame hold. Ignite the star at ~86% and fade in the UI only at the end.
>
> Photos: 24 framed photos float in three spiral bands just outside the tree. Selecting one flies it in front of the camera at scale 4.5 while everything else stays put — never scatter the tree. Hide the page title while a photo is focused.
>
> Gestures via MediaPipe HandLandmarker (local model): fist → assemble the tree, open palm → scatter, thumb-index pinch → focus the nearest photo. Decide with ratios (tip-to-wrist distance / palm size: <1.5 fist, >1.7 palm; pinch <0.28) and latch the pinch. Request the camera only after a button click and show Chinese error messages for permission / HTTPS failures.
>
> Audio: synthesise a looping Christmas melody with Web Audio (triangle oscillator, exponential envelope, master gain 0.6), no audio files, auto-start on first interaction with a toggle button.
>
> Settings panel (top-right): particle count, tree height/radius, particle size, rotation speed, glow colour, title, subtitle — apply instantly and re-layout particles, photos, ribbon and star.
>
> Drag to rotate, double-click to scatter, slow idle auto-rotation, full-screen responsive, and on desktop the whole tree must always fit in frame. Vendor all dependencies locally — no overseas CDNs.

---

## 验收清单

- [ ] 桌面 16:9 下静置构图完整：树顶星星到树底都不被裁切
- [ ] 入场 15 秒左右，能清楚看到光带一圈圈向上，镜头跟着升高，不是"树在原地自转"
- [ ] 前 3 秒画面不是一块扁平的光盘（整棵树应已有轮廓）
- [ ] 到顶后镜头拉远、定格，树居中
- [ ] 点照片：只有这一张飞到镜头前，其余照片与树不动
- [ ] 捏合选中照片时不出现缩略图条/照片列
- [ ] 握拳 / 张手 / 捏合三态切换正常，捏合不会连续跳照片
- [ ] 首次点击后音乐自动播放，开关按钮状态正确
- [ ] 设置面板每项改完立即生效，无错位
- [ ] 断网状态下页面仍能打开（依赖已本地化）
- [ ] 手机上竖屏可用，手势在 https 下正常工作
