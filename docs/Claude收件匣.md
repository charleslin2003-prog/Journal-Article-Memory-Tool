# Claude 收件匣：讓 Claude 直接把論文加進論憶

論憶沒有自己的伺服器資料庫（文獻存在瀏覽器，透過雲端硬碟同步），所以 Claude 不直接寫進文獻庫，而是把論文放進你雲端硬碟的 **「論憶收件匣」** 資料夾。論憶登入 Google 後，每次開啟、重新登入、或隔 2 分鐘以上回到分頁時會檢查收件匣，把新的論文加進文獻庫，接著翻譯、比對引用。

## 第一次設定（每台裝置一次）

1. 在論憶用 Google 登入。
2. 「設定 → 同步與備份 → Claude 收件匣」按「檢查收件匣」，在 Google 視窗允許讀取雲端硬碟（唯讀，和「從雲端硬碟匯入 PDF」同一個權限）。
3. 之後就會自動檢查。權杖過期（約 1 小時）時不會跳視窗，重新登入後會再檢查。

## 日常使用

在 Claude（已連接 Google 雲端硬碟）說：

> 把 10.1016/j.envres.2024.118000 加到論憶的「空汙與 AMI」專案

Claude 找書目、摘要（開放取用的話抓全文段落），在雲端硬碟建立「論憶收件匣」資料夾（沒有的話）並放一個 JSON 檔；有 PDF 時一起放進去。打開論憶就會看到「Claude 收件匣加入了 N 篇論文」。

## 檔案格式（給 Claude）

資料夾名稱必須是 `論憶收件匣`，放在自己雲端硬碟的任何位置。別人分享給你的同名資料夾不會被讀取。

- **JSON 檔**（建立時 `contentMimeType: application/json`，不要轉成 Google 文件）：一篇論文的物件、論文陣列，或 `{ "papers": [...] }`。
- **PDF 檔**：可單獨放（論憶自己解析，跟「新增論文 → PDF」一樣；放進來 2 分鐘後才處理，等它的 JSON），或在 JSON 的 `pdf` 欄寫 PDF 的檔名或檔案 ID。**先放 PDF，再放 JSON。**

每篇論文的欄位（只有 `title` 和內文是必要的）：

| 欄位 | 說明 |
|---|---|
| `id` | 選填。不填時用 DOI（沒有就用標題）算出固定 ID，同一篇不會重複加入 |
| `title` | 原文標題 |
| `authors` | 字串或字串陣列，例如 `["Lin, C.", "Wang, Y."]` |
| `journal`, `year`, `volume`, `issue`, `pages`, `doi`, `url` | 書目資訊；DOI 可帶 `https://doi.org/` |
| `project` 或 `projects` | 要放進的專案名稱（沒有的專案會自動建立） |
| `keywords` | 陣列或逗號分隔字串，最多 8 個 |
| `paras` | 內文段落（英文原文）陣列；也可用 `text`（空行分段） |
| `abstract` | 沒有全文時，只放摘要也可以 |
| `references` | 參考文獻（陣列或字串），用來比對文獻庫裡的引用 |
| `pdf` | 同資料夾裡 PDF 的檔名或檔案 ID；沒有 `paras` 時從 PDF 解析內文 |
| `replacePdf` | 選填，`true` 時換掉這篇已經附上的原始檔（例如放錯 PDF） |

範例：

```json
{
  "papers": [
    {
      "title": "Short-term exposure to fine particulate matter and acute myocardial infarction",
      "authors": ["Lin, C.", "Wang, Y."],
      "journal": "Environmental Research",
      "year": 2024,
      "doi": "10.1016/j.envres.2024.118000",
      "project": "空汙與 AMI",
      "keywords": ["PM2.5", "acute myocardial infarction", "case-crossover"],
      "abstract": "…",
      "paras": ["Background …", "Methods …"],
      "references": ["Smith J, et al. Seasonal effects of particulate matter. Environ Health. 2020."]
    }
  ]
}
```

## 規則

- 已經在文獻庫、或刪除過的論文（同一個 ID）不會再加入，也不會覆蓋你改過的內容。
- **替已有的論文補 PDF**：放 `{"id": "論憶裡這篇的 ID", "pdf": "檔名"}`。這篇還沒有原始檔時會附上（或 `replacePdf: true` 時換掉），其他內容不動。
- 收件匣裡的檔案不會被刪除或修改（論憶只有讀取權限），整理與否由你決定。
- 處理過的檔案記在這台瀏覽器；檔案內容改過（修改時間不同）會再讀一次。
- 有 PDF 的論文，原始檔會存在這台瀏覽器，並照常上傳一份到「論憶/PDF 庫」供其他裝置閱讀。
