# 修正範本

這個資料夾的論文只會出現在 Vercel 的**分支預覽網址**（`…-git-<分支>-….vercel.app`），打開就能看到每次修正的地方。正式網站不會載入，也不會複製進登入後的帳號文獻庫。

## 新增一篇（每修一個看得到的問題就加一篇）

1. 把能重現問題的**單頁** PDF 放進來。這個 repo 是公開的，只能放 CC BY 授權的論文；其他授權（包括 CC BY-NC）請自己做一頁版面相同、文字自寫的 PDF。
2. 在 `samples.json` 的 `samples` **最前面**加一筆：`paper.id` 用 `smp-` 開頭；`paras` 放原文與譯文（`pg` 填頁碼，超過一頁時另外加 `pages`）；`note` 寫「看這裡：應該是什麼樣子，修正前是什麼樣子」。
3. 修改既有範本時把 `v` 加 1，已經打開過的預覽才會更新。

## 來源

| 檔案 | 來源 | 授權 |
| --- | --- | --- |
| `short-headings.pdf`、`slanted-p-value.pdf`、`heading-same-words.pdf`、`keywords-list.pdf` | 自製，文字與數字皆為虛構 | 無限制 |
| `tone-and-terms.pdf` | Vanoli et al. 2024, Environ. Int., doi:10.1016/j.envint.2024.109011（第 1 頁） | CC BY 4.0 |
| `two-column-layout.pdf` | Brown et al. 2025, Eur. J. Prev. Cardiol., doi:10.1093/eurjpc/zwaf165（第 1 頁） | CC BY 4.0 |
| `missing-paragraphs.pdf`、`table.pdf` | Ma et al. 2026, Environ. Health Perspect., doi:10.1021/EHP.6c00004（第 9、4 頁） | CC BY 4.0 |
| `two-column-table.pdf` | Moorthy et al. 2025, Sci. Total Environ., doi:10.1016/j.scitotenv.2025.179596（第 2、3 頁） | CC BY 4.0 |
| `math-symbols.pdf` | Pereira et al. 2025, mAbs, doi:10.1080/19420862.2025.2584935（第 3 頁） | CC BY 4.0 |

PDF 只擷取需要的頁面並移除連結註解，內容未改；中文譯文為另外加上的。
