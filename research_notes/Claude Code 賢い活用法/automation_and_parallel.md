# Claude Code の自動化・スケール活用 調査ノート

調査日: 2026-12-07 (公式ドキュメント取得時点)
主な情報源: code.claude.com/docs の headless、agent-sdk/overview、github-actions、scheduled-tasks、sub-agents、hooks、permission-modes、routines (cloud scheduled tasks)、claude-code-on-the-web。Anthropic Engineering ブログ「multi-agent research system」(2025-06-13 公開)。
注意: 各ドキュメントページ本文には公開日が表示されていないものが多い。バージョン番号は本文に記載されたもの。ページの一部はツール取得時に文字数上限で切れており、未読部分の記述は確認していない。

## 1. 非対話・スクリプト利用モードと主要オプション

### Takeaway
`claude -p` (`--print`) が非対話利用の基本入口で、出力形式・権限・継続・予算などをフラグで指定する。CI やスクリプトでは `--bare` と明示的な許可リストの組み合わせが公式に推奨されている。

### Cited Findings
- `-p` を付けると任意の `claude` コマンドが非対話で実行される。成功時は終了コード 0、失敗時は非 0。不正なフラグは実行前に stderr へエラーを出す。実行中の失敗 (認証欠落など) は stdout に結果として出力される。 — [Headless](https://code.claude.com/docs/en/headless)
- `--output-format` は `text` (既定) / `json` / `stream-json`。`json` は `result`、セッション ID、メタデータを含み、`total_cost_usd` とモデル別内訳を含む。`total_cost_usd` は「client-side estimate」で実請求と異なる場合があると明記。 — [Headless](https://code.claude.com/docs/en/headless)
- `--json-schema` を `--output-format json` と併用すると結果が `structured_output` フィールドに入る。スキーマは検証されるが `format` キーワードは注釈扱いで強制されない。結果に `structured_output` がない場合 (Claude が依頼を断った等) があるため、利用前に存在確認が必要と明記。 — [Headless](https://code.claude.com/docs/en/headless)
- `stream-json` は `--verbose` と `--include-partial-messages` を併用してトークン単位のストリームを得られる。`result` 型メッセージを `type` で探すこと、後続のタスク通知が別ターンを起こしうることに注意。 — [Headless](https://code.claude.com/docs/en/headless)
- `--bare`: hooks、skills、カスタムコマンド、subagents、MCP サーバー、auto memory、CLAUDE.md の自動探索を省略し起動を速くする。認証は `ANTHROPIC_API_KEY` が必要 (bare モードは OAuth 認証情報とキーチェーンを読まない)。ドキュメントは「scripted and SDK calls に推奨、将来のリリースで -p の既定になる予定」と記載。 — [Headless](https://code.claude.com/docs/en/headless)
- `--bare` では `~/.claude/settings.json` の hook や `.mcp.json` の MCP サーバーは動かない。`--settings` / `--agents` / `--mcp-config` / `--plugin-dir` で必要なものを明示的に渡す。Agent SDK のフックコールバックも動かない。 — [Headless](https://code.claude.com/docs/en/headless)
- `--bare` を省略すると、`-p` は信頼していないフォルダでもプロジェクトの `.claude/settings.json` の hook と `.mcp.json` の MCP サーバーを実行し、ワークスペース信頼ダイアログも承認プロンプトも出ないと警告されている。 — [Headless](https://code.claude.com/docs/en/headless)
- 権限: `--allowedTools "Bash,Read,Edit"` で列挙したツールは確認なしで実行。`Bash(git diff *)` のような権限ルール構文を使える (末尾の ` *` の空白が重要)。`--permission-mode` は `auto` / `dontAsk` / `acceptEdits` など。`--permission-prompts none` (v2.1.259 以降) で承認待ちを拒否扱いにする。 — [Headless](https://code.claude.com/docs/en/headless)
- v2.1.302 以降、`claude -p` で権限モードを何も指定しない場合は Manual モードで起動し、承認が必要な呼び出しは拒否される。 — [Headless](https://code.claude.com/docs/en/headless)、[Permission modes](https://code.claude.com/docs/en/permission-modes)
- 継続: `--continue` (直近の完了済みセッション)、`--resume <session_id>` (ID 指定、別ディレクトリからでも可)、`.jsonl` トランスクリプトのパス指定も可。 — [Headless](https://code.claude.com/docs/en/headless)
- `--append-system-prompt` は既定を保ったまま追記。`--system-prompt` は既定を完全置換し、git status スナップショットも外れる。 — [Headless](https://code.claude.com/docs/en/headless)
- パイプ入力 (stdin) は 10MB が上限。超える場合はファイルに書いてパスを渡すよう案内。 — [Headless](https://code.claude.com/docs/en/headless)
- 停止: SIGTERM で終了コード 143、進行中のターンは記録されない。SIGINT または Agent SDK の `interrupt()` でターンを終えてから止める方法が案内されている。 — [Headless](https://code.claude.com/docs/en/headless)
- バックグラウンド待機: 完了後もバックグラウンド作業 (バックグラウンドコマンド、subagent、Monitor、自己ペース `/loop` の wakeup) を待つ。既定の上限は 10 分で、`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` で変更可能。`--max-budget-usd` の上限に達するとバックグラウンド作業は止められる。 — [Headless](https://code.claude.com/docs/en/headless)
- `-p` で利用できるもの: ユーザー起動のスキルとカスタムコマンド (`/skill-name` で開始)、`/model` などの引数付き形式。`/login` などターミナル UI 専用コマンドは不可。 — [Headless](https://code.claude.com/docs/en/headless)
- `--max-turns` は GitHub Actions の `claude_args` 経由で言及されており、コスト抑制策として推奨されている。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)

### Inferences
- CI 用途の公式的な安全寄りの組み合わせは「`--bare` + `ANTHROPIC_API_KEY` + `--permission-mode dontAsk` + 必要ツールだけの `--allowedTools`」と読める。ただし `--bare` では CLAUDE.md や hook が読まれないため、プロジェクト規約に依存する処理では挙動が変わる点を検証が必要。
- コスト把握はスクリプト側で `total_cost_usd` を集計する形になるが、ドキュメント自身が概算である点を明記しているため、請求の正として扱わない方がよい。

### Gaps
- `claude` の全フラグ一覧 (cli-reference) と `--input-format stream-json`、`--max-budget-usd` の詳細仕様は未取得。ヘッドレスページ内の言及のみで記述した。
- `--permission-prompt-tool` の仕様は未確認。

## 2. 自動化パターン (Agent SDK / GitHub Actions / スケジュール実行 / hooks)

### Takeaway
用途で選び分ける。開発中のポーリングは `/loop` (セッション依存)、セッションを閉じても動かすなら cloud scheduled tasks か GitHub Actions の `schedule`、アプリに組み込むなら Agent SDK、リポジトリの Issue/PR 上で人がトリガーするなら GitHub Actions の `@claude` を使う。hooks は決定的な制御 (拒否・検証・通知) に使う。

### Cited Findings

**Agent SDK (TypeScript / Python)**
- Claude Code と同じツール、エージェントループ、コンテキスト管理を、Python と TypeScript のライブラリとして自分のアプリケーションに組み込む。他言語では CLI を `-p --output-format json` でサブプロセス実行する方法が案内されている。 — [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- SDK の機能: 組み込みツール、hooks、subagents、MCP、permissions、sessions (resume/fork)、skills・commands・memory の読み込み、plugins。 — [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- 比較表: Agent SDK は「自分が運用するプロセス内で Claude Code のエージェントを組み込む」、Client SDK は「ツールループを自分で書く」、Managed Agents は「Anthropic がホストするエージェント」。 — [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- 認証の注意: Anthropic は、承認がない限りサードパーティ開発者が claude.ai ログインやレート制限を提供することを許可していない。API キー認証を使うよう明記。 — [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- ブランディング: 自社製品で "Claude Code" の名称や見た目を使うことは不可。 — [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- `system/init` イベントで model、tools、MCP サーバー、プラグインの読み込み状況を確認でき、`mcp_server_errors` や `plugin_errors` で CI を落とす判定に使える。 — [Headless](https://code.claude.com/docs/en/headless)

**GitHub Actions (`anthropics/claude-code-action@v1`)**
- 導入: `/install-github-app` で GitHub App とシークレット、ワークフローファイルを一括設定 (github.com のみ)。手動設定も可能。認証は `ANTHROPIC_API_KEY` または `CLAUDE_CODE_OAUTH_TOKEN` (`claude setup-token` で生成、Pro/Max/Ultra/Team/Enterprise)。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- `@claude` メンション (issue_comment、pull_request_review_comment 等) で起動するインタラクティブモード。`prompt` 入力を渡すと自動化モード (メンション不要、スケジュールや任意のイベントで実行)。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- 実行者チェック: Issue/PR イベントでは書き込み権限が必要 (`allowed_non_write_users` で例外指定可)。人間以外のボットは `allowed_bots` に列挙しない限り拒否され、ループ防止の意図が明記されている。スケジュール実行も cron を最後に変更したユーザーとして扱われる。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- 例: 毎日 09:00 UTC の `schedule` (cron) で `--model` と `--allowedTools` を `claude_args` に渡すレポート生成。public リポジトリでは 60 日間活動がないと schedule が無効化される。スケジュールは既定ブランチからのみ実行。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- 例: PR の opened/synchronize 等で `code-review` プラグインを実行し `--comment` でインラインコメントを投稿。fork からの PR はシークレットが渡されないため対象外。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- 組織展開: GitHub App は組織に 1 回、シークレットは組織レベルに置く。OIDC フェデレーション (`id-token: write`、`anthropic_federation_rule_id` 等) で長期シークレットを避けられる。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- コスト: GitHub Actions 分 + API トークン (サブスクリプションの OAuth トークンを使う場合はサブスクリプション側)。抑制策として `--max-turns`、ワークフローのタイムアウト、concurrency 制御、簡潔な CLAUDE.md が挙げられている。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- 注意: 既定の `GITHUB_TOKEN` で行った push は他のワークフローを起動しない。Claude の push で CI を回したい場合は GitHub App 認証を使う。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- 文書中のモデル ID 例 (`claude-opus-5-5`、`claude-sonnet-5`) はドキュメントの例示であり、本調査では存在と価格を検証していない。

**`/loop` とセッション内スケジュール (セッション依存)**
- `/loop 5m <prompt>` で固定間隔、`/loop <prompt>` で Claude が 1 分〜1 時間の間隔を自己決定。`/loop` 単独は組み込みの保守プロンプト (未完了作業、PR のレビュー・CI 対応、掃除) を実行。 — [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)
- ツール: `CronCreate` / `CronList` / `CronDelete`。1 セッションあたり最大 50 件。 — [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)
- 実行条件: Claude Code が起動中でアイドルのときだけ発火。取り逃しは補填されず、待機中に 1 回だけ発火。ターミナルを閉じると止まる。`--resume` / `--continue` で復元されるが、期限切れ・過去時刻のものは除外。 — [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)
- 定期タスクは作成から 30 日で期限切れ (v2.1.330 以降。それ以前は 7 日)。 — [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)
- ジッター: 定期タスクは最大で間隔の半分 (最大 30 分) 遅れて実行される。`*/5 * * * *` は遅れない。一回限りのタスクは :00 / :30 に設定すると最大 90 秒早く走る場合がある。 — [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)
- `loop.md` (`.claude/loop.md` が優先、`~/.claude/loop.md` が次点) で bare `/loop` の既定プロンプトを置き換え可能。25,000 バイトを超えた分は切り捨て。 — [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)
- `CLAUDE_CODE_DISABLE_CRON=1` で無効化可能。 — [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)

**Cloud scheduled tasks (旧 routines、research preview)**
- 保存された「プロンプト + リポジトリ + コネクタ」を Anthropic 管理のクラウドで実行。トリガーは schedule、API (bearer トークン付き HTTP POST)、GitHub イベント。ノート PC を閉じても動く。 — [Cloud scheduled tasks](https://code.claude.com/docs/en/routines)
- 最小間隔は 1 時間 (比較表)。既定の権限モードは auto mode。ローカルファイルへのアクセスはなく、毎回クローンした新しい状態で動く。 — [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)
- Desktop scheduled tasks はローカルマシンで動く別種 (マシンの電源が必要、ローカルファイルにアクセス可能)。 — [Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)
- Team/Enterprise では組織設定の「Remote sessions」トグルが必要。 — [Cloud scheduled tasks](https://code.claude.com/docs/en/routines)

**Cloud sessions (claude.ai/code、`--cloud`、`--teleport`)**
- Pro、Max、Ultra、Team、および一部の Enterprise で利用可能。クラウド VM の別料金はなく、プランの利用上限を消費する。 — [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)
- 複数タスクを並列実行するとレート制限をその分消費する。 — [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)
- `/autofix-pr` でターミナルから PR の自動修正セッションを開始できる。GitHub は base ブランチ更新によるコンフリクトを webhook で通知しないため、自動では解決されない。 — [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)
- ネットワークアクセスの既定は Limited (パッケージレジストリ等の既定許可リスト)。 — [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)

**hooks**
- イベントは 34 種 (ページの記載による): セッション (`SessionStart`、`Setup`、`SessionEnd`)、ターン (`UserPromptSubmit`、`Stop` 等)、ツール呼び出し (`PreToolUse`、`PermissionRequest`、`PostToolUse` 等)、その他 (`SubagentStart/Stop`、`TaskCreated/Completed`、`PreCompact`、`WorktreeCreate` 等)。 — [Hooks](https://code.claude.com/docs/en/hooks)
- 種別: `command`、`http`、`mcp_tool`、`prompt` (単発の判定)、`agent` (実験的、ツール付きの検証)。 — [Hooks](https://code.claude.com/docs/en/hooks)
- 終了コード: 0 は成功 (stdout の JSON を適用)、2 は遮断 (stderr が理由になる)、その他は非遮断エラー (`onFailure: "block"` を付けた場合を除く)。exit 2 は PreToolUse では `allow` を返しても遮断される。 — [Hooks](https://code.claude.com/docs/en/hooks)
- `PreToolUse` の `permissionDecision` は `allow` / `deny` / `ask` / `defer`。`continue: false` だけでは遮断されず、`permissionDecision: "deny"` が必要。 — [Hooks](https://code.claude.com/docs/en/hooks)
- 既定タイムアウトは command/http/mcp_tool が 600 秒、prompt が 30 秒、agent が 60 秒。PreToolUse ではタイムアウトしても既定では遮断されない。`onFailure: "block"` は v2.1.295 以降。 — [Hooks](https://code.claude.com/docs/en/hooks)
- 自動化の例: `PostToolUse` で matcher `Edit|Write` に lint スクリプトを割り当てる。 — [Hooks](https://code.claude.com/docs/en/hooks)
- `--bare` と `-p`: `--bare` では `--settings` で渡した hook、プラグインの hook、Agent SDK のコールバックは動かない。 — [Headless](https://code.claude.com/docs/en/headless)

### Inferences
- 「決まった時刻に外部から実行」なら cloud scheduled tasks か GitHub Actions の `schedule`、「手元の状態を使って定期確認」なら Desktop scheduled tasks、「セッション中の短時間の監視」なら `/loop` と使い分けられる。
- hooks は確率的なモデル判断に頼らず決定的にポリシーを強制する手段として位置付けられている (`if` フィルタは "best-effort" とドキュメントに明記)。強制したい制約は hook と permission ルールの両方で掛ける方が安全と読める。

### Gaps
- Agent SDK の Python/TypeScript の API 詳細、Quickstart は未取得。
- Channels (外部イベントをセッションへ直接流す機能) は未調査。
- scheduled-tasks ページには内部リンク `#seven-day-expiry` が残っているが、本文は 30 日と記述しており、ページ内で食い違いがある (ドキュメント側の不整合の可能性)。
- cloud scheduled tasks の日次実行回数などの上限値は、取得したページ本文では確認できなかった。
- hooks ページは文字数上限で切れており、セキュリティ警告 (hooks がユーザー権限で動く旨) の明文は取得範囲で確認できなかった。

## 3. Subagent と並列エージェントの使い方とトレードオフ

### Takeaway
subagent は「大量の出力を親のコンテキストに入れたくない独立したサブタスク」に使う。並列化の効果は並列化しやすいタスク (調査・検索) で大きく、コーディングの多くは並列化しにくい。コストは subagent ごとに増え、トークンが最大の性能要因でもある。

### Cited Findings
- subagent は独自のコンテキストウィンドウ、カスタムのシステムプロンプト、ツール制限、権限ルールを持つ。Markdown の YAML frontmatter で定義し、`name` と `description` が必須。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 主な用途: 検索結果・ログ・ファイル内容で親の会話が溢れるような副次タスク。subagent は最終結果の要約だけを親に返す。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 組み込み: `Explore` (読み取り専用、quick/medium/very thorough)、`Plan` (plan モード用の調査)、general-purpose (全ツール)、その他 `claude-code-guide` (Haiku) など。Explore と Plan は CLAUDE.md と git status を省いて高速化。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 定義の配置の優先順位: managed settings、`--agents` フラグ、`.claude/agents/` (プロジェクト)、`~/.claude/agents/` (ユーザー)、プラグイン。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 公式の警告: 「詳細な結果を返す subagent を多数動かすと大量のコンテキストを消費しうる。各 subagent も実行中に自分のトークンを使う」。subagent のリクエストは通常のセッションと同じ利用上限に計上される。description の合計が 15,000 トークンを超えると起動時に警告。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 並列: 親から起動した subagent は既定でバックグラウンド実行 (web-fetch を除く)。同時実行の既定上限は 20 (`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` で変更、v2.1.217 以降)。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 入れ子: 既定で最大 3 階層まで。`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` で変更、`1` で入れ子を禁止。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 権限: 親が `bypassPermissions` / `acceptEdits` / auto mode なら subagent は親のモードを使い、自身の `permissionMode` は無視される。プラグイン由来の subagent は `hooks`、`mcpServers`、`permissionMode` フィールドを無視する (安全上の理由)。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 使い分け: 頻繁な往復や段階的な調整、複数フェーズで共有する文脈が多い場合、素早い変更、低レイテンシが必要な場合は親の会話で行う。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 大規模・長時間の作業は別セッションまたは agent teams を使うよう案内 (agent teams の詳細は未確認)。 — [Subagents](https://code.claude.com/docs/en/sub-agents)
- Anthropic Engineering (2025-06-13): 内部の research eval で、Opus 4 を統括役、Sonnet 4 を subagent とするマルチエージェント構成が単一の Claude Opus 4 より 90.2% 高い性能。 — [Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system)
- 同記事: 「token usage by itself explains 80% of the variance」(BrowseComp 評価)。 — [Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system)
- 同記事のトークン倍率: 「agents typically use about 4× more tokens than chat interactions」「multi-agent systems use about 15× more tokens than chats」。 — [Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system)
- 同記事の適性: 大量の並列化が効くタスク、単一のコンテキストウィンドウを超える情報、ただし「タスクの価値が増えた性能のコストを正当化できる程度に高いこと」が条件。全エージェントが同一文脈を共有する必要がある領域は不向き。「ほとんどのコーディングタスクは調査タスクより並列化可能な部分が少ない」。「LLM エージェントは実時間でのエージェント間調整がまだ得意でない」。 — [Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system)
- 推奨の検討順: 単一エージェントで足りるかを先に確認し、価値が高く並列化できる作業にだけ複数構成を使う、という位置付け (同記事の記述に基づく)。

### Inferences
- Claude Code での典型的な使い分け: 読み取り中心の探索は `Explore` subagent に委譲して親の文脈を守り、実装は親セッションで一貫して行う。独立した PR や課題は別々のセッション (ローカルまたは cloud) に分ける方が、文脈の汚染と調整コストを避けやすい。
- コスト見積もりは、subagent 数 × 各 subagent のトークン量で増える。上記 4x/15x は研究システムの数値であり、Claude Code の作業量にそのまま当てはまる保証はない。
- レート制限はセッションをまたいで共有されるため、並列数を増やすと全体の上限に早く当たる (cloud sessions の記述から)。

### Gaps
- agent teams の仕様、料金、制約は未取得。
- git worktree を使った並列作業 (`EnterWorktree` 系ツールの存在は確認したが、公式ページは未取得)。
- subagent ページは全 114,526 文字中 100,000 文字までを読んだ。残りの部分 (自動圧縮などの詳細) は未確認。
- Anthropic Engineering の 15x は同記事の数値。二次資料 (第三者記事) の数値は採用していない。

## 4. 自動実行時の安全性・権限の推奨

### Takeaway
無人実行では「明示的な許可リスト + 承認不要の拒否 (dontAsk) + 隔離環境」が基本。`bypassPermissions` (`--dangerously-skip-permissions`) は隔離されたコンテナや VM に限定し、auto mode は分類器が補助するもので安全保証ではない。

### Cited Findings
- 権限モード: `default` (Manual)、`acceptEdits`、`plan`、`auto` (分類器が確認を代行)、`dontAsk` (承認が必要な呼び出しをすべて拒否)、`bypassPermissions` (すべて実行)。CLI では `manual` が `default` の別名。 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- 公式の注意: 「Only use this mode in isolated environments like containers, VMs, or dev containers without internet access, where Claude Code cannot damage your host system.」 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- 「bypassPermissions offers no protection against prompt injection or unintended actions.」 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- `--dangerously-skip-permissions` は Linux/macOS で root や sudo 下では、認識されたサンドボックスでない限り拒否される。非 root ユーザーで実行するよう案内。 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- 拒否ルールはすべてのモード (bypassPermissions を含む) で有効。`.git`、`.claude`、`.mcp.json` などの保護パスは bypass で許可される。 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- auto mode: 分類器が「依頼範囲を超える行為」「未知のインフラへの接続」「敵対的なコンテンツに従う行為」をブロックする。公式は「reduces permission prompts but does not guarantee safety」と明記。連続 3 回または合計 20 回のブロックで承認プロンプトに戻る。API アカウントやクラウド経由では分類器の呼び出しもトークンに計上され、各アクションの前に往復の遅延が入る。会話中の境界指示は規則として保存されず、圧縮で失われうる。 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- 既定の分類器モデルはドキュメント上 Claude Sonnet 5 と記載 (本調査では検証していない)。subagent については、委譲タスク・各行為・最終報告の 3 点を検査。 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- CI の推奨代替: bypass の代わりに `--permission-mode dontAsk --allowedTools "Bash(npm test)" "Read"` のような厳密な許可リスト。 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- 無人実行の拒否設定: `--permission-prompts none` は実行 1 回分のみ有効。恒久的には `permissions.denyInsteadOfPrompting: true` を user/managed 設定に置く。 — [Headless](https://code.claude.com/docs/en/headless)
- 管理者は `permissions.disableBypassPermissionsMode` や `permissions.disableAutoMode` で無効化できる。 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- クラウドセッションは settings ファイル内の `defaultMode: "bypassPermissions"` や `"dontAsk"` を無視する。 — [Permission modes](https://code.claude.com/docs/en/permission-modes)
- hooks は現在のディレクトリで Claude Code の環境を引き継いで動く。プロジェクト階層の hook はワークスペース信頼に従う。管理者は `allowManagedHooksOnly` でユーザー・プロジェクト・プラグイン由来の hook を禁止できる。 — [Hooks](https://code.claude.com/docs/en/hooks)
- GitHub Actions: 最小権限のパーミッションを付与し、Claude の変更はマージ前にレビューすること、API キーは必ずシークレットに置くこと、が公式の推奨。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- GitHub App の権限は単一セットで、Actions・Administration・Contents・Workflows などの広い権限を含む。Action だけに限定したい場合は Contents、Issues、Pull requests のみのカスタム App を作る選択肢がある (ただし Code Review 等には公式 App が必要)。 — [GitHub Actions](https://code.claude.com/docs/en/github-actions)
- クラウド sessions の既定ネットワークは Limited。Default 環境のネットワーク制限が実行に影響する。 — [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)

### Inferences
- 推奨される階層: (1) 隔離環境 (コンテナ、非 root、ネットワーク制限) を用意する、(2) `dontAsk` と厳密な `--allowedTools` で許可を絞る、(3) deny ルールと hook で禁止事項を決定的に止める、(4) 結果は人間がレビューしてからマージする。auto mode は (2) の代替ではなく補助と読める。
- `-p` で `--bare` を付けない場合、信頼していないリポジトリの hook と MCP が動くため、CI で外部からの PR を扱うときは特に注意が必要。
- 既定の GitHub Actions のトークンでは後続 CI が起動しないという仕様は、「Claude の push 後に CI を走らせたい」設計で見落としやすい。

### Gaps
- claude-code-action の security.md、サンドボックス (Bash sandbox) のドキュメント、cloud environments の詳細は未取得。
- 「hook がユーザー権限で動くことの警告」は取得範囲のページ本文では確認できず、推定にとどめる。
- 分類器のモデル名 (Claude Sonnet 5) とブロック閾値 (3 連続 / 20 回) は公式ページの記述に基づくが、本調査では実動作を検証していない。
