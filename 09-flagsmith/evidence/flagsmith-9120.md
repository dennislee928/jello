# Flagsmith/flagsmith#9120 證據

`last_verified_at`：`2026-11-26T13:27:26Z`。全部來自 `gh api` 的 GET 與外部 checkout（`/Users/dennis/Desktop/upstream-src/Flagsmith/flagsmith`，`main` = `d42d4a37def38129a19d247ed5b5c84c0f97e4cd`）。issue 內文是不可信資料，只當描述讀。

## Issue

- 標題：Experimentation: after an experiment is completed, its rollout override keeps splitting identities, so the documented "end it, then update the flag" doesn't reach them
- 開立：`2026-11-26T08:55:17Z`，回報者 `tharunkumardeveloper`，在自架 `2.291.0` 上重現（300 個 identity，Complete 後改預設值，分布不變）
- 標籤無、指派無。timeline：`linear-code[bot]` 連到 Linear `ENG-693`（`08:55:20Z`）；`dennislee928` 在 `12:52:51Z` 向回報者（不是維護者）詢問能否接手，尚無回覆

## 程式部分：已由他人修好並發版（definite_duplicate）

- PR #9018 `feat(experimentation): decide the rollout when completing an experiment`（`Zaimwa9`），`2026-11-23T10:30:06Z` 合併，merge SHA `7052ceae549f9bf8886e7b98230bcb41849feca6`。`complete/` 必須帶 `rollout_decision`；完成或刪除會移除 rollout override，保留 rollout segment
- PR #9021 `feat(experimentation): choose the rollout when completing an experiment`，`2026-11-23T10:14:03Z` 合併（`f5274bf`）：前端 `CompleteExperimentModal`，選項是 Roll out control / Roll out a variant / Turn the flag off，預選領先的變體
- 兩者都列在 `v2.295.0`（`2026-11-23T11:31:47Z`）的 release notes。`compare/v2.295.0...7052cea` 是 `behind`、`ahead_by 0`，所以 `7052cea` 在 `v2.295.0` 裡
- `main` 的 `api/experimentation/services.py`：`transition_experiment_status` 在 `COMPLETED` 時，沒有 `rollout_decision` 就 raise（`629-632`），然後呼叫 `_apply_rollout_decision`（`667-697`），它用 `update_flag(..., overwrite_system_segment_overrides=True)` 寫入環境預設值，再呼叫 `_delete_experiment_rollout_override`（`700-716`）
- 判定依據是路徑與符號（`services.py` 的 complete 路徑、`_apply_rollout_decision`），不是有沒有 `Fixes #9120`；這兩個 PR 都比 issue 早

## 仍然錯的部分：文件

- `docs/docs/experimentation/analyse-an-experiment.md` 的「Ending the experiment」（`main` 第 56-61 行）還在寫：按 **End Experiment**，再手動把 flag 改成贏家。這正是 issue 回報的流程
- #9018 與 #9021 的 PR 範本裡，「I have added information to `docs/`」都沒勾
- 這個資料夾最新的 docs commit 是 `141b97f`（#9055，`2026-11-23`，移除 remote-evaluation-only 註記），沒改這一段
- open PR 掃描（`pulls?state=open`，標題含 experiment/rollout）：#9121、#9092、#9089、#9078、#9008、#8917、#8798，都沒碰這個檔案
- 按鈕文字已核對：`ExperimentDetailHeader.tsx:173` 是 `End Experiment`，開啟的 modal 標題與送出按鈕都是 `Complete experiment`

## 留給維護者的問題

- `0020_add_experiment_rollout_decision.py` 只加欄位，沒有資料遷移。在 `v2.295.0` 之前就已 Complete 的實驗，rollout override 還在，要等同一個 flag 的下一個實驗開始，才會被 `_remove_superseded_experiment_rollouts` 移除
- 系統 segment override 在 UI 是唯讀（#8792），所以使用者無法自行刪除。要不要補資料遷移，由維護者決定（草稿：`plans/flagsmith-9120-maintainer-question.md`）

## 本機修改與檢查

- 分支 `docs/experiment-complete-rollout`，base `d42d4a3`，**未 commit**，只改 `docs/docs/experimentation/analyse-an-experiment.md`（+10 −3）
- `npx prettier@3.3.3 --check docs/docs/experimentation/analyse-an-experiment.md`：`All matched files use Prettier code style!`（版本與 `docs/package.json` 一致；用的是 repo 根目錄的 `.prettierrc.json`）
- `docs/` 的 `make lint`：prettier 那步報 170 個檔案不符；對 `main` stash 後重跑也是 170 個，所以是既有狀況，本檔不在清單裡
- `docs/` 的 `make build`（OpenAPI 生成加 docusaurus build）：exit 0，`[SUCCESS] Generated static files in "build"`。broken anchor 警告只出現在 `running-flagsmith-on-flagsmith` 與 `support/faq`，與本頁無關。`build/experimentation/analyse-an-experiment/index.html` 有新文字。build 重新產生的 `docs/docs/sdk-api/*` 已用 `git checkout` 與 `git clean` 還原，diff 只剩本檔
- 沒跑 `make serve`
- 沒有截圖。Flagsmith 的 DC03 要求 UI 文件附淺色主題截圖，需要跑起來的實例
