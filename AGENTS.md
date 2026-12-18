# SocialRadar Content Monitor Impl 規則

- 本 repo 是 Module Impl git
- 產品為 SocialRadar
- module id 為 `no1_content_monitor`

## 多層配對

- Spec git 是本 module 的行為規格仲裁端，位於同產品 `no3_product_specs/no1_content_monitor/`
- Design git 不建立，profile 為 app_basic
- 依公司 `company-impact` 核對模組配對，來源為 `~/Doc/ai-company/company_control/data/products/products_registry.md`。

---

## 架構分工

- 取得貼文與篩選依規格進行。本 Git 不提供抓取腳本，依當次授權選擇工具。
- 未確認當次範圍、收件端與傳送授權前不推播。產品文件不啟動巡邏或排程。
- 組訊息與推播段落為機械式流程，由本 repo 的 `push_to_discord.py` 承載
- 抓取端輸出的候選貼文清單，格式須符合本 repo `no1_candidates_schema.md` 定義後，才能餵給推播腳本

---

## 目錄責任

- `push_to_discord.py`
  - 讀取候選貼文 JSON，組裝 Discord embed 並推播
  - Webhook 位址一律讀環境變數 `DISCORD_WEBHOOK_URL`，不寫死於程式碼
- `no1_candidates_schema.md`
  - 候選貼文 JSON 的輸入格式說明

---

## 原生工作規則

- 任何改動先使用 `product-scope`
- Markdown 改動使用 `doc-markdown`
- Impl 變動要對照 Spec 的 `no3_logics/no1_content_monitor_logic.md`
- 跨層 branch 名稱必須一致
- 配對 commit 內容必須一致
- Webhook URL、API Key 等密鑰不得寫入本 repo 任何檔案

---

## 相容與漂移控制

- `AGENTS.md` 是本目錄的規則真相
- `CLAUDE.md` 只保留 Claude Code 入口
- 產品規則不得複製回相容入口
- 漂移檢查確認相容入口只含導向規則

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
