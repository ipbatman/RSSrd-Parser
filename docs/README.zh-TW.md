# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · **繁體中文**

![RSSrd Parser Studio 圖示](../icons/icon-128.png)

**適用於 [RSSrd](https://github.com/ipbatman/RSSrd) 的文章擷取範本視覺化編輯器。**

Parser Studio 協助設定個別資源的網頁處理方式，無需手動研究 HTML。使用者選取文章容器，標記不需要的區塊，檢查結果並將規則匯出為 JSON。RSSrd 在載入相應網站的文章全文時使用此範本。

擴充功能以 Manifest V3 為基礎，適用於 Google Chrome 和 Microsoft Edge。無需獨立伺服器。

## 功能

- 視覺化選取文章正文及要排除的元素。
- 在父層與子層 HTML 元素之間切換。
- 考量父層元素的上下文，自動產生 CSS 選擇器。
- 手動編輯選擇器。
- 診斷符合的數量並預覽找到的容器內容。
- 縮小過於寬泛的選擇器範圍。
- 偵測已選取容器與遭排除的祖先元素之間的衝突。
- 分別根據目前 DOM 和原始 HTML 預覽文字。
- 為每個網域在本機儲存草稿。
- 匯入與匯出 JSON v1 格式的範本。

## 安裝

**目前版本：0.2.0。**

1. 將 `RSSrd-Parser-Studio-v0.2.0.zip` 壓縮檔解壓縮至獨立資料夾。壓縮檔僅包含瀏覽器擴充功能，不包含 RSSrd Android 應用程式。
2. 開啟擴充功能管理頁面：
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. 啟用**開發人員模式**。
4. 按一下**載入未封裝項目**。
5. 選取包含 `manifest.json` 檔案的 `parser-studio` 資料夾。
6. 如有需要，將 RSSrd Parser Studio 圖示釘選至瀏覽器工具列。

更新時，將已安裝擴充功能的檔案替換為新版本，按一下擴充功能的重新載入按鈕，然後重新整理開啟的網頁。

目前尚未在官方擴充功能商店發布。

## 建立範本

### 1. 開啟文章

前往所需資源的文章發布頁面，然後按一下 Parser Studio 圖示。編輯器將出現在已開啟的頁面上方。再次按一下圖示或關閉按鈕即可停用編輯器。

### 2. 設定適用範圍

指定範本名稱、網域以及 URL 路徑模式。

| 欄位 | 範例 | 用途 |
| --- | --- | --- |
| 名稱 | Smart-Lab | 範本名稱 |
| 網域 | `smart-lab.ru` | 完全符合的主機名稱 |
| 網址模式 | `/blog/news/*` | 規則適用的網站區段 |

`/*` 模式涵蓋網站的所有路徑。如果資源對新聞與評論採用不同版面配置，請為這些區段建立個別範本檔案。

### 3. 選取文章正文

1. 按一下**+ 文章正文**。
2. 將游標移到主要文字上，然後按一下所需元素。
3. 如有需要，使用 **↑ 父層** 和 **↓ 子層** 按鈕精確界定區塊邊界。
4. 按一下**新增**。

擴充功能會產生 CSS 選擇器，並將其填入「文章正文」欄位。可以選取多個容器；巢狀符合不應造成文字重複。

### 4. 排除不需要的區塊

按一下 **− 排除**，選取廣告區塊、推薦內容、登入表單或其他不需要的元素，然後按一下**新增**。

對其餘區塊重複此操作。也可以手動輸入 CSS 選擇器，每行一個。

| 選擇器 | 選取的內容 |
| --- | --- |
| `.advertisement` | 具有 advertisement 類別的元素 |
| `#login-form` | ID 為 login-form 的元素 |
| `form[action="/login/"]` | 具有指定 action 屬性的表單 |
| `div.topic > div.content` | 直接位於 topic 內的 content 容器 |

排除規則在已選取內容的範圍內生效。如果遭排除的元素是已選取容器的祖先元素，編輯器會建議精確選取，以確保與 RSSrd 相容。

### 5. 檢查選擇器

在**選擇器檢查**區段中，編輯器會顯示：

- 各選擇器的符合數量；
- 找到的容器及其文字片段；
- 包含與排除的容器；
- 與文章正文相交的排除項目；
- 相容性衝突。

如果一個選擇器找到多個區塊，請使用所需容器旁的**僅保留此區塊**按鈕。編輯器會嘗試找出更精確的選擇器。

若發生排除祖先元素的衝突，請精確指定文章正文選擇器，或按一下**直接排除容器**。衝突未解決時會封鎖匯出。

### 6. 檢查結果

按一下**預覽**，查看從頁面目前的 DOM 擷取的文字。

接著按一下**原始 HTML**。擴充功能將嘗試在不傳送憑證的情況下重新載入頁面，並在不執行 JavaScript 的情況下，根據取得的 HTML 檢查選擇器。

這對於採用動態版面配置的網站尤其重要：某些元素存在於瀏覽器中，卻不存在於 RSSrd 取得的 HTML 中。

在資源的多篇文章中檢查範本。草稿會針對目前網域儲存在本機。

### 7. 匯出 JSON

按一下**匯出 JSON**。瀏覽器會下載類似 `smart-lab.ru.rssrd.json` 的檔案。

如果編輯器偵測到排除祖先元素的衝突、目前頁面結果為空，或已檢查的原始 HTML 中缺少文字，就會封鎖匯出。如果最終有多個容器，擴充功能會要求確認匯出。

若要修改先前建立的範本，請按一下**匯入 JSON**，然後選取包含一條 v1 格式規則的檔案。

## 在 RSSrd 中套用範本

在支援自訂範本的 RSSrd 版本中：

1. 將 JSON 檔案傳輸到 Android 裝置。
2. 開啟**設定 → 剖析範本**。
3. 選取**匯入 JSON**。
4. 指定檔案，並在應用程式版本支援該功能時重新載入文章全文。

RSSrd 將文章的網域與路徑和範本規則進行比對，擷取已選取的容器並移除遭排除的元素。如果沒有合適的規則或可用結果，應用程式可能會使用內建的自動剖析器。

> Parser Studio 不取代 RSSrd，也不修改 RSS 資訊提供本身。使用 JSON 需要支援 v1 範本格式的 RSSrd 版本。重新剖析、備份與範本管理功能是否可用取決於 Android 應用程式的版本。

## JSON v1 格式

Smart-Lab 的範例範本：

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| 欄位 | 型別 | 用途 |
| --- | --- | --- |
| `version` | 數字 | 格式版本，目前為 1 |
| `name` | 字串 | 範本名稱 |
| `hosts` | 字串陣列 | 允許的主機名稱 |
| `rules` | 物件陣列 | 網站區段的規則 |
| `rules[].path` | 字串 | URL 路徑模式 |
| `rules[].body` | 字串陣列 | 內容的 CSS 選擇器 |
| `rules[].exclude` | 字串陣列 | 排除項目的 CSS 選擇器，可以為空 |

網域必須完全相符。路徑模式中的 `*` 字元對應任意字元序列。URL 查詢參數與片段不包含於模式中。

目前的編輯器一次可以匯入與匯出一條規則。JSON v1 允許多條規則，但編輯器不會覆寫包含多條規則的檔案：它會拒絕此類匯入，且不會遺失資料。

範例：

- [通用範例](example.rssrd.json)
- [Smart-Lab 範本](smart-lab.example.rssrd.json)

## 常見問題疑難排解

### 文章中出現登入表單

在 Smart-Lab 上，一般選擇器 `div.content` 同時符合文章正文和登入區塊。

使用更精確的選擇器：

```css
div.topic > div.content
```

在診斷區段可以查看兩個符合項目並保留所需容器。只有當相應區塊確實與已選取的文章正文相交時，額外的排除項目 `#login-form` 才有用。

### 瀏覽器中有文字，但 RSSrd 無法取得

檢查原始 HTML。如果文章透過 JavaScript 載入或需要驗證身分，RSSrd 可取得的 HTML 結構可能與瀏覽器的 DOM 不同。範本不執行 JavaScript，也不提供受限內容的存取權。

## VirusTotal 驗證

截至 2026 年 12 月 31 日，65 個掃描引擎皆未將該檔案標記為惡意檔案（0/65）。

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60,407 位元組
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`