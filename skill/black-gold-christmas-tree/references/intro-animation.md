# 入场动画：镜头跟着光带一圈圈向上

这是整页最难的部分。效果要求：镜头贴着金色螺旋光带从树根盘旋升到树顶，光带扫过的高度才被"点亮"，到顶后拉远定格，露出完整的一棵树。

## 时间结构（`STATE.introDuration = 15000`）

| 归一化时间 `t` | 阶段 | 发生什么 |
|---|---|---|
| 0 – 0.80 | 环绕上升 | 镜头绕 3.2 圈、从树根升到树顶；粒子按高度依次点亮 |
| 0.80 – 0.94 | 拉远 | 镜头从 r=19 退到 r=48，视线回到树心 |
| 0.86 | 星星 | 树顶星星缩放点亮 |
| 0.93 | UI | 标题、按钮 1.4s 淡入 |
| 0.94 – 1.0 | 静止 | 定格的成片构图 |

## 镜头曲线

```js
const INTRO_CAM = { turns: 3.2, orbitEnd: 0.80, settleEnd: 0.94,
                    startAngle: -Math.PI/2, startR: 27, endR: 19,
                    camOffset: 2.6, tilt: 2.6 };

function updateIntroCamera(t) {
  const C = INTRO_CAM, h = CONFIG.particles.treeHeight;
  if (t < C.orbitEnd) {
    const k = t / C.orbitEnd;
    const e = k*k*(3-2*k);                       // 转角缓入缓出
    const angle = C.startAngle + C.turns*Math.PI*2*e;
    const front = Math.min(1, 0.08 + 1.15*t);    // 与粒子前沿同步（线性）
    const frontY = -h*0.5 + h*front;
    const offset = THREE.MathUtils.lerp(9.0, C.camOffset, e);  // 起步更低，仰视
    const tilt   = THREE.MathUtils.lerp(4.0, -C.tilt, e);      // 仰视 → 略俯视
    const y = frontY - offset;
    const r = THREE.MathUtils.lerp(C.startR, C.endR, k) + Math.sin(k*Math.PI)*1.4;
    camera.position.set(Math.cos(angle)*r, y, Math.sin(angle)*r);
    camera.lookAt(0, y + tilt, 0);
  } else {
    // 拉远：位置与注视点各自缓动到 (0,2,48) 与 (0,2,0)，叠加一点上抛弧线
  }
}
```

要点：

- **高度跟"成形前沿"走，不跟 `t` 走**。若直接用 `lerp(startY,endY,k)`，中段镜头会跑在粒子前面，画面下半是已完成的树、上半是空场。
- **转角用缓动、高度用线性**。转角缓动让起步和收尾不生硬；高度线性才能和粒子前沿对齐（前沿是线性的）。
- **起步时镜头在树根下方仰视**（`offset` 从 9 收到 2.6），避免一开始就俯视一个"扁平的光盘"。
- 拉远阶段要让 `camera.lookAt(0,2,0)`，否则定格时树会偏出画面中心；`HOME_POS` 必须等于静止机位 `(0, 2, camera.z)`。

## 粒子"点亮前沿"

```js
const norm  = (posTree.y + h*0.5) / h;            // 0 底部，1 树顶
const front = introT * 1.45 + 0.05;               // 前沿随时间匀速上升
const local = clamp((front - norm) / 0.16, 0, 1); // 该粒子自身的点亮进度
// 位置：从"略微外扩 + 下沉"回到树上的位置
const e = 1 - Math.pow(1 - local, 3);
const r = lerp(targetR + (1-e)*1.8, targetR, e);
const y = lerp(posTree.y - (1-e)*1.5, posTree.y, e);
// 尺寸：未点亮时是原尺寸的 42%，被扫过后恢复 100%
s *= 0.42 + 0.58 * local * local;
```

- `1.45` 是前沿速度：使前沿在 `t≈0.66` 到达树顶，比镜头（`t=0.80` 到顶）略早，镜头到达时树已长好。
- `/0.16` 是点亮窗口宽度：约 3.8 个世界单位高的粒子在同一时刻"膨起"，形成一条清晰的亮带。窗口太小会像扫描线，太大就失去方向感。
- **未点亮的粒子不要设 `visible=false`**：让它们以 42% 尺寸留在原位，整棵树的轮廓从第一帧就成立，否则前几秒只有一个扁平的底座。
- 照片用 0.5 而不是 0.42，缩太小会看不见。

## 光带

```js
// 每点
const y = -h*0.5 + t*h*0.94;
const grow = Math.min(1, t/0.07);                       // 起头从中心"长出来"
const radius = base*(1-t)*1.3*(0.12 + 0.88*grow);       // 1.3 倍，浮在粒子壳外侧
const angle = t*Math.PI*2*10 + Math.sin(t*26)*0.12;     // 10 圈
// 渲染进度
geometry.setDrawRange(0, Math.floor(Math.min(1, introT*1.55) * total));
```

- 半径必须大于粒子壳外缘（约 `1.2 * base`），否则光带被埋在粒子里面看不见。
- 10 圈是观感上限：18 圈会糊成一坨同心圆，6 圈速度感不足。
- 用 `AdditiveBlending` + 顶点色，末端用 `taper = min(1,(1-t)/0.10) * min(1, t/0.04)` 压暗，避免顶部出现突兀的亮块。
- `drawRange` 用 `introT*1.55` 让光带跑在粒子前沿前面，视觉上才是"光带把树卷出来"。

## 调参对照

| 现象 | 改哪里 |
|---|---|
| 整体太快看不清 | 加大 `introDuration`（15000 → 18000），或减 `turns` |
| 中段镜头跑到粒子前面，上半场空 | 把镜头高度改为跟随 `front`（见上），而不是 `lerp(startY,endY,k)` |
| 前 3 秒像一个发光盘子 | 提高未点亮尺寸（0.42 → 0.5），或让视频/演示从 `t≈0.3` 开始 |
| 光带看不见 | 检查半径系数是否 > 1.2，以及是否被 `depthWrite` 吃掉 |
| 定格时树偏出画面 | `HOME_POS` 与 `camera.z` 不一致，或拉远时没 `lookAt(0,2,0)` |
| 顶部有突兀亮块 | 光带末端 taper 没生效，或 bloom 过曝 |
