DRAFT

這是給人用的交付檔。代理與 workflow 都不得張貼、推送或開 PR。PR 描述由人自己寫，下面只列參考事實。

## 位置

- 外部 checkout：`/Users/dennis/Desktop/upstream-src/Flagsmith/flagsmith`（`--depth 50` 的 clone）
- 本機分支：`docs/experiment-complete-rollout`，base 是 `d42d4a37def38129a19d247ed5b5c84c0f97e4cd`
- 改動**尚未 commit**：只有 `docs/docs/experimentation/analyse-an-experiment.md`（「Ending the experiment」一節）
- 證據：`09-flagsmith/evidence/flagsmith-9120.md`

## 建議的 PR 標題（人可改）

Flagsmith 的 PR002 要求 `type(Scope): <issue 名稱>`：

```
docs(Experimentation): After an experiment is completed, its rollout override keeps splitting identities
```

## Reference facts (not PR text — write the description yourself)

- Follow `.github/pull_request_template.md` (four checkboxes, "Changes", "How did you test this code?"). Flagsmith's PR003 also asks for a "Review effort: N/5" line. This is about 1/5.
- **Why:** the "Ending the experiment" section still tells users to end the experiment and then update the flag by hand. #9018 and #9021 (released in v2.295.0) replaced that flow with a rollout decision at completion, but did not update `docs/` (their docs checkbox is unticked). The outdated step is the flow #9120 reports.
- **Change:** the section now describes the three choices in the Complete experiment modal (Roll out control, Roll out a variant with the leading one pre-selected, Turn the flag off). It also states that the rollout override is removed, that the choice applies to the whole environment and not only the audience, and that it can't be undone. Wording follows `CompleteExperimentModal.tsx` and `RolloutDecisionPicker.tsx`, in British English.
- **Link:** use `Contributes to #9120`, not `Closes`. The code fix shipped separately, and whether the issue closes, or still needs a migration for experiments completed before v2.295.0, is the maintainers' decision.
- **Tested:** `npx prettier@3.3.3 --check` on the file passes; `make build` in `docs/` succeeds and the page renders the new section. `make lint`'s prettier step reports 170 files on unmodified `main` too (pre-existing, not this file).

## 開 PR 前（只有人能做）

1. 讀過 diff（`git -C /Users/dennis/Desktop/upstream-src/Flagsmith/flagsmith diff`）。
2. DC03：使用者在 `2026-11-26` 決定不附截圖。PR 裡寫明：這段描述的是 #9021 已合併的 UI，沒有新增畫面；reviewer 若要截圖再補。代理沒有生成截圖（本機 Docker daemon 未啟動，跑實驗還要接 warehouse）。
3. 想看渲染結果的話，在 `docs/` 跑 `npm install && make serve`。
4. commit message 自己寫。Flagsmith 不要求 DCO，但要先 `make install-hooks`（pre-commit）。
5. 要不要揭露 AI 協助、用什麼方式揭露，由人決定。
6. 考慮先在 issue 確認：`12:52` 那則認領留言是問回報者，不是問維護者，而且 issue 連到 Linear `ENG-693`，內部可能已有人在做。
7. 自己 fork、推送、開 PR，PR 描述自己寫。開 PR 後把 `09-flagsmith/candidates.json` 改成 `PR_OPEN`，附上 PR URL 與時間戳。
