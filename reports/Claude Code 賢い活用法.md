# 検証の仕組みを先に与え、文脈は意図して手放す

Claude Code を賢く使う中心は、**Claude が自分で成否を判定できる check（テスト、build の exit code、linter、screenshot など）を先に用意すること**である。公式 best practices は、Claude が作業の終わったように見えた時点で止まりやすいと述べ、pass/fail の check があれば変更、実行、修正を自分で繰り返せると説く（[Best practices](https://code.claude.com/docs/en/best-practices)、本文確認）。その上で、タスクごとにセッションを切り、`/clear`、`/compact`、rewind、subagent を判断肢として使い分けること、CLAUDE.md は短く保ち守らせたい規則は hooks と権限設定に任せること、並列化は worktree による隔離と無人実行の許可の絞り込みを前提にすることが、取得できた公式文書の間で一貫して支持されている。日本語の実践記事（Zenn、Qiita など）も、カスタムコマンド、通知や整形の hooks、調査のサブエージェント化、タスク単位のセッション分割という同じ方向の定番を挙げている。ただし、日本語の個人記事は本文を取得できず検索要約のみに基づくため、これらは事実ではなく傾向として扱うべきである。

本文で使う確度の表記は次のとおりとする。「本文確認」は公式本文を取得して確認したもの、「要約のみ」は検索スニペットや二次情報に由来するもの、「未確認」は根拠が見つからなかったものである。

## 検証の仕組みを先に与えれば、Claude は自分で回せる

公式 best practices は、思い通りにいかない原因の大半を**「読めない情報が欠けている」か「完了を宣言したが確認手段がなかった」のどちらか**に分けている（本文確認）。後者への対処として、テストファイル、build の exit code、linter、fixture との出力比較、mockup と比べる browser screenshot を check として与えるよう勧める。リポジトリに検証コマンドがあるなら、CLAUDE.md に書く最も有用な 1 行はそのコマンドだとされる（本文確認）。完了報告についても、「All tests pass」だけでは情報がほとんどなく、**実行したコマンドとその出力、または screenshot を求めるべき**だと述べる（本文確認）。

検証の強制度は段階的に選べる。最も軽いのはプロンプト内の指示（例: `run the auth tests after, and keep going until they pass`）、次に `/goal`（別モデルが毎ターン条件を判定する）、さらに **`Stop` hook が exit code 2 で停止をブロックする**方法（例: `pnpm tsc --noEmit 1>&2 || exit 2`）、最後に会話を見ていない subagent による `/code-review` である（いずれも本文確認）。無人実行では、この段階の選択がそのまま安全性の設計になる。

仕様が固まっていない段階では、計画を先に作る。公式の例は「`Interview me until you could write the spec, then write it to SPEC.md`」と依頼し、SPEC.md から新しいセッションで実装を始める方法である。新しいセッションは clean context と定義された完了条件を得られる（本文確認）。権限モードは Shift+Tab で循環でき、そこに Manual モードも含まれる（本文確認）。Plan Mode を Shift+Tab や `/plan` で選ぶ方法は第三者記事の記述で、公式側の確認は未済である（[DataCamp](https://www.datacamp.com/tutorial/claude-code-plan-mode)、要約のみ）。計画と承認のあとに自動承認へ切り替える運用は、Boris Cherny（Claude Code の作者）の方法として報じられている。ただし、これは [InfoQ](https://www.infoq.com/news/2026/01/claude-code-creator-workflow) と [Medium の記事](https://medium.com/@rub1cc/how-claude-codes-creator-uses-it-10-best-practices-from-the-team-e43be312836f) の検索スニペットによる二次情報であり、投稿日は記事によって 1 月 3 日と 1 月 31 日で食い違う（要約のみ）。

依頼の具体性も結果を左右する。公式は「fix the login bug」よりも、症状、場所、再現するテストを指定した依頼（`users report login fails after the session times out. look at token refresh in src/auth/, write a failing test that reproduces it, then fix it`）を例に挙げる（本文確認）。レビューを頼むときは `skip style` を外さないよう注意が促される。外すと何でも指摘させることになり、不要な抽象化やテストが増えるためである（本文確認）。計画で「完了の定義」を作り、検証で自動判定すれば、人間の確認なしに回りやすくなる。これは公式の「check を与える」原則からの推論である。

## セッションは使い捨てにし、文脈は意図して選ぶ

公式ブログ「Using Claude Code: session management and 1M context」（Thariq 氏、**2026-04-15**）は、**新しいタスクには新しいセッションを使い、関連する既存の文脈が必要な作業は同じセッションで続ける**ことを基本とする。新しいセッションではファイルの再読が必要になり、遅く高コストになるからである（本文確認、[Thariq 氏のブログ](https://claude.com/blog/using-claude-code-session-management-and-1m-context)）。各ターンの判断肢は、continue、rewind（double-Esc または `/rewind`）、`/clear`（自分で書いた brief で開始）、`/compact`（要約して続行）、subagent への委任の 5 つとされる（本文確認）。

失敗したアプローチの後は、修正を積み重ねず、有用な read の直後まで rewind し、学んだことを盛り込んで再指示するのが良いとされる。例えば `Don't use approach A, the foo module doesn't expose that—go straight to B.` のような一文である。公式 best practices も、同じ修正を 2 回試して直らなければ 3 回目の修正は避けるよう勧め、`/clear` と学びを含む 1 つのプロンプトの方が「ほぼ常に」よいとする（本文確認）。`/compact` は focus を指定でき（例: `/compact focus on the auth refactor, drop the test debugging`）、無関係なタスクの間は `/clear` に名前を付けて（`/clear oauth-migration`）後で戻れるようにする。作業を再開するには `/rename` で名前を付け、`claude --resume <名前>` を使う（本文確認）。

**1M コンテキストでも context rot は残る。** 自動 compact は窓がほぼ満杯の時に走り、その時点でモデルは最も鈍いとされるため、次のステップを添えて先に手動の `/compact` を実行するのがよい（本文確認）。コストの観点では、プロンプトキャッシュは subscription で約 1 時間、API キーで約 5 分持続する。無関係な 3 つのタスクを 1 セッションに積むと、4 つ目のタスクの各ターンで 3 つ分の履歴を再送することになる（本文確認）。

subagent を使うかどうかの基準は、Thariq 氏の「**will I need this tool output again, or just the conclusion?**（そのツール出力をまた必要とするか、結論だけで足りるか）」である（本文確認）。ここで公式文書の間に食い違いがある。best practices は「subagent で context を守れ」を古い助言として撤回している。一方、subagents ドキュメントは主な用途として、検索結果やログで親の会話が溢れる副次タスクの切り出しを挙げる（本文確認）。両者は、**中間出力が後で要らない作業を切り出し、回答の質を上げる手段としては使わない**と読めば整合する。この読み方は推論である。

## CLAUDE.md は短く保ち、守らせたいことは仕組みに任せる

日本語版の公式 memory ページ（冒頭部分を取得）は、**CLAUDE.md は強制ではなく、曖昧または矛盾する指示は厳密に守られない**と明記する。2 つの指示が矛盾すると Claude は任意に一方を選ぶ。遵守を保つため、CLAUDE.md は **200 行以下**に抑えるよう勧められ、超えると起動時と `/status` で警告が出る（本文確認、[memory（ja）](https://code.claude.com/docs/ja/memory)）。`/init` で開始用の CLAUDE.md を生成でき、`/doctor` はコードから導ける内容（ディレクトリ構成など）の削除を提案する。`/context all` で、どの CLAUDE.md とルールが読み込まれたかを確認できる（本文確認）。

何を書くかの基準は、best practices の 2 つの問いが分かりやすい。**「Could it find this by reading the code?」「Would it actually go and look?」**のどちらも yes なら書かない。アーキテクチャやファイル構成の説明は、Claude がリポジトリを自分で読めるため不要とされる（本文確認）。分割の手段としては、ファイルの種類ごとの指示を `.claude/rules/` に置き、YAML フロントマターの `paths` で一致するファイルを扱うときだけ読み込ませる方法がある。個人用の設定は `CLAUDE.local.md` に書いて `.gitignore` に入れる。`@パス` による取り込みは便利だが、取り込んだ内容も同じコンテキストに載るため、量は減らない（本文確認）。

**CLAUDE.md の落とし穴として、`AGENTS.md` の既定の扱いがある。** ワーキングディレクトリかその上位に `CLAUDE.md`、`CLAUDE.local.md`、`.claude/CLAUDE.md` のいずれかがあると、既定では `AGENTS.md` が読み込まれない。対処は `CLAUDE.md` に `@AGENTS.md` を書くか、`/config` の Project instructions で設定することである。この仕様は Claude Code v2.1.277 以降を前提とする（本文確認）。日本語記事ではほとんど扱われていないため、見落とされやすいと思われる（推論）。

守らせたい規則は、CLAUDE.md ではなく仕組みで止める。公式は「決まったことを確実にブロックしたいなら、CLAUDE.md ではなく PreToolUse hook を使う」と明記する（本文確認）。hooks は `permissionDecision: "deny"` で遮断でき、exit 2 は PreToolUse で allow を返しても遮断される（本文確認、[Hooks](https://code.claude.com/docs/en/hooks)）。deny ルールは bypassPermissions を含むすべてのモードで有効である（本文確認、[Permission modes](https://code.claude.com/docs/en/permission-modes)）。日本語の実践例として、Claude の入力待ちをデスクトップ通知する hook は、公式 hooks-guide の例（冒頭部分のみ取得）として確認できる。保存時の prettier 自動整形（[Zenn（coji）](https://zenn.dev/coji/articles/claude-code-hooks-prettier-auto-format)）や、セッション終了時に Stop hook で CLAUDE.md を更新する運用（[Zenn（hatappo）](https://zenn.dev/hatappo/articles/8e086ca380cf87)）は要約のみの紹介である。後者は無限ループや意図しない書き換えの安全性が未確認のため、そのまま採用すべきではない。

## 並列と無人実行は、隔離と許可の絞り込みを前提にする

並列作業では、各セッションに独立した checkout を与える。公式は `claude --worktree feature-auth`（短縮形 `-w`）で `.claude/worktrees/<name>/` に worktree を作り、ブランチ `worktree-<name>` で起動する方法を示す（本文確認、[Worktrees](https://code.claude.com/docs/en/worktrees)）。worktree は fresh checkout のため、`.env` などの gitignore 対象は含まれない。`.worktreeinclude` にパターンを書けばコピーされるが、`node_modules` のような大きなディレクトリを入れるとコピーが worktree ごとに増えるため、`worktree.symlinkDirectories` を使うか、インストール手順を CLAUDE.md に書いて Claude に実行させるのがよいとされる。掃除については、名前のない session で git status が clean かつコミットがなければ自動で削除される。`claude -p --worktree` は確認なしで終了するため、`git worktree remove` で手動削除する必要がある（本文確認）。「Yes, and don't ask again」で保存した Bash の許可ルールは本体の `.claude/settings.local.json` に入り、すべての worktree に効く（本文確認）。

subagent も並列化の手段である。親から起動した subagent は既定でバックグラウンド実行され、同時実行の既定上限は 20 である（`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` で変更、v2.1.217 以降）。入れ子は既定で最大 3 階層である（本文確認、[Subagents](https://code.claude.com/docs/en/sub-agents)）。ただし、各 subagent は自分のトークンを使い、subagent のリクエストは通常セッションと同じ利用上限に計上される。公式は、詳細な結果を返す subagent を多数動かすと大量のコンテキストを消費しうると警告する（本文確認）。大規模な機械的変更については、`/batch` が 5〜30 単位に分け、計画を見せて承認を求めたうえで、単位ごとに worktree で PR を作るか結果を報告する（本文確認）。

並列化の効果については、Anthropic のエンジニアリングブログが参考になる。内部の research eval で、Opus 4 を統括役、Sonnet 4 を subagent とするマルチエージェント構成は、単一の Opus 4 より **90.2% 高い性能**を示した。一方で、エージェントは通常のチャットの約 4 倍、マルチエージェントは約 15 倍のトークンを使うとされる（[Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system)。Anthropic の一次資料だが、本調査では本文取得の記録がないため、数値は参考扱いとする）。同記事は「ほとんどのコーディングタスクは調査タスクより並列化可能な部分が少ない」とも述べる。この数値は research eval のものであり、Claude Code の作業にそのまま当てはまる保証はない（推論）。

無人実行では、許可を絞るのが基本である。`claude -p`（headless）は、スクリプトや CI の入口であり、`--output-format json` で結果とセッション ID、メタデータを受け取れる。`total_cost_usd` は概算で、実際の請求とは異なる場合があると明記されている（本文確認、[Headless](https://code.claude.com/docs/en/headless)）。公式が CI に推奨する組み合わせは、`--bare`（hooks、skills、CLAUDE.md の自動探索を省いて起動を速くする。認証は `ANTHROPIC_API_KEY` が必要）、`--permission-mode dontAsk`、必要なツールだけを列挙した `--allowedTools` である。`--max-turns` と `--max-budget-usd` で停止条件を置く。`-p` で権限モードを指定しないと Manual モードになり、承認が必要な呼び出しは拒否される（v2.1.302 以降）。`bypassPermissions`（`--dangerously-skip-permissions`）は「containers, VMs, or dev containers without internet access」のような隔離環境に限るとされ、prompt injection や意図しない行為への保護はない（本文確認、[Permission modes](https://code.claude.com/docs/en/permission-modes)）。auto mode は分類器が確認を代行するが、安全を保証するものではない。

自動実行の手段は、用途で選び分ける。公式の資料から整理すると次のようになる。

| 手段 | 動く場所 | 向く用途 | 注意点 |
|---|---|---|---|
| `/loop`（セッション内スケジュール） | 起動中の Claude Code（アイドル時のみ発火） | 開発中の短時間の監視 | 1 セッション最大 50 件。ターミナルを閉じると止まる |
| Desktop scheduled tasks | 自分のマシン | ローカルファイルを使う定期確認 | マシンの電源が必要 |
| Cloud scheduled tasks（[routines](https://code.claude.com/docs/en/routines)） | Anthropic のクラウド | ノート PC を閉じても動かす定期実行 | 最小間隔 1 時間。毎回クローンした新しい状態で動く |
| GitHub Actions（[ドキュメント](https://code.claude.com/docs/en/github-actions)） | GitHub 上 | `@claude` メンションや `schedule` による PR、Issue の自動化 | 書き込み権限のある実行者のみ。既定の `GITHUB_TOKEN` による push は後続の CI を起動しない |
| Agent SDK（[概要](https://code.claude.com/docs/en/agent-sdk/overview)） | 自分のアプリケーション内 | Claude Code の機能をプロダクトに組み込む | API キー認証を使う。Claude Code の名称や見た目は使えない |

定期タスクについては、公式ページの記述に食い違いがある。`/loop` の定期タスクは作成から 30 日で期限切れになるとされるが、同じページに 7 日の旧仕様を示す内部リンクが残っている（本文確認）。どちらが現行かは、実機での確認が必要である。

## 日本語の実践記事は定番を示すが、裏取りは検索要約に限られる

本調査では、zenn.dev、qiita.com、dobachi.github.io、weel.co.jp、atmarkit.itmedia.co.jp、claudecode.jp、support.claude.com の本文を取得できなかった。このため、日本語の実践記事の内容はすべて検索エンジンの要約に基づく。本文を確認できた日本語ページは、公式 memory（ja）と hooks-guide（ja）の冒頭部分のみである。公開日が確認できるのは URL に日付がある記事だけである。

複数の要約で一致した定番は三つある。一つ目は**カスタムコマンド**で、`.claude/commands/` に Markdown を置き、`$ARGUMENTS` で引数を受け取り、`!` を使うと Bash の実行結果をプロンプトに埋め込めるという説明である（[dobachi（2025-07-26）](https://dobachi.github.io/memo-blog/2025/07/26/Introduction-to-Claude-Code-Custom-Commands)、[Zenn（driller）](https://zenn.dev/driller/articles/06f916dc73a514)、要約のみ）。二つ目は**通知と整形の hooks**で、前述の公式例のほか、整形の自動化が複数の記事に出てくる（要約のみ）。三つ目は**調査と検証のサブエージェント化**で、[@IT（2026-09-17）](https://atmarkit.itmedia.co.jp/ait/articles/2609/17/news003_3.html) は、Plan で計画を立て、実装は subagent、検証は安価なモデルの verifier、レビューは上位モデルに任せる運用を紹介する。これはメディア記事であり、個人の体験談ではない。記事は「Anthropic が推奨」と書くが、その一次情報は確認できていない（要約のみ、未確認）。

トークン節約の定番は、タスクごとにセッションを分けること、対象のファイルとテスト名を明示すること、機能を小さく分けて順に依頼することである（要約のみ、複数の記事で一致）。一方、「トークン消費を最大 90% 削減」と主張する OSS の紹介（[pasqualepillitteri.it](https://pasqualepillitteri.it/ja/news/1189/claude-code-token-10-github-repository-sakugen)）は、削減率の根拠が確認できず、採用していない。

記事間で食い違う数字もある。並列セッションの数は、Boris Cherny の方法として 3〜5、5、5〜10 と記事によって異なる（Medium、要約のみ）。第三者ガイドの一つ（[Better Stack](https://betterstack.com/community/guides/ai/git-worktrees-claude/)）は持続可能な上限を 2〜3 とするが、根拠は示されていない。日本語の失敗談（実プロジェクトでのトラブルと回避策）は見つからなかった。見つかったのは英語の [DEV](https://dev.to/cheetah100/pitfalls-of-claude-code-1nb6) や [Anti-Patterns](https://ao92265.github.io/claude-code-playbook/docs/anti-patterns/) などの要約で、`--dangerously-skip-permissions` の常用や、一括コミットによる revert の困難を挙げている（要約のみ、英語、未検証）。

## 結論

Claude Code の使いこなしに共通するのは、**Claude 自身の完了判断を信用の起点にしないこと**である。公式が勧める実践は、完了の定義を check、CLAUDE.md の検証コマンド、SPEC.md として外部化し、その上で文脈、許可、停止条件を人間が設計する形に揃っている。人間の役割は、指示を書く人から、検証と境界を設計する人へと移りつつある。公式が「古い助言」として撤回したもの（強く管理せよという文脈の扱い、subagent を品質向上のために使うという発想）を見ると、個人記事の定番は公式の現行版と照合してから採用すべきである。日付のない記事や、2025 年以前の手法は特に確認が必要になる。

未解決の点も明示しておく。並列セッションの現実的な上限には公式の根拠がなく、日本語の実践記事の具体的な雛形、ショートカット一覧、コストの数値（公式ページの「1 人 1 日約 13 ドル」という記述は要約のみ）は本文を確認できていない。`/loop` の期限、Plan Mode の起動フラグの具体例、auto mode の分類器の挙動も、実機での確認が必要である。次の調査では、zenn.dev や qiita.com を許可ホストに加えて本文を取得し、「広く共有」の判定を記事の数で数え直すことが優先される。
