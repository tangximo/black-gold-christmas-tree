---
name: black-gold-christmas-tree
description: 生成"黑金粒子圣诞树"单页 3D 网页（Three.js + MediaPipe）。当用户想要一个可发给朋友或发朋友圈的圣诞树 H5、黑金/金色粒子圣诞树、带照片墙的节日页面、带入场动画的圣诞网页，或需要握拳/张手/捏合手势控制的互动页面时使用。产出一个可直接部署的静态页：粒子树 + 螺旋光带入场上长 + 照片悬浮 + 手势切换 + 合成圣诞音乐 + 参数设置面板。
agent_created: true
---

# 黑金粒子圣诞树（Black Gold Christmas Tree）

## 概述

产出一个单文件结构的静态网页：黑金粒子圣诞树、金色螺旋光带从底部盘旋向上"点亮"整棵树、照片环绕树身、握拳/张手/捏合三种手势切换形态、内置合成圣诞旋律、可调参数面板。全部依赖本地化，不依赖境外 CDN。

参考实现：本仓库根目录 `index.html`（约 1300 行，所有 CSS/JS/HTML 内联），技能内 `assets/template/index.html` 为其快照。

## 何时使用

- 用户说"做个圣诞树网页/圣诞树 H5/发给朋友的圣诞页面/抖音那种粒子圣诞树"
- 需要节日主题的 3D 粒子场景，或用照片做装饰的互动页面
- 需要浏览器端手势识别（MediaPipe Hands）驱动页面状态
- 需要在页面里合成背景音乐而不引入音频文件

不适用：需要后端存储/多用户/账号体系的场景；需要真实视频渲染或服务端渲染的场景。

## 快速产出流程

1. **搭骨架**：把 `assets/template/index.html` 复制为目标目录的 `index.html`。它是完整的单页应用，不要重新手写 Three.js 场景。
2. **放依赖**：把 `vendor/`（three r160 的 `three.module.js` + 必要 `jsm` 子集、mediapipe 的 `vision_bundle.mjs` 与 `wasm/`）一起复制到目标目录，保持 `index.html` 里 importmap 的相对路径不变：
   ```html
   "three": "./vendor/three/three.module.js",
   "three/addons/": "./vendor/three/jsm/",
   "@mediapipe/tasks-vision": "./vendor/mediapipe/vision_bundle.mjs"
   ```
   MediaPipe 的 `FilesetResolver.forVisionTasks('./vendor/mediapipe/wasm')` 必须同时改到本地路径，否则离线打开会卡在加载。
3. **放照片**：`images/(1).jpg` … `images/(N).jpg`，与 `CONFIG.preload.scanCount` 一致；数量可少（≥6 张效果才饱满），缺号会自动跳过并在控制台报 404，不影响运行。
4. **改参数**：只改 `CONFIG` 与文案，不改渲染逻辑。参数见下节。
5. **本地验证**：`python -m http.server 8000`，浏览器开 `http://localhost:8000`。**手势必须 localhost 或 https**，`file://` 打不开摄像头。
6. **部署**：纯静态，任意静态托管（GitHub Pages / Vercel / 对象存储 / 自建 nginx）均可，无需构建。

## 参数速查（CONFIG）

```js
particles: { count: 1500, visibleCount: 1500, dustCount: 800, snowCount: 400,
             treeHeight: 24, treeRadius: 8 }
visual:    { particleSize: 1.0, rotationSpeed: 1.0, glowColor: '#ffd966' }
camera:    { z: 48 }          // 静止机位，必须能完整框住整棵树
preload:   { autoScanLocal: true, scanCount: 24 }
```

- `camera.z` 是竖屏/横屏裁切的唯一开关：树高 24 时 z=48 在 16:9 下刚好留白；改成 42 会切掉树顶星星。
- 粒子总数直接决定帧率。低端机/投屏场景把 `count` 降到 700–900、`dustCount` 降到 300。
- `treeHeight` 改动后必须同步 `starMesh.position.y = treeHeight/2 - 0.5` 与 `updatePhotoLayout()`，否则星星与照片错位。

## 手势映射

| 手势 | 判定 | 效果 |
|---|---|---|
| 握拳 | `extensionRatio < 1.5`（指尖到掌心距离 / 手掌尺寸） | 粒子聚合成圣诞树 |
| 张开五指 | `extensionRatio > 1.7` | 照片与粒子四散 |
| 拇指 + 食指捏合 | 两点距离 / 手掌尺寸 < 阈值，带 latch 防抖 | 选中最靠近捏合点的照片，飞到镜头前放大 |

- 判定基于 MediaPipe 的 21 点手部关键点，不依赖具体手指角度，因此对不同手型更稳。
- `pinchLatched` 必须在"手指松开"时复位，否则会连续触发。
- 聚焦态下：握拳退出、张手散开、再次捏合切换下一张。

## 常见改法

- **换配色**：改 `CONFIG.colors`（`bg` / `champagneGold` / `deepGreen` / `accentRed`），再把 `buildIntroRibbon()` 里的 `palette` 换成同色系；蓝色系把 gold 换 `#9fd8ff`、背景 `0x02060f`。
- **换文案**：`<h1 id="tree-title">` 与 `#tree-subtitle` 的初始值，以及设置面板里 `set-title` / `set-subtitle` 的 `value`，两处要一致。
- **去掉手势**：删掉 `<div class="control-btn" id="cam-btn">`，并把 `initMediaPipe()` 的调用去掉；其余功能不受影响。
- **改入场时长**：`STATE.introDuration`（默认 15000ms）。低于 9000ms 会看不清螺旋，高于 20000ms 显得拖。镜头曲线见 `references/intro-animation.md`。
- **不需要照片墙**：把 `CONFIG.preload.autoScanLocal` 设为 false 且不提供上传入口，粒子树照常工作。

## 性能与兼容

- 每个粒子是独立 `Mesh`（约 1500 个 draw call），这是本项目最大的成本项；移动端 Safari 建议 `count ≤ 900`。
- 泛光用 `UnrealBloomPass(res, 1.5, 0.4, 0.85)` + `ReinhardToneMapping(exposure 2.2)`；调 `exposure` 比调 bloom 强度更安全，后者容易过曝成白团。
- 无 `preserveDrawingBuffer`：截图需在同一帧内 `canvas.toDataURL()`，否则得到空白图。
- 手势模型加载约 10MB（wasm + 模型），必须在用户点击"开启手势"后再加载，不要随页面启动。

## Resources

- `references/design-spec.md`：视觉规范（配色、粒子构成比例、字体、面板样式），改风格时先读它。
- `references/intro-animation.md`：入场动画的镜头曲线、粒子"点亮前沿"公式与调参方法，是复刻效果的核心。
- `references/implementation-notes.md`：粒子类、手势判定、照片聚焦、音乐合成的实现要点与坑。
- `assets/template/index.html`：完整参考实现，直接复制后改 `CONFIG`。
