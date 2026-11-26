DRAFT

這份檔案是給人改寫的草稿。第一行 `DRAFT` 表示尚未張貼。代理與 workflow 都不得把這份草稿貼到上游 issue、discussion 或 pull request。

## 要問維護者的問題

- org / repo：`Flagsmith/flagsmith`
- issue 或 PR 編號：#9120
- 問題（人寫，一問一事）：v2.295.0 之前就已 Complete 的實驗，rollout override 還留著，要等同一個 flag 的下一個實驗開始才會移除。你們希望用資料遷移清掉它們，還是只在文件或 release notes 說明？

## 已核對的事實

`last_verified_at`：`2026-11-26T13:27:26Z`

- #9018（`7052cea`）與 #9021（`f5274bf`）在 v2.295.0 發版；從那之後，Complete 要求選 rollout decision，並移除 rollout override
- `0020_add_experiment_rollout_decision.py` 只加了 `rollout_decision` 與 `rollout_variant` 兩個欄位，沒有 `RunPython`
- `_remove_superseded_experiment_rollouts`（`api/experimentation/services.py`）只在同一個 flag／環境的新實驗開始時，移除已完成或已刪除實驗的 override
- 系統 segment override 在 UI 是唯讀（#8792）

推論（未驗證）：從 2.291–2.294 升級的自架使用者，舊實驗的 override 會一直分流，直到他們開下一個實驗。

## 不要問的事

- 不要請維護者代為認領。
- 不要問「我直接寫遷移可以嗎」。先問他們要哪種做法。

## 張貼前

人決定要不要貼、貼在哪個討論串。貼出之後把狀態與網址寫回 `candidates.json`，並拿掉這份副本的草稿用途。本檔保留 `DRAFT` 字樣，直到人明確改掉。
