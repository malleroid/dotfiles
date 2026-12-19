# stack-profile

brew-new の判定と、手動の導入レビューで使う。
パッケージ一覧（flake.nix / Brewfile.* / mise）からは分からない運用の事情と、判定の基準をまとめる。
public repo なので、dotfiles から読み取れる範囲の事実だけを書く。

## 1. 運用の事情

### 端末・エディタ
- 端末は ghostty、作業は zellij の中で行う。tmux は使っていない
  - 画像表示やマルチプレクサを前提にするツールは、zellij で動くかを確かめる（互換性表があれば読む）
- メインのエディタは neovim。GUI エディタ（Zed、VS Code など）は補助
- worktree は gwq + `worktree-new` で作る。repo ごとの準備処理は `scripts/local/worktree-config.sh` で差し込む
  - worktree を自動で作るツールは、この準備処理を差し込めるかが論点になる

### 言語ランタイムと開発環境
- 開発は各 repo の Docker コンテナの中で行う。npm / npx / pip / cargo build / go build などをローカルで直接実行しない
- 動かすのにローカルでのビルドやパッケージの取得が必要なツールは、その分だけ不利になる

### AI エージェント周り
- 主力は Claude Code。設定は `dot_claude/`（CLAUDE.md、skills、hooks、plugins、permissions）にある。Codex と Copilot CLI も mise で入れている
- エージェントの UI やオーケストレーターは、Claude Code に加えて GitHub Copilot も扱えることが条件
- Claude Code をアプリ独自の UI で包むツールは、`~/.claude` の設定（hooks・skills・plugins）が効くかが論点になる
- ブラウザ操作は playwright mcp、chrome-devtools-mcp、Claude in Chrome
- 外部サービスとの連携は、claude.ai のコネクタ（Gmail・Calendar・Drive・Slack など）と `mcp/` の MCP サーバー
- 自作の仕組み
  - Agent Queue: エージェントにやらせる作業の待ち行列
  - cloud scheduled task: brew-new、release-digest などの定期実行
  - Agent Feedback Inbox
- 「作業を自動で拾う」「定期的に実行する」機能は、これらと重なるので新しく得られるものが少ない

### 音声・会議・メモ
- 音声入力は handy、aqua-voice、anomaly-hex（試用中）
- 文字起こしは speech.cpp（Haas-ja）、mlx-whisper など。日本語の精度を重視する
- 議事録とメモは Obsidian に集め、スキルで作成・検索している

### クラウド・インフラ
- Cloudflare を使っていて、今後広がる可能性がある（cf-terraforming、`cf`）
- Terraform を使う。Kubernetes は使っていない

### 導入経路の優先順位
- CLI: nixpkgs（flake.nix。バイナリキャッシュがあるもの）> mise（npm: / pipx: / github: / aqua:）> curl インストーラ（他に手段がないときだけ。`run_onchange_after_24-native-tools.sh.tmpl`）
- GUI: 公式 cask を Brewfile.casks に入れる
- Brewfile.formulae は macOS に統合されたものだけを入れる（今は container のみ）。普通の CLI は入れない
- 常に置いておく必要がないものは、dotfiles に入れずその場で試す

### 試用中のもの
- Brewfile.casks と flake.nix のコメントに `(trial against X)` / `(trial)` が付いているものが試用中
- 同じ領域で試用中のものがあるときは、新しい候補を増やさない方が比べやすい

## 2. 採用判定の基準

### 試す
次の 3 つをすべて満たすときだけ付ける。
1. 足りないところを埋めるか、既存の道具より具体的な点で勝っている（何に勝つのかを書く）
2. 上の運用の事情の中で動く（zellij、Docker の決まり、Copilot 対応など）
3. 判断を止めるような未確認の危険がない（権限、外部への送信、テレメトリ、サンドボックスのすり抜けなど）

満たすかどうかは、公式サイトのトップだけで判断しない。README の制限・互換性・セキュリティ・テレメトリの記述まで読む。

### 採用
「試す」の条件を満たし、試用を挟まずに入れてよいほど明らかなとき（公式ツールで空白を埋める、など）。

### 保留
条件のどれかを今は満たせないが、状況が変われば試す価値があるとき。
何がどうなったら見直すのか（例:「zellij#5648 がマージされたら」）を必ず書く。書けないなら「見送り」にする。

### 見送り
上記のどれにも当たらないとき。情報が取れず評価できないものは「見送り（情報不足）」とする。
