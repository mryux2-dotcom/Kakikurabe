# Claude Code の実践的ワークフローとコンテキスト管理

調査日: 2026-12-07。対象は 2025 年以降の資料を優先した。各項目の日付は、本文または検索結果で確認できたものだけを記載し、確認できないものは「日付不明」と明記する。
出典の区分: **[Anthropic]** = Anthropic 公式（公式ドキュメント、Anthropic/Claude 公式ブログ）、**[個人]** = 個人の実践者による記事。
注意: 本文を取得できたのは公式ドキュメント 3 本（best-practices、worktrees、Thariq 氏のブログ）のみ。その他は検索結果のスニペットか二次情報であり、本文未確認と明記した。
注意: 本調査は予定の呼び出し回数（約 15 回）を超えた。未確認の項目は Gaps に記載した。

## 計画・タスク分割・検証（explore → plan → implement → verify）

### Takeaway
公式ベストプラクティスの中心は「Claude が自分で成否を判定できる check を用意すること」である。計画（Plan Mode や SPEC.md）は、その check を定義する手段として位置づけられている。

### Cited Findings
- 公式は、Claude は「作業が終わったように見えた時点」で止まるため、pass/fail で返る check がないと、確認は人間の仕事になると述べる。pass/fail の check があれば、Claude は変更→実行→修正を自分で繰り返せる。 — [Anthropic] [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（日付不明。取得時点の現行版）
- check の例として、テストファイル、build の exit code、linter、出力を fixture と比較する script、mockup と比べるブラウザ screenshot が挙げられている。リポジトリに検証コマンドがあるなら、CLAUDE.md に書く最も有用な 1 行はそのコマンドだと公式は述べる。 — [Anthropic] 同上
- 検証の強制度は段階的とされる。(1) プロンプト内の指示（例: `run the auth tests after, and keep going until they pass`）、(2) `/goal`（別モデルが毎ターン条件を判定する）、(3) `Stop` hook（exit code 2 で停止をブロックする。例: `pnpm tsc --noEmit 1>&2 || exit 2`）、(4) `/code-review` による、会話を見ていない subagent レビュー。 — [Anthropic] 同上
- 完了報告は証拠を求める。「All tests pass」だけでは情報がほとんどなく、実行したコマンドとその出力、または screenshot を求めるべきだと公式は述べる。 — [Anthropic] 同上
- 仕様に対するレビューのプロンプト例: `use a subagent to review the rate limiter diff against SPEC.md, check every requirement is implemented and the listed edge cases have tests, report gaps that affect correctness and skip style`。公式は `skip style` を外さないよう注意している。何でも指摘させると不要な抽象化やテストが増えるためである。 — [Anthropic] 同上
- 仕様が固まっていない場合の例: `I want to add rate limiting to the public API but haven't thought it through yet. Interview me until you could write the spec, then write it to SPEC.md.` SPEC.md ができたら、新しいセッションで SPEC.md から実装を始めると、clean context と定義された完了条件で作業できる。 — [Anthropic] 同上
- 依頼の具体性の例: 「fix the login bug」よりも「users report login fails after the session times out. look at token refresh in src/auth/, write a failing test that reproduces it, then fix it」の方がよい。 — [Anthropic] 同上
- scope を伝えるには、`be ambitious` が有効だと公式は述べる。`think hard` や `be thorough` は思考量のキーワードではなく、effort 設定の範囲で働く通常のプロンプト文だとされる。 — [Anthropic] 同上
- Plan Mode は、読み取り専用で計画を作り、承認まで編集をブロックするモードとされる。有効化は Shift+Tab（モード循環）、`/plan` の接頭辞、`claude --permission-mode plan` の 3 通り。ただし、これは第三者ガイドの記述であり、公式 permission-modes のページは検索スニペットしか得られず、フラグ名は未確認。 — [個人] [DataCamp: Claude Code plan mode](https://www.datacamp.com/tutorial/claude-code-plan-mode)（日付不明、スニペットのみ）。公式側の参照先は [Permission modes](https://code.claude.com/docs/en/permission-modes.md)（未取得）
- 公式は Shift+Tab で permission mode を循環できると述べ、Manual モードも含まれる。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)
- Boris Cherny（Claude Code の作者）の方法は二次情報のみ確認した。セッションを Plan Mode で始め、計画が固まったら auto-accept edits に切り替えると、多くの場合 1 回で完了すると報じられている。投稿日は 2026-01 とされるが、記事によって 1/3 と 1/31 で食い違う。 — [個人] [InfoQ: Claude Code creator workflow（2026-01）](https://www.infoq.com/news/2026/01/claude-code-creator-workflow)（検索スニペットのみ、本文未確認）
- 公式は、`/batch` が大きな機械的変更を 5〜30 の単位に分け、計画を見せてから承認を求めると述べる。承認後、単位ごとに worktree で PR を作るか、結果を報告する。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)
- 公式は、「作業が思い通りでないとき、大半は次の 2 つのどちらか」と述べる。(a) リポジトリから読めない情報が欠けている、(b) Claude が完了を宣言したが、確認手段がなかった。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)

### Inferences
- 計画と検証はセットで効く。計画で「完了の定義」を作り、検証で自動判定すると、Claude は人間の確認なしに回りやすくなる。これは公式の「check を与える」原則からの推論である。
- Plan Mode の具体的な操作は、公式の permission-modes ページで確認が必要である。

### Gaps
- Plan Mode の公式本文は未取得。フラグ名（`--permission-mode plan` など）は第三者記述のみ。
- 「Explore → Plan → Code → Commit」の原典である Anthropic の 2025 年の engineering 記事（`anthropic.com/engineering/claude-code-best-practices`）は、取得時に `code.claude.com/docs/en/best-practices` へリダイレクトされた。元記事の本文と公開日は確認できなかった。
- Anthropic の "The new rules of context engineering for Claude 5 generation models"（`claude.com/blog/...`）は、取得時に `claude.dev` へリダイレクトされたが、その先のホストが解決できず取得できなかった。検索スニペットでは 2026-07-24 公開、system prompt の 80% 超を削除、と記載されているが、本文で未確認のため採用しない。`claude.dev` はセッションのネットワーク許可に含まれていない可能性がある。
- 公式 best-practices の公開日は本文に記載がなかった。

## コンテキスト管理（/clear、/compact、再開、rewind、subagent）

### Takeaway
公式ブログは、新しいタスクには新しいセッションを使い、関連作業は同じセッションで続けることを基本とする。各ターンで「続ける・rewind・/clear・/compact・subagent」のどれかを選ぶ判断点として扱う。1M コンテキストでも context rot は残るため、窓が満杯になる前に、次の作業を添えて手動の `/compact` を使うことが推奨される。

### Cited Findings
- 「when you start a new task, you should also start a new session.」関連する既存の文脈が必要な作業（例: 作ったばかりの機能のドキュメント執筆）は同じセッションで続ける。新しいセッションでは、ファイルの再読が必要になり、遅くて高コストになるため。 — [Anthropic] Thariq Shihipar, [Using Claude Code: session management and 1M context](https://claude.com/blog/using-claude-code-session-management-and-1m-context)（**2026-04-15**）
- 各ターンの判断肢は次のとおり。continue、rewind（double-Esc または `/rewind`）、`/clear`（自分で書いた brief で開始）、`/compact`（要約して続行）、subagent への委任。 — [Anthropic] 同上（2026-04-15）
- 失敗したアプローチの後は、修正を積み重ねず、有用な read の直後まで rewind し、学んだことを書いて再指示する。例: `Don't use approach A, the foo module doesn't expose that—go straight to B.` 「Summarize from here」で、失敗の経緯を引き継ぎメモにできる。 — [Anthropic] 同上（2026-04-15）
- `/compact` は要約で履歴を置き換えるため手軽だが、情報が欠ける。focus を指定できる（例: `/compact focus on the auth refactor, drop the test debugging`）。`/clear` は、残す内容を自分で選べる。長いデバッグの後の自動 compact は、後で必要になる警告を落とすことがある。 — [Anthropic] 同上（2026-04-15）
- 1M コンテキストでも context rot（コンテキストが増えると性能が落ちる現象）は残る。自動 compact は窓がほぼ満杯の時に走り、その時点でモデルは最も鈍いとされる。1M なら次のステップを添えて、先に `/compact` を実行できる。 — [Anthropic] 同上（2026-04-15）
- subagent は独立したコンテキストで動き、最終報告だけを親に返す。使い分けの基準は「will I need this tool output again, or just the conclusion?」。例: `Spin up a subagent to verify the result of this work based on the following spec file.` — [Anthropic] 同上（2026-04-15）
- 公式 best-practices は、無関係なタスクの間には `/clear` を使うよう推奨する。`/clear oauth-migration` のように名前を付けると、後で戻れる。また、`/compact keep the API changes and the test commands` のように focus を指定する。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)（日付不明）
- 公式は、同じ修正を 2 回試して直らなければ、3 回目の修正は避けるよう勧める。失敗した 2 回分の履歴が残るため、Claude がそれを読み続けてしまう。`/clear` と、学んだことを盛り込んだ 1 つのプロンプトの方が「ほぼ常に」よいとされる。 — [Anthropic] 同上
- 操作: `Esc` は作業を保ったまま途中で止める。`/rewind` または空の入力で Esc を 2 回押すと、コード・会話・両方を巻き戻せる。チェックポイントは Claude のファイル編集ツールによる変更だけが対象で、Bash による変更は戻らない。`/btw` は履歴に残らない質問に使う。 — [Anthropic] 同上
- 再開: `/rename oauth-migration` で名前を付けると、`claude --resume oauth-migration` で戻れる。`claude --continue` は直近のセッションを再開する。 — [Anthropic] 同上
- コストの観点: プロンプトキャッシュは、サブスクリプションでは約 1 時間、API キーでは約 5 分持続する。無関係な 3 つのタスクを 1 セッションに積むと、4 つ目のタスクの各ターンで 3 つ分の履歴を再送する。長く放置したセッションは、200K トークンを超えると、キャッシュ切れの前に要約されることがある。`/usage` で内訳を確認できる。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)（日付不明）
- 古いアドバイスとして撤回されたもの: 「context window を強く管理せよ」「subagent で context を守れ」「IMPORTANT や ALL CAPS で強調せよ」。ただし、`/clear` はタスク間で今も有効とされる。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)（日付不明）
- CLAUDE.md は毎セッション読み込まれるため、短く保つ。判断基準は 2 つ。「Could it find this by reading the code?」「Would it actually go and look?」。どちらも yes なら書かない。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)（日付不明）

### Inferences
- 「タスク 1 つにつき 1 セッション」「失敗 2 回で /clear」「完了の証拠を求める」の 3 つは、公式の文書間で一貫しており、最も信頼できる基本ルールと考えられる。
- Thariq 氏の判断肢（continue / rewind / clear / compact / subagent）は、そのまま運用の判断フローに使える。

### Gaps
- `/compact` と `/clear` の挙動の細部（例: 自動 compact の閾値）は、公式の model-config や context-window ページで未確認。
- 「Resume past sessions」の詳細は、Thariq 氏の記事では扱われていない。sessions ページは未取得。

## 並列セッションと git worktree

### Takeaway
公式は、並列作業では各セッションに独立した checkout を与えることを推奨する。`claude -w <name>` で worktree を作る方法が基本である。worktree は fresh checkout であり、`.env` や依存関係が無い点に注意する必要がある。

### Cited Findings
- `claude --worktree feature-auth`（短縮形 `-w`）で、`.claude/worktrees/<name>/` に worktree を作り、ブランチ `worktree-<name>` で起動する。名前を省略すると `bright-running-fox` のような名前が生成される。別のターミナルで別の名前を使えば、2 つ目の隔離セッションを起動できる。 — [Anthropic] [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees)（日付不明、2026 年の機能を含む）
- `.claude/worktrees/` を `.gitignore` に追加すると、worktree の中身が本体の untracked として表示されない。 — [Anthropic] 同上
- worktree は fresh checkout のため、`.env` などの gitignore 対象は含まれない。`.worktreeinclude` にパターンを書くと、作成時にコピーされる（追跡ファイルは重複しない）。 — [Anthropic] 同上
- 公式は、大きなディレクトリ（`node_modules` など）を `.worktreeinclude` に入れないよう注意する。コピーはリンクではないため、worktree ごとに完全なコピーができる。代わりに `worktree.symlinkDirectories` を使うか、インストール手順を CLAUDE.md に書いて Claude に実行させる。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)（日付不明）
- 終了時の掃除: 名前のない session で、git status が clean でコミットも無ければ、worktree は自動で削除される。変更がある場合や名前付きの session では確認が入る。`claude -p --worktree` は終了時の確認が無いため、`git worktree remove` で手動削除する。 — [Anthropic] [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees)
- subagent に worktree を使わせるには、frontmatter に `isolation: worktree` を書く。 — [Anthropic] 同上
- worktree は同じ `.git` を共有する。「Yes, and don't ask again」で保存した Bash の許可ルールは、本体の `.claude/settings.local.json` に保存され、すべての worktree に適用される。 — [Anthropic] [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees)
- worktree はファイル編集を隔離するが、subagent は同じ session 内で作業を分割する。公式は両者を別の手段として比較している。 — [Anthropic] 同上
- 手動で作る場合: `git worktree add ../project-feature-a -b feature-a` のあと、そこで `claude` を起動する。 — [Anthropic] 同上
- 公式は、独立した 2 つ目の session を最も手軽なレビュアーとして挙げる。片方が実装し、もう片方が `@src/middleware/rateLimiter.ts` を見ずにレビューする。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)（日付不明）
- Boris Cherny の方法（二次情報）: ターミナルで 5 つの Claude を並列に動かし、タブに番号を振り、通知で入力待ちを知る。claude.ai/code でも 5〜10 セッションを並列に動かす。数は記事によって 3〜5 とも 5 とも書かれ、食い違う。 — [個人] [How Claude Code's Creator Uses It: 10 Best Practices from the Team（Medium）](https://medium.com/@rub1cc/how-claude-codes-creator-uses-it-10-best-practices-from-the-team-e43be312836f)（日付不明、本文未確認）
- 第三者ガイドの一部は、並列セッションの持続可能な上限を 2〜3 とする。ただし根拠は示されておらず、推奨として扱うべきではない。 — [個人] [Better Stack: Git worktrees with Claude Code](https://betterstack.com/community/guides/ai/git-worktrees-claude/)（最終更新 2026-03-02、スニペットのみで、該当箇所は未確認）

### Inferences
- 並列化の単位は「独立してマージできる作業」に限るのが安全である。公式が worktree を「ファイル編集の隔離」と限定している点から推論した。
- worktree の掃除と `.env` の扱いは、設定を忘れると作業を失う原因になる。公式の注意書きを運用手順に含めるべきである。

### Gaps
- 並列数の上限を示す公式の根拠は見つからなかった。
- 公式 desktop アプリでの並列 session の説明は未取得。

## アンチパターン

### Takeaway
公式が繰り返し警告する失敗は、「確認手段のないまま完了を信じる」「同じ失敗に修正を重ねる」「無人実行で目的や停止条件を定めない」の 3 つに集約できる。

### Cited Findings
- 「Claude said it was done and it wasn't quite」は、確認手段がないことが原因であることが多い。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)（日付不明）
- 失敗した修正の積み重ね（3 回目の修正）は避け、`/clear` して 1 つのプロンプトにまとめ直す。 — [Anthropic] 同上
- 「think hard」「be thorough」「IMPORTANT / ALL CAPS」を付けても、効果は限定的である。ルールを確実に守らせたい場合は、hook・deny rule・managed setting を使う。`CLAUDE.md` は guideline であり、Claude は適用しないと判断することがある。 — [Anthropic] 同上
- 「Use subagents to protect your context window」や「Delegate to a subagent for a better answer」は、古い助言とされる。subagent は並列作業や独立したレビューには有効だが、回答の質を上げる手段ではないとされる。 — [Anthropic] 同上
- 「Tell Claude to keep going, loop until done」は、現行モデルでは不要で、過剰作業を招くことがある。作業が途中で止まった場合は `continue` と指示する。無人実行では `/goal` や `Stop` hook を使う。 — [Anthropic] 同上
- 「Describe your architecture and file layout in CLAUDE.md」は不要とされる。Claude はリポジトリを自分で読めるため、書くのはリポジトリから分からない情報だけでよい。 — [Anthropic] 同上
- レビューを頼むときに `skip style` を外すと、何でも指摘させることになり、不要な抽象化やテストが増える。 — [Anthropic] 同上
- 無人実行（`claude -p`、`/loop`）の前には、5 つの問いに答えるよう勧められる。(1) 完了の定義、(2) 自己検証の手段、(3) 触れてよい範囲、(4) 停止条件（`--max-turns`、`--max-budget-usd`）、(5) 結果の承認者。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)（日付不明）
- 長い会話の中で `/loop` を続けることは避ける。各実行が同じ session の 1 ターンとして積まれるため。 — [Anthropic] 同上
- worktree の掃除で、gitignore 対象のファイル（`.env`）は消えても確認が出ないことがある。終了前に必要なファイルを退避する。 — [Anthropic] [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees)
- 作業が思い通りでない場合、ほとんどは次のどちらかである。(a) Claude が読めない情報（会議での決定、デプロイ手順など）が欠けている、(b) 完了確認の手段がない。 — [Anthropic] [Best practices](https://code.claude.com/docs/en/best-practices)（日付不明）

### Inferences
- 「Claude の完了宣言」は、検証の証拠（コマンドと出力）に置き換えて受け取るのが安全である。
- 公式の「古い助言の撤回」リストは、過去の記事や動画の助言が陳腐化している可能性を示す。古い記事のテクニックを採用する前に、公式の現行版と照合すべきである。

### Gaps
- 公式以外で、個人の実践者が挙げるアンチパターンの本文は未確認。DataCamp や builder.io などの記事は、検索結果のスニペットのみ。
- 「Kitchen sink セッション」（無関係な作業を 1 セッションに積むこと）という語の一次資料は見つからなかった。ただし、公式の「3 つの無関係なタスクを 1 セッションに積むと、毎ターンで履歴を再送する」という記述が同じ問題を指している。

## 参考: 検索で見つかったが本文未確認の資料
- [Anthropic] [Effective context engineering for AI agents](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents)（公開日不明、スニペットのみ）
- [Anthropic] [Context management](https://www.anthropic.com/news/context-management)（公開日不明、スニペットのみ）
- [Anthropic] 日本語版の公式 common-workflows: `https://code.claude.com/docs/ja/common-workflows.md`（存在のみ確認）
- [個人] [Armin Ronacher: What is plan mode（2025-12-17）](https://lucumr.pocoo.org/2025/12/17/what-is-plan-mode.md)（タイトルと日付のみ確認、本文未確認）
