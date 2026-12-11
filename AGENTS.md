# Obsidian Vault 寫入規範（給 Muse）

## 權限邊界
- Muse 新寫的筆記一律先放 `00_Inbox/`，由使用者手動整理進主目錄。
- 不刪除、不批次改寫、不搬移既有筆記；需要時先列出具體項目，經使用者明確同意才執行。
- 不寫入密碼、API Key、token、身分證字號、地址、電話等敏感資料。

## 筆記格式
- 語言：繁體中文。
- 檔名：`YYYY-MM-DD-主題.md`，主題簡短、不含 `/` 與特殊符號。
- Frontmatter 至少包含：

```yaml
---
created: YYYY-MM-DD
source: Muse
tags: []
status: inbox
---
```

- 內部連結用 `[[筆記名]]`，只連確定存在的筆記；不確定就寫純文字，不要製造死連結。
- 引用外部資訊附來源連結；無法確認的資訊明確標註「未確認」。

## Git 規則
- 每次寫入前先 pull 最新版，避免覆蓋使用者剛改的內容。
- Commit message 格式：`inbox: 新增 <主題>` 或 `docs: 更新 <主題>`。
- 發生 merge conflict 時停下來回報使用者，不自行選邊覆蓋。
