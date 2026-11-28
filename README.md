# 黑金粒子圣诞树 · Black Gold Christmas Tree

一棵能发给朋友的 3D 圣诞树：黑金粒子组成树身，金色螺旋光带从底部盘旋向上把整棵树点亮，照片挂在树上，握拳 / 张手 / 捏合手势就能切换形态。

纯静态单页，无构建、无后端，所有依赖（Three.js r160、MediaPipe Tasks Vision、手势模型）都已本地化，断网也能跑。

**在线体验**：https://christmas-memory-tree.app.workbuddy.host/?sharecode=CEEWGYNUGQ
（手势需要 https 或 localhost，手机浏览器打开同样可用）

![圣诞树](docs/screenshots/tree.jpg)

## 效果

| 入场：光带盘旋向上，逐圈点亮 | 张手：照片与粒子散开 |
|---|---|
| ![intro](docs/screenshots/intro.jpg) | ![scatter](docs/screenshots/scatter.jpg) |

| 捏合：照片飞到眼前放大 | 设置面板 |
|---|---|
| ![photo](docs/screenshots/photo.jpg) | ![settings](docs/screenshots/settings.jpg) |

## 功能

- **粒子圣诞树**：1500 个独立粒子（绿针叶 / 金礼盒 / 金球 / 红球 / 糖果棒），金属材质 + 环境贴图 + 泛光
- **入场动画**：15 秒，镜头绕树 3.2 圈从根部升到树顶，金色光带跑在前面，光带扫过的高度才被点亮，到顶后拉远定格
- **照片**：24 张示例图（可直接换成自己的），沿树身螺旋悬浮，点一下飞到镜头前放大，其余照片与树保持不动
- **手势**：握拳聚树 / 张手散开 / 拇指食指捏合照
- **音乐**：Web Audio 实时合成圣诞旋律，无音频文件，首次交互后自动播放，可随时开关
- **设置面板**：粒子数量、树高、树半径、粒子大小、旋转速度、光晕颜色、标题、祝福语，改完即时生效
- **移动端**：触摸拖拽旋转、双击散开，全屏自适应

## 快速开始

```bash
git clone <this-repo>
cd gold-photo-tree
python -m http.server 8000
# 打开 http://localhost:8000
```

手势必须运行在 `localhost` 或 `https` 下，否则浏览器不给摄像头权限。

## 换成自己的照片

把照片按 `images/(1).jpg`、`images/(2).jpg` … 命名放进去，数量与 `CONFIG.preload.scanCount` 一致即可（少于 24 张时把 `scanCount` 改成实际数量；缺号会自动跳过）。

也可以不改代码：页面右上角「选择照片文件夹 / 上传照片」，照片只存在浏览器内存里，不会上传到任何服务器。

## 手势

| 手势 | 效果 |
|---|---|
| ✊ 握拳 | 粒子聚合成圣诞树 |
| 🖐 张手 | 照片与粒子四散 |
| 🤏 拇指食指捏合 | 选中最靠近捏合点的照片，飞到镜头前放大；再捏一次切换下一张 |

点右上角「✋ 开启手势」并允许摄像头后生效。模型约 7.5MB，第一次加载稍慢。

## 参数

改 `index.html` 顶部的 `CONFIG`：

```js
particles: { count: 1500, dustCount: 800, snowCount: 400, treeHeight: 24, treeRadius: 8 }
visual:    { particleSize: 1.0, rotationSpeed: 1.0, glowColor: '#ffd966' }
camera:    { z: 48 }   // 静止机位：调小会裁掉树顶，调大则树变小
preload:   { autoScanLocal: true, scanCount: 24 }
```

低配设备把 `count` 降到 700–900 会明显更流畅。

## 目录结构

```
gold-photo-tree/
├── index.html                 # 全部 HTML/CSS/JS（约 1300 行）
├── images/                    # 示例照片
├── vendor/
│   ├── three/                 # Three.js r160 本地副本
│   └── mediapipe/             # Tasks Vision + wasm + 手部模型
├── docs/screenshots/          # 截图
├── skill/black-gold-christmas-tree/   # 可复用的 AI 技能包
├── PROMPT.md                  # 一键复刻提示词
├── NOTICE.txt                 # 上游项目与修改说明
└── LICENSE                    # MIT
```

## 用提示词或技能复刻

- **[PROMPT.md](PROMPT.md)**：一段可直接粘给 AI 编程助手的提示词，描述全部视觉与交互要求，附验收清单。
- **[skill/black-gold-christmas-tree](skill/black-gold-christmas-tree/SKILL.md)**：标准技能包（`SKILL.md` + 视觉规范 / 入场动画数学 / 实现要点 + 模板文件）。放进 `~/.workbuddy/skills/` 或 Claude Skills 目录即可被自动调用。

## 技术要点

- Three.js r160 + `EffectComposer` / `UnrealBloomPass`，`ReinhardToneMapping`，`RoomEnvironment` 环境贴图
- 入场镜头：高度跟随"粒子点亮前沿"线性上升，转角缓动；光带 `drawRange` 跑在前沿之前
- 手势：MediaPipe `HandLandmarker`，用"指尖到手腕距离 / 手掌尺寸"的比值判定握拳与张手，捏合带 latch 防抖
- 音乐：`OscillatorNode`（triangle）+ 指数包络，无缝循环

更多实现细节见技能包里的 `references/` 三份文档。

## 协议

- 本项目代码：MIT，见 [LICENSE](LICENSE)
- 基于 [electronicminer/gesture-Christmas_tree-3d_with_photo](https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo)（MIT）修改，改动说明见 [NOTICE.txt](NOTICE.txt)
- Three.js：MIT；MediaPipe Tasks Vision：Apache-2.0
- `images/` 内为演示用占位插图，**不含任何第三方照片**；正式使用时请替换为你自己的照片

## 致谢

- 原项目作者 wp / electronicminer
- 视觉参考自抖音上流行的黑金粒子圣诞树效果
