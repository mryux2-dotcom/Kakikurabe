# AI ワークフロー変更の効果を個人が測る評価方法（成功基準・小規模テストセット・ルーブリック・A/B・LLM-as-judge・多様性・統計）

調査日: 2026-12-07。

取得状況の注記（レポート作成者向け）:
- fetch できなかったホスト: platform.openai.com / cookbook.openai.com / developers.openai.com / hamel.dev / eugeneyan.com / ai.google.dev / arxiv.org（いずれも名前解決エラー。この環境のネットワーク許可外）。
- 直接読めた一次ソース: Anthropic の platform.claude.com ドキュメント2ページ、anthropic.com の engineering 記事2本。
- それ以外（OpenAI、Google、Hamel Husain、Eugene Yan、arXiv 論文）は WebSearch の要約文面のみに基づく。論文の数値は検索結果が示したものだけを載せ、確認できない数値は書いていない。そのため [論文] の項目でも、原文照合は未了のものがある（各項目に「検索要約経由」と明記）。
- 証拠レベル表記: [公式] 公式ドキュメント・公式ブログ / [論文] 査読または arXiv 論文 / [実践者] 実務者の記事・講演 / [二次・要約] 第三者による要約や検索要約 / [推論] 私の推論（根拠となる上記の事実に基づく）。
- 一部 arXiv ID（例: 2609.xxxxx, 2607.xxxxx）は検索結果に出たものをそのまま転記しており、原文を開いて確認していない。

---

## 1. 公式ソース（Anthropic / OpenAI / Google）は成功基準の定義と eval 構築をどう勧めているか

### Takeaway
Anthropic は「具体的・測定可能・達成可能・関連性のある」基準を先に決め、実際のタスク分布に沿った多数の自動採点可能なテストを作ることを勧める。2026年1月の記事では「実際の失敗から取った20〜50件の単純なタスク」から始めればよいとされ、個人でも着手できる規模が公式に示されている。OpenAI は「生成より比較・分類・基準別採点のほうが LLM は得意」と述べ、変更のたびに eval を回す継続評価を勧める（OpenAI は検索要約経由のみ）。Google Cloud は rubric を pass/fail のテストの集合として扱う方式（adaptive rubrics）を提供している。

### Cited Findings
- 良い成功基準の4条件は Specific / Measurable / Achievable / Relevant。「"good performance" ではなく "accurate sentiment classification" と書く」、測定は「定量指標、または一貫して適用される明確な定性尺度」で、定性評価も定量と併用すれば有用、とされる。 [公式] — [Anthropic: Define success criteria](https://platform.claude.com/docs/en/test-and-evaluate/define-success)
- 悪い例「感情分類がうまくできること」に対し、良い例は「多様な Twitter 投稿1万件の held-out セットで F1 0.85 以上、現行ベースラインより5%改善」。 [公式] — [同上](https://platform.claude.com/docs/en/test-and-evaluate/define-success)
- 代表的な基準の次元（網羅ではない）: task fidelity、consistency、relevance and coherence、tone and style、privacy preservation、context utilization、latency、price。「多くのユースケースは複数の基準にわたる多面的評価が必要」。 [公式] — [同上](https://platform.claude.com/docs/en/test-and-evaluate/define-success)
- eval 設計原則は (1) task-specific（実タスクの分布に合わせ、無関係入力・長すぎる入力・曖昧で人間でも意見が割れるケースなどのエッジケースも入れる）、(2) 自動採点できる形にする（選択式、文字列一致、コード採点、LLM 採点）、(3) 「質が少し低い自動採点の多数の問題は、高品質な人手採点の少数の問題より良い」（volume over quality）。 [公式] — [Anthropic: Create strong empirical evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- 基準と手法の対応例: 一貫性は「言い換え質問50グループの SBERT 埋め込みの平均ペアワイズ cosine 類似度」、トーンは「顧客問い合わせ100件に LLM 採点の1〜5 Likert」、プライバシーは「500件の模擬クエリに LLM 採点の二値 yes/no」。LLM 採点は「生成に使ったのとは別のモデルで評価するのが一般にベストプラクティス」。 [公式] — [同上](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)（ページ後半の grading methods / LLM 採点のコツの節は、取得が途中で切れたため未確認）
- 「20〜50件の、実際の失敗から取った単純なタスクは良い出発点」。リリース前に手でやっている確認をそのままタスク化する。本番運用があるなら、バグトラッカーやサポートに来た失敗報告をタスクにする。 [公式] — [Anthropic Engineering: Demystifying evals for AI agents（2026-01-09）](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- 採点は「決定的な採点器（コード）を優先、必要なところに LLM 採点、人間は検証用に控えめに」。「エージェントがたどった経路ではなく、生み出した成果物を採点する」ほうが、手順の厳格チェックより壊れにくい。複数パートのタスクには部分点を与える。 [公式] — [同上](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- 「多数の試行のトランスクリプトと採点結果を読まなければ、採点器が機能しているかは分からない」。読むことで、本当の失敗か、有効な解答を採点器が落としたのかが分かる。 [公式] — [同上](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- 「やるべきケース」と「やるべきでないケース」の両方をテストする（片側だけの eval は片側だけの最適化を生む。例: 何でも検索するエージェント）。多数試行で合格率0%なら、能力不足ではなくタスクか採点器の不備を疑う。 [公式] — [同上](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- OpenAI のガイド（Evaluation best practices）は、LLM は開放的な生成よりも識別が得意なので、eval は pairwise 比較・分類・特定基準での採点を中心にせよ、と述べる。また変更のたびに回す継続評価（CE）、本番での新しい失敗パターンの監視、eval セットの継続的な拡充を勧める。 [二次・要約]（検索要約経由、原文は fetch 不可） — [OpenAI: Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- 同要約によれば、OpenAI Evals プラットフォームは既存ユーザーに対し2026-10-31に読み取り専用、2026-11-30に終了予定。 [二次・要約]（検索要約経由、未検証） — [同上](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- Google Cloud の Gen AI evaluation service は、プロンプトごとに合否テスト（rubric）を生成する adaptive rubrics と、全プロンプト共通の static rubrics（1〜5 の数値スコア）を区別する。rubric 検証は各応答に Pass/Fail と理由を返し、スコアは rubric 合格率。PointwiseMetric / PairwiseMetric を自分の基準でカスタムできる。判定モデルの既定は gemini-2.5-flash。 [二次・要約]（検索要約経由、プレビュー表記の版が混在） — [Google Cloud: Gen AI evaluation service overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/evaluation-overview), [rubric-based metrics 詳細](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/rubric-metric-details)
- ai.google.dev（Gemini API のプロンプト戦略ページ）は fetch 不可で、成功基準・eval に関する Google の記述は確認できなかった。

### Inferences
- [推論] Anthropic の "volume over quality" は2023〜24年頃の考え方で、2026年の記事は「20〜50件から始め、トランスクリプトを読んで採点器を検証せよ」と小規模・高精査寄りに見える。両者は矛盾というより段階の違い（個人の最初の eval は少数＋精読、その後に自動化・拡大）と読める。ただし公式が明示的に統合しているわけではない。
- [推論] 個人利用では「成功基準」を、自分の成果物ごとの合否チェック項目（二値）と、少数の主観的次元（例: 読みやすさ）に分けると、Anthropic の multidimensional 評価と OpenAI の「基準別採点」の両方に沿う。

### Gaps
- OpenAI（platform.openai.com / cookbook）、Google（ai.google.dev）の一次ページを直接読めていない。特に OpenAI の「データセットのおよその件数」の推奨は確認できなかった。
- Anthropic develop-tests ページ後半（grading methods、LLM 採点のコツ）は取得が途中で切れ、未読。

---

## 2. ルーブリックの書き方、絶対評価と pairwise の使い分け

### Takeaway
一貫性のあるスコアには、基準を細かい二値チェックに分解し、観点ごとに独立して採点し、「判断不能」の逃げ道を与え、人間の判断に照合するのが公式・実践者の共通線。pairwise は「どちらが良いか」を相対的に決めやすく OpenAI も勧めるが、位置バイアスや「注意をそらす特徴」に弱いという反証があり、絶対評価（pointwise）との併用が安全。

### Cited Findings
- 構造化されたルーブリックを使い、観点（dimension）ごとに別々の独立した LLM 判定にする。判定には「情報不足なら Unknown を返してよい」という逃げ道を与えて、幻覚的な採点を避ける。LLM 判定は人間専門家と照合して較正する。 [公式] — [Anthropic Engineering: Demystifying evals（2026-01-09）](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Anthropic のドキュメントの例では LLM 採点の Likert は「Output only the number」と指示し、プライバシー検査は二値 yes/no。 [公式] — [Anthropic: Create strong empirical evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- Google の adaptive rubrics は、プロンプトごとの合否テストの集合として応答を採点し、合格率を出す（文章品質・安全・指示遵守向け）。 [二次・要約] — [Google Cloud: rubric-based metrics](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/rubric-metric-details)
- Eugene Yan は、可能なら二値出力にするほうが、モデル性能が上がり分類指標も使いやすいという立場。Cohen's kappa は二値・カテゴリ向きで、順序データ（Likert）では過度に罰する可能性がある、とも述べる。 [二次・要約]（検索要約経由、原文は fetch 不可） — [Eugene Yan: Evaluating LLM-Evaluators](https://eugeneyan.com/writing/llm-evaluators/)
- 二値ラベルは、クリーンな文章と破損した文章を run 間の分散が小さく一貫して分け、プロンプトやモデルをまたいで再現した。A〜E の文字評価は分散が狭まるが分解能が落ちた。 [実践者]（Arize のブログ。Eugene Yan がレビューしたが著者ではない。検索要約経由） — [Arize: Testing Binary vs Score Evals](https://arize.com/blog/testing-binary-vs-score-llm-evals-on-the-latest-models/)
- 反証: 2026年の研究で、0〜5 が人間と LLM の絶対評価一致を最大化し、0〜10 が一貫して最悪だった。また NeurIPS 2026 の "Ask, Then Grade" は、二値分解は原子的な検証や設問単位の診断には有用だが、総合的な構成概念の人間評価との一致では一般に優れた既定とは言えないと報告。 [論文]（検索要約経由） — [Ask, Then Grade (NeurIPS 2026)](https://neurips.cc/virtual/2026/161241), [arXiv 2601.03444](https://arxiv.org/pdf/2601.03444)
- rubric 方式の LLM 判定でも、選択肢のスコアがリスト内の特定位置にあると選ばれやすい位置バイアスがあり、スコア選択肢の並びをバランスよく入れ替えて集約すると人間との相関が改善、少数のランダム順列でも誤差が減る。 [論文]（EMNLP 2026 Findings, 検索要約経由） — [Am I More Pointwise or Pairwise?](https://arxiv.org/abs/2602.02219)
- OpenAI は pairwise・分類・基準別採点を勧める（LLM は比較が得意）。 [二次・要約] — [OpenAI: Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- 反証: pairwise は「注意をそらす特徴（distractor）」を埋め込むと生成側が選好を反転させられ、絶対スコアのほうが頑健だったとする論文（Tripathi ら）。pairwise は評価者のバイアスを増幅し、敵対的な例では pointwise より大幅に悪いとする論文（The Comparative Trap）。同論文は両者を組み合わせた PRePair を提案し、LLMBar で改善、MT-Bench で pointwise を上回ったと報告。 [論文]（検索要約経由） — [arXiv 2504.14716](https://arxiv.org/abs/2504.14716), [arXiv 2406.12319](https://arxiv.org/html/2406.12319v4)
- pairwise の運用ヒント（実装ガイド）: 各候補の位置を記録する、実質同等なら引き分け（tie）を許可して判定者に勝者を捏造させない、リリース判断では pointwise で致命的失敗を検出し、現行版との pairwise で改善を確認する。LLM 判定は推移性を満たさないことがある。候補が増えると組合せが二乗で増える。 [二次・要約] — [MLflow: Pairwise LLM Evaluation](https://mlflow.org/articles/tags/compare-llm-outputs/)、[MT-Bench 論文](https://arxiv.org/pdf/2306.05685)

### Inferences
- [推論] 「新旧2条件の比較」という個人の主ユースケースでは、同じ入力に対する2出力を並べる pairwise（順序を入れ替えて2回）が、少ない件数で差を拾えそう。理由は、タスク難度のばらつきが対比で相殺されることと、人間（自分）にとっても絶対点より優劣判断のほうが容易なこと。ただし、ここを直接検証した個人規模の研究は見つけられていない。
- [推論] 絶対評価は「必須条件が満たされたか」（事実誤り、要件漏れ、形式違反）の二値チェックに使い、pairwise は「どちらがより良い提案か」のような総合的・主観的な質に使う、という役割分担が上記の証拠と整合する。
- [推論] ルーブリックの各項目は「第三者が同じ出力を見て同じ判定をできるか」で書き直す。曖昧な項目は、人間2回（日を置いて）の自己一致率で点検できる。

### Gaps
- 「個人が少数サンプルで二値と Likert のどちらが一貫するか」を直接比較した証拠は見つからなかった。Hamel Husain の二値推奨（pass/fail を推す立場）は、hamel.dev が fetch 不可で、検索要約でも「二値」の明確な記述は確認できなかったので記載していない。

---

## 3. LLM 判定者のバイアス（位置・冗長性・自己選好ほか）と緩和策

### Takeaway
LLM 判定者は位置、長さ（冗長性）、自己選好などのバイアスを持つことが複数の論文で示されている。強い判定者は人間と80%超一致する（人間同士の一致と同水準）が、バイアスはタスクと判定者で大きく異なる。緩和の基本は、順序入れ替え、長さの統制、判定者と生成者を別モデルにすること、理由を先に書かせること、人間ラベルとの一致度確認。

### Cited Findings
- MT-Bench / Chatbot Arena 論文（Zheng ら、NeurIPS 2023 Datasets and Benchmarks）: GPT-4 級の判定者は、統制された人間の選好とクラウドソースの選好の両方と80%超一致し、これは人間同士の一致と同水準。位置バイアス、冗長性バイアス、自己強化（self-enhancement）バイアス、限定的な推論能力を扱い、一部は軽微または緩和可能と述べる。MT-Bench は80問のマルチターン問題、約3Kの専門家票と30Kの会話を公開。 [論文]（検索要約経由） — [Judging LLM-as-a-Judge (arXiv 2306.05685)](https://arxiv.org/abs/2306.05685), [NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract.html)
- 位置バイアス: 2つの応答を入れ替えて2回問い合わせると、矛盾した結果になりやすく、モデルが特定位置を好む（"conflict rate" で測定）。Vicuna ベンチマークで GPT-4 / ChatGPT を判定者に使った。緩和策は Multiple Evidence Calibration（採点前に根拠を生成させる）、位置のバランス調整、人手を一部介在させる方法の3つ。人手の win/tie/lose ラベルと FairEval ツールキットを公開。 [論文]（ACL 2024、検索要約経由。具体的な改善率は未確認） — [Large Language Models are not Fair Evaluators](https://aclanthology.org/2024.acl-long.511)
- 位置バイアスの体系研究（Judging the Judges）: 位置バイアスは偶然ではなく、判定者モデルとタスクで強さが大きく異なる。プロンプト長の影響は弱く、解答間の品質差の影響が強い（品質差が大きいと影響しにくい）。gpt-4-0613 は一貫性が高い反面、位置への選好は他より強く、GPT-3.5 系は公平だが一貫性が低い。 [論文]（検索要約経由） — [arXiv 2406.07791](https://arxiv.org/html/2406.07791v9)
- 自己選好: 判定者は自分の出力を、人間が同等と評価する他者の出力より高く採点する。素のままでも自己認識（自分の出力を見分ける）は偶然水準を超え、500例のファインチューニングで GPT-3.5 と Llama 2 は90%超になる。自己認識の強さと自己選好の強さには線形の関係があり、因果的と主張される。 [論文]（NeurIPS 2024、検索要約経由） — [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076)
- 冗長性・その他: CALM は12種のバイアスを扱う枠組みで、冗長性（長い応答を好む）、論理誤りの見逃し、感情（sentiment）などを評価した。先進モデルは概ね良好だが、特定タスクでは有意なバイアスが残る、と結論。 [論文]（ICLR 2025、検索要約経由、個別の数値は未確認） — [Justice or Prejudice?](https://arxiv.org/abs/2410.02736)
- 長さ統制: Length-Controlled AlpacaEval は、判定の選好を長さの差などで回帰し、長さの差を0にした反事実の選好を推定する。AlpacaEval と Chatbot Arena の Spearman 相関が0.94から0.98に上がる。ただし比較は38モデル、bootstrap の p 値0.07で、改善は示唆的（有意とまでは言えない）。Chatbot Arena 自体が表面的特徴を好む可能性があり、真値ではなく silver standard。 [論文]（COLM 2024、検索要約経由） — [Length-Controlled AlpacaEval](https://arxiv.org/abs/2404.04475)
- 判定の再現性: LLM 判定者は同じプロンプト・設定で run 間の評価者内信頼性が低い。温度0でもインフラ起因の非決定性で結果が最大9ポイント動いた研究がある。 [論文]（検索要約経由） — [Rating Roulette](https://arxiv.org/html/2510.27106)、[Bias and Uncertainty in LLM-as-a-Judge Estimation](https://arxiv.org/pdf/2605.06939)
- 実務ルール: 「生成に使ったのとは別のモデルで評価するのが一般的なベストプラクティス」。 [公式] — [Anthropic](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- 実務ルール: 判定者を人間専門家と照合して較正し、トランスクリプトを読み、判定に「Unknown」の逃げ道を与え、観点ごとに別の判定者を使う。 [公式] — [Anthropic Engineering](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

### Inferences
- [推論] 個人の比較実験では「同じ出力に対し AB を入れ替えて2回判定し、2回で一致した場合のみ勝敗に数える（不一致は引き分け）」が最小コストの位置バイアス対策になる。上記 Wang ら・Zheng らの知見と整合するが、この具体手順そのものを検証した個人規模の研究は未確認。
- [推論] 比較する2条件の出力長が違う場合（例: マルチエージェント版のほうが長い）、冗長性バイアスが「改善」を偽装しうる。長さを測って併記し、「長さを揃えるよう指示」や「長さが近いペアだけで再集計」で感度を確認する。
- [推論] 判定者が生成に使ったモデルと同系統だと自己選好が入る。「別モデルを足す」条件を評価するとき、足したモデルを判定者にしない、または判定者を第三のモデルにする。最終的な較正基準は自分の人間判定。
- [推論] 判定者のスコアが人間と合っているかは、少数（20〜30件）の人間ラベルとの一致率で確認できる。ただし必要件数の根拠となる一次ソースは未取得。

### Gaps
- 冗長性バイアス・自己選好の具体的な効果量（例: 長い応答の勝率上昇幅）は、検索要約に数値がなく未取得。
- Claude 系・最新モデル（2026年）を判定者にしたときのバイアス強度は、取得できた資料では確認できなかった。上記論文の多くは2023〜24年の判定者を対象にしており、現行モデルでは弱まっている可能性がある。

---

## 4. 小規模 eval の実践者の推奨（実トレースのエラー分析、少数例から開始、二値 pass/fail）

### Takeaway
実践者側の中心的主張は「汎用指標（hallucination、toxicity など）から始めず、実際のトレースを読んで失敗モードを洗い出し（error analysis）、その頻度で優先順位をつけ、決定的に検査できるものはコード、主観的なものだけ LLM 判定にする」。Anthropic の「20〜50件の実失敗から始める」と整合する。

### Cited Findings
- Hamel Husain の2024年3月の記事 "Your AI Product Needs Evals" は、Rechat の AI アシスタント Lucy の事例で、assertion を速く安く走らせ、コード変更のたびに回すことを述べる。例: 応答に UUID が含まれないことを正規表現でアサート。 [実践者]（検索要約経由、原文 fetch 不可） — [Hamel: Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)
- Husain と Shreya Shankar のコースでは、error analysis は「どこに注力すべきかを教え、製品で最も多い失敗モードの整理された優先リストになる」プロセス。最もよくある間違いは、既製の流行指標から測り始めること。代わりに open coding でトレースにメモをつけ、カテゴリを数える。決定的な失敗にはコード評価、主観的な場合に LLM-as-judge。 [実践者]（検索要約経由） — [Lenny's Newsletter](https://www.lennysnewsletter.com/p/building-eval-systems-that-improve), [Pragmatic Engineer: evals](https://newsletter.pragmaticengineer.com/p/evals)
- NurtureBoss は会話トレースの体系的なレビューから新しいワークフローを始めた。 [実践者]（検索要約経由） — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/evals)
- 後続の Lenny's Newsletter の記事は error analysis を "error discovery" と呼び替えつつあり、エージェントにトレースの束を渡して問題を探させるのは魅力的だが、本物の失敗を見逃しうると警告する。 [実践者]（検索要約経由。日付が不整合に見えるページがあり、日付は未検証） — [Lenny's Newsletter](https://www.lennysnewsletter.com/p/building-eval-systems-that-improve)
- 二値出力の優先は Eugene Yan の立場（検索要約）。Arize の検証でも二値が run 間で安定。 [二次・要約] — 第2節参照。
- Anthropic: 「手動テスト、ドッグフーディング、直感だけでも、エージェント開発の初期はかなり進められる」が、eval が事後対応のループを避けるのを助ける。能力評価（capability eval）は、エージェントが向上すると回帰評価（regression eval）に「卒業」する。 [公式]／[二次・要約]（要約経由） — [Anthropic Engineering](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

### Inferences
- [推論] 個人の作業では「本番トレース」の代わりに、過去の自分の成果物（AI が出して自分が手直しした箇所）が失敗の記録になる。手直しした箇所を分類するのが、個人版の error analysis として最も安価。
- [推論] 日本語圏の実践記事（zenn / qiita）は、今回の検索では該当する内容を確認できなかった。

### Gaps
- Hamel Husain / Eugene Yan の原文を読めておらず、「何件のトレースを読めば飽和するか」など具体的な件数の推奨は未確認。
- Simon Willison、YouTube 講演は未調査（ツール呼び出し数の上限と、ホスト制限のため）。
- Zenn・Qiita の日本語実践記事は検索で見つからなかった。

---

## 5. アイデアの多様性・新規性の測り方

### Takeaway
最も一般的なのは、生成されたアイデア群の埋め込みの平均ペアワイズ cosine 距離（1 − 類似度）だが、クラスタ構造を見逃す。クラスタ認識型の指標（Vendi Score、UMAP のセル占有数）と、人間による分類・評価で補うのがよい。また「AI を足すと多様性が下がる」という証拠が複数あり、マルチエージェントや別モデル追加の評価では多様性を必ず測るべき。ただし多様性崩壊の主張には反論もある。

### Cited Findings
- 標準指標: 生成応答の埋め込み空間での Average Pairwise Dissimilarity（1 − cosine 類似度を全ペアで平均）。同一テキストは0、直交は1。 [論文]（検索要約経由） — [AI and Its Impact on Creativity and Diversity](https://arxiv.org/pdf/2607.27553)
- 盲点: 物理1件、計算生物1件、NLP の近重複3件のような集合は、NLP クラスタが平均類似度を押し上げるため、見かけの多様性が低く出る。代替として、UMAP 射影の2次元セルのうち少なくとも1アイデアを含むセルの数、Vendi Score（類似度カーネルに基づく「実効的な異なるアイテム数」）、最近傍距離などが併用されている。 [論文]（サーベイ、検索要約経由） — [LLMs for Scientific Idea Generation: Creativity-Centered Survey](https://arxiv.org/pdf/2511.07448)
- Vendi Score は類似度カーネルのスペクトルエントロピーから計算する、実効的な異なるサンプル数。マルチエージェントの発想研究（ACL 2026 Findings）で主要指標に使われ、人間評価との一致は87%（試した自動指標の中で最高）。マルチエージェント討論（debate）に関する別研究では、Vendi Score の順位付けが5つの埋め込みモデルで頑健だった。 [論文]（検索要約経由） — [Diversity Collapse in Multi-Agent LLM Systems](https://arxiv.org/abs/2604.18005), [Creative Generation via Multi-Agent Debate](https://arxiv.org/pdf/2609.00683)
- 埋め込み cosine は粗い信号で、意味的に同等の主張を見逃しうる。埋め込みモデルの選択に結果が依存する。主張単位または人間判定の指標で照合すべき。 [論文]（検索要約経由） — [What and Whose Knowledge? Measuring Epistemic Diversity in LLMs](https://arxiv.org/pdf/2510.04226)
- Anthropic のドキュメントも、一貫性の測定例として「SBERT 埋め込みの平均ペアワイズ cosine 類似度」を挙げる（用途は一貫性だが、同じ道具で多様性も測れる）。 [公式] — [Anthropic](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- ホモジナイゼーション: InstructGPT と共同執筆したエッセイは、単独執筆や素の GPT-3 との共同執筆より互いに似ており、語彙・内容の多様性も低い（p < 0.05）。原因は、フィードバックチューニングによる出力分布のエントロピー低下と、InstructGPT が共同執筆の中で出す文章の多様性が低いこと。1つのエッセイ課題と1つの参加者集団に限られる。 [論文]（ICLR 2024、検索要約経由） — [Does Writing with Language Models Reduce Content Diversity?](https://arxiv.org/abs/2309.05196)
- Artificial Hivemind（Jiang ら、NeurIPS 2025 D&B oral）: 26K の実世界の開放的クエリ（Infinity-Chat）で70超のモデルを調べ、同一モデルの反復と、複数モデルがほぼ同じ出力を出す「モデル間同質性」が見られると報告。31,250の人間アノテーション（1例につき25人）を含む。 [論文]（検索要約経由） — [arXiv 2510.22954](https://arxiv.org/abs/2510.22954)
- 反証: Schaeffer らの再検証 "How Strong Is the Evidence for the Artificial Hivemind?" は、旗艦例（time metaphor）は代表的でなく有利な例、測られた同質性の多くは「同じプロンプトに答える」ことによる共通の幾何構造を反映し、残余の効果はある、プロンプトで測定上の多様性は確実に上がる、と主張。ただし著者らは Hivemind が実在するかは決着していないとする。収束判定の cosine 閾値は0.8 とされる。 [論文]（検索要約経由。独立の再現研究は見つからなかった） — [Reevaluating the Artificial Hivemind](https://arxiv.org/pdf/2609.33936)
- マルチエージェントでの多様性崩壊（ACL 2026 Findings）: より強く整合されたモデルは、サンプル単位の質が上がっても追加の多様性が逓減する。権威主導のダイナミクスは意味的多様性を抑える。エージェント数を増やしても逓減し、密な通信トポロジーは早期収束を早める。原因はモデル能力ではなく主に相互作用の構造で、独立性と意見の不一致を保つ設計を推奨。 [論文]（検索要約経由） — [arXiv 2604.18005](https://arxiv.org/abs/2604.18005)

### Inferences
- [推論] 個人向けの実用手順: (a) 同じ依頼から N 本（例: 各条件10本）のアイデアを生成、(b) 埋め込みで平均ペアワイズ cosine 距離と Vendi Score（または単純に「cosine 0.8 超の近重複を除いた個数」）を出す、(c) 自分で重複を除いたカテゴリ数を数える、(d) 上位候補を人間（自分）が盲検で新規性・有用性評価。(c)・(d) を入れる理由は、埋め込みが意味的同等を見逃し、クラスタを均すため。
- [推論] 新規性（既存と違う）と有用性（使える）は別軸。多様性指標が高くても質が低いと意味がないので、多様性は合格基準を満たすアイデアに限って数えるか、質の指標と併記する。
- [推論] 「別モデルを足す」「マルチエージェント化」の効果を見るとき、上記の研究から、同系統モデルの組合せや密な通信は多様性を下げうる。逆に、独立に生成して最後に統合する構成は検証する価値がある（推論であり、個人規模での検証は見つかっていない）。

### Gaps
- 新規性（novelty）そのものを測る標準的な個人向け手法の一次ソースは確認できていない（上記は多様性中心）。
- Vendi Score の個人向け実装手順、推奨する埋め込みモデルの一次情報は取得できなかった。
- 引用した arXiv ID の一部（2607.*, 2609.*）は検索結果の表示のままで、原文確認は未了。

---

## 6. 何件・何回繰り返せば差を信頼できるか（実行ごとの揺れがある場合）

### Takeaway
eval は実験であり、スコアには標準誤差をつけ、同じ問題リストでの対応のある差（paired difference）を分析し、問題ごとに複数回サンプリングして平均し、事前に検出したい差から件数を逆算する（検出力分析）。個人規模の小さな件数では CLT ベースの区間は楽観的になりうるため、正確検定（符号検定）や bootstrap を使う。判定者のノイズは件数を増やしても縮まないので、判定の再実行も含めて分散を見る。

### Cited Findings
- eval スコアを「問題の母集団」での平均の推定値とみなし、SEM を併記する。95% 信頼区間は スコア ± 1.96 × SEM。 [公式] — [Anthropic: A statistical approach to model evals](https://www.anthropic.com/engineering/statistical-approach-to-model-evals)
- 関連する問題（同じ文章に基づく複数問題など）がある場合、ランダム化の単位でクラスタ化した標準誤差にする。人気 eval ではクラスタ化 SE が素朴な SE の3倍超になる例がある。 [公式] — [同上](https://www.anthropic.com/engineering/statistical-approach-to-model-evals)
- chain-of-thought の eval では、各問題を複数回リサンプリングして問題ごとに平均してから SEM を計算する（Inspect の epochs）。 [公式] — [同上](https://www.anthropic.com/engineering/statistical-approach-to-model-evals)
- モデル比較は共通の問題リストでの paired differences を使うと、問題難度による分散が除かれる。精度はモデル間の問題単位スコアの相関に依存し、相関が高いほど差の標準誤差が小さい。前線モデルの相関は主要 eval で約0.3〜0.7。平均差、標準誤差、信頼区間、相関を報告する。 [公式] — [同上](https://www.anthropic.com/engineering/statistical-approach-to-model-evals)
- 検出力分析は、問題数、検出力、偽陽性率、効果量を結びつける。「A が B を3ポイント上回る」のような仮説と帰無仮説（同等）を決め、必要な問題数を計算する。 [公式] — [同上](https://www.anthropic.com/engineering/statistical-approach-to-model-evals)、元論文 [Miller, Adding Error Bars to Evals (arXiv 2411.00640, 2024-11-01)](https://arxiv.org/abs/2411.00640)
- 反証・注意: 2025年の position paper は、CLT ベースの方法は小さなデータセットで非常に性能が悪く、代替手法を推奨する、と主張する（検索要約のみで、論文名・ID は未確認）。 [論文]（検索要約経由） — [Miller 論文の検索結果ページ](https://arxiv.org/abs/2411.00640)
- 信頼性指標: pass@k は k 回のうち少なくとも1回成功する確率（1回当たればよい用途）、pass^k は k 回すべて成功する確率（一貫性が要る用途）。本番向けは高い pass^k を目指すべき、と Anthropic は述べる。 [公式] — [Anthropic Engineering](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- 判定者ノイズ: 同一応答に対する複数回の判定は正の相関があるため、応答単位でクラスタ化して区間を作る（9回を独立とみなすと不確実性を過小評価する）。応答のサンプリングのノイズが判定者のノイズを上回った研究では、判定の再実行より独立した応答サンプルを増やすほうに予算を使うべきとした。一方、小さな安全性分類セットでは判定者間の不一致が全分散の44%（プロンプトの文言は4%）という結果もある。素朴な信頼区間は、プロンプト・判定者・温度由来の分散が N とともに縮まないため、被覆率が不足する。 [論文]（検索要約経由、複数の arXiv 論文。結論は研究ごとに異なる） — [arXiv 2604.11581](https://arxiv.org/html/2604.11581v1)、[arXiv 2605.06939](https://arxiv.org/pdf/2605.06939)、[arXiv 2608.11434](https://arxiv.org/pdf/2608.11434)
- 最小件数や検出力の目安を LLM 判定 eval について示した一次ソースは、検索では見つからなかった。

### Inferences（私の計算を含む。数値は Python で確認済み）
- [推論] 二値合否の合格率が約70%、件数 n のとき、単純な標準誤差 √(p(1−p)/n) は n=20 で約0.10、30で0.084、50で0.065、100で0.046。対応なしで比較すると、20〜30件で10ポイントの差は1.0〜1.5 SE 程度の差でしかなく、ノイズに埋もれる。つまり少数件では「独立した2つの合格率の比較」は不適切で、同じタスクでの対応のある比較にする必要がある。
- [推論] 同じタスク・同じ判定基準で新旧を比べ、片方だけが合格のタスク（不一致ペア）だけを数える符号検定（McNemar の正確版）なら: 新のみ合格 vs 旧のみ合格が 6対0 で両側 p=0.031、7対0 で0.016、8対1 で0.039、9対1 で0.022、10対2 で0.039、12対3 で0.035、15対5 で0.041。8対2 は p=0.109 で有意でない。目安: 不一致ペアが約10件前後で、片方に8〜9割が偏れば信頼しうる。そのためには、30タスクで新旧の判定が変わるタスクが10件以上出る程度に、元の失敗が分散している必要がある。
- [推論] 繰り返し（同じタスクを3〜5回）はタスク内の揺れを平均化するが、タスクの数を増やさない。判断単位は「タスク」なので、まずタスク数（例: 30〜50）を確保し、各タスクを新旧それぞれ3回程度走らせて、タスクごとの合格率（または平均点）の差を paired に分析する。
- [推論] 重要な AI 条件の違い（プロンプト差など）が小さい場合は、数十タスクでは検出できないことが多い。この場合「差は検出できなかった」であって「差がない」ではない。効果が大きくなければ採用の根拠にならない、と事前に決めておく。
- [推論] pass^k の考え方は個人の成果物にも使える。「毎回安定して基準を満たす」ことが重要な定型作業では、平均点でなく「3回すべて合格したタスクの割合」を指標にする。

### Gaps
- 個人規模の LLM-as-judge 比較について、推奨件数・検出力を示した一次ソースは確認できていない（上の件数は統計的な計算による推論）。
- Miller 論文の本文（式）は arXiv が fetch 不可のため直接確認していない。Anthropic の解説記事の内容を使用。

---

## 7. 具体的な before/after 実験設計（個人向け、ステップ別）

位置づけ: 以下は上記の証拠に基づく [推論] による設計案。個々の要素（20〜50件から開始、実際の失敗から選ぶ、成果物を採点、観点別の独立判定と Unknown の逃げ道、別モデル判定、トランスクリプトを読む、paired 比較、複数回サンプリング、SE 報告）は [公式] に由来し、全体の組合せ自体を検証した資料は見つかっていない。

### 前提となる比較対象の例
- 条件A（before）: 現行のプロンプト／ワークフロー。条件B（after）: 改善したプロンプト、スキル追加、マルチエージェント化、別モデルの追加など。**1回に変える要素は1つ**にする（複数変えると原因が分からない。[推論]）。

### ステップ
1. **成功基準を書く（所要: 30〜60分）** [公式の4条件に沿う]
   - 成果物の種類ごとに「合格条件」を二値の文で書く。例: 「事実の主張に出典URLが付く」「依頼された全項目に触れる」「指定の文字数・形式を満たす」「禁止事項がない」。主観的な次元（読みやすさ、トーン）は最大2〜3個に絞り、別枠にする。
   - 主要指標を1つ決める（例: 全合格条件を満たしたタスクの割合）。副次指標（長さ、所要時間、トークンコスト、多様性）も事前に列挙する。基準は結果を見る前に固定する [推論: 事後に基準を変えると差を作れてしまうため]。
2. **テストセットを作る（30〜50タスク）** [Anthropic: 20〜50件の実失敗、タスク分布に沿う、エッジケースを含める]
   - 過去の実際の依頼から取る。うまくいかなかったもの、自分が大きく手直ししたものを優先する。簡単なものも一部入れる（片側だけの eval は片側だけの最適化を生む）。
   - 各タスクに入力一式と、「良い答えの特徴」の簡単な注記を付ける。開発用（プロンプトを調整する）と最終検証用（調整中は見ない）に分ける（例: 3分の1を封印）。過学習を避けるため [推論]。
3. **現状（A）で error analysis を先にやる（60〜90分）** [実践者: オープンコーディング → カテゴリ集計]
   - Aの出力を全部読み、失敗にメモ（自由記述）を付け、カテゴリに集約して数える。上位の失敗モードが、Bで直したい対象であり、ルーブリック項目の元になる。
   - コードで判定できる項目（形式、文字数、禁止語、リンクの有無）はスクリプト化する [公式: 決定的な採点器を優先]。
4. **ルーブリックを確定する** [公式: 観点別、Unknown の逃げ道]
   - 各項目を「第三者が同じ判定になる」二値の文にする。判定不能な場合は "判断不能" を許す。主観的な総合評価は pairwise に回す。
   - 時間を置いて自分でA出力の一部（10件程度）を再採点し、自己一致率を見る。一致しない項目は書き直す [推論]。
5. **出力を生成する（新旧各 k=3 回）** [公式: 問題ごとに複数回]
   - 同じタスク × 条件A/B × 3回（約 30×2×3 = 180 出力）。他の設定（モデル、温度）は固定する。実行順序や日時を混ぜ、A を全部先、B を全部後にしない [推論]。
   - 長さ、トークン、所要時間を記録する。
6. **採点する（盲検）**
   - 絶対評価: コード判定＋二値ルーブリック。LLM 判定を使う場合は、生成とは別モデル、観点ごとに別呼び出し、理由を先に書かせ、Unknown を許す [公式]。どちらの条件の出力か分からない状態にする [推論]。
   - 較正: 20〜30出力を自分で採点して、判定者との一致率を確認する（一致しない項目は判定プロンプトを直す）[公式: 人間に照合、トランスクリプトを読む]。
   - pairwise（総合品質）: 同じタスクについて A と B のペア（各条件から1本、または3対3）を、位置を入れ替えて2回判定し、2回とも同じ側が勝った場合のみ勝敗に数える。不一致は引き分け [位置バイアス対策。推論]。人間（自分）も盲検で一部を判定し、LLM 判定と比べる。
7. **分析する** [公式: paired、SE、クラスタ]
   - タスク単位で集計する（3回を平均、または「3回とも合格」）。タスクごとに B − A の差を出し、平均差、標準誤差（または bootstrap の信頼区間）を報告する。タスク内の3回は独立でないので、タスクをクラスタ（単位）にする。
   - 合否の二値なら、新のみ合格/旧のみ合格の不一致ペアに対する正確符号検定（第6節の表）。8対1 程度の偏りがなければ「効果あり」と言わない。
   - 長さの差を併記し、長さが近いペアでも結果が変わらないか確認（冗長性バイアス対策 [推論]）。コストと時間の増加も併記（Anthropic の基準例に latency と price が含まれる）。
8. **error analysis をもう一度行い、結果を読む** [公式: 読まなければ採点が機能しているか分からない]
   - 数値が改善したタスク／悪化したタスクを実際に読み、判定が正しいか、新しい失敗モードが出ていないかを確認する。悪化のカテゴリがあれば採用を見送る、または条件を絞る。
9. **多様性が目的のとき（アイデア出し等）** [推論＋第5節]
   - 同じ依頼から条件ごとに10本以上生成し、埋め込みの平均ペアワイズ距離と Vendi Score（または近重複を除いた個数）と、自分で数えた異なるカテゴリ数を比較する。品質の合格基準を満たすアイデアだけで再計算する。最終候補を盲検で新規性・有用性を評価する。
   - 「別モデル追加」「マルチエージェント化」は多様性が下がる可能性があるため（第5節）、多様性の指標を必ず含める。
10. **判断ルールを事前に決めておく** [推論]
    - 例: 「主要指標が改善し、悪化のカテゴリが重大でなく、コスト増が許容内なら採用」。「差が検出できなかった」場合は、効果が小さい／検出力不足のどちらかとして扱い、コストの低い方を残す。封印した検証用セットで1回だけ最終確認する。

### 規模の目安（推論）
- 最小: 30タスク × 2条件 × 3回 = 180出力。
- 判定: 二値ルーブリック（コード＋LLM）で全出力、pairwise は各タスク1〜2ペア（位置入れ替えで2回判定）、人間の盲検確認は20〜30件。
- 注意: 差が小さい（数ポイント）改善は、この規模では検出できない可能性が高い（第6節の計算）。大きな改善（不一致ペアが一方に偏る）だけを拾う設計。

---

## 追加で重要な反証・限界のまとめ（レポート作成者向け）
- 判定者バイアスの強度は判定者モデルとタスクに依存し、古い論文（2023〜24）の数値が現行モデルにそのまま当てはまる保証はない（第3節）。
- pairwise は推奨される一方で、注意をそらす特徴に弱く、評価者バイアスを増幅するという論文がある（第2節）。
- 二値 vs 段階評価は、原子的チェックでは二値が安定するが、総合的な質では段階評価が人間と合うという研究もあり、一律ではない（第2節）。
- 「AI は多様性を下げる」は、InstructGPT 共同執筆の研究では支持されるが、Hivemind は再検証で測定上の同質性の多くがプロンプトの共通構造によると反論されており、決着していない（第5節）。
- Anthropic の「量より質ではなく量優先」と、2026年の「少数から開始し精読」は、段階の違いとして整合的に読めるが、公式が統合して説明しているわけではない（第1節）。
- 個人規模・少数サンプルでの LLM 判定の信頼性そのものを直接検証した資料は見つけられなかった。第6節の件数目安は統計計算による推論である。
