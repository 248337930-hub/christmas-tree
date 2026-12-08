# Christmas Tree v17.6

一个单文件的 3D 圣诞树网页：纯 Canvas 2D 手写 3D 投影，**不依赖任何外部库和 CDN**，断网、弱网都能正常打开。

## 效果

- 1900 个点云组成螺旋锥形树冠，16 圈螺旋 + 随机抖动，转起来有体积感
- 150 颗彩灯循环闪烁，6 种配色
- 220 个点组成流动光带，沿树身缓慢上滚
- 8 颗挂饰球，带高光和明暗
- 树顶五角星，十字光芒呼吸脉动
- 远景星空 + 前景飘雪（带横向风摆）
- 点击画面播放 / 暂停《铃儿响叮当》，WebAudio 实时合成，无音频文件

## 使用

直接双击 `index.html`，或用任意静态服务器打开：

```bash
npx serve .
```

## 部署到 GitHub Pages

1. 新建仓库，把 `index.html` 推到 `main` 分支根目录
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`
3. 等 1 分钟左右，访问 `https://<用户名>.github.io/<仓库名>/`

## 自定义

在 `<script>` 开头的参数区调整：

| 参数 | 作用 |
| --- | --- |
| `TREE_H` / `TREE_R` | 树高 / 底半径 |
| `TURNS` | 螺旋圈数，越大越密 |
| `LEAF_COUNT` | 树叶点数，低端机可降到 900 |
| `LIGHT_COUNT` | 彩灯数量 |
| `LIGHT_COLORS` | 彩灯配色 |
| `MELODY` | 音乐旋律，`NOTE` 里有音符频率表 |

## 兼容性

Chrome / Edge / Safari / Firefox 现代版本，含移动端。已适配 `prefers-reduced-motion` 与刘海屏安全区。