# マルチエージェント構成は AI 成果物の質をいつ高め、いつ高めないか

調査日: 2026-12-07。証拠レベルのラベル: [公式]=Anthropic 公式ブログ/ドキュメント、[論文]=査読または arXiv 論文(本文を直接読んだ場合のみ)、[実践者]=企業・個人の実務者ブログ、[二次・要約]=検索結果要約や解説記事経由、[推論]=調査者の推論。

**取得上の制約(重要)**: この環境では arxiv.org / export.arxiv.org / cognition.ai / cognition.com / www.langchain.com の WebFetch が名前解決エラー(ネットワーク許可外)で失敗した。このため論文と Cognition の記事は本文を読めておらず、WebSearch が返した要約文(検索結果の要約)に依拠している。それらは [二次・要約] と明記し、数値は「要原典確認」とした。Anthropic の公式ブログ・code.claude.com のドキュメントは WebFetch で本文を直接読めた。

---

## Q1. Anthropic はマルチエージェントについて何を公表しているか(性能向上、トークンコスト倍率、向くタスク)

### Takeaway
Anthropic 自身のマルチエージェント研究システム(Opus 4 リード + Sonnet 4 サブエージェント)は、社内の研究評価で単一 Opus 4 を 90.2% 上回ったが、チャットの約 15 倍のトークンを使う。BrowseComp の分散の 80% はトークン使用量だけで説明され、向くのは「幅優先・並列化可能・単一コンテキストに収まらない高価値タスク」で、コーディングの大半は向かないと Anthropic 自身が明記している。

### Cited Findings
- 構成は orchestrator-worker。リードエージェント(Claude Opus 4)が計画し、サブエージェント(Claude Sonnet 4)が並列に検索する。この構成が単一エージェントの Claude Opus 4 を社内の研究評価で 90.2% 上回った。ただし評価は Anthropic 内部のもので、初期は約 20 クエリで始めた。[公式] — [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- トークン倍率: エージェントはチャットの約 4 倍、マルチエージェントはチャットの約 15 倍のトークンを使う。[公式] — 同上
- BrowseComp の性能分散の 95% は 3 要因で説明され、トークン使用量だけで 80%。残りはツール呼び出し回数とモデル選択。[公式] — 同上
- モデルと予算の比較: Sonnet 3.7 でトークン予算を倍にするより、Sonnet 4 へ更新した方が大きな向上が出た。[公式] — 同上
- 速度: 並列化により複雑なクエリで調査時間を最大 90% 短縮。[公式] — 同上
- 向くタスク: 独立した方向性を持つ幅優先クエリ、大量の並列化、1 つのコンテキストウィンドウを超える情報、多数の複雑なツール。[公式] — 同上
- 向かないタスク: 全エージェントが同じコンテキストを共有する必要がある領域、エージェント間の依存が多いタスク。「ほとんどのコーディングタスクは並列化できる部分が少ないので該当する」と明記。経済性として高価値タスクのみコストに見合う。[公式] — 同上
- 設計上の教訓: (1) 委任時に目的・出力形式・ツール/情報源の指針・境界を明記しないと作業が重複する。(2) 努力量のスケーリング規則を prompt に埋め込む(単純な事実確認は 1 エージェント 3-10 回のツール呼び出し、直接比較は 2-4 サブエージェント各 10-15 回、複雑な調査は 10 超)。初期版は単純なクエリに過剰なサブエージェントを生成した。(3) サブエージェントが成果物を外部ストレージに書き、軽量な参照だけをリードに返すと、リード経由の情報損失を避けられる。[公式] — 同上
- 評価方法: 1 回の LLM-as-judge 呼び出し(0.0-1.0 のスコアと合否、ルーブリックは事実正確性・引用正確性・網羅性・情報源品質・ツール効率)が最も一貫し人間の判断と整合。人間のテストでは、エージェントが SEO コンテンツファームを権威ある情報源より選ぶ偏りが見つかった。[公式] — 同上
- 限界(Anthropic 自身の記載): 同期実行でリードがサブエージェントを途中で誘導できない、小さな変更が創発的に挙動を変える、エラーが累積する、リアルタイムの調整と委任はまだ弱い、非決定性でデバッグが難しい。[公式] — 同上
- 「Building effective agents」の基本姿勢: 可能な限り単純な解から始め、評価で改善が示せる場合にのみ複雑さを足す。エージェントはレイテンシとコストを性能と交換し、誤りが累積するリスクがある。ワークフロー型の整理は prompt chaining / routing / parallelization(sectioning と voting)/ orchestrator-workers / evaluator-optimizer。voting は「複数 prompt でコードの脆弱性をレビューする」例で信頼度向上に使う。evaluator-optimizer は評価基準が明確で、フィードバックが測定可能に改善する場合に向く。[公式] — [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- Claude Code の公式コスト文書: エージェントチームは通常セッションに比べ、teammate が plan mode で動く場合に約 7 倍のトークンを使う。チームは小さく、teammate には Sonnet を使うことを推奨。[公式] — [Claude Code: Manage costs](https://code.claude.com/docs/en/costs)
- Anthropic の C コンパイラ事例(Nicholas Carlini、2026-02-05): 16 の並列 Claude インスタンスが共有コードベースで作業し、約 2,000 セッション・約 2 週間・API 費用約 2 万ドル未満で約 10 万行の Rust 製 C コンパイラを生成(モデルは多くの二次ソースで Opus 4.6 とされるが、1 つは Opus 4 としており不一致)。タスクのロック(git 上)で衝突を回避、テストの質が決定的、分解可能性がスループットを決める。コンパイラは実コンパイラの代替にはならず生成コードも非効率とされる。本文は未読で、検索結果の要約に依拠。[二次・要約](一次は [公式] ブログ) — [Anthropic Engineering: Building a C compiler](https://www.anthropic.com/engineering/building-c-compiler)、[The Register](https://www.theregister.com/2026/02/09/claude_opus_46_compiler/)

### Inferences
- [推論] 「トークン使用量が分散の 80% を説明」という Anthropic 自身のデータは、マルチエージェントの利得の相当部分が「より多くの計算を使うこと」に由来する可能性を示唆する。後述の等予算比較研究(Q2)と整合的で、並列性そのものの効果と計算量の効果は区別して評価する必要がある。ただし Anthropic のタスクは単一コンテキストに収まらない広範な Web 検索なので、等予算比較研究の前提(証拠が 1 コンテキストに収まる)とは条件が異なる。
- [推論] 90.2% という数字は社内評価で、独立再現も公開評価セットもなく、一般化には注意が必要。

### Gaps
- 90.2% の絶対スコア、評価セットの詳細、等トークン予算の単一エージェント比較は Anthropic の記事に見当たらなかった。
- 15 倍という倍率は研究システム固有で、Claude Code のサブエージェントの倍率は公式に数値化されていない(エージェントチームの約 7 倍は plan mode の場合のみの記載)。
- C コンパイラ記事の本文は未読。

---

## Q2. 研究は、マルチエージェント討論・アンサンブル・投票を、単一モデルの自己一貫性(self-consistency)や追加の思考と比べてどう評価しているか(批判的研究を含む)

### Takeaway
証拠は割れている。単純なサンプリング+多数決は一貫して効くが、「討論」は等計算量の self-consistency や CoT にしばしば勝てず、等しい推論トークン予算では単一エージェントが同等以上という報告が 2026 年にも出ている。一方、タスクが並列化可能な場合や、情報が破損・分断されている場合、異種モデルを混ぜる場合には利得の報告もある。多くの結果は [二次・要約] 経由であり、数値は原典確認が必要。

### Cited Findings
**肯定的/条件付きの証拠**
- "More Agents Is All You Need"(Li ら、Tencent、arXiv 2024-02、TMLR 2024-10): 同一モデルを複数回サンプリングして多数決する(sampling-and-voting)だけで、エージェント数に応じて性能が向上し、小さいモデルのアンサンブルが大きいモデルに並ぶか上回る場合がある。他手法との併用でさらに向上。モデルは本調査では未確認。[二次・要約] — [arXiv 2402.05120](https://arxiv.org/html/2402.05120v1)(検索要約経由)
- Mixture-of-Agents(Wang ら、ICLR 2025): 層状に複数 LLM の出力を後続層に渡す構成で、オープンソースモデルのみで AlpacaEval 2.0 の 65.1% を達成し、GPT-4 Omni の 57.5% を上回ると報告(v1 は 65.8%、不一致あり)。[論文](検索要約経由のため [二次・要約] 扱いが妥当) — [ICLR 2025 論文](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5434be94e82c54327bb9dcaf7fca52b6-Abstract-Conference.html)
- Google Research "Towards a Science of Scaling Agent Systems"(arXiv 2512.08296): 並列化可能なタスクでは調整により性能が向上し(金融分析で約 +81% という要約あり)、逐次推論タスクでは検証した全てのマルチエージェント変種で 39-70% 低下したとされる。独立エージェント(通信なし)は誤りを 17.2 倍に増幅、中央集権的調整は 4.4 倍に抑制。構成数は版により 180 または 260 と記述が揺れ、数値がどの版のものか未確認。OpenAI・Google・Anthropic の 3 モデルファミリーで検証。[二次・要約] — [Google Research ブログ](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)、[arXiv](https://arxiv.org/pdf/2512.08296)(検索要約経由)

**否定的/批判的な証拠**
- Huang ら "Large Language Models Cannot Self-Correct Reasoning Yet"(2023): 外部フィードバックなしの自己修正は性能を落とすことがあり、GSM8K でマルチエージェント討論は同数の応答の self-consistency(多数決)に有意に劣った。利得は自己修正ではなく応答間の一貫性に由来するとの主張。モデルは GPT-3.5/GPT-4 世代で古い。[二次・要約] — [arXiv 2310.01798](https://arxiv.org/pdf/2310.01798)
- Smit ら "Should we be going MAD?"(ICML 2024): マルチエージェント討論は self-consistency やアンサンブルなど他の prompting 手法を安定して上回らない。[二次・要約] — [arXiv 2311.17371](https://arxiv.org/html/2311.17371v3)
- Zhang ら "Stop Overvaluing Multi-Agent Debate"(arXiv 2502.08788、2025): 5 つの代表的 MAD 手法を 9 ベンチマーク・4 基盤モデルで評価し、MAD は多くの推論時計算を使うのに CoT や Self-Consistency といった単純な単一エージェント基線をしばしば上回れないと報告。既存研究は基線が弱く、設定が不統一と批判。モデルの異種混合(Heter-MAD)が MAD を改善するとして、討論形式よりモデル多様性が重要だと主張。具体的なモデル名とベンチマーク別数値は未確認。[二次・要約] — [arXiv 2502.08788](https://arxiv.org/html/2502.08788v3)
- Li ら "Rethinking Mixture-of-Agents"(Princeton、arXiv 2502.00674、2025): 異種モデルを混ぜる MoA より、最良の単一モデルの出力だけを集約する Self-MoA の方が AlpacaEval 2.0 で 6.6%、複数ベンチ(MMLU、CRUX、MATH)平均で 3.8% 上回ると報告。多様性より個々の出力の質が重要という主張。Zhang らの「異種モデルが重要」という主張とは結論が逆向きで、競合する。[二次・要約] — [arXiv 2502.00674](https://arxiv.org/html/2502.00674v1)
- Tran & Kiela(Stanford、arXiv 2604.02460、2026-04): 推論(思考)トークンを揃えると、マルチホップ推論で単一エージェントがマルチエージェントと同等以上。Qwen3、DeepSeek-R1-Distill-Llama、Gemini 2.5 を検証し、データ処理不等式に基づく情報理論的議論を付す。5 種のマルチエージェント変種(逐次・サブタスク並列・並列ロール・討論・アンサンブル)を比較。情報が破損している(マスク・置換)場合はマルチエージェントが競争力を持つ。思考トークンが極端に少ない(100)場合は両者とも出力が切れて比較不能。[二次・要約](VentureBeat 等の報道あり) — [arXiv 2604.02460](https://arxiv.org/abs/2604.02460)、[VentureBeat](https://venturebeat.com/orchestration/are-you-paying-an-ai-swarm-tax-why-single-agents-often-beat-complex-systems)
- PACE(arXiv 2611.17610): 「より多くのエージェントか、サンプルか、思考か」を切り分け、単一エージェントが大きな 1 回当たり予算を使えばマルチエージェント討論と同等以上になるとの要約。本文未確認。[二次・要約] — [arXiv 2611.17610](https://arxiv.org/pdf/2611.17610)(検索要約経由、ID は検索結果のまま記載。未検証)
- 多くの公表ベンチマークで、マルチエージェント側が単一エージェントの 2-4 倍の推論トークンを使っているという指摘がある。一次ソースではなくブログ。[実践者/二次] — [DEV Community](https://dev.to/greza_dev/why-single-agents-beat-multi-agent-systems-at-equal-token-budgets-445c)
- MAST(Cemri ら、UC Berkeley、arXiv 2503.13657、NeurIPS 2025 poster): 7 つの人気オープンソース MAS フレームワークの 200 トレース(アノテータ一致 κ=0.88)から 14 の失敗モードを 3 カテゴリ(仕様/設計問題、エージェント間の不整合、タスク検証)に分類。データセット MAST-Data は 1,642 トレース。失敗の多くは LLM の限界ではなくシステム設計に由来するとする。ChatDev の ProgramDev での正答率は 33.33%。モード別の割合は確認できず(段階別の割合 44.2%/32.3%/23.5% は v3 の図に記載との断片のみ。カテゴリ割合とは別物)。[二次・要約] — [NeurIPS 2025 poster](https://neurips.cc/virtual/2025/poster/121528)、[arXiv](https://arxiv.org/html/2503.13657v3)
- 自己修正のサーベイ(Kamoi ら、TACL 2024): 自己修正が機能するのは信頼できる外部フィードバックが使えるタスクで、コードは実行結果が外部フィードバックになるため代表的な例外。[二次・要約] — [TACL 論文](https://aclanthology.org/2024.tacl-1.78.pdf)

### Inferences
- [推論] 「討論」の効果の大部分は、複数サンプルの集約(self-consistency 的効果)で説明できる可能性が高い。公平な比較には、等トークン予算・強い単一エージェント基線(CoT、self-consistency、十分な思考予算)が必須。
- [推論] 古い研究(2023-2024、GPT-3.5/GPT-4 世代)の結論を、2026 年の推論モデル(長い思考を行うモデル)にそのまま当てはめるのは危険。2026 年の Tran & Kiela は推論モデル系を含み、より現在に近い。一方で、いずれも本文を直接読めておらず、確度は中程度。
- [推論] 異種混合の価値は研究間で結論が割れている(Zhang らは有利、Li らは Self-MoA で不利)。実務では「まず同一の強いモデルで複数サンプル」を基線にするのが安全。

### Gaps
- arxiv.org がブロックされており、上記論文の本文・表・具体数値は読めていない。数値(特に 39-70%、+81%、17.2x/4.4x、6.6%/3.8%)は引用前に原典確認が必要。
- 2026 年に Claude 系モデル(Opus 4.x/5.x、Sonnet 5.x)で討論や council を等予算比較した独立研究は見つからなかった。
- 「The Illusion of Multi-Agent Advantage」(arXiv 2606.13003)は検索結果に出たが、内容を確認できなかった。

---

## Q3. マルチエージェント設計に反対する実務者・業界の見解と、その代替案

### Takeaway
最も影響力のある反対論は Cognition の「Don't Build Multi-Agents」(2025-06)で、コンテキストの共有不足と並列書き込みによる暗黙の決定の衝突を問題視する。ただし同社自身が 2026-04 に「書き込みを単一スレッドに保ち、他のエージェントは知見の提供に徹する限定的な形は機能する」と修正した。LangChain は「読み取り中心は容易、書き込み中心は困難」と整理しており、Anthropic の見解とも矛盾しない。

### Cited Findings
- Cognition(Walden Yan)「Don't Build Multi-Agents」(2025-06-12): 原則 1「コンテキストを共有し、個々のメッセージだけでなく完全なエージェントトレースを共有する」、原則 2「アクションは暗黙の決定を運ぶ」。これらを破るエージェント設計はデフォルトで除外すべき、とする。サブエージェントに分けると決定が分散し、コンテキストが十分に共有されない。解決の専用の取り組みは見当たらないとの趣旨。本文は取得不能で、検索結果の引用に依拠。[実践者](要約経由) — [Cognition ブログ](https://cognition.ai/blog/dont-build-multi-agents)(WebFetch 不可)
- Cognition「Multi-Agents: What's Actually Working」(2026-04-22): 10 か月前に反対したが、今は限定的なクラスが機能する、すなわちエージェントが知能を提供し書き込みは単一スレッドに保つ形。コーダーの蓄積コンテキストを持たない「クリーンコンテキスト」のレビュアーの方が良い結果になる。Devin Review は PR あたり平均約 2 件のバグを検出し、うち約 58% が重大(同社内部データで、独立検証ではない)。並列ライターの群れ(swarm)は有意な普及を見ていないとの立場は維持。[実践者](要約経由、本文未読) — [Cognition ブログ](https://cognition.com/blog/multi-agents-working)(WebFetch 不可)、検索要約で確認
- LangChain(Harrison Chase)「How and when to build multi-agent systems」: Anthropic の研究システム記事と Cognition の記事は、題名が対立するが共通点が多く、コンテキストエンジニアリングが中心。読み取り中心のマルチエージェントは書き込み中心より容易。[実践者](要約経由) — [LangChain ブログ](https://blog.langchain.com/how-and-when-to-build-multi-agent-systems)(WebFetch 不可)
- 日本語圏の解説: Cognition の更新を「単一ライター原則」として整理する note 記事あり。内容未確認。[二次・要約] — [note.com](https://note.com/masa_wunder/n/n495e03a4cf7d)
- Simon Willison はサブエージェントを、新しいトークンコンテキストで別のエージェントループを送り、完了したら報告させるものと説明し、主な価値をコンテキスト制限の回避とみなす。品質向上の主張ではない。[実践者] — [Simon Willison: Subagents](https://simonwillison.net/guides/agentic-engineering-patterns/subagents/)(検索要約経由)
- 実務者の警告: サブエージェントの長い出力を返すと、コンテキスト隔離の利点が失われる。[実践者] — 検索結果で hackernoon / dev.to の記事が挙がったが本文未読のため参照のみ([DEV](https://dev.to/diggidydale/escaping-the-dumbzone-part-2-subagents-divide-and-conquer-1p29))
- 代替として推奨されるもの: 単一スレッドの線形エージェント(完全なトレースを共有)、長い履歴は圧縮(別の LLM で要約)、単純な構成から始めて評価で正当化できる場合のみ複雑化。[公式](Anthropic の "start simple")、[実践者](Cognition) — 上記各リンク

### Inferences
- [推論] 見かけ上の対立(Anthropic 賛成 vs. Cognition 反対)は、対象タスクの違いでほぼ説明できる。Anthropic は読み取り中心の調査(並列で独立)、Cognition は書き込み中心のコーディング(決定が相互依存)を前提にしており、Anthropic 自身も「ほとんどのコーディングは該当しない」と述べている。
- [推論] Cognition の 58%/2 件という数値は自社製品の内部データで、比較対象(コンテキストを引き継いだ同モデルの自己レビューなど)が示されていない可能性が高く、「新しいコンテキストが原因」の証明にはならない。

### Gaps
- Cognition と LangChain の原文を読めておらず、引用は検索要約の範囲。Yan の 2026-04 記事のモデル・実験条件は不明。
- Hamel Husain、zenn.dev、qiita.com の関連記事、YouTube 講演は今回調べていない(上限の都合)。

---

## Q4. 最も安定して品質を上げるパターン(独立レビュアー、役割特化、並列検索、検証エージェント)と、調整・コスト上の落とし穴

### Takeaway
証拠が相対的に強いのは (a) 広範囲検索の並列化(Anthropic)、(b) 実行結果・テストなど外部シグナルを伴う検証、(c) 生成側のコンテキストを持たないレビュアーによる 1 回のレビュー。逆に、外部シグナルのない反復的な批評・討論や、書き込みの並列化は、品質を上げる確実な証拠が薄いか、劣化の証拠がある。

### Cited Findings
**比較的支持される**
- 並列検索(breadth-first): Anthropic の研究システム。独立した方向を持つクエリで性能向上と時間短縮(上記 Q1)。[公式]
- 外部フィードバックを伴う修正: コードでは実行結果が外部フィードバックとなり、自己修正が機能する。[二次・要約] — [TACL 2024 サーベイ](https://aclanthology.org/2024.tacl-1.78.pdf)
- 並列化可能なタスクでの調整: Google の研究で並列化可能なタスクは向上、逐次タスクは大きく低下。調整(中央集権的な検証)により誤り増幅が 17.2 倍から 4.4 倍に抑制。[二次・要約] — [Google Research](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)
- クリーンコンテキストのレビュアー: Cognition の Devin Review(Q3)。[実践者]
- 生成と検証のセッション分離(Cross-Context Review、2026、単独著者、査読なし): 生成と検証を独立セッションに分けると検証が向上する。ただし複数ラウンドのレビューは F1 を有意に低下させ(-0.073)、最適なラウンド数は 1。言葉のやり取りだけでは外部フィードバックにならないとも主張。ベンチマークとモデルは未確認。[論文(プレプリント)・二次・要約] — [arXiv 2603.16244](https://arxiv.org/pdf/2603.16244.pdf)(検索要約経由、数値は要原典確認)
- Claude Code の公式な例: セキュリティ・性能・テストカバレッジなど異なる観点を別 teammate に割り当てる並列コードレビュー(単一レビュアーは 1 種類の問題に偏りがちとの説明)、競合仮説デバッグ(teammate が互いの仮説を反証し合い、逐次調査のアンカリングを避ける)。有効性を示す測定データは文書にない。[公式(設計意図のみ、効果の実測なし)] — [Claude Code: Agent teams](https://code.claude.com/docs/en/agent-teams)
- Anthropic のワークフロー整理: voting(同じタスクを複数回実行、脆弱性レビューなど)と sectioning(独立した部分タスクの並列)、evaluator-optimizer(基準が明確なとき)。[公式] — [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

**落とし穴**
- トークンコスト: 約 15 倍(Anthropic)、約 7 倍(Claude Code のエージェントチーム、plan mode 時)。[公式]
- 計算量の交絡: マルチエージェントの利得が追加計算によるものである可能性(Q2)。[論文・二次・要約]
- 委任の曖昧さ: 作業の重複、過剰なサブエージェント生成、努力量の誤判断(Anthropic)。[公式]
- 同一ファイル編集の衝突: チームは各 teammate に別ファイルを持たせる。[公式] — [Agent teams](https://code.claude.com/docs/en/agent-teams)
- 誤りの増幅: 独立エージェントで 17.2 倍(要原典確認)。[二次・要約]
- サブエージェントの出力が長いと主コンテキストを圧迫する(Claude Code ドキュメントも「詳細なレポートを返す多数のサブエージェントはメインコンテキストを埋めうる」と記載)。[公式] — [Subagents](https://code.claude.com/docs/en/sub-agents)
- 公式の失敗モード: チームの teammate が早期に停止する、リードが早期に完了と判断する、タスク状態が更新されず依存タスクがブロックされる。[公式] — [Agent teams](https://code.claude.com/docs/en/agent-teams)
- 評価の弱さ: Anthropic は最小 20 クエリでの評価と LLM-as-judge、人間評価を併用。討論研究の多くは基線が弱いと批判される。[公式][論文・二次・要約]

### Inferences
- [推論] 品質向上の機構として最も説得力があるのは、(1) コンテキスト汚染の回避(新しい目でレビュー)、(2) 外部検証シグナル(テスト、実行、ツール)、(3) 単一コンテキストに収まらない情報量の分担、の 3 つ。「複数の AI が議論するから賢くなる」という機構には、直接の支持が乏しい。
- [推論] レビュアーが偽陽性を出して作業が増えるコストは、公開研究でほとんど測られていない(Cross-Context Review の F1 低下が唯一の手がかり)。
- [推論] 「別の観点を持つ複数のレビュアーを並列に走らせ、リードが統合する」は Anthropic の公式例だが、複数の観点に分ける効果と、単に複数回レビューする効果(voting)は区別されていない。

### Gaps
- 独立レビュアー(新しいコンテキスト)を、同一セッション内の自己レビューと、同じ予算で統制比較した査読済み研究は見つからなかった。
- 役割特化(ペルソナ付与)単独の効果を等予算で測った研究は、今回の調査では確認できなかった。

---

## Q5. Claude Code のサブエージェント、エージェントチーム、並列セッションの設定方法と制限

### Takeaway
サブエージェントは Markdown+YAML frontmatter で定義し、独立コンテキストで動いて最終メッセージのみ親に返す。エージェントチームは実験的機能(既定オフ)で、独立した複数セッションがメッセージと共有タスクリストで調整する。並列の独立セッションは git worktree などで人間が運用する。

### Cited Findings
**サブエージェント(Claude Code)** — [公式] [Claude Code: Subagents](https://code.claude.com/docs/en/sub-agents)(取得は先頭 100,000 文字、末尾約 14,500 文字は未読)
- 定義: `.claude/agents/`(プロジェクト、コミット可)、`~/.claude/agents/`(ユーザー)、`--agents` CLI フラグ(JSON、セッション限定)、プラグイン、管理設定。優先順位は管理設定 > CLI フラグ > プロジェクト > ユーザー > プラグイン。必須は `name` と `description`、本文がシステムプロンプト。
- 主な frontmatter: `tools`(許可リスト)、`disallowedTools`、`model`(sonnet/opus/haiku/fable/フルID/inherit)、`permissionMode`、`maxTurns`、`skills`、`mcpServers`、`hooks`、`memory`(user/project/local)、`effort`、`isolation: worktree`、`background`、`omitClaudeMd` など。タイプミスしたフィールドは黙って無視される。
- 組み込み: Explore(読み取り専用の高速探索)、Plan(読み取り専用の調査)、general-purpose、web-fetch(Haiku)ほか。Explore と Plan は CLAUDE.md と git status を読み込まない。
- コンテキスト: サブエージェントは新しいコンテキストで開始し、受け取るのは自身のシステムプロンプト、委任メッセージ、CLAUDE.md(Explore/Plan 等を除く)、git status、事前読み込みスキル。親の会話履歴は受け取らない(従って必要な規則は委任 prompt に書く)。親が受け取るのは最終メッセージのみ。
- 制限: ネストは既定で最大 3 層(`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`、1 で無効)。同時実行は既定 20(`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`)で、セッション全体の生成総数に上限なし。バックグラウンドは小さい組み込みツールセットになる。サブエージェントの説明の合計が 15,000 トークンを超えると警告。
- 呼び出し: 自動委任(description に基づく。「use proactively」で促進)、自然言語、@メンション、`claude --agent <name>` でセッション全体をサブエージェント化。再開は SendMessage。トランスクリプトは 30 日(`cleanupPeriodDays`)で削除。
- モデル選択の優先順位: 呼び出し時の model パラメータ > 定義の model > `CLAUDE_CODE_SUBAGENT_MODEL` > 親のモデル。拡張思考は親から継承(サブエージェント単位の設定なし)。
- 推奨: 冗長な出力の隔離、自己完結した作業、ツール制限、安いモデルへの振り分けに使う。反復的な往復、フェーズ間でコンテキストを共有する作業、小さな修正、レイテンシ重視は主会話で行う。サブエージェントのトークンも同じ利用上限に計上される。

**Agent SDK** — [公式] [Agent SDK: Subagents](https://code.claude.com/docs/en/agent-sdk/subagents)
- `query()` の `agents` パラメータで `AgentDefinition` を渡す(description、prompt が必須。tools、disallowedTools、model、skills、memory、mcpServers、maxTurns、background、effort、permissionMode など)。Agent ツール(旧称 Task)経由で呼び出し、`allowedTools` に `Agent` を含める必要がある。プログラム定義はファイルベース定義より優先される。
- サブエージェントが受け取るのは Agent ツールの prompt 文字列のみ(親の履歴は継承しない。fork は例外)。ファイルパス、エラーメッセージ、決定事項を prompt に含める。
- 制限: 深さ(既定 3)、同時実行(既定 20 以上)、支出(`maxBudgetUsd`/`max_budget_usd`)。支出上限に達すると「Budget limit reached」でサブエージェントの新規生成を拒否し、実行中のバックグラウンドを停止する。TypeScript SDK の `env` はサブプロセス環境を置き換える(`process.env` を展開する必要)。Python は併合。
- Opus 5 はサブエージェントへの委任を積極的に行うため、上限の設定が重要。`claude_code` プリセットではシステムプロンプトに「依頼されない限り Agent ツールを呼ばない」旨が追加される。カスタムプロンプトでは自分で書く。
- 数十から数百のエージェントを調整する用途には `Workflow` ツール(TypeScript SDK v0.3.149 以降)がある。

**エージェントチーム** — [公式] [Claude Code: Agent teams](https://code.claude.com/docs/en/agent-teams)
- 実験的機能で既定オフ。`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`(settings.json の `env` または環境変数)で有効化。非対話モード(`-p`)や Agent SDK セッションでは teammate は生成されない。
- 構成: リード、teammate(各自が独立した Claude Code セッションで独立コンテキスト)、共有タスクリスト(pending/in progress/completed、依存関係、ファイルロックで取り合いを防止)、メールボックス。teammate 同士が直接メッセージできる点がサブエージェントとの違い。
- 表示モード: in-process(既定)または tmux/iTerm2 の分割ペイン(`teammateMode`、`--teammate-mode`)。
- 推奨規模: 3-5 teammate から始める。teammate 当たり 5-6 タスクが目安。トークンは teammate 数に概ね比例。teammate への spawn prompt に作業固有の文脈を書く(リードの会話履歴は引き継がれない)。
- 向く用途: 調査・レビュー、独立した新モジュール、競合仮説デバッグ、層をまたぐ調整。向かない用途: 逐次タスク、同一ファイル編集、依存の多い作業。
- 品質ゲート: hooks の `TeammateIdle`、`TaskCreated`、`TaskCompleted`(終了コード 2 でフィードバックして継続/阻止)。
- 制限: `/resume` と `/rewind` で in-process teammate は復元されない、タスク状態の遅延、シャットダウンが遅い、1 セッション 1 チーム、チームの入れ子不可、リードの固定、teammate ごとの権限モードを spawn 時に指定できない(リードのモードを継承。`bypassPermissions` も継承)。有効化中は Claude が名前付きで起動するサブエージェントが teammate として起動し、意図せずチームが形成されうる(`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=0` で戻せる)。
- teammate のモデル: spawn prompt の指定 > サブエージェント定義の model > `CLAUDE_CODE_SUBAGENT_MODEL` > リードのモデル。コスト文書は teammate に Sonnet を推奨。

**並列セッション** — [公式]
- Git worktree により、チーム調整なしで複数の Claude Code セッションを人間が運用できる。セッション間のメッセージング(cross-session messaging)で知見を渡せる。サブエージェント定義の `isolation: worktree` は一時的な worktree で実行する。[Agent teams: Next steps](https://code.claude.com/docs/en/agent-teams)、[Subagents](https://code.claude.com/docs/en/sub-agents)

### Inferences
- [推論] 公式文書の設計意図(サブエージェント=結果だけが重要な焦点の絞られた作業、チーム=議論・相互批判が必要な作業)は、Q2 の「討論の効果は不確か」という証拠より強い主張を暗に含む。公式文書は並列レビューや反証型デバッグの有効性を測定データで裏付けていないため、導入時は自分のタスクで効果を測るべき。
- [推論] 既定の 3 層ネスト・20 並列・無制限の総数は、Opus 5 のように委任に積極的なモデルでコストが予期せず増えうる設計で、`maxBudgetUsd` と並列数の上限設定は実質的に必須。

### Gaps
- sub-agents ドキュメントの末尾約 14,500 文字(auto-compact の節以降)は未読。
- 「Dynamic workflows」ページ(`/docs/en/workflows`)と cross-session messaging ページは未取得。
- Claude Code 機能のバージョン番号は取得時点(2026-12)のドキュメント記載であり、今後変わりうる。

---

### 横断的な実務ルール案(Q1-Q5 を統合した調査者の提案。証拠レベル: [推論])

1. 基線を先に作る: 単一エージェント+十分な思考(effort)+必要なら self-consistency(同一モデルの複数サンプル+多数決)。マルチエージェントは、これに対して改善を測定できたときだけ採用する(Anthropic の "start simple"、Q2 の等予算批判と整合)。
2. 使う価値が高い場面: (a) 独立した方向への広範囲検索・調査、(b) 1 コンテキストに収まらない情報量、(c) 生成側の文脈を持たない 1 回の独立レビュー、(d) テスト・実行など外部検証シグナルがある検証。
3. 避ける場面: 逐次的で依存が強い作業、同一ファイルの並列編集、コンテキスト共有が本質のコーディング、外部シグナルのない反復的な「討論」、安価な単純タスク。
4. 書き込みは単一スレッドに保ち、他のエージェントは読み取り・分析・レビューに限定する(Cognition 2026-04、LangChain、Anthropic が一致)。
5. 委任 prompt には目的・出力形式・境界・努力量を明記し、サブエージェントの出力は短い要約か外部ファイルへの参照にする。
6. 上限(並列数、深さ、予算)を必ず設定し、レビューは 1 ラウンドから試す。
7. 公式データの限界に注意: Anthropic の 90.2% は社内評価、Devin Review の数値は自社データ、いずれも独立再現なし。
