# 视觉规范

## 配色

| 用途 | 值 | 说明 |
|---|---|---|
| 背景 / 雾 | `0x050d1a` | 深海军蓝，偏黑。雾用 `FogExp2(density 0.015)`，让远处粒子自然沉进背景 |
| 主金 | `0xffd966` | 香槟金，所有金属材质与光带基色 |
| 暗绿 | `0x03180a` | 粒子树的"针叶"，接近黑绿，只靠高光被看见 |
| 暗红 | `0x990000` | 装饰球，少量点缀，不要超过 5% |
| 星黄 | `0xffdd88` + `emissive 0xffaa00` | 树顶星星 |
| 文字金 | `#fceea7` / `#d4af37` | 标题渐变与 UI 文字 |

## 材质

- 金色：`MeshStandardMaterial({ metalness: 1.0, roughness: 0.1, envMapIntensity: 2.0, emissive: 0x443300, emissiveIntensity: 0.3 })`
- 绿色：`metalness 0.2, roughness 0.8, emissive 0x002200, emissiveIntensity 0.2`
- 红色：`MeshPhysicalMaterial({ clearcoat: 1.0 })`
- 环境光用 `RoomEnvironment` 经 `PMREMGenerator` 烘一张环境贴图，没有这张图金属会发黑。

## 粒子构成（1500 个）

| 比例 | 类型 | 尺寸 |
|---|---|---|
| 40% | 绿色立方体（针叶） | 0.4–0.9 随机 |
| 30% | 金色立方体（礼盒） | 同上 |
| 22% | 金色球（灯球） | 同上 |
| 5% | 红色球（装饰球） | 同上 |
| 3% | 糖果棒（TubeGeometry） | 同上 |

树形分布：`t = pow(random, 0.8)`，`y = t*h - h/2`，半径 `h*(1-t)` 的 80%–120% 抖动，角度 `t*50π + random`，因此粒子天然沿螺旋线排布，转动时会有"缠绕"感。

## 后处理

```js
new UnrealBloomPass(new THREE.Vector2(w, h), 1.5, 0.4, 0.85)
renderer.toneMapping = THREE.ReinhardToneMapping
renderer.toneMappingExposure = 2.2
```

`threshold 0.85` 保证只有金色高光发光，暗绿不发光。过曝时优先降 `exposure`（2.2 → 1.8），其次降 bloom `strength`。

## 排版与 UI

- 标题：56px、`letter-spacing 6px`、白色到金色的 `background-clip:text` 渐变、`text-shadow 0 0 50px` 金色辉光。桌面端固定 56px，移动端 `8vw`。
- 副标题：12px、`rgba(212,175,55,0.55)`、字距 2px。
- 按钮：`border 1px solid rgba(212,175,55,0.35)`、深色半透明底、悬停时金色描边加亮；所有按钮 `border-radius: 8px`，不用大圆角。
- 设置面板：右上角弹出，深色玻璃（`rgba(6,12,24,0.92)` + `backdrop-filter: blur(14px)`），滑块统一金色轨道。
- 提示文字只有 9px，不抢画面；正式展示时按 `H` 可隐藏全部 UI。

## 照片

- 外框：`BoxGeometry(1.4, 1.4, 0.05)` 金属金，照片 `PlaneGeometry` 贴在 `z=0.04`，按原图比例缩放，避免拉伸。
- 布局：沿树高均分，`r = treeRadius*(1-normalizedH) + 3.5`，绕 3 圈，即"悬浮在树身外侧"，不埋进粒子。
- 聚焦态：飞到世界坐标 `(0, 2, camera.z - 12)`，缩放 4.5，始终 `lookAt(camera)`；其余照片保持原位不动（不要整棵树飞散）。
- 聚焦时隐藏页面标题（`body.focus-mode #tree-title {opacity: 0}`），否则大标题会压在照片上。
