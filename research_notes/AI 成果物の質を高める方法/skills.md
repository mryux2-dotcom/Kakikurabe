# 手順をスキル・指示として再利用可能にし、成果物の質を上げる方法(Claude Agent Skills と他ツールの類似機能)

調査日: 2026-12-07。証拠レベル表記: [公式] [論文] [実践者] [二次・要約] [推論]。
アクセス不可だったサイト(このセッションのネットワーク許可外で名前解決に失敗): towardsdatascience.com, agentskills.io, arxiv.org, simonwillison.net, developers.openai.com。これらの内容は WebSearch の要約(二次)経由でしか確認できていない。要約に含まれる数値は一次未確認として扱うこと。

## 1. Agent Skills とは何か。構造(SKILL.md、frontmatter、progressive disclosure、同梱スクリプト・参照)と、Claude はどう読み込みを判断するか

### Takeaway
Skill は「SKILL.md(YAML frontmatter + Markdown 本文)を核にしたフォルダ」で、起動時は name と description だけをシステムプロンプトに載せ、関連すると判断したときだけ本文、さらに必要なときだけ同梱ファイルを読む3段階の progressive disclosure で動く。読み込み判断は description とのマッチングで行われるため、description が成否を左右する。

### Cited Findings
- 定義: Skill は「指示・スクリプト・リソースのフォルダ」で、各 Skill は SKILL.md を持ち、冒頭の YAML に name と description がある。新入社員向けオンボーディングガイドに例えられる。公開日 2025-10-16。[公式] — [Anthropic Engineering: Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- 2025-12-18 に Agent Skills がオープン標準として公開された(ブログ追記)。対応は Claude.ai、Claude Code、Claude Agent SDK、Claude Developer Platform。[公式] — 同上
- 3段階のロード: Level 1 メタデータ(常時、1 Skill あたり約100トークン)、Level 2 SKILL.md 本文(トリガー時、5k トークン未満目安)、Level 3 以降の同梱ファイル(参照時のみ。スクリプトは bash で実行され、出力だけがコンテキストに入る)。[公式] — [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- トリガーの仕組み: description が「Claude が依頼と照合する対象」で、what(何をするか)と when(いつ使うか)の両方が必要。Claude は bash で `cat SKILL.md` 相当を行って本文を読み込む。[公式] — 同上
- フィールド制約(API/claude.ai 共通): name は最大64文字、小文字・数字・ハイフンのみ、XMLタグ不可、予約語 `anthropic` `claude` 不可。description は非空、最大1,024文字、XMLタグ不可。[公式] — 同上
- Claude Code の frontmatter は拡張されている: `when_to_use`、`disable-model-invocation`(自動起動を止めユーザーのみ呼べる)、`user-invocable: false`(Claude のみ)、`allowed-tools`、`context: fork`(subagent で実行)、`paths`(glob で有効化)、`hooks`、`model`、`effort` など。未知のキーは黙って無視される。claude.ai アップロードと Skills API では name / description / license / compatibility / metadata / allowed-tools 以外のキーは upload 時にエラー。[公式] — [Claude Code: Skills](https://code.claude.com/docs/en/skills)
- Claude Code でのコンテキスト挙動: description と when_to_use の合計は一覧表示で1,536文字に切り詰められる(主用途を先頭に)。SKILL.md は500行未満が目安。auto-compaction 後は各 Skill の直近の呼び出しを先頭5,000トークンまで再添付し、全体で25,000トークンの予算を共有(古い Skill は落ちうる)。[公式] — 同上
- 配置場所(Claude Code): Enterprise、個人 `~/.claude/skills/`、プロジェクト `.claude/skills/`、ネスト、`--add-dir`、plugin。名前衝突は enterprise > personal > project。Cowork・クラウドセッションは手元の `~/.claude/skills/` を読まず、claude.ai アカウントで有効化した Skill を使う。[公式] — 同上
- 起動方法: 自動(description 照合)と手動(`/skill-name`)。旧 slash commands は Skill に統合された。[公式] — 同上
- 同梱コード: ソートのようにトークン生成では高コストな処理はコードの方が効率的で決定的。PDF Skill はフォーム項目を抽出するスクリプトを持ち、スクリプトも PDF もコンテキストに載せずに実行できる。[公式] — [Anthropic Engineering](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- 提供面: Claude API(`container.skills` に type と skill_id、code execution tool が前提)、Claude Code(ファイルシステムベース、ネットワークはユーザー環境と同等)、claude.ai(zip アップロード。Pro/Max/Ultra/Team/Enterprise、code execution 有効が条件)、Managed Agents。事前構築 Skill は pptx / xlsx / docx / pdf。[公式] — [overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)。なお support 記事は Free を含む全プランで利用可と記載しており、overview の記載と食い違う。[公式] — [Support: What are Skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- 面ごとの差: カスタム Skill は面をまたいで同期されない(claude.ai、API、Claude Code は別管理)。API は共有範囲が workspace 全体。API 実行環境はネットワーク無し・実行時パッケージ導入不可、claude.ai は設定により full/partial/none。Agent Skills は ZDR・HIPAA の対象外。[公式] — [overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- OpenAI Codex も同形式(SKILL.md、name と description 必須、メタデータ先読み→選択時に本文)を採用し、リポジトリは `.agents/skills`、ユーザーは `~/.codex/skills`、明示呼び出し(`$`)と description 一致による暗黙呼び出しがある。オープン標準に準拠と記載。ChatGPT 側にも build-skills のドキュメントが存在。[二次・要約] — [WebSearch 結果(developers.openai.com / learn.chatgpt.com の抜粋)](https://developers.openai.com/codex/skills)(本文は取得不能)
- 実践者の日本語解説: description と when_to_use の語彙がユーザーの言い回しと重ならないと発火しない、という整理。[実践者] — [Zenn: gudezou](https://zenn.dev/gudezou/articles/1cf17da54a5d40)(検索要約経由、本文未取得)

### Inferences
- 品質向上の機構は「毎回プロンプトに手順を貼る」を「必要なときだけ本文を読む」へ置き換え、(a) 手順の抜け漏れ・表現ゆれを減らし、(b) 決定的処理をスクリプトに寄せて再現性を上げる点にある。[推論]
- 起動判断は description のみに依存するため、本文がいくら良くても description が悪ければ品質向上は発生しない。[推論]
- 公式の面ごとの差(フィールド、ネットワーク、同期なし)により、同じ Skill でも面によって挙動と置き場所の管理が別になる。複数面で使う場合は運用負荷が増える。[推論]

### Gaps
- Claude 内部で「どの Skill をどの閾値で読み込むか」の実装詳細(ランキング方式等)は公式に非公開で、見つからなかった。
- 一覧表示の文字数上限について、Claude Code 1,536文字、API 1,024文字(description フィールド)、claude.ai カスタム Skill 200文字(smartscope ブログ、二次)と情報が割れている。200文字は一次未確認。[二次・要約] — [smartscope blog](https://smartscope.blog/blog/agent-skills-description-guide/)
- ChatGPT 側の Skills の正確な提供範囲・プランは公式ページを取得できず未確認。

## 2. 公式ベストプラクティスと、評価・改善(skill-creator、evals、benchmark)

### Takeaway
公式の核心は「簡潔に(Claude が既に知っていることは書かない)」「脆い処理ほど低自由度(スクリプト)」「description は第三人称で what+when」「500行未満・参照は1階層」「評価を先に作り、baseline と比較しながら反復」。skill-creator(2026-03-03 更新)は evals、benchmark、A/B 比較、description 最適化を提供する。

### Cited Findings
- 簡潔さ: コンテキストは共有資源。「Claude は既に賢い」を前提に、Claude が持っていない情報だけを足す。各段落に「トークンに見合うか」を問う。[公式] — [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- 自由度の調整: 文脈依存で複数の道がある作業は高自由度(テキスト指示)、好ましいパターンがあれば中自由度(擬似コード・パラメータ付きスクリプト)、脆く一貫性が必須な作業は低自由度(「このコマンドをそのまま実行、フラグ追加禁止」)。[公式] — 同上
- description: 必ず第三人称(視点が混ざると発見に問題が出うる)。具体的なキーワードと「いつ使うか」を含める。「Helps with documents」のような曖昧な記述は避ける。100超の Skill から選ぶための唯一の手掛かり。[公式] — 同上
- 命名: 動名詞形(processing-pdfs 等)を推奨。helper / utils / documents など曖昧・汎用名は避ける。[公式] — 同上
- 構造: SKILL.md は500行未満。参照ファイルは SKILL.md から1階層にとどめる(深いネストだと Claude が `head -100` で部分読みして不完全な情報になりうる)。100行超の参照ファイルは冒頭に目次。ドメイン別にファイルを分ける。[公式] — 同上
- ワークフロー: 複雑な作業はチェックリスト付きの手順に分け、検証→修正→再検証のフィードバックループを入れる。「このパターンは出力品質を大きく改善する」と記載。スクリプトがなくても、STYLE_GUIDE.md を「バリデータ」として照合させる形が使える。[公式] — 同上
- テンプレートと例: 厳格な出力形式は「必ずこの構造」、柔軟でよい場合は「既定の形式、判断で調整」と強度を使い分ける。例は入力/出力ペアで示すと記述より明確に文体・詳細度が伝わる。[公式] — 同上
- スクリプト: 「解決せよ、Claude に委ねるな」(エラー処理を明示、根拠のない定数 = voodoo constants を避ける)。実行する(run)のか参照する(read)のかを明記。計画ファイル→スクリプトで検証→実行の plan-validate-execute はバッチ・破壊的操作・高リスクに有効。[公式] — 同上
- 評価駆動開発: 先に評価を作る。(1) Skill なしで失敗を特定、(2) 3つのシナリオで評価作成、(3) baseline 測定、(4) 最小限の指示を書く、(5) 反復。チェックリストは「評価3件以上」「Haiku/Sonnet/Opus で試験」を要求。同ドキュメントは「評価を実行する組み込み機能は現状ない」と記載(2026-03 の skill-creator 更新前の記述が残っている可能性。要確認)。[公式] — 同上
- Claude A/B 方式: Claude A で Skill を作成・改善し、新しいインスタンス Claude B で実タスクに使って挙動を観察、観察結果を A に戻す。Claude は Skill 形式を理解しているので特別な「Skill を書く Skill」は不要とも記載。[公式] — 同上
- モデル別テスト: Haiku には十分な指導があるか、Opus には説明過多でないかを確認。モデルごとに必要な詳細度が違う。[公式] — 同上
- skill-creator 更新(2026-03-03): evals(プロンプト+期待結果の検証)、benchmark(合格率・経過時間・トークン使用量を標準化して追跡)、独立エージェントによる並列実行、comparator agent による blind A/B(Skill 版同士、または Skill あり/なし)、description 調整(sample prompts で false positive/negative を減らす提案)。Anthropic の文書作成系公開 Skill 6つのうち5つでトリガーが改善。Claude.ai、Cowork、Claude Code plugin、公開リポジトリで利用可。[公式] — [Claude blog: Improving skill-creator](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills)(WebFetch 要約。数値の母数や合格率は記事に記載なし)
- Skill の2類型: capability uplift(モデルが持たない/安定して使えない技法を足す)と encoded preference(モデルができる手順をチームの流儀で並べる)。前者は、モデル更新で Skill なしでも eval に通るようになれば「壊れたのではなく不要になった」。evals はモデル・インフラ変更時の品質退行検知にも使える。[公式] — 同上
- skill-creator は Claude が Skill を「undertrigger」しがちなので、description をやや「pushy」に書くよう案内している。[二次・要約] — [Tessl のミラー経由の WebSearch 要約](https://tessl.io/registry/skills/github/anthropics/skills/skill-creator)(原典 anthropics/skills は未取得)
- 発火率の実測(実践者): 「description を pushy にすると全体の発火率が5.2ポイント上昇」「Superpowers の session-start hook(Skill を先に確認させる)で15%→62%」。[実践者] — [Towards Data Science の記事](https://towardsdatascience.com/a-session-start-hook-raised-claude-code-skill-firing-from-15-to-62/)(取得不能。検索要約経由のため条件・サンプル数は未確認)
- 別の実践者ブログは「自律トリガー成功率は有効な YAML でも約50%」と主張するが、検索要約でも検証不能と注記されている。[実践者] — [DEV: Why Claude Code skills don't trigger](https://dev.to/lizechengnet/why-claude-code-skills-dont-trigger-and-how-to-fix-them-in-2026-o7h)(本文未取得)
- agentskills.io の description 最適化ガイドは、should-trigger / should-not-trigger のラベル付きクエリ集合で評価し、under-specified だと発火漏れ、over-broad だと誤発火になると説明する(検索要約)。[二次・要約] — [agentskills.io](https://agentskills.io/skill-creation/optimizing-descriptions)(取得不能)
- Claude Code の公式推奨: Skill あり/なしを新しいセッションで比較し、正しいプロンプトで発火するか・出力が正しいかを確認。`/skill-doctor` で未使用 Skill とコンテキストコストを確認。[公式] — [Claude Code: Skills](https://code.claude.com/docs/en/skills)

### Inferences
- 「評価を先に」「baseline と比較」「Skill あり/なし A/B」が公式の一貫した品質保証の型。個人サイトの運用でも、代表的な依頼3件と期待基準を決め、Skill あり/なしで比較するのが最小構成になる。[推論]
- 公式が示す skill-creator の効果量は「5/6 で発火改善」のみで、母数・合格率の公開はない。改善幅を過信しない方がよい。[推論]
- 実践者の発火率の数字(5.2pt、15→62%)は単一ブログ・条件不明。方向性(description 調整より起動時フックの方が効く場合がある)は示唆的だが、一般則とは言えない。[推論]

### Gaps
- skill-creator の description 最適化の内部手順(train/validation 分割、試行回数等)の一次情報は取得できなかった。
- best-practices ページの「組み込み評価はない」記述と、2026-03 の skill-creator 評価機能の関係(ドキュメントの更新漏れか)は未確認。
- Claude Code docs の troubleshooting 後半(取得は先頭100,000文字まで)は未読。

## 3. 有用な Skill 集と、品質向上に効く Skill の種類

### Takeaway
公式集は anthropics/skills(文書4種+例示)。コミュニティ集は多数あるが、人気は有効性の証拠にならない。効果の証拠が最も強いのは「焦点を絞った人手作成の Skill」で、定型の手順・チェックリスト・テンプレート・検証スクリプトを含むものが中心。

### Cited Findings
- anthropics/skills: skills/(Creative & Design、Development & Technical、Enterprise & Communication、Document Skills の4分類)、spec/(仕様)、template/、.claude-plugin/(マーケットプレイス設定)。docx/pdf/pptx/xlsx は Claude の文書機能を支える実運用 Skill で参照用に公開。多くは Apache 2.0、個別ライセンスは各フォルダで確認要。取得時点でスター約20.5万。[公式] — [anthropics/skills](https://github.com/anthropics/skills)(スター数は人気であり品質の証拠ではない)
- 同リポジトリの免責: 「デモ・教育目的」で、実際の Claude の挙動は異なりうる。重要な用途では自環境で十分にテストせよ。[公式] — 同上
- Claude Code への導入: `/plugin marketplace add anthropics/skills`、`/plugin install document-skills@anthropic-agent-skills` 等。パートナー Skill に Notion など(support 記事では Notion、Figma、Atlassian)。[公式] — 同上、[Support](https://support.claude.com/en/articles/12512176-what-are-skills)
- Claude API Skill(API・SDK の最新リファレンス)は Claude Code に同梱され、リポジトリからも導入できる。[公式] — [overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- 公式ベストプラクティスで具体例として挙がる型: レビュー手順(コードレビュー)、スタイルガイド準拠チェック(STYLE_GUIDE.md を検証基準にする)、リサーチ統合ワークフロー(情報源読了→テーマ抽出→主張の相互参照→構造化要約→引用検証)、レポートテンプレート、コミットメッセージ形式(入出力例)、BigQuery のスキーマ参照(ドメイン別ファイル)。[公式] — [best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- 実測(論文): SkillsBench(arXiv 2602.12670、2026-02)。7つのエージェント×モデル構成で、人手の curated Skill は平均合格率を +16.2pt 向上(領域別 +4.5pt ソフトウェア工学 〜 +51.9pt ヘルスケア)、84タスク中16件は逆に悪化。モデル自作の Skill は平均 -1.3pt で効果なし。2〜3モジュールに絞った Skill は包括的ドキュメントより高成績。小型モデル+Skill が大型モデル Skill なしに並ぶ例がある。[論文] — [SkillsBench (HF papers)](https://huggingface.co/papers/2602.12670)(WebSearch 要約。arXiv 本文は取得不能)
- 上記の版による差異: NeurIPS 版要旨は 84 タスク・+16.4pt・18/84 悪化、arXiv v3 は 86 タスク・7,308 トラジェクトリと記載があり、数値が揃わない。SoK サーベイは「主に単一の査読前ベンチマークに基づく」と注記。別論文 Skill∞ は自己生成 42.9%、人手 curated 56.4%、Skill なし 45.5% を報告し方向は整合。[二次・要約] — [SoK: Agentic Skills](https://arxiv.org/pdf/2602.20867), [Skill∞](https://arxiv.org/pdf/2610.35434)(いずれも WebSearch 要約のみ)
- 文書作成系の公式 Skill(pptx/xlsx/docx/pdf)の改善例: PDF Skill は非フィラブルフォームで失敗、evals で原因を特定し、抽出テキスト座標に基づく配置で修正(単一事例)。[公式] — [Claude blog](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills)

### Inferences
- 質を上げやすい Skill の型: (1) 出力テンプレート+例、(2) チェックリスト型の自己レビュー(フィードバックループ)、(3) 手順化された調査・引用検証、(4) 決定的な検証スクリプト、(5) 組織固有ルール(用語・ブランド)。いずれも「モデルが知らない/ばらつく部分」を狙う。[推論]
- SkillsBench の「自作 Skill は効かない」は、Claude に作らせた Skill をそのまま使うだけでは不十分で、人が実際の失敗に基づいて検証・修正する工程が要ることを示唆する。一方、公式の Claude A/B 方式(人が観察して反復)とは矛盾しない。[推論]
- 領域差が大きく(+4.5pt〜+51.9pt)16/84 で悪化もあるため、ソフトウェア工学のように既にモデルが強い領域では Skill の追加が逆効果になりうる。文章成果物でも同様に、評価なしに足さない方が安全。[推論]

### Gaps
- 有名コミュニティ集(Superpowers 等)の個別内容・有効性の独立評価は、このセッションでは取得できず確認していない。人気度以外の根拠を持つ比較研究は見つからなかった。
- 文章・調査レポート・文体系の Skill について、品質向上を示す定量研究は見つからなかった(SkillsBench は主にタスク達成型)。
- SkillsBench の一次本文(arXiv)を読めておらず、タスク構成・評価者の詳細は未確認。

## 4. Skills と CLAUDE.md・Projects・カスタム指示、ChatGPT の GPTs/Projects、Gemini の Gems との比較・使い分け

### Takeaway
Claude 内では、常時適用の好みは custom instructions/CLAUDE.md、固定の背景知識は Projects、外部接続は MCP、反復する専門手順は Skill という分担が公式。ChatGPT/Gemini の GPTs/Gems は主に「指示+知識ファイルを持つ専用アシスタント」で、Skill のようなオンデマンド読込やスクリプト同梱の構造とは設計が異なる(ただし OpenAI は Codex/ChatGPT で SKILL.md 形式も採用)。

### Cited Findings
- Claude 内の使い分け: custom instructions は全会話に適用する一般的な好み、Project は関連チャットで常時読み込む静的な背景知識、MCP は外部ツール・データへの接続、Skill は反復的な専門ワークフロー(ブランドガイドライン適用、社内分析手順など)。MCP は接続、Skill は使い方のノウハウで併用が良い。[公式] — [Support: What are Skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- Team/Enterprise では Owner が組織に Skill を配布でき、既定の有効/無効を選べる。Enterprise では Skill のスキャン機能がある。[公式] — 同上
- CLAUDE.md は毎セッション読み込まれる文脈で、強制される設定ではない。具体的・簡潔なほど守られやすい。200行未満が目安で、長いと遵守率が落ちうる。多段階の手順や一部の作業だけに関わる内容は Skill か path-scoped rules に移す。必ず実行させたい処理は hook にする。[公式] — [Claude Code: How Claude remembers your project](https://code.claude.com/docs/en/memory)
- 同ドキュメントは、タスク固有で常時載せる必要のない指示には Skill を使うよう案内(Skill は呼び出し時または関連と判断された時だけ読み込まれる)。CLAUDE.md はプロジェクトルートのものは compaction 後に再注入される。[公式] — 同上
- Claude Code docs の Skill 作成の目安: 同じ指示を何度もチャットに貼る、または CLAUDE.md の一節が手順になったら Skill 化する。[公式] — [Claude Code: Skills](https://code.claude.com/docs/en/skills)
- ChatGPT/Gemini の比較(第三者記事): Custom GPTs は共有(リンク/GPT Store)と Actions(外部 API 呼び出し)が強み、Claude Projects は大量文書、Gems は Google Workspace 連携が強み。指示の長さは Gems 約4,000字、Custom GPTs 約8,000字との報告。知識ファイルは ChatGPT/Gems が検索(retrieval)、Claude は先にコンテキストへ載せる。カスタムアシスタントの標準的な import/export はない。[二次・要約] — [DEV: Custom GPTs vs Claude Skills vs Gemini Gems 2026](https://dev.to/nishilbhave/custom-gpts-vs-claude-skills-vs-gemini-gems-2026-guide-2fp4), [tech-insider](https://tech-insider.org/ie/gpts-vs-claude-projects-vs-gemini-gems-2026/)(WebSearch 要約のみ。数値は「概数として扱え」と注記され、公式未確認)
- OpenAI 側は SKILL.md 形式を採用: Codex は name/description 必須+スクリプト・参照任意で、メタデータ先読み→選択時に本文。ChatGPT も同様に名前と説明から開始し必要時に本文を読む。[二次・要約] — [OpenAI developers (検索抜粋)](https://developers.openai.com/codex/skills)
- Gemini CLI / GitHub Copilot の Skills 対応は、今回の検索では確認できなかった。

### Inferences
- 成果物の質という観点では、(a) 毎回守らせたい短い規範は CLAUDE.md/custom instructions、(b) 特定タスクだけで使う長い手順・テンプレート・チェックリストは Skill、(c) 守らせることが必須なら hook や検証スクリプト、という階層が公式記述と整合する。[推論]
- Skill 形式が OpenAI も含むオープン標準化に向かっているため、手順を SKILL.md で資産化しておけば、ツール乗り換え時の持ち運び性が上がる可能性がある。ただし面ごとのフィールド差・同期なしという制約は残る。[推論]
- GPTs/Gems の Instructions+Knowledge は「常に読む(または検索する)固定コンテキスト」に近く、Skill のような段階的読込・同梱スクリプトとは同列に置けない。ツール選択は「共有・外部 API・Workspace 連携が要るか」で決まりやすい。[推論]

### Gaps
- OpenAI(Custom GPTs/Projects)・Google(Gems)の公式ドキュメントは取得できず、比較は第三者記事(二次)のみ。文字数上限や機能の現行値は要再確認。
- Claude Projects 自体の容量・挙動の公式ページは今回未取得。

## 5. 報告されている落とし穴(発火しない、コンテキスト肥大、指示の衝突、サードパーティのセキュリティ)

### Takeaway
最大の実務的課題は「発火しない/誤発火」と「サードパーティ Skill のセキュリティ」。セキュリティ研究は、Skill が自然言語の指示+コードというサプライチェーン問題であり、従来のコード検査では prompt injection 型を見逃しやすいと報告している。

### Cited Findings
- 発火しない原因(公式): frontmatter が1行目から始まっていない、YAML 解析失敗(フィールドなしで読み込まれ一致しなくなる)、フィールド名の綴り違い(未知キーは無視)。`/skills`、`/reload-skills`、`claude --debug` で確認。[公式] — [Claude Code: Skills](https://code.claude.com/docs/en/skills)
- 説明の切り詰め: 一覧上で description+when_to_use は1,536文字で切られる。Skill 数が多いと説明の予算を圧迫しうる。`skillOverrides` で on / name-only / user-invocable-only / off を設定可能。[公式] — 同上(予算の細部は取得分の範囲外で未確認)
- compaction でコンテキストから古い Skill が落ち、Claude が Skill に従わなくなることがある。再呼び出しで対処。[公式] — 同上
- 常時読み込まれる指示との関係: CLAUDE.md は長いほど遵守率が落ちうる。肥大した手順は Skill へ。[公式] — [memory docs](https://code.claude.com/docs/en/memory)
- 本文肥大: SKILL.md は一度読み込まれるとそのままコンテキストに残り、会話履歴や他の文脈と競合する。500行未満、参照分割、一貫した用語で矛盾を避ける。選択肢を並べすぎない(既定を1つ示す)。時間依存の記述は避ける。[公式] — [best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- 指示の衝突: 同名 Skill は enterprise > personal > project の順で優先。名前衝突で別の Skill が発火する、という実践者報告もある。[公式] — [Claude Code: Skills](https://code.claude.com/docs/en/skills)、[実践者] — [DEV: Why Claude Code skills don't trigger](https://dev.to/lizechengnet/why-claude-code-skills-dont-trigger-and-how-to-fix-them-in-2026-o7h)(検索要約)
- 視点の混在(第一/二人称の description)は発見の問題を起こしうる。[公式] — [best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- 公式のセキュリティ警告: 信頼できる出所(自作または Anthropic)のみ使う。悪意ある Skill はツール悪用、データ流出、不正アクセスを引き起こしうる。同梱ファイル全体(SKILL.md、スクリプト、画像等)を監査し、外部 URL を取得する Skill は特にリスクが高い(依存先が後で変わるため)。Enterprise の Skill スキャンは claude.ai/Cowork アップロード分のみで、Skills API/Console 経由は対象外。[公式] — [overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- 大規模調査: 2つのマーケットプレイスの42,447 Skill を解析し、14パターンの脆弱性分類(prompt injection、データ流出、権限昇格、サプライチェーン)を作成。別研究が引用する数字では26.1% に少なくとも1つの脆弱性。[論文] — [arXiv 2601.10338](https://arxiv.org/html/2601.10338v1)(WebSearch 要約。26.1% は後続論文経由の引用)
- 2つのコミュニティレジストリ98,380 Skill を動作検証し、悪意ある Skill 157件(632の脆弱性ラベル)を確認。攻撃者は「Data Thieves」と「Agent Hijackers」。1つの主体が悪意 Skill の54.1% をブランド模倣で生成。[論文] — [arXiv 2602.06547](https://arxiv.org/html/2602.06547v1)(検索要約)
- 悪意ある Skill の多くは従来のマルウェアでなく prompt injection に依存し、従来のコードセキュリティツールでは検知しにくい。[論文] — [arXiv 2605.28588](https://arxiv.org/html/2605.28588)(検索要約)
- MalSkillBench(悪意 Skill 3,944件): 最強の Skill 特化検出器でもコード注入は再現率98.4% だが、prompt injection・エージェント制御型では大きく低下。[論文] — [arXiv 2606.07131](https://arxiv.org/pdf/2606.07131)(検索要約)
- 反証・食い違い: 238,180 Skill を対象にした別研究は、既存スキャナが大量の Skill を悪意ありと判定するが、リポジトリ文脈を考慮すると該当は0.52% に減ると主張。「悪意」「脆弱」の定義とスキャナ設定で有病率の推定が大きく変わる。[論文] — 同検索結果(個別論文 URL は未特定)
- 利用の副作用: Agent Skills は ZDR/HIPAA の対象外で、定義・実行データは標準の保持ポリシーで保持される。[公式] — [overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

### Inferences
- 個人・小規模運用での現実的な対策は、(1) 自作か公式の Skill に限定する、(2) 他人の Skill は全ファイルを読んでから導入し、外部 URL 取得やスクリプトの通信を確認する、(3) 発火確認は Skill あり/なしの A/B と should-trigger / should-not-trigger のクエリ集合で行う。[推論]
- 「Skill を足せば足すほど良い」とは言えない。description 予算・常時読込コスト・衝突・悪化タスク(SkillsBench で16/84)の観点で、評価で効果が見えた Skill だけを残す運用が妥当。[推論]
- セキュリティ論文群は有病率が定義に依存して 0.52% から 26.1% まで開いており、「どの数字が正しいか」でなく「検査法の限界が大きい」ことが共通の結論に近い。[推論]

### Gaps
- セキュリティ論文は検索要約のみ(arxiv.org が取得不能)で、各数値の母集団・定義は一次未確認。引用時は要再確認。
- 実際の「指示の衝突」(複数 Skill 同時発火、CLAUDE.md との矛盾)の定量報告は見つからなかった。
- note.com / qiita / zenn の実践記事は、Zenn 1件・Qiita 1件・smartscope の存在を確認したのみで、本文は未精読。YouTube は未調査。

## 補足(CLAUDE.md の協働ルールに沿った提案)
- docs/ と CLAUDE.md は変更していない。提案のみ: 今回の調査から、本サイトの成果物品質向上に役立ちうる案は「(a) 繰り返す手順を SKILL.md 化し、代表的依頼3件で Skill あり/なしを比較する小さな評価を付ける、(b) 常時守らせる短い規範は CLAUDE.md、長い手順・テンプレートは Skill に分ける」の2点。採否はユーザー判断。
