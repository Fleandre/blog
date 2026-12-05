# 好文章收藏

Chou 的个人好文章收藏博客：每天从 X、GitHub、Hacker News 和技术博客里筛出来的好内容，只记要点和出处，不全文搬运。

- 首页：`index.html`（搜索、标签筛选、按日期排序）
- 单篇：`posts/<n>.html`，共 27 篇
- 部署：GitHub Pages，仓库 `Fleandre/hao-wen-zhang-shou-cang`，main 分支根目录；`.nojekyll` 让 Pages 直接托管静态文件，不走 Jekyll。
- 上线地址：https://fleandre.github.io/hao-wen-zhang-shou-cang/

## 怎么更新

1. 新文章先记进 `link-collection.md`（Ace 每日简报自动追加）。
2. 用 `generate.py` 从 md 重新生成本站文件（解析、去重、按日期排序）。
3. 提交并推送到 main 分支，GitHub Pages 自动更新。

## 技术说明

纯静态、无构建步骤、无外部依赖（无 CDN 字体或库），离线也能打开；浅色/深色随系统自适应；手机可正常浏览。
