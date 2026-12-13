# Git 分支沙盒 Git Visualizer

瀏覽器記憶體內的迷你 Git 模型，commit graph 即時視覺化。

## 功能
- commit（自動 hash）、branch、checkout（含 detached HEAD）、merge（fast-forward / merge commit / 檔案層級衝突模擬與解衝突流程）、rebase（重播 commit、hash 改變）、reset --soft/--mixed/--hard、tag、log、reflog
- 真實 git 風格指令輸入（`git commit -m "..."` 等）+ 快速操作按鈕 + 檔案編輯器
- SVG commit graph（分支泳道/顏色、HEAD/branch/tag 標籤）、工作區/暫存區狀態面板
- 三個引導情境：功能分支合併、合併衝突、rebase 整理歷史

## 範圍
教學用簡化模型：檔案整檔比對、無 remote/push/pull、無 stash/cherry-pick/interactive rebase。單一 `index.html`、無外部依賴。
