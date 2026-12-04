# Chat Workbench — Single-Page AI Chat Frontend

# Chat Workbench — 一頁式 AI 前端聊天頁面

**Chat Workbench** is a single-file (`index.html`), single-page AI chat frontend. All styles, layout, and streaming logic live inside one HTML file, requiring no build tools or backend servers to deploy. It connects directly to local or LAN OpenAI-compatible inference endpoints.

**Chat Workbench** 是一份單檔（`index.html`）一頁式 AI 前端聊天頁面。整份介面將樣式、版面與串流邏輯集中在同一個 HTML 檔案中，不需要建置工具或後端伺服器即可直接部署使用，可直接連接本機或區域網路的 OpenAI 相容推論端點。

> 📷 **Interface Demo Screenshot**
> *(Insert your chat interface screenshot here)*

> 📷 **介面演示截圖**
> *<img width="1919" height="924" alt="image" src="https://github.com/user-attachments/assets/00bacd2b-8517-495c-9c32-56fb4a9df122" />
*

---

## Key Features & Advantages

## 核心優點與特色

- **Simple & Single-Page Deployment:** Built as a standalone `index.html` file—drop it onto any static web server or open it directly without frontend bundlers.

- **方便簡單、一頁式部署：** 僅需單一 `index.html` 檔案，放到靜態網頁伺服器或直接開啟即可使用，免去繁瑣的前端打包流程。

- **Clean Architecture for Easy Customization:** Zero external framework lock-in makes it straightforward to restyle or connect to self-hosted backends such as **LM Studio**, **Ollama**, **vLLM**, **llama.cpp**, or any endpoint implementing `/v1/chat/completions`.

- **介面簡單、容易二次開發與對接自有 AI 服務：** 結構精簡、無外部框架綁定，方便自行修改樣式或對接自建服務，可搭配 **LM Studio**、**Ollama**、**vLLM**、**llama.cpp** 或其他支援 `/v1/chat/completions` 的 OpenAI 相容端點使用。

- **Bilingual UI & Synchronized Output Language:** Switch between English and Traditional Chinese interfaces; switching languages automatically updates the hidden system prompt so the model responds in the selected language.

- **多語言支援與同步指定回覆語言：** 支援繁體中文與英文介面切換，並在切換語言時同步調整隱藏的系統提示詞（System Prompt），要求模型依所選語言輸出回應。

- **Modern Web UI Design:** Features a clean white-and-blue palette, wide-screen toggle, subtle translucent bottom fade, and a floating circular `↓` scroll-to-bottom button when scrolled up—without forcing auto-scroll during streaming.

- **整體設計參考流行網頁前端設計：** 採用清爽白藍配色、寬屏模式切換、向上漸層半透明底部過渡，以及離開底部時顯示的圓形「↓」跳底按鈕，且串流輸出時不會強制拉扯捲軸。

- **Code Windows & One-Click File Download:** Code and data blocks include language badges, line numbers, one-click copy, and direct download buttons for `csv`, `tsv`, `json`, `xml`, `yaml`/`yml`, `toml`, `sql`, `md`, `txt`, `html`, and `svg`.

- **代碼窗框與可以直接下載：** 程式碼與資料區塊具備語言標籤、行號、一鍵複製，以及針對 `csv`、`tsv`、`json`、`xml`、`yaml`/`yml`、`toml`、`sql`、`md`、`txt`、`html`、`svg` 等格式的直接下載按鈕。

- **Auto-Convert Long Pastes to `.txt`:** Pasting large blocks of text beyond the configured threshold automatically converts them into temporary `.txt` attachments so your prompt box stays tidy.

- **大段落文字可以直接變成 TXT：** 當貼上超過設定門檻的大量文字時，自動建立為暫存 `.txt` 附件，避免直接塞爆輸入框並方便補充說明。

- **File Uploads & Stream Cancellation:** Supports multi-file text/data uploads and lets you abort model generation mid-stream at any time.

- **有上傳檔案與停止功能：** 可多檔上傳文字／資料檔案，並在模型生成期間隨時點擊「停止輸出」中止串流。

- **Quick Model & Endpoint Switching:** Update the model name and API URL from the top-right **Settings** popover, persisted automatically in `localStorage`.

- **可以很方便切換模型和服務器：** 右上角「設定」選單可直接修改模型名稱與 API 位址，並自動保存在瀏覽器本機儲存空間。

---

## Windows Usage Guide

## Windows 使用方式

First, rename the HTML file to `index.html`.

請先將檔案重新命名為 `index.html`。

### Option 1: Host with Windows IIS

### 方法一：使用 IIS 建立站台並指向 `index.html`

1. Ensure **Internet Information Services (IIS)** is enabled on Windows.

1. 確認 Windows 已啟用 **Internet Information Services (IIS)**。

2. Place `index.html` in your target directory (e.g., `D:\caddy` or a custom site folder).

2. 將 `index.html` 放入專案資料夾（例如 `D:\caddy` 或自訂站台目錄）。

3. Open **Internet Information Services (IIS) Manager**, create a new site, set its **Physical path** to the folder containing `index.html`, and bind a port (e.g., `1967` or `8080`).

3. 開啟「Internet Information Services (IIS) 管理員」，新增網站並將「實體路徑」指向包含 `index.html` 的資料夾，設定繫結埠號（例如 `1967` 或 `8080`）。

4. Verify `index.html` is listed under **Default Document**, start the site, and open `http://localhost:1967/` or `http://127.0.0.1:1967/` in your browser.

4. 確認預設文件包含 `index.html` 後啟動網站，即可透過瀏覽器開啟對應網址（例如 `http://localhost:1967/` 或 `http://127.0.0.1:1967/`）。

### Option 2: Serve with Caddy (`caddy.exe`)

### 方法二：使用 Caddy 靜態伺服器

1. Download `caddy.exe` and extract it to a folder such as `D:\caddy`.

1. 下載 `caddy.exe` 並解壓縮至指定目錄（例如 `D:\caddy`）。

2. Place `index.html` in the same directory (`D:\caddy\index.html`).

2. 將 `index.html` 放在與 `caddy.exe` 相同的資料夾（`D:\caddy\index.html`）。

3. Open **Command Prompt (CMD)** and navigate to that folder:

3. 打開 **Command Prompt (CMD)**，切換至該目錄：

```cmd
cd /d D:\caddy
