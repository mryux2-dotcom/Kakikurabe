# Claude Code 公式ベストプラクティス調査ノート

## 0. 調査の概要と確度

- 調査日: 2026-12-07
- 一次情報: Anthropic 公式ドキュメント (code.claude.com/docs/en/...)。各項目の出典は本文末尾に記載。
- 版情報: 公式ページに公開日は表示されていない。ページ内で言及されるバージョン番号の最大は v2.1.334 (commands ページの `/access` 行)。個々の機能の最低対応バージョンは本文に併記した。
- 確度の区分:
  - 「原文」: WebFetch で取得したページ本文を直接読んだもの (best-practices, memory, settings, context-window, commands の大部分, permissions の前半)。
  - 「要約経由」: WebFetch の組み込み要約モデルを通した内容 (hooks, subagents, skills, mcp, permission-modes)。項目名や例は公式ページ由来だが、細部の文言は原文と照合していない。重要な設定値は使う前に原文で確認すること。
- 未確認の範囲:
  - anthropics/claude-code の CHANGELOG.md: GitHub の blob ページから本文が取得できず、機能の版別変更履歴は未確認。
  - permissions ページ後半 (Critical paths、read-only commands、working directories の詳細)、subagents の fork mode 詳細、skills 後半 (Run and verify your app など)、mcp の tool search 詳細は未読。
  - リンク先のみで未取得のページ: hooks-guide, model-config, prompt-caching, sandboxing, checkpointing, headless。本文中の記述は、取得済みページの記載に基づく。

---

## 1. 全体方針 (best-practices ページ)

出典: [Best practices](https://code.claude.com/docs/en/best-practices) [原文]

- 基本: 「最初のプロンプトでよい結果が出るよう、デフォルトが設計されている」。新規のターミナル / VS Code セッションは auto mode で開始し、独立した作業はサブエージェントに委譲され、会話は自動で compact される。そのうえで、プロジェクト固有の知識・ルール・制約は利用者が設定する、という構成。
- 典型的な失敗の 4 類型 (公式の整理):
  1. Claude が別物を作る / 毎回同じ事実を再発見する → Claude が読めない情報を与える
  2. 「終わった」と言うが実は終わっていない → 検証手段 (check) を与える
  3. 絶対にしてはいけないこと・必ずすることを守らない → hook / deny rule / managed setting で強制する
  4. 正しいが時間・トークン・許可プロンプトが過剰 → デフォルト値を変える

### 1.1 非決定的指示 と 決定的強制 の区別

出典: [Best practices](https://code.claude.com/docs/en/best-practices#deterministic-and-non-deterministic-instructions) [原文]

| 種別 | 例 | 性質 |
|---|---|---|
| 非決定的 (Claude が判断) | プロンプト、CLAUDE.md、Claude が自発的に使う skill | 従うことが多いが保証はない |
| 決定的 (Claude Code が実行) | hooks、deny rule、managed settings、sandbox (strict mode) | 毎回適用される |

- 公式の指針: 「ほとんどの場合は Claude に判断させる」。決定的な仕組みは、例外が一切ない規則だけに使う。
- 例: 「`src/gen/` の生成コードを編集しない」「ファイル作成後に license-header スクリプトを実行する」は hook 化の候補。「named export を優先する」は例外が多いので CLAUDE.md に残す。
- 目安: CLAUDE.md の行を強調 (IMPORTANT など) しても守られない場合、その行は hook にすべき。逆に、好み程度の hook は削除して Claude の判断に任せる。
- hook を増やしすぎない: 強制項目が 40 個に近づいたら、多くは好みなので見直す (公式の注意)。

### 1.2 「Claude に書くべきこと」の判定テスト

出典: [Best practices](https://code.claude.com/docs/en/best-practices#tell-claude-what-it-cant-see) [原文]

- 判定は 2 問: (1) コードを読めば分かるか (2) Claude は実際にそれを探しに行くか。両方が Yes なら書かない。
- 書くべきもの: 会議で決まった判断、一人の頭の中にある手順 (デプロイ手順)、統合テストに必要な環境変数、リポジトリにあるが掘り起こすのに時間がかかる情報。

### 1.3 具体的なプロンプト

出典: [Best practices](https://code.claude.com/docs/en/best-practices#write-a-specific-prompt) [原文]

- 悪い例: 「login bug を直して」 → 良い例: 「ユーザーはセッション timeout 後にログインできないと報告。src/auth/ の token refresh を見て、再現する失敗テストを書いてから修正して」
- 既存の資料は渡す: `@` でファイルを参照、スクリーンショットを貼る、`cat error.log | claude -p "..."` でパイプ。
- 「think step by step」「be thorough」は通常のプロンプト文であり、思考量のキーワードではない。思考量は effort level で制御する。ただし `be ambitious` はスコープ拡大の指示として有効 (公式の例: 空状態・エラー状態・キーボード操作まで含める)。
- 探索的な依頼は曖昧なままでもよい (「この file で何を改善できる？」)。

### 1.4 仕様の先出し (インタビュー → SPEC.md)

出典: [Best practices](https://code.claude.com/docs/en/best-practices#brainstorm-with-claude-first) [原文]

- 例: 「レート制限を追加したいが未検討。仕様が書けるまでインタビューし、SPEC.md に書いて」。Claude は選択式の質問を返す。
- 公式の推奨: SPEC.md 完成後、新しいセッションで実装を始める (きれいなコンテキストと、完了条件を明文化した状態で開始するため)。SPEC.md は後のレビューでも使う。

### 1.5 検証手段を与える (最重要とされる項目)

出典: [Best practices](https://code.claude.com/docs/en/best-practices#give-claude-a-check-to-run) [原文]

- 原則: 「pass / fail を返す何か」を与えると、Claude は変更 → 実行 → 失敗ならログを読んで修正、を自律的に回せる。
- 使える check: テストファイル、ビルドの終了コード、linter、出力と fixture の diff、スクリーンショット (mockup との比較)。
- 公式の推奨: リポジトリに既にあるなら、CLAUDE.md で最も有用な 1 行はそのテストコマンド。
- 強度の選択肢 (弱→強):
  1. プロンプト内で指示 (`run the auth tests after, and keep going until they pass`)
  2. `/goal` で完了条件を設定 (別モデルが毎ターン条件を照合。長時間のバックグラウンド実行向け)
  3. `Stop` hook で、ターン終了時に typecheck を強制
  4. `/code-review` で文脈を持たない新しいサブエージェントにレビューさせる
- 結果の証拠 (コマンドと出力、スクリーンショット) を求める。「All tests pass」だけでは不十分。
- レビュー依頼のプロンプト例 (公式): `use a subagent to review the rate limiter diff against SPEC.md, check every requirement is implemented and the listed edge cases have tests, report gaps that affect correctness and skip style`
- 注意: `skip style` を外さない。問題探しを頼まれたレビュアーは必ず何かを指摘するため、全部直すと不要な抽象化が増える。
- `/verify` (ビルドして起動し、結果を観察) と `/run` (アプリを起動して変更を確認) は、テストや型チェックで捕まらない問題の検出に使う (公式の推奨)。

### 1.6 「やめてよい」古い助言 (公式の表)

出典: [Best practices](https://code.claude.com/docs/en/best-practices#what-you-can-stop-doing) [原文]

公式は、以下を「現行モデルでは不要になった旧来の助言」として挙げている:
- コンテキスト窓を最大の制約として積極的に管理する → 現在は 1M トークン窓と自動 compact があり、枯渇は稀。ただし、タスク間の `/clear` は集中と節約のため依然有効。
- 守られない指示に IMPORTANT / ALL CAPS を付ける → 過剰適用を招く。曖昧な行は、長すぎるファイルの兆候か、hook にすべき規則のどちらか。
- コンテキスト保護のためにサブエージェントを使う → 並列作業・ノイズの隔離・独立レビューには有効だが、コストは増える。
- 「think hard」「be thorough」を入れる → effort で制御する。`ultrathink` は 1 ターンだけ深く考える用途として有効。
- 「続けて」「最後まで」と指示する → 通常は不要。止まった場合は `continue`、無人運転なら `/goal` や `Stop` hook。
- CLAUDE.md にアーキテクチャやファイル構成を書く → Claude はリポジトリを読める。書くのは「そこに無い情報」だけ。

### 1.7 修正・やり直しの操作

出典: [Best practices](https://code.claude.com/docs/en/best-practices#steer-the-session) [原文]

- `Esc`: 途中で停止し、そこまでの作業を保ったまま方向を変える。
- `/rewind` (または Esc を空プロンプトで 2 回): コードと会話を任意の時点に戻す、または古くなった部分を要約する。チェックポイントは Claude の file tool による編集のみ対象で、Bash コマンドによる変更は戻らない (git と併用する前提)。
- 同じ修正を 2 回しても直らない場合: 3 回目の修正は避け、`/clear` して、学んだことを含む新しいプロンプトを書く (公式の推奨)。
- `/btw`: 履歴を増やさずに一時的な質問をする。
- `/rename <name>` と `claude --resume <name>`、`claude --continue`: 数日にわたる作業の再開。

---

## 2. CLAUDE.md

出典: [How Claude remembers your project](https://code.claude.com/docs/en/memory) [原文] および [Best practices](https://code.claude.com/docs/en/best-practices#keep-claude-md-short) [原文]

### 2.1 何であるか、なぜ使うか

- Claude は起動時に CLAUDE.md を読む。セッションは毎回空の文脈から始まるため、ここに「毎回説明し直すこと」を書く。
- 追加のタイミング (公式): 同じ誤りを 2 回した時、コードレビューで指摘された知識、同じ訂正を毎セッション入力している時、新メンバーに必要な文脈。
- CLAUDE.md は強制設定ではない。ユーザーメッセージとして配信され (system prompt ではない)、従うことは保証されない。確実に行わせたい事は hook / deny rule / managed settings へ。

### 2.2 配置場所と読み込み順

| 種類 | 場所 | 対象 |
|---|---|---|
| Managed policy | macOS `/Library/Application Support/ClaudeCode/CLAUDE.md`、Linux/WSL `/etc/claude-code/CLAUDE.md`、Windows `C:\Program Files\ClaudeCode\CLAUDE.md` | 組織全体。開発者は `claudeMdExcludes` で除外不可 |
| User | `~/.claude/CLAUDE.md` | 個人の全プロジェクト |
| Project | `./CLAUDE.md` または `./.claude/CLAUDE.md` | チーム共有 (VCS にコミット) |
| Local | `./CLAUDE.local.md` | 個人・当該プロジェクト (`.gitignore` に追加) |

- 作業ディレクトリと祖先ディレクトリの CLAUDE.md / CLAUDE.local.md は起動時に全て連結される。祖先 → 作業ディレクトリの順。同一ディレクトリでは CLAUDE.local.md が CLAUDE.md の後に来る。
- サブディレクトリの CLAUDE.md は起動時には読まず、そのサブディレクトリのファイルを Claude が読み書きした時に遅延ロードされる。
- 確認方法: `/context all` の **Memory files** 一覧。`/memory` で編集。`InstructionsLoaded` hook で読み込みをログ化できる。
- `--add-dir` 先の CLAUDE.md は既定では読まれない。読ませるには `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`。

### 2.3 サイズと構成

- 目安: 1 ファイル 200 行未満 (memory ページ)。長いほど文脈を食い、遵守率が下がる。
- 文字数の上限 (サブディレクトリの CLAUDE.md とオンデマンドのルールファイルに適用): 200K 窓では 40,000 文字、1M 窓では Opus 4.6 / Sonnet 4.6 で 200,000 文字、それ以降のモデルで 150,000 文字。超えると先頭だけが読まれ、残りは Read で読むよう Claude に指示される (context-window ページ、memory ページ)。
- 構成: 見出しと箇条書き。矛盾する指示があると Claude が恣意的に一方を選ぶ。定期的に見直す。
- 検証: `/doctor prompt-audit` が古いモデル向けの指示、存在しないファイルへの参照、相互矛盾を報告する。修正は利用者の承認後。`/doctor` は、Claude が読めば分かる内容 (ディレクトリ構成、依存一覧、架空の architecture 説明) の削除を提案する。
- `/init`: 既存の CLAUDE.md がある場合は上書きせず改善案を出す。`CLAUDE_CODE_NEW_INIT=1` で対話型フロー (CLAUDE.md、skill、hook を選択) になる。

### 2.4 入れるべき内容 / 入れない内容 (公式の基準)

入れる (Best practices の箇条書きを要約):
- このリポジトリで作業を確認する方法: テスト、型チェック、lint のコマンドと、単一テストファイルの実行方法
- コードが誤解を招く箇所: 広く使われているが新規コードでは真似てはいけない古いパターン、一見未使用だが使われているディレクトリ
- リポジトリに無い決定: 採用しているエラー処理ヘルパー、デプロイ方法、マイグレーションのレビュー要件
- 2 回以上訂正したこと

入れない:
- Claude が読めば分かること (ディレクトリ構成、依存関係、アーキテクチャ概要)
- 多段の手順書 → skill へ
- 特定の部分にしか関係ないルール → `.claude/rules/` に `paths:` 付きで

公式の例 (best-practices ページ):

```markdown
# Commands
- Install: pnpm install
- Run one test file: pnpm vitest run path/to/file.test.ts
- Typecheck: pnpm tsc --noEmit

# Conventions
- Use the error helpers in src/lib/errors.ts, never throw raw strings
- src/legacy/ is still live but don't copy its patterns into new code

# Gotchas
- Integration tests need DATABASE_URL set, see .env.example
```

### 2.5 `@path` によるインポート

出典: [memory](https://code.claude.com/docs/en/memory#import-additional-files) [原文]

- 構文: `See @README for project overview and @package.json for available npm commands.` のように、CLAUDE.md 内で `@パス` を書く。
- 相対パスは、インポートを書いたファイル基準で解決される (作業ディレクトリ基準ではない)。絶対パスも可。
- 再帰的なインポートは最大 4 ホップ。
- 空白を含むパスはバックスラッシュでエスケープ (`@Design\ Docs/api-conventions.md`)。引用符で囲むとインポートされない。
- コードスパンとフェンス付きコードブロック内の `@` は無視される。言及だけしたい場合はバッククォートで囲む。
- インポートは文脈の節約にはならない (インポートしたファイルは、取り込み元と一緒に読み込まれるため)。
- プロジェクト外のパスへのインポート (例: `@~/.claude/my-project-instructions.md`) は、初回に承認ダイアログが出る。ホームディレクトリにある個人ファイルを worktree 間で共有する用途が公式の例。

### 2.6 `.claude/rules/` とパス指定ルール

出典: [memory](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/) [原文]、[Best practices](https://code.claude.com/docs/en/best-practices#scope-rules-to-one-part-of-the-codebase) [原文]

- `.claude/rules/*.md` は再帰的に読まれる。トピックごとに 1 ファイル (`testing.md`、`api-design.md`、`security.md`)。`paths` のないルールは起動時に `.claude/CLAUDE.md` と同じ優先度で読まれる。
- `paths` frontmatter を付けると、対象ファイルを Read / Write / Edit した時だけ読み込まれる。

公式の例 (`.claude/rules/api.md`):

```markdown
---
paths:
  - "src/api/**/*.ts"
---
- Validate request bodies with the zod schemas in src/api/schemas/, don't hand-roll checks
- Every new endpoint needs an entry in openapi.yaml, CI fails without it
```

- glob は `**/*.ts`、`src/**/*`、`*.md`、`/*.md` (直下のみ) など。`{ts,tsx}` の展開は 1,000 パターン / 4 MiB の予算内。
- `paths` の frontmatter が YAML として解析できない場合、無視されて全体読み込みになる (`claude --debug` で確認)。
- ユーザー単位のルールは `~/.claude/rules/`。プロジェクトのルールと矛盾する場合、Claude がどちらに従うか保証されないので、両者を揃える。
- シンボリックリンクで共有可能。ただしプロジェクト外を指すリンクは外部インポートとして承認が要る。
- 注意: `paths` 付きルールは `/compact` 後、該当ファイルに再度触れるまで再ロードされない。会話のどこでも必要な規則は `paths` を外すか、プロジェクトルートの CLAUDE.md に置く。

### 2.7 skill との使い分け

出典: [memory](https://code.claude.com/docs/en/memory#when-to-add-to-claude-md) [原文]、[Best practices](https://code.claude.com/docs/en/best-practices#put-team-procedures-in-skills) [原文]

- CLAUDE.md / rules: 毎回必要な事実と規則。
- skill: 手順と、必要な時だけ読みたい参考資料。手順を CLAUDE.md に書いているなら skill へ移す。skill は name と description だけが常時文脈にあり、本文は呼び出された時にだけ読まれる。

### 2.8 AGENTS.md との関係

出典: [memory](https://code.claude.com/docs/en/memory#agents-md) [原文] (v2.1.277 以降)

- 作業ディレクトリ以上の階層に CLAUDE.md / CLAUDE.local.md が無い場合のみ、Claude は AGENTS.md を読む。CLAUDE.md が 1 つでもあれば AGENTS.md は読まれない。
- 両方読ませる設定: `/config` の **Project instructions** を `claude-md-and-agents-md` にする。settings では `pluginConfigs` の `cc-plugin-agents-md@builtin` (v2.1.285 以降。それ以前は `agents-md@builtin`)。
- 推奨の形 (公式): CLAUDE.md の先頭に `@AGENTS.md` を書き、その下に Claude 固有の指示を追記する。Windows 環境では symlink は避ける。Edit / Write は symlink 越しの書き込みを拒否する。

### 2.9 managed CLAUDE.md と除外

- `managed-settings.json` の `claudeMd` キーで、組織の指示を直接書ける。`user` / `project` / `local` 設定の `claudeMd` は無効。
- 強制は managed settings の `permissions.deny` などで行い、CLAUDE.md は行動指針として使う、という役割分担が公式の推奨 (表あり)。
- 大規模モノレポでは `claudeMdExcludes` (glob) で他チームの CLAUDE.md を除外できる。managed CLAUDE.md は除外不可。
- HTML ブロックコメント (`<!-- メモ -->`) は文脈に入る前に除去される。人間向けメモに使える。

### 2.10 `/compact` 後の残存

出典: [memory](https://code.claude.com/docs/en/memory#instructions-seem-lost-after-compact) [原文]

- プロジェクトルートの CLAUDE.md は `/compact` 後にディスクから再読み込みされ、再注入される。
- 会話の中だけで与えた指示は compact で消える。持続させたい指示は CLAUDE.md に書く。

---

## 3. Auto memory

出典: [memory](https://code.claude.com/docs/en/memory#auto-memory) [原文]

### 3.1 概要

| 項目 | CLAUDE.md | Auto memory |
|---|---|---|
| 書く人 | 利用者 | Claude |
| 内容 | 指示と規則 | 学習した事項 |
| 範囲 | プロジェクト / ユーザー / 組織 | リポジトリ単位 (worktree 間で共有) |
| 読み込み | 毎セッション | auto memory 有効時、`MEMORY.md` の先頭 200 行または 25KB まで |

- 種類 (frontmatter `type`): `user` (役割・好み)、`feedback` (訂正・承認された手法)、`project` (進行中の作業・決定。コードや git 履歴から分からないもの)、`reference` (外部の情報源の所在)。
- 保存しないもの: コードから導けるもの (構造、パス、修正内容)、CLAUDE.md に既にあるもの。
- ローカル (既定で有効)。`self-hosted` 環境では既定で無効。

### 3.2 保存場所と構造

- 既定: `~/.claude/projects/<project>/memory/`。`<project>` は git リポジトリから導出されるため、同じリポジトリの全 worktree とサブディレクトリで共有される。
- 構成: `MEMORY.md` (索引。毎回読まれる) と、メモごとのトピックファイル (`user_role.md` など。必要な時だけ Read で読まれる)。
- `MEMORY.md` は 200 行 / 25KB を超えると、超過分が次回以降に読まれなくなる。Claude Code はその時点でエラーを返し、索引の書き直しを促す。
- サブエージェントには main の auto memory は読み込まれない (fork は例外)。サブエージェント自身の memory は別ディレクトリ。
- 他マシン・クラウド環境とは共有されない。

### 3.3 有効化・無効化

- `/memory` の toggle (`~/.claude/settings.json` の `autoMemoryEnabled` に保存)。
- プロジェクト単位: そのプロジェクトの settings に `"autoMemoryEnabled": false`。
- 環境変数: `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`。
- 保存先の変更: `autoMemoryDirectory` (絶対パスまたは `~/` 始まり)。プロジェクトの設定に書く場合は trust の対象。
- バックグラウンドセッションや、Claude が Bash から起動したセッションでは、toggle で有効化できない。

### 3.4 確認と編集

- `/memory` で auto memory フォルダを開き、中身を閲覧・編集・削除。すべて平文 markdown。
- 「覚えて」と頼むと auto memory に保存される。CLAUDE.md に入れたい場合は「CLAUDE.md に追加して」と明示する。

---

## 4. Settings (設定ファイルと優先順位)

出典: [Settings files and precedence](https://code.claude.com/docs/en/settings) [原文]

### 4.1 ファイルとスコープ

| スコープ | ファイル | 対象 | 用途 |
|---|---|---|---|
| User | `~/.claude/settings.json` | 自分の全プロジェクト | 個人設定、個人の permission |
| Shared project | `.claude/settings.json` | フォルダを使う全員 (commit する) | チームの permission、hook、plugin、必要な環境変数 |
| Project local | `.claude/settings.local.json` | 自分・当該プロジェクトのみ | 個人の上書き。git 管理外 (初回書き込み時に global excludes に追加される) |
| Managed | `managed-settings.json`、MDM、server-managed | 組織全体 | セキュリティ方針 |

- `~/.claude.json` は Claude Code が自動で書く (アカウント、MCP 設定、trust 判定など)。通常は直接編集しない。
- 「Yes, and don't ask again」で保存された permission は `.claude/settings.local.json` に入る (git リポジトリでは root に置かれ、worktree では main checkout のもの)。

### 4.2 優先順位

出典: [Settings precedence](https://code.claude.com/docs/en/settings#settings-precedence) [原文]

上位が勝つ順序:
1. Managed settings
2. コマンドライン `--settings <file-or-json>` (そのセッションのみ)
3. Project local (`.claude/settings.local.json`)
4. Shared project (`.claude/settings.json`)
5. User (`~/.claude/settings.json`)

- 配列 (例: `permissions.allow`) は上書きではなく**統合される**。ただし `fallbackModel`、`modelPicker`、`availableModels` などは例外的なルールを持つ。
- 環境変数はこの階層の一部ではない。`ANTHROPIC_MODEL` と `model` のように、キーごとに優先関係が決まる。
- セキュリティ系の一部キーは、下位からでも厳しい値が勝つ (例: `disableClaudeAiConnectors: true`、`permissions.blockReadsOutsideWorkingDirectories: true`、`permissions.denyInsteadOfPrompting: true` (user または `--settings` から))。

### 4.3 変更・確認の方法

- `/config`: 設定画面。`/config verbose=true` のように `key=value` で直接設定もできる。
- 直接編集: JSON は厳密。`//` コメントや末尾カンマは構文エラー。`$schema` を付けるとエディタで補完が効く。
- 一時的な変更: `claude --settings '{"model": "..."}'`、`--model` などのフラグ、`ANTHROPIC_MODEL` 等の環境変数。
- 確認: `/status` の `Setting sources` 行。拒否された設定は `claude doctor`。
- 反映: `permissions`、`hooks`、`apiKeyHelper` などはセッション中の編集が即時反映される。`model` は `/model` で変更する。

### 4.4 公式のサンプル (個人設定)

出典: [Settings](https://code.claude.com/docs/en/settings#edit-a-settings-file) [原文]

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(npm run lint)",
      "Bash(npm run test *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  }
}
```

### 4.5 プロジェクトファイルの注意点

- 共有 `.claude/settings.json` の `permissions.allow`、`additionalDirectories`、`extraKnownMarketplaces`、多くの `env` 値は、メンバーがフォルダを trust するまで適用されない。`deny` と `ask` は即時適用される。
- 次のキーは共有ファイルから効かない: `permissions.defaultMode` の `auto` と `bypassPermissions` (user、managed、または `--permission-mode` で指定する)、telemetry 系の `env` 変数 (一部の off 値を除く)。
- クラウドセッションでは、利用者の `~/.claude/settings.json` と `.claude/settings.local.json` は読まれない。リポジトリの `.claude/settings.json` は、単一リポジトリのセッションでは読まれる。

---

## 5. Permissions

出典: [Configure permissions](https://code.claude.com/docs/en/permissions) [原文 (前半)]、[Permission modes](https://code.claude.com/docs/en/permission-modes) [要約経由]、[Best practices](https://code.claude.com/docs/en/best-practices#limit-access-with-permission-rules-and-the-sandbox) [原文]

### 5.1 ツール別の承認要否 (既定の Manual モード)

| 種類 | 例 | 承認 | 「don't ask again」の範囲 |
|---|---|---|---|
| 読み取り | Read, Grep | 作業ディレクトリ内は不要 | 該当なし |
| Bash | シェル | 読み取り専用コマンドの組み込み一覧を除き必要 | リポジトリ単位・コマンド単位で永続 |
| ファイル変更 | Edit, Write | 必要 (計画ファイルやauto memory は除く) | セッション末まで |
| WebFetch | URL | 組み込みの一部ドキュメントドメインを除き必要 | リポジトリ・ドメイン単位で永続 |
| WebSearch | 検索 | 必要 | リポジトリ単位で永続 |

### 5.2 評価順序と優先

出典: [Configure permissions](https://code.claude.com/docs/en/permissions#manage-permissions) [原文]

- 評価順序は **deny → ask → allow**。最初にマッチしたものが結果になる。具体性は順序を変えない。
- `Bash(aws *)` を deny すると、より具体的な allow `Bash(aws s3 ls)` があっても拒否される。allow で deny の例外は作れない。ask も allow より優先される。
- 裸のツール名 (例: `Bash` を deny) は、そのツールを Claude の文脈から除去する。スコープ付き (`Bash(rm *)`) は、マッチする呼び出しだけを拒否する。
- deny / ask / allow は `/permissions` で確認・編集できる。セッション中に変更しても次のツール呼び出しから反映される。

### 5.3 構文

出典: [Configure permissions](https://code.claude.com/docs/en/permissions#permission-rule-syntax) [原文]

- 書式: `Tool` または `Tool(specifier)`。
- 例:
  - `Bash(npm run build)`: 完全一致
  - `Read(./.env)`: 読み取り
  - `WebFetch(domain:example.com)`: ドメイン指定
  - `Agent(model:opus)`: 引数の値で一致 (deny / ask で使える。直接の入力パラメータのみ)
  - `mcp__puppeteer__*`: サーバー単位の MCP ツール。allow は `mcp__<server>__` の接頭辞が必須 (`"*"` や `"mcp__*"` の allow は無効化される)
- Bash のワイルドカード: `*` は任意の文字列に一致。**サブコマンドの後ろに置く**。`Bash(git log *)` は git log のみ、`Bash(git *)` は全 git コマンド。`Bash(git * main)` は起動時に警告される。
- 末尾 ` *` は、そのコマンド単体にも一致する (`Bash(ls *)` は `ls` にも一致、`lsof` には不一致)。`:*` も同義で使える。
- 公式の例:

```json
{
  "permissions": {
    "allow": ["Bash(npm run *)", "Bash(git commit *)"],
    "deny": ["Bash(git push *)"]
  }
}
```

- 公式の注意点:
  - `&&`、`||`、`;`、`|`、改行で区切られた複合コマンドは分割して判定する。すべての部分が許可された場合のみ自動承認。ただし `npm test &&` のように末尾が欠けたものは分割されず、allow に一致しない。
  - deny / ask は、サブシェル、コマンド置換、for 文の中の呼び出しも検出する。
  - Bash 用の接頭辞ラッパー (`timeout`、`time`、`nice`、`nohup`、`stdbuf`、`command`、`builtin`、`xargs` (フラグなし)) は除去して判定する。`npx`、`devbox run`、`docker exec` などは除去されない。
  - allow は、`FOO=bar` のような任意の環境変数の前置を許さない。deny / ask は前置を越えて一致する。
  - 「`Bash(rm *)` を deny」しても、`git -C . push` のような別表記は一致しない。Bash rule は限界がある。したがって「絶対に禁止」の場合は sandbox や hook を併用する (公式の注意)。

### 5.4 ファイル読み取りの規則と注意

出典: [Best practices](https://code.claude.com/docs/en/best-practices#limit-access-with-permission-rules-and-the-sandbox) [原文]

- `Read(./.env)` の deny は `cat .env` などの一部 Bash コマンドにも適用される。ただし、`.env` を開くスクリプトには適用されない。
- `WebFetch(domain:...)` の deny は、sandbox が有効でない限り、同じドメインへの `curl` を止めない。
- OS レベルの制限が必要なら `/sandbox` を有効化する。sandbox は Read deny と `WebFetch(domain:...)` も取り込む。
- 既定では、sandbox でブロックされたコマンドを sandbox 外で再試行する要求ができる。これを止めるのが strict sandbox mode (`/sandbox` の Overrides タブ)。

### 5.5 Permission mode

出典: [Permission modes](https://code.claude.com/docs/en/permission-modes) [要約経由]、[Configure permissions](https://code.claude.com/docs/en/permissions#permission-modes) [原文]

| mode (設定値) | 動作 | 向いている場面 |
|---|---|---|
| `default` (CLI 表示は Manual。`manual` も可) | 編集、コマンド、ネットワーク要求の前に確認 | 慎重に進めたい作業、不慣れなコード |
| `acceptEdits` | 作業ディレクトリ内の編集と mkdir、touch、mv、cp などを自動承認 | レビューしながらの反復 |
| `plan` | 読み取りと探索のみ。ソースは編集しない | 変更前の調査と計画 |
| `auto` | 背景の classifier が各操作を確認し、通常は確認を出さない | 長い作業、プロンプト疲れの軽減 |
| `dontAsk` | 確認が必要な呼び出しを自動拒否。事前許可された呼び出しは通る | CI、スクリプト、ロック下の運用 |
| `bypassPermissions` | ほぼ全て承認 (deny は有効) | 隔離されたコンテナや VM のみ |

- 切り替え: セッション中は `Shift+Tab` (循環)。起動時は `--permission-mode <mode>`。既定は settings の `permissions.defaultMode`。
- 優先: `--permission-mode` > `defaultMode` > 組み込み既定。
- 対話型の既定は auto (v2.1.283 以降のターミナルと VS Code)。`claude -p` と Agent SDK の既定は Manual (v2.1.302 以降)。
- deny rule は、`bypassPermissions` や `auto` を含む全 mode で有効。
- `permissions.disableBypassPermissionsMode` と `permissions.disableAutoMode` で、これらの mode を禁止できる (managed settings での利用が想定)。
- `permissions.denyInsteadOfPrompting: true`: 確認が必要な呼び出しを、確認せず拒否する。無人セッション向け。

### 5.6 Auto mode の設定

出典: [Best practices](https://code.claude.com/docs/en/best-practices#change-the-permission-mode) [原文]

- Auto mode は、classifier がブロックするもの (curl | bash、本番デプロイ・マイグレーション、他人の作業を壊す force push、機密データの外部送信、読んだ内容に駆動された行動) を止める。
- ブロックされた操作は `/permissions` の **Recently blocked** に表示され、承認して再試行させられる。連続 3 回 (または計 20 回) のブロックで確認に戻る。
- 誤ブロックの調整は `autoMode.allow` と `autoMode.environment` で行い、`"$defaults"` を必ず残す (消すと組み込みの除外と block が失われる)。`autoMode` は **`~/.claude/settings.json` にのみ書く** (プロジェクト設定は無視される)。
- `/auto-mode-setup` が `environment` の草案を生成する。

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.com/example-org and every repo under it",
      "Trusted internal domains: *.internal.example.com"
    ],
    "allow": [
      "$defaults",
      "Deploying to the staging namespace is fine, it's isolated from production and resets nightly"
    ]
  }
}
```

### 5.7 承認プロンプトの減らし方

- 「Yes, and don't ask again」は settings.local.json に保存される (CLI)。VS Code では保存先を選べる。
- `/fewer-permission-prompts`: 直近のトランスクリプトから読み取り専用の Bash・MCP 呼び出しを集め、`.claude/settings.json` に優先順の allowlist を追加する。
- 公式の推奨: 「ある呼び出しを毎回承認している」なら、allow に入れる (または auto mode の説明に加える)。

### 5.8 公式の推奨の書き分け

出典: [Best practices](https://code.claude.com/docs/en/best-practices#choose-who-a-rule-applies-to) [原文]

- `settings.local.json` と `~/.claude/settings.json`: 個人のみ。
- `.claude/settings.json` とその中の hook: リポジトリ全員に適用。deny は即時、allow は trust 後。
- managed settings: 組織。個人設定で上書きできない。セキュリティ方針の唯一の置き場所。
- 強制ルールは少数に保つ。hook と deny rule は時々誤発火し、保守が必要になる。

公式の例 (best-practices):

```json
{
  "permissions": {
    "allow": ["Bash(pnpm tsc --noEmit)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)", "Read(./.env.local)", "Read(./secrets/**)"]
  }
}
```

---

## 6. Hooks

出典: [Hooks reference](https://code.claude.com/docs/en/hooks) [要約経由]、[Best practices](https://code.claude.com/docs/en/best-practices#enforce-the-rules-that-cant-have-exceptions) [原文]。hooks-guide は未取得。

### 6.1 設定構造

- 3 階層: イベント → matcher group → handler。
- 設定場所: `~/.claude/settings.json`、`.claude/settings.json`、`.claude/settings.local.json`、managed policy、plugin の `hooks/hooks.json`、skill / subagent の frontmatter。
- 設定変更はセッション中に反映される (`ConfigChange` イベントで検知可能)。`/hooks` で一覧・確認。

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "if": "Bash(rm *)",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
            "args": []
          }
        ]
      }
    ]
  }
}
```

### 6.2 イベント

要約経由 (原文との照合は未実施):

| 区分 | イベント |
|---|---|
| セッション単位 | `SessionStart`、`SessionEnd`、`Setup` |
| ターン単位 | `UserPromptSubmit`、`UserPromptExpansion`、`Stop`、`StopFailure` |
| ツール呼び出し単位 | `PreToolUse` (ブロック可)、`PostToolUse`、`PostToolUseFailure`、`PostToolBatch`、`PermissionRequest`、`PermissionDenied` |
| サブエージェント・タスク | `SubagentStart`、`SubagentStop`、`TaskCreated`、`TaskCompleted`、`TeammateIdle` |
| 文脈・設定 | `InstructionsLoaded`、`ConfigChange`、`CwdChanged`、`DirectoryAdded`、`FileChanged`、`PreCompact`、`PostCompact` |
| その他 | `Notification`、`MessageDisplay`、`WorktreeCreate`、`WorktreeRemove`、`PreModelSwitch`、`PostModelSwitch`、`Elicitation`、`ElicitationResult`、`PreSkillShellCommand` |

### 6.3 handler の種類

- `command`: シェルコマンド。入力は stdin の JSON。結果は終了コードと stdout で返す。
- `http`: JSON を URL に POST。
- `mcp_tool`: 設定済みの MCP サーバーのツールを呼ぶ。
- `prompt`: モデルに 1 ターンの判定をさせる (非決定的)。
- `agent`: ツールを持つサブエージェントで条件を検証する (実験的)。
- 共通フィールド: `if` (permission rule 形式。ツールイベントのみ)、`timeout` (既定: command / http / mcp_tool は 600 秒、prompt は 30 秒、agent は 60 秒)、`statusMessage`、`once`。
- 強制が必要なら `command`、`http`、`mcp_tool` を使い、hook 自体が失敗・タイムアウトした時も止めたい場合は `onFailure: "block"` を付ける (best-practices)。`prompt` と `agent` は別モデルが判断するため決定的ではない。

### 6.4 matcher

- `"*"`、`""`、省略: 全てに一致。
- 英数字・`_`・`-`・空白・`,`・`|` のみ: 完全一致、または `Edit|Write` のような列挙。
- それ以外の文字を含む場合: JavaScript の正規表現 (非アンカー)。例: `^Notebook`、`mcp__memory__.*`。
- ツールイベントでは `tool_name` に対して評価される。MCP ツールは `mcp__<server>__<tool>`。

### 6.5 終了コードと入出力

- 終了コード 0: 成功。stdout が JSON オブジェクトならそれを解釈する。プレーンテキストは一部のイベントで文脈に追加される。
- 終了コード 2: ブロック。stderr の内容が Claude への理由として返る。`PreToolUse` ではツール呼び出しを止め、`UserPromptSubmit` ではプロンプトを拒否し、`Stop` では作業を継続させる。
- 他の非 0 終了コード: 非ブロッキングエラー。処理は続き、transcript に通知が出る。
- `PostToolUse`、`Notification` などでは、アクションは既に起きているので exit 2 でも止められない。stderr は Claude または利用者に表示される。
- stdin の共通フィールド: `session_id`、`transcript_path`、`cwd`、`permission_mode`、`hook_event_name`、`tool_name`、`tool_input`、`tool_use_id` など。サブエージェント内では `agent_id`、`agent_type` も入る。
- JSON で判定を返す例: `hookSpecificOutput.permissionDecision: "deny"` と `permissionDecisionReason`。

### 6.6 公式の例

出典: [Best practices](https://code.claude.com/docs/en/best-practices) [原文] / [Hooks reference](https://code.claude.com/docs/en/hooks) [要約経由]

**(a) Stop hook で型チェックを強制する** (best-practices):

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "pnpm tsc --noEmit 1>&2 || exit 2" }
        ]
      }
    ]
  }
}
```

- 失敗すると、コンパイラ出力が stderr 経由で Claude に返り、型が通るまで作業が続く。
- 連続 8 回、ツール呼び出しなしでブロックされると、Claude Code は次のブロックを無視してターンを終わらせる。上限は `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` で変更できる。

**(b) 編集後に整形する (PostToolUse)** (best-practices):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\"" }
        ]
      }
    ]
  }
}
```

**(c) 特定パスの編集をブロックする (PreToolUse)**: best-practices は「`migrations/` 配下への exit 2」を例示し、`write a hook that blocks edits to the migrations folder` と頼めば作成できると説明している。

**(d) `rm` をブロックする** (要約経由。exit 2 版):

```bash
#!/bin/bash
input=$(cat)
command=$(jq -r '.tool_input.command' <<<"$input")
if [[ "$command" == rm* ]]; then
  echo "Blocked: rm commands are not allowed" >&2
  exit 2
fi
exit 0
```

- 注意: これらの例は `jq` を使うため、PATH に `jq` が必要。

### 6.7 hook の使い方の指針

- 決定的に強制するのは「例外が一切ない」規則のみ。好みは CLAUDE.md に残す。
- `prompt` / `agent` hook は、判断を別モデルに委ねるため、強制には不向き。
- 決定的な強制と、Claude の判断の両方がある場合、「強制を最小限・明確に」が公式の方針。

---

## 7. Slash commands と skill

出典: [Commands](https://code.claude.com/docs/en/commands) [原文]、[Skills](https://code.claude.com/docs/en/skills) [要約経由]

### 7.1 組み込みコマンドの使いどころ (公式の「ワークフロー別」説明より)

- **初回セッション**: `/init` で CLAUDE.md の雛形、`/memory` で編集、`/mcp` で MCP 設定、サブエージェントの作成依頼、`/permissions` で承認ルール。
- **作業中**: `/plan` (計画モード)、`/model` と `/effort` (モデルと思考量)、`/context` (文脈の使用量)、`/compact [指示]` (要約で空ける)、`/btw` (履歴に残さない質問)。
- **並列**: `/tasks` (バックグラウンド作業の一覧)、`/background` (セッションを背景化)、`/batch <指示>` (大規模変更を 5〜30 単位に分解し、各々を worktree で実行。計画を承認してから実行)。
- **出荷前**: `/diff`、`/code-review` (`--fix` で修正、`--comment` で PR に投稿。`/review` は別名)、`/security-review` (現在のブランチの差分をセキュリティ観点で確認)。
- **セッション間**: `/clear [名前]` (新規会話。プロジェクトのメモリは保持)、`/resume`、`/branch` (会話を分岐)、`/fork` (背景セッションに複製)、`/rename`。
- **問題時**: `/rewind`、`/doctor`、`/debug`、`/feedback`。

### 7.2 主なコマンドの一覧 (抜粋)

| コマンド | 用途 (公式の説明の要点) |
|---|---|
| `/init` | CLAUDE.md の雛形を生成。既存があれば改善案を出す |
| `/clear` | 空の文脈で新しい会話を始める。エイリアス `/reset`、`/new` |
| `/compact [指示]` | 会話を要約して空きを作る。指示で要約の焦点を指定 |
| `/context [all]` | 文脈使用量を表示。`all` で Memory files などを展開 |
| `/memory` | CLAUDE.md 系の編集、auto memory の on/off |
| `/permissions` | allow / ask / deny の管理。エイリアス `/allowed-tools` |
| `/hooks` | hook の設定を表示 |
| `/agents` | サブエージェントの作成・管理 (旧版では対話 UI) |
| `/mcp` | MCP サーバーの接続・認証・有効化 |
| `/plan [説明]` | 計画モードに入り、そのまま作業を開始できる |
| `/model`、`/effort` | モデル、思考量 (`low` から `max`、`auto`) |
| `/autocompact <tokens>` | 自動 compact が発動する文脈量を設定 (例: `500k`) |
| `/rewind` | 巻き戻し、または会話の一部の要約。エイリアス `/checkpoint`、`/undo` |
| `/config`、`/status` | 設定画面、現在の状態 (`Setting sources` を含む) |
| `/usage` | セッションのコスト、プラン上限、内訳。エイリアス `/cost`、`/stats` |
| `/doctor [prompt-audit [path]]` | 設定の点検。`prompt-audit` は指示ファイルの矛盾・陳腐化を監査 (v2.1.283 以降) |
| `/simplify` | 変更箇所の再利用・簡素化・効率を見直して修正 (バグ探しはしない) |
| `/code-review` | 差分の正しさを確認。`--fix`、`--comment`、`ultra` (クラウドの深いレビュー) |
| `/verify` | ビルドして起動し、結果を観察して変更を確認 |
| `/run` | アプリを起動して変更を確認 |
| `/batch`、`/loop`、`/goal` | 大規模並列変更、定期実行、完了条件の設定 |
| `/schedule` | クラウドの定期実行 (routines) を作成・管理 |
| `/fewer-permission-prompts` | 読み取り専用コマンドを allowlist に追加 |
| `/update-config` | settings の変更を自然言語で依頼 (hook 追加を含む) |
| `/skills`、`/skill-doctor` | skill の一覧、文脈コストと使用頻度 |
| `/plugin-authoring` | 利用者が自分の拡張 (mod) を作るための参照 |

- 注記: 多くのコマンドは利用可能性がプラン・環境で異なる (例: `/upgrade` は Enterprise では表示されない)。
- 旧コマンド: `/vim` (v2.1.92 で削除。`/config` の Editor mode へ)、`/ultraplan` (削除。plan mode を使う)、`/pr-comments` (v2.1.91 で削除)。
- 一部のコマンドは作業中でも即時実行される (`/status`、`/tasks`、`/usage` など)。それ以外はターン終了後に実行される。

### 7.3 カスタムコマンド (skill)

出典: [Skills](https://code.claude.com/docs/en/skills) [要約経由]

- 旧来の `.claude/commands/*.md` は引き続き動く。新規の作業には skill ディレクトリを推奨 (補助ファイルを持てるのは skill のみ)。
- 配置:
  - Project: `.claude/skills/<name>/SKILL.md` (commit して共有)
  - Personal: `~/.claude/skills/<name>/SKILL.md`
  - Nested: `<subdir>/.claude/skills/...` (そのサブディレクトリ配下のセッション)
  - Plugin: `<plugin>/skills/<name>/SKILL.md` (`/plugin名:skill名` で呼ぶ)
  - 同名の場合、personal が project より優先。クラウドセッションでは personal が読まれない。
- frontmatter (主要): `name`、`description` (Claude が使うかを判断する根拠。最も重要な用途を先頭に)、`when_to_use`、`argument-hint`、`disable-model-invocation`、`user-invocable`、`allowed-tools`、`model`、`effort`、`context: fork`、`agent`、`hooks`、`paths`。`description` と `when_to_use` の合計は 1,536 文字まで。
- 呼び出し制御:

| 設定 | 利用者が呼べる | Claude が呼べる | 説明が文脈に常時載る |
|---|---|---|---|
| (既定) | はい | はい | はい |
| `disable-model-invocation: true` | はい | いいえ | いいえ |
| `user-invocable: false` | いいえ | はい | はい |

- 引数: `$ARGUMENTS` (全体)、`$0`、`$1` など (位置引数)。例: `/fix-issue 123` で `Fix GitHub issue 123`。
- `` !`command` `` は、Claude が skill を見る前にコマンドを実行し、結果で置き換える (例: `!`git diff HEAD``)。
- `context: fork` で別のサブエージェントの文脈で実行する。タスク型の skill に使い、ガイドラインだけの skill には使わない。
- `Skill(name)`、`Skill(name *)`、`Skill(deploy *)` の permission rule で、呼び出しを許可・拒否できる。
- `SKILL.md` は 500 行未満を推奨し、補助資料は別ファイルに置く (必要時のみ読まれる)。

公式の例 (要約経由):

```yaml
---
name: deploy
description: Deploy the application to production
context: fork
disable-model-invocation: true
---
Deploy the application:
1. Run the test suite
2. Build the application
3. Push to the deployment target
```

best-practices の例 (原文) (副作用のある手順は手動呼び出しのみに):

```markdown
---
name: release
description: Cut a new release. Bumps the version, writes the changelog entry, tags it and pushes the tag so CI can publish.
disable-model-invocation: true
---
1. Make sure you're on main with a clean tree. If not, stop and ask.
2. Run `pnpm changeset version` and commit the result.
3. Summarize the PRs merged since the last tag into CHANGELOG.md, one line each, user-facing changes only.
4. Tag `v<new version>` and push the tag. CI publishes from there, never publish from your machine.
```

### 7.4 CLAUDE.md・skill・サブエージェントの使い分け (公式)

- CLAUDE.md: 常に必要な事実と規則。
- skill: オンデマンドの手順と参考資料。CLAUDE.md にある手順はここへ移す。
- サブエージェント: 別の文脈で作業させる。skill に `context: fork` を付ければ、その skill をサブエージェントとして走らせられる。逆に、サブエージェントの `skills` フィールドは skill を参考資料として事前に読み込ませる。

---

## 8. サブエージェント

出典: [Subagents](https://code.claude.com/docs/en/sub-agents) [要約経由]、[Best practices](https://code.claude.com/docs/en/best-practices#know-what-subagents-cost) [原文]

### 8.1 概要と役割

- 各サブエージェントは独自の文脈窓、システムプロンプト、ツール制限、permission rule で動く。戻るのは最終要約だけなので、大きな出力 (検索結果、ログ、ファイル内容) を主会話から遠ざけられる。
- 目的: 文脈の保護、ツールの制約、設定の再利用、専門化、コストの最適化 (安いモデルへの振り分け)。

### 8.2 組み込みのサブエージェント

| 名前 | モデル | 用途 |
|---|---|---|
| Explore | 親のモデル (Anthropic 接続環境では Opus) | 広いコード探索。thoroughness を quick / medium / very thorough で指定。Edit、Write、NotebookEdit は除外 |
| Plan | 親から継承 | plan mode 中の調査。Edit、Write は除外 |
| general-purpose | 親のモデル | 探索と実行の両方を要する複雑な作業 |
| claude | 状況による | 該当が無い場合の汎用 |
| statusline-setup | Sonnet | `/statusline` の実行 |
| claude-code-guide | Haiku | Claude Code の機能質問への回答 |
| web-fetch | Haiku (不可なら親) | Web ページの読み取り |

- 無効化: `permissions.deny` に `Agent(Explore)` や `Agent` を入れる。Explore と Plan だけを外す場合は `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1` (v2.1.198 以降)。
- Claude は既定で、広い探索を Explore へ、副作用の少ない作業を fork へ委譲する。fork は既定で有効 (`CLAUDE_CODE_FORK_SUBAGENT=0` で無効)。

### 8.3 カスタムサブエージェントの定義

- 形式: YAML frontmatter + Markdown の本文 (システムプロンプト)。
- 配置 (優先度の高い順): managed settings、`--agents` (JSON、セッションのみ)、`.claude/agents/` (プロジェクト、commit 可能)、`~/.claude/agents/` (全プロジェクト)、plugin の `agents/`。同名は高い優先度が勝つ。
- Claude Code はディレクトリを監視しており、ファイルの変更は数秒で反映される。
- 必須は `name` と `description` のみ。フィールド名は camelCase で大文字小文字を区別する。未知のフィールドは無視される。

| フィールド | 内容 |
|---|---|
| `name` | 一意の識別子 (最大 256 文字、`:` 不可) |
| `description` | いつ委譲するかの説明。短く。"use proactively" で自動委譲を促せる |
| `tools` | 許可するツール (カンマ区切りまたは YAML リスト)。省略で継承 |
| `disallowedTools` | 除外するツール |
| `model` | `sonnet`、`opus`、`haiku`、`fable`、完全なモデル ID、`inherit` |
| `permissionMode` | `default`、`acceptEdits`、`auto`、`dontAsk`、`bypassPermissions`、`plan` (`manual` は `default` の別名) |
| `maxTurns` | 最大ターン数 |
| `skills` | 起動時に事前読み込みする skill |
| `mcpServers` | 利用できる MCP サーバー |
| `hooks` | サブエージェント専用の hook |
| `memory` | 永続メモリの範囲 (`user`、`project`、`local`) |
| `isolation` | `worktree` で一時的な git worktree 内で実行 |
| `background` | `true` で背景実行 |
| `effort` | 思考量 |
| `omitClaudeMd` | `true` で CLAUDE.md を読み込まない |

公式の例 (best-practices、原文): 読み取り専用のレビュアー。

```markdown
---
name: reviewer
description: Reviews changed files against the spec they were built from. Use after implementing a feature, before opening the PR.
tools: Read, Grep, Glob
---
You're reviewing code you didn't write. Compare the changed files against the spec you're given,
check that every requirement is implemented and the listed edge cases have tests,
and report only the gaps that affect correctness. Skip style.
```

- `tools` で書き込みを禁じる制限は、プロンプトによる依頼ではなく Claude Code が強制する (公式)。

### 8.4 モデルの選択順序

1. 呼び出し時に Claude が渡す `model` パラメータ
2. サブエージェント定義の `model`
3. `CLAUDE_CODE_SUBAGENT_MODEL`
4. 親会話のモデル

- 強制: `CLAUDE_CODE_SUBAGENT_MODEL` と `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257 以降)。
- 公式の注意: 単純作業 (import 元の収集、リンク確認など) は `model: haiku`。サブエージェントは同じモデル (または小さいモデル) で同じ課題を解くため、賢い答えは得られず、並列性と独立した視点が得られる。

### 8.5 呼び出し・再開・ネスト

- 呼び出し方: 自然言語 (`Use the test-runner subagent to fix failing tests`)、`@"code-reviewer (agent)"`、セッション全体をサブエージェントとして起動 (`claude --agent code-reviewer`、または settings の `"agent"`)。
- 前景 (ブロック) と背景 (並行)。背景からの権限プロンプトは主セッションに出る。
- 再開: 新しい呼び出しは新しいインスタンス。過去の作業を続けるには、サブエージェントを再開するよう依頼する (履歴は保持)。
- ネスト: 既定で 3 階層まで (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` で変更)。同時実行は既定で 20 (`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`、v2.1.217 以降)。
- 権限ルールでの制御: `Agent(model:opus)`、`Agent(isolation:worktree)` などのパラメータ一致 (deny / ask)。

### 8.6 使うべき場面と費用 (公式)

- 向いている: 独立した作業を同時に進める、大きな出力 (テスト全体、広い検索) を主会話から遠ざける、書いたのとは別の視点でレビューさせる、ツールを減らして作業させる (読み取り専用など)。
- 費用: 主にトークン。各サブエージェントが自分のリクエストを送り、同じ使用量に加算される。新規に文脈を集め直すため、単純な作業では遅くなることもある。
- 確認: `/usage` で、サブエージェントの種類ごとの使用割合を見る。

---

## 9. MCP サーバー

出典: [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) [要約経由]、[Best practices](https://code.claude.com/docs/en/best-practices#connect-the-tools-claude-needs) [原文]

### 9.1 トランスポート

| 種類 | 状態 | 例 |
|---|---|---|
| HTTP | 推奨 | `claude mcp add --transport http notion https://mcp.notion.com/mcp` |
| SSE | 非推奨 | `claude mcp add --transport sse asana https://mcp.asana.com/sse` |
| stdio | 現行 | `claude mcp add --transport stdio airtable --env AIRTABLE_API_KEY=YOUR_KEY -- npx -y airtable-mcp-server` |
| WebSocket | JSON 設定のみ | `claude mcp add-json events-server '{"type":"ws","url":"wss://...","headers":{...}}'` |

- HTTP は v2.1.265 以降、失敗時に SSE へ自動フォールバックする。
- stdio の `--` より後ろは、そのままサーバーコマンドに渡される。

### 9.2 追加のスコープ

| スコープ | フラグ | 読み込み先 | 共有 | 保存先 |
|---|---|---|---|---|
| Local (既定) | `--scope local` | 現在のプロジェクトのみ | 不可 | `~/.claude.json` |
| Project | `--scope project` | 現在のプロジェクト | git で共有 | プロジェクトルートの `.mcp.json` |
| User | `--scope user` | 全プロジェクト | 不可 | `~/.claude.json` |

- 優先順位: local > project > user > plugin 提供 > claude.ai コネクタ。同名はエントリ全体が上位のものに置き換わる (フィールドは統合されない)。

### 9.3 `.mcp.json`

```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": { "Authorization": "Bearer ${API_KEY}" }
    },
    "airtable": {
      "command": "npx",
      "args": ["-y", "airtable-mcp-server"],
      "env": { "AIRTABLE_API_KEY": "${AIRTABLE_API_KEY}" },
      "timeout": 600000
    }
  }
}
```

- `${VAR}` と `${VAR:-既定値}` が `command`、`args`、`env`、`url`、`headers` で展開される。未設定で既定値もない場合は警告され、文字列のまま残る。
- 認証情報系の変数 (`ANTHROPIC_API_KEY`、`HTTPS_PROXY`、`NPM_TOKEN` など) は、リモートの `url` と `headers` では空として読まれる。プロジェクトの `.mcp.json` が利用者の資格情報を任意サーバーへ送るのを防ぐため。使う場合は独自名の変数にコピーする。
- `timeout` (ミリ秒) でサーバー単位の呼び出し上限を設定 (例: 600000 は 10 分)。

### 9.4 管理・操作

- `claude mcp list`、`claude mcp get <name>`、`claude mcp remove <name>`、`claude mcp login <name>`、`claude mcp logout <name>`、`claude mcp reset-project-choices`。
- セッション内は `/mcp`。状態表示 (`✔ Connected`、`! Needs authentication`、`✘ Failed to connect`、`⊘ Disabled for this project`)。無効化しても設定は消えない。`/mcp reconnect all` は失敗したものを再接続 (v2.1.284 以降)。
- 注意: `claude mcp remove` は OAuth トークンをローカルから消すだけで、失効はさせない。失効させるには先に `claude mcp logout`。

### 9.5 文脈コストと tool search

- 公式 (best-practices、原文): 接続した MCP サーバーは、使わなくてもツール名と指示を文脈に加える。使わないサーバーは `/mcp` で無効化する。
- 公式 (MCP ページ、要約経由): Tool search は既定で有効。MCP ツールは全件を最初に読み込まず、`ToolSearch` で必要に応じて読み込む。
- **両者の記述は整合していない可能性がある** (後述の「矛盾・未解決点」参照)。

### 9.6 セキュリティと信頼

- 接続前に各サーバーを検証する。外部コンテンツを取得するサーバーは、プロンプトインジェクションの経路になりうる。
- `.mcp.json` のサーバーは、インタラクティブ実行時に承認を求められる (`claude mcp reset-project-choices` で選択をリセット)。
- `claude -p`、Agent SDK、クラウドセッションでは承認なしで読み込まれる。止める方法: settings の `disabledMcpjsonServers`、`--setting-sources` の制限、`--strict-mcp-config` (`--mcp-config` で指定したものだけ読む)。
- 未信頼フォルダでは、リポジトリ内の `enableAllProjectMcpServers` と `enabledMcpjsonServers` は trust 承認まで無視される。
- データベース系は読み取り専用ユーザーを接続文字列で使う (公式の PostgreSQL 例)。
- managed policy で禁止されたサーバーは `✘ Blocked by enterprise managed policy` と表示される。

---

## 10. Plan mode

出典: [Permission modes](https://code.claude.com/docs/en/permission-modes) [要約経由] (plan mode の節)、[Context window](https://code.claude.com/docs/en/context-window#what-survives-compaction) [原文] (compact 後の扱い)、[Best practices](https://code.claude.com/docs/en/best-practices#brainstorm-with-claude-first) [原文]

- 目的: 読み取り・調査・計画のみを行い、承認まではソースを編集させない。
- 開始:
  - `Shift+Tab` で循環させる
  - `/plan [説明]` (説明を付けると、そのまま計画作業に入る)
  - `claude --permission-mode plan`
  - `defaultMode: "plan"` をプロジェクトの `.claude/settings.json` に書くと、既定で plan になる。VS Code はプロジェクト設定を読まないため、VS Code では `claudeCode.initialPermissionMode` をユーザー設定に書く。
- 計画中のシェルコマンドの扱い:
  - auto mode が使えて `useAutoModeDuringPlan` が有効 (既定): classifier が確認し、承認されたものは実行、拒否されたものは止める (重大な削除は除く)。
  - auto mode が使えない、または無効: 読み取り専用の組み込み一覧外のコマンドは確認を求める。
- 終了: 確認プロンプトが出ていない状態で `Shift+Tab`。確認プロンプト中は、先に `Esc` を押す (`Shift+Tab` は計画を承認してしまう)。
- 計画の承認時の選択肢: 「Yes, and use auto mode」、「Yes, manually approve edits」、「No, keep planning」。`Ctrl+G` で計画をエディタで開いて編集してから進められる。
- 計画は `/compact` 後もディスクから再注入される。
- `/ultraplan` は削除済み。計画は plan mode を使う。
- 公式の推奨ワークフロー (best-practices): 仕様をインタビューで固めて SPEC.md を作る → 新しいセッションで実装 → レビュー。プランを立てさせてから承認する流れは、大きな変更で有効 (公式が plan mode を「変更前の調査と計画」と位置づけている)。

---

## 11. 文脈 (context window) の管理

出典: [Explore the context window](https://code.claude.com/docs/en/context-window) [原文]、[Best practices](https://code.claude.com/docs/en/best-practices#keep-cost-and-context-down) [原文]、[Commands](https://code.claude.com/docs/en/commands) [原文]

### 11.1 何が文脈を占めるか

- 起動時に載るもの: system prompt、auto memory (`MEMORY.md`)、環境情報、MCP ツール名、skill の説明、`~/.claude/CLAUDE.md`、プロジェクトの CLAUDE.md。
- 作業中に増えるもの: 読んだファイル、path 付きルール (該当ファイル操作時)、編集結果、hook の出力、コマンド出力、応答。
- 公式のシミュレーションでは、compact 前の使用量はおよそ 22K トークン (例)。数値は例示。

### 11.2 compact で残るもの

出典: [Context window](https://code.claude.com/docs/en/context-window#what-survives-compaction) [原文]

| 仕組み | compact 後 |
|---|---|
| system prompt、output style | 有効なまま |
| プロジェクトルートの CLAUDE.md、paths なしのルール | ディスクから再注入 |
| auto memory | ディスクから再注入 |
| skill の説明 | 再構築して再注入 (v2.1.304 以降) |
| 計画モードの計画 | ディスクから再注入 |
| `paths:` 付きルール、サブディレクトリの CLAUDE.md | 該当ファイル操作時にオンデマンドで再読み込み |
| 読んだ・編集したファイル | 最近の順に最大 5 つを再読み込み。5,000 トークン超のファイルは参照のみ |
| 呼び出した skill の本文 | 1 skill あたり先頭 5,000 トークン、合計 25,000 トークンまで。古いものから落ちる |
| バックグラウンドのコマンドとサブエージェント | 継続。実行中であることを Claude に通知 |
| 会話内でのみ与えた指示 | 要約に含まれる (消えうる) |

### 11.3 操作

- `/clear`: 無関係な作業に移る時。古い会話が次の作業の文脈を圧迫し、毎ターンのトークン費用になる。名前を付けると `/resume` で後から選べる (`/clear oauth-migration`)。
- `/compact [指示]`: 要約の焦点を指定する (例: `/compact keep the API changes and the test commands`)。長い会話では、要約自体が大きな処理になる。
- `/rewind` → **Summarize from here** / **Summarize up to here**: 会話の一部だけを要約する。
- `/autocompact 500k` など: 自動 compact が発動する文脈量を変更する。`auto` で既定に戻す。
- 大きな読み込みはサブエージェントに任せる (文脈を主会話に持ち込まない)。
- 1M トークン窓のモデルを選べば、compact までの余裕が増える (Fable、Sonnet 5 以降、Haiku 5.5、Opus 4.6 以降、Sonnet 4.6)。`[1m]` のモデル指定。
- 確認: `/context` (内訳と最適化の提案)、`/usage` (セッションの費用、キャッシュミス、長い文脈の警告)。

### 11.4 費用と prompt cache

出典: [Best practices](https://code.claude.com/docs/en/best-practices#keep-cost-and-context-down) [原文]

- 毎回のリクエストは会話全体を送る。無関係な 3 タスクを抱えたままの 4 つ目は、毎ターン 3 つ分を読み直す。
- キャッシュは、サブスクリプションで約 1 時間、API キー・クラウドプロバイダー・利用クレジットで約 5 分。切れると全額の入力扱いになる。
- 1 時間キャッシュ時、約 200K トークンを超えた会話が放置されると、キャッシュ切れ前に自動 compact される (昼休み後は要約から再開する)。不要な履歴なら新しいセッションの方が安い。
- 背景処理 (`/loop`、goal の判定、サブエージェント) も、利用者が入力していない間にリクエストを送る。

---

## 12. 検証 (Verification)

出典: [Best practices](https://code.claude.com/docs/en/best-practices#give-claude-a-check-to-run) [原文]

- 検証手段の例: テスト、ビルド終了コード、linter、出力と fixture の差分、ブラウザのスクリーンショットと mockup の比較 (`/chrome` 経由の連携)。
- 強制の段階: プロンプト指示 → `/goal` (別モデルが条件を毎ターン照合) → `Stop` hook (exit 2 で終了をブロック) → 別セッションや `/code-review` によるレビュー。
- 証拠を求める: 実行したコマンドと出力、スクリーンショット。「All tests pass」だけでは不十分。
- `/code-review` は差分を、会話を見ていない新しいサブエージェントがレビューする。`--fix` で修正まで、`--comment` で PR に投稿。
- 別セッションをレビュアーにする: 実装セッションとは別のセッションで `@src/middleware/rateLimiter.ts` をレビューさせ、指摘を実装セッションへ貼る (公式の例)。
- `/verify`: 完了を宣言した後に、ビルドと起動、結果の観察を行う。テストと型チェックでは捕まらない問題の検出に使う。
- `/simplify`: 再利用・簡素化・効率・抽象度を見る。バグは探さない (バグは `/code-review`)。

---

## 13. 長時間・無人の実行

出典: [Best practices](https://code.claude.com/docs/en/best-practices#let-claude-run-without-you) [原文]、[Permission modes](https://code.claude.com/docs/en/permission-modes) [要約経由]

### 13.1 無人実行前の 5 つの確認 (公式)

1. 完了の定義があるか (goal 条件、SPEC、落ちているテスト)
2. 自己検証できるか (テスト、Stop hook、レビュー段階)
3. 触ってよい範囲 (permission rule、`dontAsk`、sandbox、worktree、push 先ブランチ)
4. 停止条件 (`--max-turns`、`--max-budget-usd`、支出上限)
5. 結果の行き先と承認者 (PR、コメント、要約。マージやデプロイは人が承認)

### 13.2 `claude -p` (ヘッドレス)

- `claude -p "..."` は 1 回実行して終了する。CI、git hook、シェルのループで使う。
- 主なフラグ:
  - `--bare`: hook、skill、MCP、リポジトリとホームの CLAUDE.md を読まない。API キーや `apiKeyHelper` が必要 (claude.ai のログインは使わない)。`--settings` で渡した hook も動かない。
  - `--append-system-prompt`、`--mcp-config`、`--settings`: 必要なものを明示的に渡す。
  - `--allowedTools`: 事前承認。
  - `--permission-mode dontAsk`: 承認が要るものを拒否。
  - `--max-turns`、`--max-budget-usd`: 上限。
  - `--output-format json` / `stream-json --verbose`: 結果の機械処理。

公式の例 (best-practices、原文):

```bash
for file in $(cat files.txt); do
  claude --bare -p "Migrate $file to the new logger API and commit. Reply OK or FAIL." \
    --allowedTools "Read,Edit,Bash(git add *),Bash(git commit *)" \
    --permission-mode dontAsk \
    --max-turns 20
done
```

- 公式の推奨: 最初の 3 ファイルで試し、問題を見てからプロンプトを直して残りを実行する。

### 13.3 定期実行とイベント駆動

- `/loop 15m check CI on this branch, and if it's red pull the failing job's log, fix it and push`: 開いているセッション内で繰り返す。長い会話では実行しない (1 回ごとがターンとして積み上がるため)。
- `/schedule`: PC を閉じていても動くクラウドの定期実行を作成。claude.ai のログインが必要。GitHub イベントの trigger も追加できる。
- 警告: クラウドの定期実行の前に、`main` を Claude の bypass できない GitHub branch rule で保護する (公式)。

### 13.4 並列実行と worktree

- `claude -w feature-auth` で新しい worktree のセッションを起動。デスクトップアプリで並列実行、クラウドセッションで実行もできる。
- worktree は gitignore 対象の `.env` などを含まない。`.worktreeinclude` (`.gitignore` と同じ書式) に列挙すると、作成時にコピーされる (大きいディレクトリは不可)。`worktree.symlinkDirectories` も使える。
- `claude -p --worktree` の後片付けは利用者が行う (`git worktree remove <path>`)。
- `/batch <指示>`: 大規模変更を 5〜30 単位に分解し、計画の承認後、単位ごとに worktree を作って PR を作る。
- `claude agents`: バックグラウンドで動くセッションを一覧表示 (研究プレビュー)。`/background` でセッションを背景化する。

---

## 14. 矛盾・未解決点・ギャップ

1. **MCP ツールの文脈コスト**: best-practices は「接続したサーバーはツール名と指示を、使わなくても文脈に加える」と記述。一方、MCP ページ (要約経由) は tool search が既定で有効で、ツールを必要時に読み込むと記述。どちらが現行の挙動かは、本調査では確定できない (MCP ページの tool search 節が未読のため)。実機で `/context` を確認するのが確実。
2. **CLAUDE.md のサイズ基準**: memory ページは「200 行未満」、context-window 系は「文字数の上限 (40,000 〜 200,000)」を示す。前者は遵守率の目安、後者は読み込み切り捨ての上限で、役割が異なる。両方を満たす必要がある。
3. **`paths:` ルールと compact**: memory ページは `paths` 付きルールが compact 後は該当ファイルに再度触れるまで再ロードされないと記述。best-practices の「強制ルールは CLAUDE.md へ」と組み合わせると、持続させたいルールは `paths` を外すべき、という結論になる (本ノートでは公式の記述を並べただけで、この結論自体は公式には明記されていない)。
4. **バージョン依存の挙動**: 多くの機能に最低バージョンがある (例: `/doctor prompt-audit` は v2.1.283 以降、AGENTS.md の直接読込は v2.1.277 以降。`bypassPermissions` は v2.1.257 より前には任意のファイル (project 設定を含む) から効いたが、以降は project 設定では無効)。利用環境のバージョンを `claude --version` で確認する必要がある。
5. **CHANGELOG 未確認**: anthropics/claude-code の変更履歴は取得できなかった。機能の追加時期・廃止の経緯は、本ノートでは各ページ内の版表記のみに基づく。
6. **要約経由の項目**: hooks のイベント一覧、subagents の frontmatter、skills の frontmatter、MCP のトランスポート、permission modes は、要約モデルを経由している。使う前に原文 (`/en/hooks`、`/en/sub-agents`、`/en/skills`、`/en/mcp`、`/en/permission-modes`) で値を照合すること。
7. **未読の節**: permissions の Critical paths、read-only commands 一覧、working directories、sandbox の細部、subagents の fork mode 詳細、skills の Run and verify your app 節、MCP の tool search 詳細。
8. **公式の「推奨モデル名」**: ページ内では Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2 などが既定や例として登場する。本ノートではページの記述をそのまま転記しており、モデルの現況は各プランの model-config ページで確認が必要 (未取得)。

---

## 15. 参照ソース (取得状況)

| URL | 取得 | 備考 |
|---|---|---|
| https://code.claude.com/docs/en/best-practices | 原文 | 全体方針、CLAUDE.md、検証、hook、permission、subagent、cost、unattended |
| https://code.claude.com/docs/en/memory | 原文 | CLAUDE.md の配置、import、rules、AGENTS.md、auto memory、トラブルシュート |
| https://code.claude.com/docs/en/settings | 原文 | 設定ファイル、優先順位、確認方法、クラウドセッションでの扱い |
| https://code.claude.com/docs/en/context-window | 原文 | 文脈の内訳、compact で残るもの、操作 |
| https://code.claude.com/docs/en/permissions | 原文 (前半) | 承認表、評価順序、構文、Bash パターン、ツール別の注意 |
| https://code.claude.com/docs/en/commands | 原文 | 組み込みコマンドの全表 (本ノートは抜粋) |
| https://code.claude.com/docs/en/hooks | 要約経由 | イベント、設定、exit code、例。後半は未読 |
| https://code.claude.com/docs/en/sub-agents | 要約経由 | 組み込み、frontmatter、委譲、モデル選択。fork 詳細は未読 |
| https://code.claude.com/docs/en/skills | 要約経由 | 配置、frontmatter、呼び出し制御、例。後半は未読 |
| https://code.claude.com/docs/en/mcp | 要約経由 | トランスポート、scope、.mcp.json、セキュリティ。tool search の詳細は未読 |
| https://code.claude.com/docs/en/permission-modes | 要約経由 | mode の一覧、plan mode。後半 (Critical paths 等) は未読 |
| https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md | 取得失敗 | 本文が取得できず、版別の変更履歴は未確認 |

以下は本文中で参照されたが、本調査では取得していない: hooks-guide、model-config、prompt-caching、sandboxing、checkpointing、headless、cli-reference、agent-view、routines、worktrees、auto-mode-config。これらの記述は取得済みページ内の要約に基づく。
