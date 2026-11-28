# 圣诞树 v17.6 · Merry Christmas

一个零依赖的单页圣诞树网页：纯 Canvas 粒子渲染，打开即看，可挂在 GitHub Pages 上。

## 效果

- 旋转的粒子圣诞树：5 条螺旋灯带 + 体积填充粒子，透视投影实时旋转
- 96 颗随机闪动的彩灯（暖黄 / 红 / 冰蓝 / 粉 / 薄荷 / 白）
- 树顶金色五角星：呼吸光晕 + 缓慢摆动的星芒
- 全屏飘雪、闪烁星空、地面光晕
- 鼠标 / 手指拖动旋转，滚轮缩放，松手自动回转
- 适配手机与桌面，支持 `prefers-reduced-motion`

## 使用

直接双击 `index.html` 用浏览器打开即可，无需联网、无需安装任何依赖。

## 部署到 GitHub Pages

1. 新建仓库，把 `index.html` 推到默认分支（`main`）
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`
3. 等 1 分钟左右访问 `https://<用户名>.github.io/<仓库名>/`

## 自定义

想改效果，主要在 `index.html` 的 `<script>` 顶部：

| 变量 | 作用 |
| --- | --- |
| `TREE_H` / `TREE_R` | 树高 / 底部半径（世界单位） |
| `SPIRALS` / `PER` | 螺旋条数 / 每条点数，越大越密 |
| `BULBS` | 彩灯颜色数组（RGB） |
| `spin` | 自动旋转速度 |
| `.overlay h1` 文本 | 底部标题文字 |

## 版本

v17.6 — 单文件版，无外部资源、无 CDN 依赖。
