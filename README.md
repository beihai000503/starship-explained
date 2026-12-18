# 星舰是个啥（不用动脑子版）

一页大白话讲清 SpaceX 星舰：它是什么、怎么飞上去、为什么能自己飞回来。

绝无术语堆砂，自包含单文件（`index.html`），内联 CSS 与 SVG 图解，无外部依赖（仅拉一份中文 web 字体）。

## 本地看

双击 `index.html`，或：

```bash
python3 -m http.server 8000
```

## 部署

推到 `main` 后，GitHub Actions（`.github/workflows/pages.yml`）会自动构建并发布到 GitHub Pages。
