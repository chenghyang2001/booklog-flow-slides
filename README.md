# booklog 流程圖網站（Boris Cherny 方法演練）

這是 **Boris Cherny 方法演練（booklog 專案）** 的程式流程圖網站：共 51 支必學程式，依 9 章分組，每支都有流程圖（PNG）與繁體中文語音說明（mp3）。

- 網站：<https://chenghyang2001.github.io/booklog-flow-slides/flow/>
- 演練專案 booklog：<https://github.com/chenghyang2001/booklog>
- 訪談影片（Lex Fridman Podcast #507，Boris Cherny）：<https://youtu.be/Ghu6Od2nCuA>

## 目錄

| 路徑 | 內容 |
| --- | --- |
| `flow/index.html` | 總頁：依章分組的卡片清單＋搜尋 |
| `flow/view.html` | 看圖＋播語音 |
| `flow/png/` | 流程圖 |
| `flow/audio/` | 語音說明 |

## 更新方式

網站由 `lex-fridman-claude-code/drill-video/booklog-flow/tools/build_flow_site.py` 產生（輸出在同層 `site/flow/`）。重建後把 `site/flow/` 整個覆蓋到本 repo 的 `flow/`，commit 並 push，GitHub Pages（main 分支根目錄）會自動重新部署。
