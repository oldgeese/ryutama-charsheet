# CLAUDE.md

@apps/web/AGENTS.md

## PR

- PR を作成したら、続けて `/code-review high <PR番号>` でその PR をレビューし、指摘をユーザーに報告する。
- 指摘のうちどれを直すかはユーザーが決める。直すよう言われた指摘だけを直し、PR に反映する。
- PR の差分が変わる push をしたら、ループの終了後であっても、同じコマンドで再度レビューして指摘を報告する。直すよう言われなかった指摘は却下済みとして扱い、過去の回の却下済みの指摘と同じものは新規の指摘と分けて報告する。このループは、新規の指摘が 0 件になるか、新規の指摘のうちユーザーが直すよう言うものがなくなった時点で終える。

## 設計ドキュメント

`docs/superpowers/` の spec と plan は、書いた時点の記録として扱い、実装を変えても更新しない。例外は冒頭に「最新に保つ」と書いたものだけで、それにはコードから読み取れない判断（なぜそうしたか、扱わないもの）だけを書き、項目名や型はコードを参照させる。その判断を変える PR では、同じ PR でそのドキュメントも直す。

## Agent skills

### Issue tracker

Issues are tracked in this repo's GitHub Issues via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Uses the five default triage labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
