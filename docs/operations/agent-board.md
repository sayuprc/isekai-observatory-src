# Agent Board

複数の worktree で並列に動かしている agent の「今の状態」を、1 つの tmux 画面で見るための手順

## 構成

あなたは各 worktree の司令塔 agent とだけやり取りし、司令塔が作業者 (subagent) に作業を任せる前提で組んでいる

```
┌──────────────┬──────────────┐
│ 司令塔 wt-1   │ 司令塔 wt-2   │
├──────────────┼──────────────┤
│ 司令塔 wt-3   │ agent board  │
└──────────────┴──────────────┘
```

作業者は pane を持たず、agent board の各 worktree のカードに集計して出る

## 起動

worktree を `mise run worktree:new <branch>` で作ってから、1 から 3 個の worktree を指定して起動する

```bash
mise run agents:up feature/a feature/b feature/c
```

agent は既定で `claude` を起動する

worktree ごとに変えるときは `<target>=<command>` で指定する

```bash
mise run agents:up feature/a feature/b=codex
```

すべての pane の既定を変えるときは `AGENT_CMD` を使う

起動済みの `isekai-agents` session があれば、新しく作らずにそれを開く

ボードだけを別の端末で見たいときは `mise run agents:board` を使う

## 表示

worktree ごとに 1 枚のカードを出す

```
feature/a ────────────────────────── ⚠ 許可待ち 2m
 目的  通知の再送処理にリトライ上限を入れる
 現状  上限値を 3 にするか確認したい
 動き  作業者 作業中 1 / 完了 2  Bash: pnpm test
```

| 項目 | 内容 |
|---|---|
| 見出しの状態 | `⚠ 許可待ち` (誰かがあなたの許可待ち) / `▶ 作業中` / `● 返答待ち` (司令塔のターンが終わった) の順に優先して出す |
| 目的 | 司令塔が登録した目的。未登録なら最初の指示の 1 行目 |
| 現状 | 司令塔が登録した現状と、司令塔の最後の発言の 1 行目のうち新しい方 |
| 動き | 状態ごとの作業者の数 (作業中 / 許可待ち / 完了、0 人の状態は出さない) と、直近のツール実行や許可待ちの内容 |

完了した作業者は 10 分で集計から外れる

セッションが終了すると、その worktree のカードは消える

## 仕組み

各 agent の hook が `tools/agent-board/report.sh` を呼び、agent ごとの状態ファイルを上書きする

hook 入力の形の違いは `report.sh` だけで吸収し、ボードと起動スクリプトはどの agent にも依存しない

| agent | hook の設定 | 作業者の区別 |
|---|---|---|
| Claude Code | `.claude/settings.json` | `agent_id` / `agent_type` で区別できることを確認済み |
| Codex | `.codex/hooks.json` | 未検証。識別子がなければ司令塔の行にまとまる |
| Cursor | `.cursor/hooks.json` | 未検証。識別子がなければ司令塔の行にまとまる |

Codex は、hooks を追加・変更すると初回にその hook を信頼するかの確認が出る

状態ファイルは worktree をまたいで共有するため、`/tmp/isekai-observatory-worktree/<hash>/agent-board/` に置く

`agents:up` は司令塔の pane に `AGENT_BOARD=1` を渡す

この環境変数があるセッションでは、`SessionStart` hook が司令塔に「目的と現状を自分で登録する」指示を渡す

作業者は `SessionStart` を通らないので、この指示は届かない

司令塔は次のコマンドで目的と現状を登録する

```bash
bash tools/agent-board/report.sh goal "通知の再送処理にリトライ上限を入れる"
```

```bash
bash tools/agent-board/report.sh note "上限値を 3 にするか確認したい"
```

Claude Code はこのコマンドを実行するたびに許可を求めるので、煩わしければ自分の設定で `Bash(bash tools/agent-board/report.sh goal *)` と `Bash(bash tools/agent-board/report.sh note *)` を許可する

hook を持たない agent や手元の作業は、次のように手で状態を出せる

```bash
bash tools/agent-board/report.sh state working "手で作業中"
```

手で出した状態は `bash tools/agent-board/report.sh state ended` で消す
