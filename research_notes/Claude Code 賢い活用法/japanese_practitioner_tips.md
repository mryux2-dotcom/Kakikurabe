# Claude Code を使う日本語話者の実践Tips

調査日: 2026-12-07（セッションの日付）。対象は2025年以降を優先。

## 調査の範囲と確度（必ず読むこと）

- **本文を直接確認できたのは公式ドキュメント（code.claude.com の memory と hooks-guide の冒頭部分）のみ。** zenn.dev、qiita.com、dobachi.github.io、weel.co.jp、atmarkit.itmedia.co.jp、claudecode.jp は、このセッションのネットワークから名前解決できず取得できなかった。support.claude.com の記事もリダイレクトエラーで本文を取得できなかった。note.com は検索していない。
- そのため、日本語の個人記事の内容は**検索エンジンが返した要約（スニペット）に基づく**。要約の正確性は未検証で、記事の公開日も多くは確認できていない。記事の公開日が分かるのは URL に日付がある dobachi（2025-07-26）と atmarkit（URL から 2026-09-17）のみ。
- 「広く共有」の判定は、検索結果で複数の独立したURL（公式、Zenn、Qiita、ブログ、メディア）に同じ内容が現れたかで行った。閲覧数やスター数は確認していない。
- 出典の表記: 「公式・検証済み」は本文を取得して確認したもの。「要約のみ」は検索要約に由来するもの。

---

## 1. CLAUDE.md や設定の使い方として有用とされるパターンは何か

### Takeaway
日本語記事の中心は「CLAUDE.md を短く、具体的に、検証可能な指示に保つ」という考え方で、公式ドキュメントの推奨とも一致する。個人記事に載った具体的なテンプレート本文は取得できていないため、実例の中身は未確認。

### Cited Findings
- CLAUDE.md は各セッションの開始時に読み込まれる平文のマークダウンで、強制設定ではなくコンテキストとして扱われる。指示が具体的で簡潔なほど従われやすい。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)（広く共有: 公式と複数の解説が一致）
- 公式は、CLAUDE.md を 200 行以下に抑え、見出しと箇条書きで構造化することを推奨。例として「2 スペースのインデントを使う」「コミット前に `npm test` を実行する」「API ハンドラーは `src/api/handlers/` にある」のような検証可能な書き方を挙げる。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- 「同じ説明を次のセッションでも繰り返すなら CLAUDE.md に書く」「同じ間違いを 2 回したら追加する」という運用基準が公式に書かれている。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- 公式は、`/init` で開始用の CLAUDE.md を生成し、既存ファイルがあれば上書きせず改善を提案するとしている。`/doctor prompt-audit` で古い指示や矛盾する指示を検査できる（変更は依頼するまで行われない）。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)（単一情報源: 公式のみ。個人記事での言及は未確認）
- 個人用の設定は `CLAUDE.local.md` に書き、`.gitignore` に入れる。ユーザー単位は `~/.claude/CLAUDE.md`。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- CLAUDE.md 内のブロックレベル HTML コメント（`<!-- -->`）は注入前に削除される。メンテナー向けメモを、トークンを消費せずに残せる。コードブロック内のコメントは残る。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)（単一情報源）
- `@パス` 構文で別ファイルを取り込める（最大 4 階層）。ただし取り込んだファイルも同じコンテキストに載るため、コンテキスト量は減らない。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- ファイルの種類ごとの指示は `.claude/rules/` に分け、YAML フロントマターの `paths` でスコープできる。一致するファイルを扱うときだけ読み込まれる。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)（広く共有: 公式が推奨する分割方法として、解説記事の「ルールとスキルを分ける」話とも整合）
- 日本語の解説では、CLAUDE.md を「初日の新しいチームメイトへのブリーフィング」に例える説明がある（Claude 公式ブログの日本語版）。 — [claude.com/ja の記事](https://claude.com/ja/blog/using-claude-md-files)（要約のみ）
- DataCamp の日本語解説は、CLAUDE.md は短く保つべきだとし、システムプロンプトに既に約 50 の指示があり、指示が約 150〜200 を超えると追従が劣化し始めるという主張を載せている。 — [DataCamp](https://www.datacamp.com/ja/tutorial/writing-the-best-claude-md)（要約のみ、単一情報源。出典の研究は未確認）
- 「スキルは関連するときだけ読み込まれるため、CLAUDE.md よりコンテキストを軽く保てる」という説明が複数の要約に出てくる。公式も、スキルはタスクに関連するときか呼び出されたときだけ読み込まれると説明している。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)（広く共有）
- Qiita の記事「CLAUDE.mdの書き方と注意点」が日本語の実践解説として検索に出たが、本文は取得できず。 — [Qiita](https://qiita.com/jyas-protein/items/9cc733d2ed7f80bef7a1)（要約のみ、本文未確認、公開日不明）

### Inferences
- 日本語の解説で見かける CLAUDE.md の書き方（短く、具体的に、検証可能に）は、公式の推奨と一致しており、公式を読めば十分な範囲と思われる。
- 「指示数の上限」（DataCamp）と「200 行の目安」（公式）は単位が違うため直接比べられない。どちらも根拠の強さは確認できていない。

### Gaps
- 個人記事に載っている CLAUDE.md の実際の雛形（コーディング規約、禁止事項、ワークフローの書き方）は本文未取得。Zenn や Qiita の本文を読めていないため、「どんな内容が実用的とされているか」の具体例は報告できない。
- 公開日とツールのバージョンは、本文を読めていない記事では確認できず。

---

## 2. よく共有されるカスタムコマンド・hooks・MCP連携は何か

### Takeaway
カスタムコマンド（`.claude/commands/` の Markdown）、hooks による自動処理（通知、保存時の整形）、サブエージェントへの作業分担が、複数の日本語記事で繰り返し取り上げられている。MCP は「どのサーバーがおすすめか」の一覧は見つからず、用途別の分類という形でのみ確認できた。

### Cited Findings

**カスタムコマンド**
- カスタムコマンドは Markdown ファイルで定義する再利用可能なプロンプト。プロジェクト単位は `.claude/commands/`、ユーザー単位は `~/.claude/commands/` に置く。引数は `$ARGUMENTS` で受け取り、`!` を使うと Bash の実行結果をプロンプトに埋め込める。 — [dobachi（2025-07-26）](https://dobachi.github.io/memo-blog/2025/07/26/Introduction-to-Claude-Code-Custom-Commands)、[Zenn（driller）](https://zenn.dev/driller/articles/06f916dc73a514)（広く共有: 2 件以上の独立した記事の要約で一致。本文は未確認）
- 実例として、エージェントが出す不要な出力を取り除くコマンドを使っているという紹介がある。 — [Zenn（driller）](https://zenn.dev/driller/articles/06f916dc73a514)（要約のみ、単一情報源）

**hooks**
- hooks は、Claude Code の特定のタイミングで実行される自分で定義したシェルコマンド。LLM の判断に頼らず、決まった処理を必ず実行できる。設定は `settings.json` の `hooks` ブロックに書く。 — [公式・検証済み](https://code.claude.com/docs/ja/hooks-guide)
- 公式の例は `Notification` イベントで、Claude が入力を待っているときにデスクトップ通知を出す（macOS の `osascript` 例）。既存の `hooks` キーがある場合は、イベントを兄弟キーとして追加する。 — [公式・検証済み](https://code.claude.com/docs/ja/hooks-guide)（広く共有: 通知の用途は複数の記事の要約にも出てくる）
- 保存時のフォーマッタ（prettier など）を PostToolUse 相当で自動実行する例が、Zenn の記事として紹介されている。 — [Zenn（coji）](https://zenn.dev/coji/articles/claude-code-hooks-prettier-auto-format)（広く共有: 整形の自動化は複数の Zenn 記事の要約に出現。本文は未確認）
- 設定ファイルは 3 種類（`~/.claude/settings.json`、`.claude/settings.json`、`.claude/settings.local.json`）。 — [Zenn（tatsuqumo）](https://zenn.dev/tatsuqumo/articles/5638af5649ad4e)（要約のみ。`settings.local.json` は公式 memory ページの `CLAUDE.local.md` の考え方とも整合）
- 「決まったことを確実にブロックしたいなら、CLAUDE.md ではなく PreToolUse hook を使う」は公式の明示的な推奨。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- 「セッション終了時（Stop）に CLAUDE.md を更新する」hook の例が Zenn の記事で紹介されている。 — [Zenn（hatappo）](https://zenn.dev/hatappo/articles/8e086ca380cf87)（要約のみ、単一情報源。Stop で何をどこまで自動化してよいかは未確認）
- 要約では「matcher でツール名を指定できるのは PreToolUse と PostToolUse のみ」とされているが、本文では確認できていない。**未検証**。

**サブエージェント（作業分担）**
- サブエージェントは Markdown ファイルで定義し、個人用は `~/.claude/agents/`、プロジェクト共有は `.claude/agents/` に置く。ツールとモデルを個別に指定できる。組み込みに Explore、Plan、general-purpose がある（要約による）。 — [weel.co.jp](https://weel.co.jp/media/tech/claudecode-subagent/)、[Zenn（tacoms）](https://zenn.dev/tacoms/articles/552140c84aaefa)、[公式 sub-agents](https://code.claude.com/docs/ja/sub-agents)（広く共有: 複数の要約で一致。公式ページは未取得）
- 検索や調査など、メインの会話を圧迫する作業をサブエージェントに切り出し、要約だけを返させるのが典型的な使い方とされる。 — 同上（広く共有）
- 依存のないタスクは並列、前段の出力が必要なタスクは直列で実行するという使い分けが紹介されている。 — [Zenn（tacoms）](https://zenn.dev/tacoms/articles/552140c84aaefa)（要約のみ）
- チーム開発の実践例として、Plan モードでメインの会話で計画を立て、実装はサブエージェント、検証は専用の verifier に任せる運用が紹介されている。検証は何度も走るため、速くて安いモデルが向くという考え方。レビューは上位モデルに任せるとしている（「Anthropic が推奨」と書かれているが、その一次情報は未確認）。 — [@IT（ITmedia、2026-09-17）](https://atmarkit.itmedia.co.jp/ait/articles/2609/17/news003_3.html)（単一情報源。メディア記事であり個人の体験談ではない）

**MCP**
- 公式は `claude mcp add` で登録し、`/mcp` で管理する流れを示す。例として課題管理、監視、DB、デザイン、メールのツールを挙げる。 — [公式 MCP quickstart](https://code.claude.com/docs/ja/mcp-quickstart)（要約のみ、本文未取得）
- 日本語の解説は MCP の用途を 4 分野（外部ツール操作の自動化、最新ドキュメント参照、ブラウザ操作と E2E テスト、ローカルファイルや DB へのアクセス）に分けている。 — [shift-ai.co.jp](https://shift-ai.co.jp/blog/61818/)（要約のみ）
- 例として GitHub MCP と Playwright MCP が挙がるが、ランキングや推奨の組み合わせは見つからなかった。 — 上記の要約（広く共有: 複数の要約で一致）

### Inferences
- 日本語記事で広く共有されているのは「カスタムコマンド」「通知と整形の hooks」「調査と検証をサブエージェントに分ける」の 3 つ。いずれも公式の仕組みで実現でき、個人の独自ツールに依存しない。
- hooks の matcher の仕様は、本文を確認するまで断定しない。

### Gaps
- 個人記事の具体的な `.claude/commands/*.md` の中身、hooks の JSON 全文は本文未取得。
- 「おすすめ MCP サーバー」の日本語の実例は見つからなかった。
- Stop hook で CLAUDE.md を書き換える運用の安全性（無限ループや意図しない上書き）は未確認。

---

## 3. 効率化Tips（ショートカット、モデル切替、コンテキスト節約、コスト管理）は何か

### Takeaway
コスト管理の中心は「タスクごとにセッションを分ける（/clear）」「対象ファイルと関数を明示する」「CLAUDE.md を短く保つ」。ショートカットについては、公式 Tips 記事の要約に一部の操作が載っているが本文は未確認。OSS ツールによる大幅な削減という主張は、確度が低い。

### Cited Findings

**コスト管理（公式）**
- 公式のコストページ（日本語）では、Claude Code は API トークン消費で課金され、企業全体の平均として開発者 1 人あたり 1 日約 13 ドルと書かれている。 — [公式 costs](https://code.claude.com/docs/ja/costs)（要約のみ、本文未取得。数値は要約どおりで未確認）

**コスト管理（日本語記事、要約）**
- タスクを切り替えるときは新しいセッションを開始するか `/clear` を使う。古いメッセージは新しいタスクに役立たず、トークンだけを増やすという指摘。 — [Zenn（driller）](https://zenn.dev/driller/articles/ff6a50ae228b2b) ほか、トークン削減を扱う複数の記事の要約（広く共有: 複数の要約で一致。本文は未確認）
- 「utils.test.ts の失敗テストを修正して」のように対象ファイルとテストを明示すると、検索の手間が減る。曖昧な依頼は長いやり取りを生み、トークンを消費する。 — 同上（広く共有: 要約が複数）
- 修正対象と直接依存するファイルだけを渡す。プロジェクト構造の共有には repomix などのツールが紹介されている。 — [promptspace](https://www.promptspace.in/ja/blog/how-to-reduce-claude-code-token-usage) などの要約（要約のみ）
- 機能を小さく分け、順に依頼する。 — 同上（広く共有: 要約が複数）
- 優先順位の提案として、影響が大きい対策（タスク間のクリア、モデルの事前決定、対象の明示）から始め、サブエージェントは明らかにコストが高い場合にだけ検討する、という順序が示されている。 — [Zenn（driller）](https://zenn.dev/driller/articles/ff6a50ae228b2b)（要約のみ）

**コンテキスト節約（公式、検証済み）**
- CLAUDE.md は 200 行以下に抑える。長いファイルはコンテキストを多く消費し、遵守も下がる。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- HTML コメントは CLAUDE.md の注入前に削除されるため、メモを残してもトークンを使わない。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- `/context all` で、どの CLAUDE.md とルールが読み込まれたかを確認できる。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- 自動メモリは `MEMORY.md` の最初の 200 行または 25KB までが起動時に読み込まれる。トピックファイルはオンデマンド。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- サブエージェントはメインの自動メモリを読み込まない（フォークを除く）。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)

**ショートカットと操作（要約のみ、単一情報源）**
- Shift+Tab で権限モードを切り替える（デフォルト、自動承認、プラン）。Ctrl+R でプロンプト履歴を検索。Shift+Enter で改行。`/chrome`（ブラウザ連携）、`/mcp`、`/stats`（利用状況）。 — [公式 Tips 記事（support.claude.com/ja）](https://support.claude.com/ja/articles/14554000-claude-code-power-user-tips)（**本文取得に失敗。検索要約のみで、単一情報源、未検証**）
- 信頼できるコマンドを事前に許可しておくと、確認プロンプトが減る。 — 同上（要約のみ）。権限設定の正確な書き方は公式の settings ページで確認が必要。

**OSS とツール（要確認）**
- caveman や RTK（Rust Token Killer）などの OSS が紹介されており、記事によっては「トークン消費を最大 90% 削減」と書かれている。 — [pasqualepillitteri.it](https://pasqualepillitteri.it/ja/news/1189/claude-code-token-10-github-repository-sakugen)（要約のみ）。**削減率の根拠は未確認で、断定しない。**

**並列作業**
- git worktree で複数のセッションを並列に動かす方法が紹介されている。 — [公式 Tips 記事の要約](https://support.claude.com/ja/articles/14554000-claude-code-power-user-tips)、[Zenn（shimada_ai）](https://zenn.dev/shimada_ai/articles/ffea13e77e7580)（単一情報源、要約のみ）

### Inferences
- 日本語記事で繰り返される節約策（セッションの分割、対象の明示、CLAUDE.md の短縮）は、公式のコスト管理とコンテキスト管理の仕組みで説明できる。
- 「90% 削減」などの数値は再現性の根拠が見つからず、参考にとどめるべき。

### Gaps
- ショートカットの一覧は、公式 Tips 記事の本文が取得できず確認できていない。
- 「モデルの切替」について、日本語の実践例（どのモデルをどの作業に使うか）の具体的な記述は本文を読めず、確認できていない。
- 「出力が 3 万文字を超えるとファイルに書き出される」という仕組みの記述は要約にあったが、公式の確認が取れていない。

---

## 4. 報告されている問題・落とし穴と対処は何か

### Takeaway
公式ドキュメントが「CLAUDE.md は強制ではない」「指示が矛盾すると Claude が任意に選ぶ」と明記しており、日本語記事もこれに沿った注意点を挙げている。問題の多くは「ルールを守らせるならhooksや設定を使う」「定期的に指示ファイルを監査する」で対処する。英語圏の失敗談は日本語の個人記事より多く見つかった。

### Cited Findings

**指示が守られない・矛盾する（公式、検証済み）**
- CLAUDE.md は強制ではなく、特に曖昧または矛盾する指示は厳密に守られない。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)（広く共有: 公式と、英語圏の失敗談の両方で指摘）
- 2 つの指示が矛盾すると、Claude が任意に 1 つを選ぶ。対策として、CLAUDE.md、ネストした CLAUDE.md、`.claude/rules/` を定期的に見直す。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- 対処の流れとして、`/context all` で読み込まれたファイルを確認 → 指示を具体化 → 矛盾を探す → 確実に止めたいものは hooks にする。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- サブディレクトリの CLAUDE.md は、そのディレクトリ内のファイルを読んだときにだけ読み込まれる。起動直後の `/context` には出ない。テストは、シェルで作ったファイルをサブディレクトリで読ませて確認する。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)

**AGENTS.md と CLAUDE.local.md の落とし穴（公式、検証済み）**
- ワーキングディレクトリかその上位に `CLAUDE.md`、`CLAUDE.local.md`、`.claude/CLAUDE.md` がある場合、既定では `AGENTS.md` は読み込まれない。`CLAUDE.local.md` を置いた途端に AGENTS.md が効かなくなる、という罠がある。対処は `/config` の Project instructions の設定、または `CLAUDE.md` に `@AGENTS.md` を書く方法。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)（この仕様は Claude Code v2.1.277 以降を前提とする。古いバージョンでは扱いが違う）
- `CLAUDE.md` を `AGENTS.md` へのシンボリックリンクにすると、Edit と Write はリンク経由の書き込みを拒否する。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)

**指示ファイルの肥大化（公式、検証済み）**
- 200 行を超えると遵守が下がる。サイズ超過時は起動時と `/status` で警告が出る。`/doctor` は、コードから導ける内容（ディレクトリ構成、依存一覧など）の削除を提案する。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)
- 自動メモリの `MEMORY.md` は先頭 200 行または 25KB を超えると切り捨てられる（書き込みは成功するが、次回読み込み時に切られる）。 — [公式・検証済み](https://code.claude.com/docs/ja/memory)

**英語圏の失敗談（日本語記事は見つからず）**
- 実装に急ぎすぎると、プロジェクトの構造や規約の理解なしに手戻りが増える。CLAUDE.md がないと命名などの判断がセッションごとに変わる。 — [DEV（choplin）](https://dev.to/choplin/claude-code-3-hard-realities-nobody-talks-about-kp0)、[DEV（cheetah100）](https://dev.to/cheetah100/pitfalls-of-claude-code-1nb6)（単一情報源の要約。英語、未検証）
- 大きな一括コミットは、機能単位の revert や bisect が難しくなる。機能ごとにコミットすることが勧められている。 — [Anti-Patterns](https://ao92265.github.io/claude-code-playbook/docs/anti-patterns/)（単一情報源、英語）
- `--dangerously-skip-permissions` は、ファイル削除や設定の上書きを防ぐ確認を無効化するため、日常的に使うべきではないとされる。 — [Anti-Patterns](https://ao92265.github.io/claude-code-playbook/docs/anti-patterns/)、[DEV（cheetah100）](https://dev.to/cheetah100/pitfalls-of-claude-code-1nb6)（英語、要約のみ）
- 生成コードに SQL インジェクションや認証の漏れが含まれることがあり、レビューが必要とされる。 — 同上（英語、要約のみ）

**エラー対応**
- 一時的な障害は自動で再試行される仕様があり、エラーの一覧と復旧方法は公式のエラーページにある。 — [公式 errors](https://code.claude.com/docs/ja/errors)（要約のみ、本文未取得）

### Inferences
- 日本語記事で見つかった落とし穴は、公式ドキュメントに書かれた仕様（強制ではない、矛盾は任意に選ばれる、長すぎると遵守が下がる）と同じ内容。個人記事に固有の失敗談は、今回の取得範囲では見つからなかった。
- AGENTS.md と CLAUDE.local.md の組み合わせは、日本語記事ではほとんど扱われていない可能性がある。公式に明記されている点で、見落とされやすい罠と思われる。

### Gaps
- 日本語の個人ブログに載る具体的な失敗談（例: 実プロジェクトでのトラブルと回避策）は、本文を取得できていないため報告できない。
- 英語圏の失敗談は、要約のみで本文を確認していない。
- 「権限スキップ」と「セキュリティ」の指摘は、日本語の一次情報を確認できていない。

---

## 追加で必要な作業（取得できなかった範囲）

- zenn.dev、qiita.com、note.com、dobachi.github.io、weel.co.jp、atmarkit.itmedia.co.jp、claudecode.jp、support.claude.com（本文）をセッションのネットワーク許可に追加すれば、今回取得できなかった本文を確認し、公開日と具体的な設定例を補完できる。
- 本文を確認できたら、「広く共有」と「単一情報源」の判定を、記事の数で改めて数え直す必要がある。
