**Last updated**: 2026-03-29

# 本機啟動教學手冊（不使用 Docker）

本指南適用於在 Windows 環境下，以 **GitHub Copilot SDK** 作為 AI 提供者，在本機直接啟動專案，不依賴 Docker。

---

## 前置需求

| 工具 | 版本 | 說明 | 下載 |
|------|------|------|------|
| **.NET SDK** | 10.0+ | 執行與建置專案 | https://dotnet.microsoft.com/download |
| **Git Bash** | 最新版 | 執行 `doctor.sh` 腳本 | 隨 Git for Windows 安裝 |
| **Neo4j Community** | 5.x | 依賴圖資料庫（本機安裝） | https://neo4j.com/download-center/ |
| **SQLite CLI** | 最新版 | 產生遷移報告 | `winget install SQLite.SQLite` |
| **GitHub 帳號** | — | 需有 **GitHub Copilot 訂閱** | — |

---

## 步驟一：安裝 SQLite CLI

在 **Windows 命令提示字元（cmd）** 執行：

```cmd
winget install SQLite.SQLite
```

安裝完後**重開終端機**使其生效。

---

## 步驟二：啟動 Neo4j Community

1. 開啟 Neo4j Desktop 或 Neo4j 服務
2. 確認 Neo4j 已在以下連接埠運作：
   - Bolt：`bolt://localhost:7687`
   - HTTP（瀏覽器）：`http://localhost:7474`
3. 預設帳號為 `neo4j`，本專案使用的密碼為 `Aa123456`

> 若您的 Neo4j 密碼不同，請修改 `Config/appsettings.json` 中的 `ApplicationSettings.Neo4j.Password`。

---

## 步驟三：申請 GitHub Classic PAT

1. 前往 https://github.com/settings/tokens
2. 點選 **Generate new token (classic)**
3. 設定 Expiration（建議 90 天）
4. 勾選 **`copilot`** scope（僅需此一項）
5. 點選 **Generate token** 並複製 token（格式：`ghp_xxxxxxxxxx`）

> ⚠️ **只能用 Classic PAT**，Fine-grained PAT 目前不支援 Copilot scope。

---

## 步驟四：建立本機設定檔

在專案根目錄建立 `Config/ai-config.local.env`，內容如下：

```bash
# =============================================================================
# GitHub Copilot SDK Configuration (Local)
# =============================================================================

AZURE_OPENAI_SERVICE_TYPE="GitHubCopilot"

_CHAT_MODEL="claude-sonnet-4.6"
_CODE_MODEL="claude-sonnet-4.6"

AZURE_OPENAI_DEPLOYMENT_NAME="$_CODE_MODEL"
AZURE_OPENAI_MODEL_ID="$_CODE_MODEL"
AZURE_OPENAI_CHAT_DEPLOYMENT_NAME="$_CHAT_MODEL"
AZURE_OPENAI_CHAT_MODEL_ID="$_CHAT_MODEL"
AZURE_OPENAI_COBOL_ANALYZER_MODEL="$_CODE_MODEL"
AZURE_OPENAI_JAVA_CONVERTER_MODEL="$_CODE_MODEL"
AZURE_OPENAI_DEPENDENCY_MAPPER_MODEL="$_CODE_MODEL"
AZURE_OPENAI_UNIT_TEST_MODEL="$_CODE_MODEL"

AISETTINGS__SERVICETYPE="GitHubCopilot"
AISETTINGS__CHATMODELID="$_CHAT_MODEL"
AISETTINGS__CHATDEPLOYMENTNAME="$_CHAT_MODEL"
AISETTINGS__MODELID="$_CODE_MODEL"
AISETTINGS__DEPLOYMENTNAME="$_CODE_MODEL"
AISETTINGS__COBOLANALYZERMODELID="$_CODE_MODEL"
AISETTINGS__JAVACONVERTERMODELID="$_CODE_MODEL"
AISETTINGS__UNITTESTMODELID="$_CODE_MODEL"
AISETTINGS__DEPENDENCYMAPPERMODELID="$_CODE_MODEL"

# Not needed for Copilot SDK but set to avoid validation errors
AZURE_OPENAI_ENDPOINT="https://copilot-sdk-placeholder"
AISETTINGS__ENDPOINT="https://copilot-sdk-placeholder"
AISETTINGS__CHATENDPOINT="https://copilot-sdk-placeholder"

# GitHub Copilot PAT Authentication
# Classic PAT with 'copilot' scope (fine-grained PATs do NOT support this)
GITHUB_COPILOT_TOKEN="ghp_你的token貼在這裡"
```

將最後一行的 `ghp_你的token貼在這裡` 替換成步驟三取得的 PAT。

### 可用的模型清單

執行以下指令查詢您帳號可用的模型：

```bash
dotnet run --project CobolToQuarkusMigration.csproj -- list-models
```

常用選擇：

| 模型 | 用途 |
|------|------|
| `claude-sonnet-4.6` | 預設，品質與速度平衡（推薦） |
| `claude-haiku-4.5` | 速度優先 |
| `claude-opus-4.6` | 品質優先，較慢 |
| `gpt-5.1` | GPT 系列 |

如需更換模型，修改 `Config/ai-config.local.env` 中的 `_CHAT_MODEL` 與 `_CODE_MODEL`。

---

## 步驟五：確認 appsettings.json 設定

確認 `Config/appsettings.json` 中以下欄位：

```json
{
  "AISettings": {
    "ServiceType": "GitHubCopilot",
    "ModelId": "claude-sonnet-4.6",
    "DeploymentName": "claude-sonnet-4.6",
    "ChatModelId": "claude-sonnet-4.6",
    "ChatDeploymentName": "claude-sonnet-4.6"
  },
  "ApplicationSettings": {
    "Neo4j": {
      "Enabled": true,
      "Uri": "bolt://localhost:7687",
      "Username": "neo4j",
      "Password": "Aa123456"
    }
  }
}
```

> 若不需要 Neo4j 依賴圖功能，可將 `Neo4j.Enabled` 設為 `false`。

---

## 步驟六：放置 COBOL 來源檔案

將 COBOL 原始碼（`.cbl`、`.cpy`）放入：

```
source/
```

---

## 步驟七：建置與啟動

開啟 **Git Bash**，切換到專案根目錄：

```bash
cd /c/Users/你的使用者名稱/Desktop/Legacy-Modernization-Agents/Legacy-Modernization-Agents
```

**建置專案：**

```bash
dotnet build Legacy-Modernization-Agents.sln
```

**啟動選項：**

| 指令 | 說明 |
|------|------|
| `./doctor.sh run` | 完整遷移：分析 COBOL → 轉換 → 報告 → 啟動 Portal |
| `./doctor.sh portal` | 只啟動 Portal（瀏覽舊結果） |
| `./doctor.sh reverse-eng` | 只做逆向工程分析，不轉換 |
| `./doctor.sh convert-only` | 只做轉換，跳過分析 |

**執行完整遷移：**

```bash
./doctor.sh run
```

過程中會詢問：

1. **目標語言**：`1` = Java Quarkus，`2` = C# .NET
2. **速度模式**：建議選 `3`（BALANCED）

遷移完成後 Portal 自動開啟於 → **http://localhost:5028**

---

## 常用指令速查

```bash
./doctor.sh              # 健康檢查（驗證設定）
./doctor.sh portal       # 只啟動 Portal
./doctor.sh run          # 完整遷移
./doctor.sh reverse-eng  # 逆向工程（分析 COBOL 業務邏輯）
./doctor.sh convert-only # 只轉換（可重用上次的分析結果）
dotnet run --project CobolToQuarkusMigration.csproj -- list-models  # 列出可用模型
```

---

## 本次修正的 Bug（2026-03-29）

### Bug 1：GitHub Copilot SDK 認證失敗（`Failed to list models: 400`）

**問題描述：**  
Agent 在呼叫 AI 時出現 `Copilot SDK error: Execution failed: Error: Failed to list models: 400`，遷移流程完全無法執行。

**根本原因：**  
`ChatClientFactory.CreateGitHubCopilotChatClient()` 建立 `CopilotClient` 時使用了 `CopilotClientOptions`，設定了 `UseStdio = true` 並透過 `options.GitHubToken` 傳入 PAT。這與 `list-models` 指令使用 `new CopilotClient()` 無參數建構子的認證路徑不同，導致 SDK 在建立 session 時向 Copilot API 發出的 models 驗證請求收到 400。

**修正內容：**

1. **`Agents/Infrastructure/ChatClientFactory.cs`**  
   - 移除 `CopilotClientOptions { UseStdio = true }`
   - 改為傳入 `options: null`，讓 `CopilotChatClient` 使用無參數建構子

2. **`Agents/Infrastructure/CopilotChatClient.cs`**  
   - 新增判斷：當 `options == null && logger == null` 時，使用 `new CopilotClient()`（無參數），與 `list-models` 使用相同的認證路徑，確保認證一致

### Bug 2：模型名稱錯誤

**問題描述：**  
`Config/appsettings.json` 與 `Config/ai-config.local.env` 設定的模型名稱（`claude-sonnet-4`、`gpt-5.1-codex-mini`、`gpt-5.2-chat`）在 GitHub Copilot SDK 環境下不存在，導致請求失敗。

**修正內容：**

- **`Config/appsettings.json`**：將所有 model/deployment 欄位改為 `claude-sonnet-4.6`（透過 `dotnet run -- list-models` 確認的可用模型）
- **`Config/ai-config.local.env`**：`_CHAT_MODEL` 與 `_CODE_MODEL` 改為 `claude-sonnet-4.6`

---

## 疑難排解

| 錯誤 | 原因 | 解決方式 |
|------|------|----------|
| `Failed to list models: 400` | PAT scope 不對或模型名稱錯誤 | 確認 Classic PAT 有 `copilot` scope；執行 `list-models` 確認可用模型名稱 |
| `sqlite3 is not installed` | 缺少 SQLite CLI | `winget install SQLite.SQLite` 後重開終端 |
| `MSB1011: 請指定要使用哪個專案檔` | 目錄有多個專案 | 改用 `dotnet build Legacy-Modernization-Agents.sln` |
| Neo4j 連線失敗 | Neo4j 未啟動或密碼錯誤 | 啟動 Neo4j 並確認密碼；或設 `Neo4j.Enabled: false` |
| `chmod +x doctor.sh` | 腳本無執行權限 | 在 Git Bash 執行 `chmod +x doctor.sh` |
