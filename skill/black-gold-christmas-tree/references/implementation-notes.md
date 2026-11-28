# 实现要点与坑

## 结构

单文件 `index.html`：`<style>` → 场景 DOM → `<script type="module">`。所有依赖通过 importmap 指向本地 `vendor/`，无构建步骤。

```
vendor/three/three.module.js      1.3MB   three r160
vendor/three/jsm/                 必需的 addons（postprocessing / shaders / environments）
vendor/mediapipe/vision_bundle.mjs 860KB
vendor/mediapipe/wasm/            17MB    Tasks Vision wasm
vendor/mediapipe/hand_landmarker.task 7.5MB  手部关键点模型
```

模型必须本地化。默认从 Google 存储下载，国内网络经常卡在"正在加载手势…"。

## 渲染循环

```js
const dt = Math.min(clock.getDelta(), 0.05);   // 切后台回来时不要一帧跳太远
particleSystem.forEach(p => p.update(dt, STATE.mode, STATE.focusTarget, introT));
```

- `STATE.mode` 只有三个值：`TREE` / `SCATTER` / `FOCUS`，所有形变都是位置 `lerp`，没有动画剪辑。
- `introT` 必须每帧透传给每个粒子：入场阶段的"点亮"是逐粒子计算的，不能只在开场播一次。

## Particle 类

```js
class Particle {
  constructor(mesh, type, isDust) { this.posTree; this.posScatter; this.baseScale; ... }
  update(dt, mode, focusTargetMesh, introT) { ... }
}
```

四种目标位置：

| 状态 | 目标 |
|---|---|
| TREE | `posTree`（入场时叠加前沿点亮偏移） |
| SCATTER | `posScatter`（球壳随机，半径 8–20） |
| FOCUS 且是选中照片 | 世界坐标 `(0, 2, camera.z - 12)` 反变换到 `mainGroup` 局部坐标 |
| FOCUS 其他 | 保持 `posTree`（**不要整棵树飞散**） |

聚焦的世界→局部换算（`mainGroup` 会自转，不能直接用世界坐标）：

```js
const desiredWorldPos = new THREE.Vector3(0, 2, CONFIG.camera.z - 12);
const inv = new THREE.Matrix4().copy(mainGroup.matrixWorld).invert();
target = desiredWorldPos.applyMatrix4(inv);
```

照片朝向：TREE 态 `lookAt(0, y, 0)` 再 `rotateY(π)` 让正面朝外；FOCUS 态 `lookAt(camera.position)`。

## 手势

```js
const handSize = dist(lm[9], lm[0]);                        // 掌心到手腕，做尺度归一
const avgTipDist = (dist(8,0)+dist(12,0)+dist(16,0)+dist(20,0)) / 4;
const extensionRatio = avgTipDist / handSize;                // <1.5 握拳，>1.7 张手
const pinchRatio = dist(lm[4], lm[8]) / handSize;            // <0.28 捏合
```

- 用比值而不是绝对像素，距离摄像头远近都能判定。
- 捏合要 **latch**：进入捏合时只触发一次，松开（`isPinching` 变 false）才复位，否则一帧内会连续切换十几张照片。
- `STATE.hand.x/y` 用掌心点归一化，SCATTER 态可以拖着手转动整个场景。
- 模型用 `delegate: "GPU"`；部分集显机器会创建失败，降级用 `CPU` 也能跑（帧率略低）。

## 音乐

```js
osc.type = 'triangle';
gain.gain.setValueAtTime(0.0001, t);
gain.gain.exponentialRampToValueAtTime(0.09, t + 0.03);
gain.gain.exponentialRampToValueAtTime(0.0001, t + dur*0.9);
// masterGain = 0.6，写完一段后 setTimeout 续下一段，形成无缝循环
```

- 浏览器要求用户手势后才能出声：监听一次性 `pointerdown` / `keydown` 自动起播，同时保留显式开关按钮。
- 用 `exponentialRamp` 包络，不要用线性，否则尾音会有"咔"声。
- 不需要任何音频文件，整段旋律约 40 行代码。

## 设置面板

修改后必须按顺序重排：`calculatePositions()` → `updatePhotoLayout()` → `buildIntroRibbon()` → 更新 `starMesh.position.y`。漏掉其中任何一步都会出现"星星悬空""照片穿树""光带不跟随新高度"。

## 已知坑

1. **每个粒子一个 Mesh**：1500 个 draw call。想上 3000+ 要改 `InstancedMesh`，但逐粒子缩放/旋转逻辑要重写。
2. **`mesh.visible` 被两处控制**：粒子数上限（`i < visibleCount`）与入场隐藏。入场结束时必须强制恢复 `visible = true`，否则被隐藏的粒子永久消失。
3. **无 `preserveDrawingBuffer`**：外部截图工具直接 `toDataURL()` 会得到黑图，必须在同一帧 `render()` 之后立即取。
4. **摄像头权限**：`getUserMedia` 只在 `https` 或 `localhost` 可用。局域网 IP 打开时手势一定失败，要在 UI 里给出提示。
5. **CSS 过渡与逐帧录制不同步**：用虚拟时钟逐帧截图时，CSS 的 `transition` 仍按真实时间走，会显得比画面快；纯网页使用不受影响。
6. **`postMessage`/iframe 预览**：部分平台的内置预览会拦摄像头，直接开新标签页测试。

## 调试

- 控制台 `window.setMode('TREE' | 'SCATTER' | 'FOCUS_RANDOM')` 可直接切状态，不用做手势。
- 逐帧检查入场：把 `performance.now` 与 `requestAnimationFrame` 换成可控虚拟时钟，再按 30fps 步进截图，可得到完全可复现的序列（录制演示视频就是这么做的）。
