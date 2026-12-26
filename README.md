# 八股自测器（interview-quiz）

手机/电脑通用的八股文面试题自测器，单文件 `index.html`，零依赖、零构建。

## 功能

- **每日自测**：错题到期优先 → 新题 → 最久没复习的题，默认每组 5 道
- **随机抽题**：自选数量随机练
- **间隔重复**：✓ 答对 → 1/3/7/21 天递增（封顶 30 天）；△ 提示才想起 → 3 天后；✗ 不会 → 明天必考
- **错题本**：按到期日排序，一键「复制错题清单」粘给 AI 同步
- **备份/恢复**：进度存浏览器 localStorage，支持下载 JSON 备份 / 粘贴恢复（每周备份一次，清缓存不丢）
- **领域开关**：只考已学的（JavaSE / MySQL / JDBC / 数据结构 / JavaWeb / 前端）
- 题库 88 道，按"已学"白名单从高频面经筛选

## 本地试用

双击 `index.html`，或在命令行 `start index.html`，用浏览器打开即可。

## 部署到 GitHub Pages（手机也能用）

1. 浏览器打开 github.com → 登录 → 右上角 **+** → **New repository**
2. 名字填 `interview-quiz`，选 **Public**，**不要**勾 README → Create repository
3. 页面中间点 **uploading an existing file** → 把本目录的 `index.html` 拖进去 → **Commit changes**
4. 仓库页 → **Settings** → 左侧 **Pages** → Build and deployment 选 **Deploy from a branch** → branch 选 `main` / `(root)` → **Save**
5. 等 1~2 分钟，访问 `https://<你的用户名>.github.io/interview-quiz/` —— 手机浏览器打开，添加到主屏幕就能像 App 一样用

> 每次更新题库/功能：把新的 `index.html` 再拖上去 Commit 一次即可（本地进度在各设备各自的浏览器里，互不同步；要换设备就"复制备份文本"搬家）。
