# Flagsmith

| 儲存庫 | 預設分支 | 本目錄怎麼對待 |
| --- | --- | --- |
| `Flagsmith/flagsmith` | `main` | feature flag 與實驗平台（Django API、React 前端、Docusaurus 文件）。PR 規則：`CONTRIBUTING.md`、`.github/pull_request_template.md`，以及 `Flagsmith/AGENTS.md` 的 PR001–PR015 與 DC01–DC04 |

外部 checkout 是 `/Users/dennis/Desktop/upstream-src/Flagsmith/flagsmith`。原始碼不放進本儲存庫。

這個目錄是 `2026-11-26` 為 `#9120` 手動加入的，還沒列進 `config/targets.json`，所以日掃不會覆寫 `candidates.json`。

`#9120`（實驗完成後 rollout override 仍在分流）：程式部分已由 #9018／#9021 修好，在 v2.295.0 發版。剩下的文件落差在 `2026-11-26T13:27:26Z` 是 `READY_FOR_HUMAN_PR`，交付檔是 `plans/flagsmith-9120-pr-draft.md`。舊實驗的殘留 override 要問維護者（`plans/flagsmith-9120-maintainer-question.md`）。證據在 `evidence/flagsmith-9120.md`。
