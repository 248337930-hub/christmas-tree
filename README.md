# Christmas Tree v17.6

一个 3D 圣诞树网页：纯 Canvas 2D 手写 3D 投影，支持摄像头手势互动。页面本体零依赖，手势用的模型和运行库同时放在仓库和 CDN 镜像里，就近取快的那个。

## 效果

- 1900 个点云组成螺旋锥形树冠，26 圈螺旋 + 随机抖动，转起来有体积感
- 150 颗彩灯循环闪烁，6 种配色
- 150 个点组成流动光带，沿树身缓慢上滚
- 挂饰球带高光和明暗过渡
- 树顶五角星，十字光芒呼吸脉动
- 远景星空 + 前景飘雪（带横向风摆）
- 点击画面播放 / 暂停《铃儿响叮当》，WebAudio 实时合成，无音频文件
- 手机竖屏、桌面宽屏自适应

## 手势互动

点右下角「✋ 开启手势」，浏览器会请求摄像头权限，之后用真实手势控制：

| 手势 | 效果 |
| --- | --- |
| 张开五指 | 树灯全亮 |
| 握拳 | 熄灯静场 |
| 只伸食指 | 手左右移动控制旋转方向和速度 |
| 拇指与食指捏合 | 捏得越紧，树拉得越近（0.7×–1.6×） |
| 双手都张开 | 暴雪模式 |

实现用的是 MediaPipe Hand Landmarker，21 个关键点，最多同时识别两只手。识别跑在浏览器里，**画面不会上传到任何服务器**。

## 运行要求

- 手势功能需要 `https://` 或 `localhost`，浏览器才允许调摄像头；直接双击 `index.html`（`file://`）只能用静态效果
- 首次开启要下载约 15MB（手部模型 + WASM 运行时），页面加载后会自动在后台预取，点按钮基本即开；下好一次会存进浏览器缓存，之后都是秒开
- 模型和 WASM 有四个源并发抢跑（国内 CDN、jsDelivr 两个节点、仓库自带文件），谁先完成用谁，全部失败时回退到仓库里的原始 `.task`

本地起服务：

```bash
npx serve .
# 或
python -m http.server 8000
```

## 目录

```
index.html              页面本体（渲染 + 手势逻辑）
vendor/hand_landmarker.task      手部关键点模型（原始，7.5MB）
vendor/hand_landmarker.task.gz   同一模型的 gzip 版（5.6MB），浏览器先下它再解压
vendor/vision_bundle.mjs         MediaPipe Tasks Vision 运行库
vendor/wasm/                     WASM 运行时（simd 与 nosimd 两套）
```

## 自定义

`<script>` 开头的参数区：

| 参数 | 作用 |
| --- | --- |
| `TREE_H` / `TREE_R` | 树高 / 底半径 |
| `TURNS` | 螺旋圈数，越大越密 |
| `LEAF_COUNT` | 树叶点数，低端机可降到 900 |
| `LIGHT_COUNT` | 彩灯数量 |
| `LIGHT_COLORS` | 彩灯配色数组 |
| `MELODY` / `NOTE` | 音乐旋律与音符频率表 |

手势阈值在第二个 `<script type="module">` 里：`classify()` 决定手势分类，`applyGesture()` 决定每个手势映射到什么效果，灵敏度改这两处即可。

## 兼容性

Chrome / Edge / Safari / Firefox 现代版本，含移动端。摄像头 API 在不支持的环境下会给出提示，不影响静态效果。