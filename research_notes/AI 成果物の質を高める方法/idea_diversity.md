# LLM から多様で質の高いアイデアを引き出す方法(2026-12-07 時点の調査ノート)

調査上の注意(全体)
- 取得手段の制約: WebFetch は arxiv.org / openreview.net / proceedings.mlr.press / huggingface.co が名前解決エラー(ネットワーク許可外)で全滅。そのため論文本文は読めておらず、**WebSearch が返した要約・抄録・ニュース記事に基づく**。数値は検索結果に現れたものだけを記載し、本文での再確認はできていない。
- 検索結果に現れた arXiv ID の一部(26xx.xxxxx 系。例: 2602.20408, 2606.00875, 2607.27553, 2611.34760, 2610.02022 など)は、検索ツール自身も「通常と異なるので要確認」と注記したもの。今日が 2026-12 なので不自然ではないが、レポート化の前に原典確認を推奨。
- 証拠レベル表記: [公式]=ベンダー公式文書 / [論文]=論文・査読誌・大学/研究所の公式紹介 / [実践者]=ブログ・記事 / [二次・要約]=ニュース・要約 / [推論]=本ノート作成者の推論(プロンプト案も含む)。
- 各論文で検証されたモデルは、検索結果で確認できたものだけ記す。不明は「不明」と書く。
- 検索結果の件数上限(約15回)を超えて約20回の検索をした。新情報が頭打ちになり始めていたため終了。

---

## Q1. LLM のアイデアの質と多様性(均質化、人間専門家との比較)はどうなっているか

### Takeaway
LLM のアイデアは「1 個ずつの質・新規性評価」では人間と同等かそれ以上と評価されうる一方、「集合としての多様性」は一貫して人間より低く、人が使うと利用者間でもアイデアが似通う(均質化)。さらに、レビュー段階で高評価でも実行後には評価が逆転した研究があり、「評価時点の新規性」を過信できない。

### Cited Findings
**人間専門家との比較(質・新規性)**
- Si, Yang, Hashimoto(Stanford、arXiv 2024-09、ICLR 2025)。100 人超の NLP 研究者を募集し、うち 79 人がブラインドレビュー。約 300 件のレビューで、AI 生成アイデアは人間専門家のアイデアより**新規性が高い**と評価された(p<0.05、多重比較補正後も維持)が、**実現可能性はやや低い**と判断された。著者らは「スケールさせると agent はアイデアの多様性を欠く」「LLM は信頼できる評価者にはまだなれない」とも述べる。[論文] — [ICLR 2025 ページ](https://iclr.cc/virtual/2025/poster/29961) / [arXiv 2409.04109](https://arxiv.org/abs/2409.04109)(検索結果経由。テスト対象モデル名は本検索では未確認)
- Si, Hashimoto, Yang「The Ideation-Execution Gap」(arXiv 2025-06、ICLR 2026 poster)。43 人の専門研究者が、人間または LLM(Claude-3.5-Sonnet ベースの agent)の NLP アイデアをランダム割当で**実際に実装・実行**。実行後は LLM アイデアの方が全指標(新規性・興奮度・有効性・総合)で大きく低下し、多くの指標で人間アイデアが上回る**順位逆転**が起きた。著者は「アイデア段階の評価だけで LLM が人間を超えたとする主張には留保が要る」と結論。[論文] — [ICLR 2026 ページ](https://iclr.cc/virtual/2026/poster/10010564) / [arXiv 2506.20803](https://arxiv.org/abs/2506.20803v1)
- 同グループの追撃論文「Towards Execution-Grounded Automated AI Research」(arXiv 2026-01)。実行報酬による強化学習は mode collapse を起こし、アイデア生成モデルの平均報酬は上がるが上限は上がらない(単純なアイデアに収束)と報告。[論文] — [arXiv 2601.14525](https://arxiv.org/abs/2601.14525v1)
- Girotra / Terwiesch ら(Wharton): 学生向け低価格(<$50)製品アイデアで、GPT-4 は 15 分で 200 個(1 個あたり $1 未満)、学生は 5 個(1 個あたり約 $25)。平均質は GPT-4 が高く、上位アイデアの多くも GPT-4 由来。ただし**新規性は学生がわずかに優位**。理論的根拠として「アイデア数と質のばらつきが重要」(Girotra et al., 2010)。[二次・要約] — [Knowledge at Wharton](https://knowledge.wharton.upenn.edu/article/is-chatgpt-a-better-entrepreneur-than-most/) / [Wharton 解説](https://knowledge.wharton.upenn.edu/?p=29770)
- 2026 年改訂の Terwiesch ら「AI and Its Impact on Creativity and Diversity: An Empirical Study of LLM-Generated Product Ideas」は、過去の LLM 創造性研究を分析すると**どれも人間より多様性が一貫して低い**と報告。[論文](検索スニペットのみ) — [IDEAS/RePEc](https://ideas.repec.org/p/arx/papers/2607.27553.html)

**均質化(モデル内・モデル間・利用者間)**
- Meincke, Nave, Terwiesch(Nature Human Behaviour 2025)。先行実験(Lee & Chung)のデータを再分析。5 実験で、ChatGPT 利用のブレストはアイデア集合が狭くなり、**45 比較中 37 で統計的に有意な多様性低下**。おもちゃ発明課題では ChatGPT 利用者のアイデアの 94% が重複概念、9 人が独立に同じ名前「Build-a-Breeze Castle」を付けた。1 実験では明確な低下なし。参加者が似たプロンプトを使ったことも収束の一因と著者が注記。GPT-4 は GPT-3.5 より多様だが人間には大きく及ばない(Axios 報道)。[論文/二次・要約] — [Mack Institute 解説](https://mackinstitute.wharton.upenn.edu/2025/new-in-nature-chatgpt-decreases-idea-diversity-in-brainstorming/) / [Axios 2025-06-18](https://www.axios.com/2025/06/18/ai-chatgpt-research-creativity-brainstorming)
- Doshi & Hauser(Science Advances 2024, vol.10, eadn5290)。GPT-4 が 3 文の短編アイデアを提示するオンライン実験。AI アイデア付きの物語は創造性・文章品質・面白さが高く評価され、特に創造性の低い書き手で効果が大きい。しかし AI 利用の物語同士は**互いにより似ている**(個人は得をするが集団の新規性は失われる社会的ジレンマ)。[論文] — [PubMed](https://pubmed.ncbi.nlm.nih.gov/38996021/) / [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11244532)
- Anderson, Shah, Kreminski「Homogenization Effects of LLMs on Human Creative Ideation」(ACM C&C 2024、arXiv 2402.01536)。36 人、ChatGPT と非 AI の創造性支援ツールを比較。ChatGPT 利用では**利用者間でアイデアの意味的差異が小さい**。LLM が異なる利用者に似た提案を返すことが原因で、モデルが似た文脈で何を提案しがちかを利用者が知ると抵抗できる可能性があると著者は述べる。[論文] — [arXiv 2402.01536](https://arxiv.org/html/2402.01536v2) / [PDF](https://mkremins.github.io/publications/Homogenization_C&C2024.pdf)
- 反証的な論点: 後続研究(arXiv 2510.23324、人間-AI 共創の実験評価)は、均質化は LLM 固有の限界ではなく**インタラクション設計の効果**であり、提案提示型ツールが特にリスクだと論じる。[論文(検索要約)] — [arXiv 2510.23324](https://arxiv.org/pdf/2510.23324)。また別研究(arXiv 2410.03703)は、LLM の支援は後続の支援なし課題での独創性・流暢性を高めず、均質化が支援除去後も残るとする。[論文(検索要約)] — [arXiv 2410.03703](https://arxiv.org/html/2410.03703v2)
- Jiang, Chai ら(Yejin Choi 他)「Artificial Hivemind」(arXiv 2025-10-27、NeurIPS 2025 Datasets & Benchmarks oral)。26K の実世界オープンエンド質問(Infinity-Chat、6 大カテゴリ・17 サブカテゴリ、brainstorm & ideation を含む)と 31,250 件の人手注釈(1 例あたり 25 人)。**モデル内の反復**と**モデル間の均質性**の両方を確認し、後者がより顕著。LM・報酬モデル・LM 審判は、注釈者の好みが割れる出力で人間評価との較正が悪い。[論文] — [NeurIPS ページ](https://neurips.cc/virtual/2025/oral/121422) / [arXiv 2510.22954](https://arxiv.org/abs/2510.22954)(テスト対象モデル数・個別数値は本検索では未確認)
- 別論文「We're Different, We're the Same: Creative Homogeneity Across LLMs」(arXiv 2501.19361)は、LLM の特徴空間の整列が創造的出力の均質性を生むという仮説を提示。[論文(検索要約)] — [arXiv 2501.19361](https://arxiv.org/html/2501.19361v1)(数値は未取得)
- Verbalized Sampling 論文(Zhang ら、Stanford CHATS lab、arXiv 2025-10、ICML 2026 採択)は、mode collapse の主因を**選好データの typicality bias**(注釈者が見慣れたテキストを好む)と主張。[論文] — [arXiv 2510.01171](https://arxiv.org/html/2510.01171v2) / [ICML 2026](https://icml.cc/virtual/2026/poster/60489)

### Inferences
- [推論] 「質は人間並みでも多様性が低い」という構図は複数独立研究で一致。したがって運用上は「1 回の応答から良案を選ぶ」より「分布全体を広げてから選別する」設計が合理的。
- [推論] 均質化は(a)モデル内反復(b)モデル間類似(c)利用者間類似の 3 層。プロンプト技法が効くのは主に(a)で、(b)(c)は複数モデル併用・人間の独自入力・利用者固有の文脈投入が必要になる。
- [推論] 評価者が「新規性」を高く付けたアイデアが実行で崩れる(Ideation-Execution Gap)ため、アイデア出し後に「実行時に何が壊れるか」の検証ステップが必須。

### Gaps
- Si ら 2024 の「重複除去後に独自アイデアが約 5% しか残らない」等、詳細数値は本文を読めず未確認(記憶ベースのため記載しない)。
- Artificial Hivemind の対象モデル数と類似度の具体値は未取得。
- Nature Human Behaviour 論文の本文、およびテスト対象の具体モデル(GPT-4 / ChatGPT 以外)は未確認。
- Claude 系モデルでの均質化を直接測った研究は今回見つかっていない(Ideation-Execution Gap の生成側が Claude-3.5-Sonnet のみ)。

---

## Q2. 多様性を上げる技法(ペルソナ/視点、サンプリング設定、大量生成後フィルタ、verbalized sampling、複数モデル、批評と改良)

### Takeaway
証拠が比較的強いのは「CoT 型の事前計画(方向性を列挙してから埋める)」「異質なペルソナ・制約の注入」「分布を言語化させる(Verbalized Sampling)」「生成を 1 セッションにまとめず全体を管理する」。temperature 単独は効果が弱い。複数モデル併用は有望だが条件付き(能力の低いモデルや権威的構造は逆効果)。

### Cited Findings
**A. Chain-of-Thought / 事前に方向性を列挙する**
- 内容: まず異なる方向性・カテゴリのリストを計画させ、それぞれを埋める。
- 証拠: Meincke, Mollick, Terwiesch「Prompting Diverse Ideas」(arXiv 2402.01727、2024-01)。**GPT-4** で大学生向け <$50 製品アイデア。指標は cosine similarity、ユニークアイデア数、アイデア空間の枯渇速度。CoT が評価した全プロンプト中で**最高の多様性**を示し人間グループに近づいたが、人間グループには届かなかった。Mollick のブログでは最良プロンプトの優位は最大 750 アイデアまで持続。[論文/実践者] — [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4708466) / [arXiv](https://arxiv.org/abs/2402.01727) / [One Useful Thing](https://www.oneusefulthing.org/p/captains-log-the-irreducible-weirdness)
- 限界: 1 ドメイン(学生向け製品)・GPT-4 のみ(検索結果上)。新しいモデルでの再現は未確認。
- プロンプト例 [推論]: 「まず、このテーマで互いに重ならない発想の方向性を 10 個列挙し(顧客層・技術・ビジネスモデル・制約の反転など)、各方向性から 3 案ずつ、それぞれ既出案と何が違うかを 1 行添えて出して」

**B. ペルソナ/視点の割当**
- 2026 年論文(arXiv 2602.20408、LLM のアイデア多様性とペルソナ修飾・CoT の併用)。LLM も人間同様に fixation(初期出力が後続を拘束)を示す。ペルソナ修飾(「創造的な人物」著名人〜抽象的ペルソナ、Meincke et al. 2024b を引用)と CoT の**併用で最高の多様性となり人間を上回った**。[論文(検索要約)] — [arXiv 2602.20408](https://arxiv.org/html/2602.20408v1)
- ストーリープロット研究(arXiv 2510.26490): 文化背景・思考様式・ジャンル嗜好が異なる 10 ペルソナ。**単一ペルソナ内では多様性が低いが、ペルソナ間では大きな多様性**。[論文(検索要約)] — [arXiv 2510.26490](https://arxiv.org/html/2510.26490)
- Cambridge の工学設計研究(Design Science 系、arXiv 2504.13868 と関連の可能性あり、要確認): 複数の専門家ペルソナを与える方式を比較し、**sequential(順番に切替)が parallel・collective より多様な概念**を生んだ。[論文(検索要約)] — [Cambridge](https://www.cambridge.org/core/product/3B346E253508337A4EE899499BE49D9B/core-reader)
- 製品アイデア研究(arXiv 2607.27553): **異質なペルソナと機能的制約の注入が多様性を有意に改善**。一方、1 アイデアだけを出す独立セッションを多数回す方式は多様性が急落、「Bold Ideas」エージェント(繰り返しアイデアを大胆化)は多様性を大きく下げた。[論文(検索要約)] — [arXiv 2607.27553](https://arxiv.org/pdf/2607.27553)
- 限界: ペルソナ集合は「母集団の代表性」と「アイデアの多様性」が別目的(arXiv 2609.30492)。ユーザーの主観的な「役立った」感覚は客観指標とずれる研究もある(UX ペルソナ研究、検索要約)。[論文(検索要約)] — [arXiv 2609.30492](https://arxiv.org/pdf/2609.30492)
- プロンプト例 [推論]: 「次の 6 つの視点それぞれになりきり、同じ課題への案を 3 つずつ出して: 経済(価格・ユニットエコノミクス)/心理(動機・習慣)/技術(実装制約)/倫理・規制/運用現場の担当者/全く無関係の業界の専門家。視点間で案が重なる場合は片方を差し替えて」

**C. Verbalized Sampling(分布レベルのサンプリング)**
- 内容: 1 つの答えでなく複数の回答とその確率を出させる。論文のテンプレは「各回答の確率を 0.10 未満になるよう分布を出す」例を含む。例は「コーヒーのジョーク 5 つと対応する確率」。[論文] — [arXiv 2510.01171](https://arxiv.org/html/2510.01171v2)
- 証拠: 創作(詩・物語・ジョーク)で直接プロンプト比 **多様性 1.6〜2.1 倍**。対話シミュレーション、オープン QA、合成データ生成でも改善し、事実正確性・安全性は損なわれない(著者主張)。**より能力の高いモデルほど恩恵が大きい**。コード公開: github.com/CHATS-lab/verbalize-sampling。[論文(検索要約=抄録ベース)] — [ICML 2026](https://icml.cc/virtual/2026/poster/60489)
- 限界: 数値は抄録ベースで本文未確認。テスト対象モデルの一覧は未確認。確率値は自己申告で較正されている保証はない [推論]。
- プロンプト例 [推論]: 「<課題> について 10 案を出し、それぞれに「このタイプの案をあなたが選びやすい度合い」を確率で付けて。各確率は 0.10 未満になるよう、普段なら出さない低確率の案を含めて」

**D. サンプリング設定(temperature 等)**
- Peeperkorn ら「Is Temperature the Creativity Parameter of LLMs?」(arXiv 2405.00492、ICCC'24 Best Student Paper)。物語生成で新規性・典型性・結束性・整合性を測定。temperature は新規性と**弱い相関**、非整合性と中程度の相関、結束性・典型性とは無関係。[論文] — [arXiv 2405.00492](https://arxiv.org/html/2405.00492)(対象モデルは本検索で未確認)
- LLM Discussion 論文(arXiv 2405.06373)でも、temperature を上げると多様性は上がるが創造性スコアは上がらない傾向。[論文(検索要約)] — [arXiv 2405.06373](https://arxiv.org/html/2405.06373v3)
- min-p / nucleus 等の他サンプラーの効果は今回未取得。
- 限界・実務 [推論]: Claude など API で温度を操作できる環境では補助的に使い、構造的な多様化(A〜C)を主にする。チャット UI では温度自体が操作できないことが多い。

**E. 大量生成してフィルタする**
- 理論と実験: アイデア数と質のばらつきが重要(Girotra et al. 2010 の理論を LLM に適用)。LLM は大量に生成でき、非一貫性が質のばらつきを増やし最良案の質を上げうる。生成数を増やすほど人間水準のカバレッジに近づく。ただし分布が狭いと最良案の質も制限される。[二次・要約] — [Wharton](https://knowledge.wharton.upenn.edu/?p=29770) / [Mack Institute PDF](https://mackinstitute.wharton.upenn.edu/wp-content/uploads/2024/02/for-web-AI-idea-variance.pdf)
- 注意: 同一プロンプトを独立に何度も回す(1 回 1 案)方式は多様性が下がる(製品アイデア研究、上記 B 参照)。同一セッション内で「既出と重複しないように」追加生成する方が良い可能性 [推論]。
- best-of-n の直接検証は今回見つからず。

**F. 複数モデルの併用**
- Meincke の提言: 「5 つのモデルを試さないのは愚か」、AI の前に人間のアイデア出し。[二次・要約] — [Mack Institute](https://mackinstitute.wharton.upenn.edu/2025/new-in-nature-chatgpt-decreases-idea-diversity-in-brainstorming/)
- 「LLM Jaggedness Unlocks Scientific Creativity」(arXiv 2605.10574): 異なるモデルが順に追記するブレスト連鎖で、性能加重版は個別モデルを上回った。一方、**上位 5 モデルを強制的に別プロバイダにした版は最強単体を下回った**。ベンダー多様性だけでは足りず、一定の能力水準と相性が必要。[論文(検索要約)] — [arXiv 2605.10574](https://arxiv.org/pdf/2605.10574)
- 多様性崩壊: マルチエージェント LLM で権威主導のダイナミクスが意味的多様性を抑制(ICML 2026)。[論文(検索要約)] — [ICML 2026](https://icml.cc/virtual/2026/77869)。研究アイデア生成ではエージェント多様性と対話の深さの両方が寄与(arXiv 2507.08350)。[論文(検索要約)] — [arXiv 2507.08350](https://arxiv.org/pdf/2507.08350)
- 「異なるモデルファミリ vs 同一モデルのプロンプト差」の直接比較は見つからず。

**G. 反復する批評・改良**
- 製品アイデア研究では「大胆化を反復する」エージェントが多様性を大きく下げた(上記)。批評して磨くほど案が同じ方向へ収束しうる。[論文(検索要約)] — [arXiv 2607.27553](https://arxiv.org/pdf/2607.27553)
- LLM Discussion(arXiv 2405.06373): LLM エージェントに役割(Six Thinking Hats 由来を含む)を与えて議論させる枠組みが、ベースラインより創造的回答(Originality/Elaboration/Fluency/Flexibility)で優位と報告。[論文(検索要約)] — [arXiv 2405.06373](https://arxiv.org/html/2405.06373v3)
- 推論 [推論]: 批評・改良は「質(実現性・明確さ)を上げる」用途には有効でも、「多様性を上げる」用途には広げる後でのみ使うべき。

**H. 公式ガイダンス**
- Anthropic 公式 Prompting best practices: 3〜5 個の例を含める、例の関連性と多様性を Claude に評価させる/初期セットから追加例を生成させる、と記載(例示集合に関する記述)。ブレスト多様性そのものに特化した公式ガイダンスは検索では見つからず。[公式] — [Anthropic Prompting best practices](https://platform.claude.com/en/docs/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- 注意 [推論]: 例示は多様性を下げる方向にも働く(例に引きずられる)ので、ブレストでは例を多様に・または例なしで。
- OpenAI / Google の創造タスク向け公式ガイダンスは今回の検索では見つからず(未調査)。
- 実践者: 「AI は平均的な答えを返しやすい。制約と役割を与えると外れ値の案が出る」と述べる日本語記事(ダイヤモンド・オンライン、shift-ai)。[実践者] — [shift-ai](https://ai-keiei.shift-ai.co.jp/generative-ai-idea-brainstorming-prompt/) / [ダイヤモンド](https://diamond.jp/articles/-/371412)

### Inferences
- [推論] 効く順の仮説: (1)構造化(方向性の事前列挙、制約)、(2)異質ペルソナ、(3)分布言語化(VS)、(4)複数モデル。temperature は後回し。いずれも「出力の初期分布を固定化させない」点で共通。
- [推論] 実用ワークフロー案: 人間が先に 3〜5 案書く → 方向性列挙 → 視点別生成 → VS で低確率案を追加 → 別モデルで重複排除と追加 → その後に批評・改良(Q4 参照)。
- [推論] 公式 Claude ドキュメントの「例の多様性」記述は、few-shot 例が出力を固定化する危険の裏返しとして使える。

### Gaps
- 各手法を Claude 系最新モデルで測った研究は見つかっていない(研究の多くは GPT-4 / GPT-3.5 世代)。
- min-p・top-p 等サンプラー、システムプロンプトのアンサンブル(arXiv 2611.34760 の題名のみ確認)の効果は未取得。
- OpenAI / Google の創造タスク公式ガイダンスは未調査。
- 組み合わせ手法の相互作用(例: ペルソナ+VS+CoT)の厳密比較は 2602.20408 の併用結果以外未確認。

---

## Q3. 人間の思考フレームワーク(SCAMPER、Six Thinking Hats、第一原理、水平思考、デザイン思考、逆転)とベストセラー書籍はレンズとして有効か

### Takeaway
フレームワークを「レンズ」として LLM に与える実践は広く紹介されているが、**プロンプトに入れて出力が改善することを直接検証した査読研究はほぼ見つかっていない**。むしろ SCAMPER・C-K・TRIZ のような複雑手法は新規性を上げるとは限らず、「think outside the box」「wild」等の単純な指示の方が新規性に効くという報告がある。ベストセラーであることは有効性の証拠にならない。

### Cited Findings
**エビデンス(直接)**
- IDEAFix(arXiv 2606.00875、ICML 2026 スライドあり): SCAMPER・C-K 理論・TRIZ 由来のプロンプトは**必ずしも新規性を上げない**。新規性は主に「think outside the box」「wild」「unconventional」等の明示指示で上がる。単純な発想拡張プロンプトが複雑な創造性手法を上回ったとスライドが要約。[論文(検索要約)] — [arXiv 2606.00875](https://arxiv.org/html/2606.00875) / [ICML 2026 slides](https://icml.cc/media/icml-2026/Slides/68567.pdf)(テスト対象モデル・効果量は未取得)
- SCAMPER 単独を基準線と比較した多様性実験は今回見つからず(検索ツール自身も同様に報告)。
- Six Thinking Hats の LLM 応用: LLM Discussion(arXiv 2405.06373)が Six Thinking Hats 由来の役割とロールプレイでエージェントを構成し、ベースラインより創造的と報告(ただし帽子単独の寄与は分離されていない)。[論文(検索要約)] — [arXiv 2405.06373](https://arxiv.org/pdf/2405.06373)
- MeMo(arXiv 2402.18252、「Towards Generalist Prompting」、2024): 第一原理・逆転などの mental model を使うプロンプトで、推論ベンチマークのゼロショットが準 SOTA。**推論タスクの結果であり、アイデア多様性の検証ではない**。[論文(検索要約)] — [arXiv 2402.18252](https://arxiv.org/html/2402.18252v1)

**Six Thinking Hats の人間向け証拠(対照)**
- Vernon & Hocking(2014)の問題構成課題: Six Hats と「Six Men」技法はいずれも対照群より流暢性が高く、効果は Six Men の方が頑健。Kaya(2013、トルコの地理教育)は Six Hats に基づく指導が他より良い結果。専門デザイナー 8 人の観察研究(2021)など。いずれも小規模・文脈限定。体系的レビューやメタ分析は検索で見つからず。[論文(検索要約)] — [Springer chapter](https://link.springer.com/chapter/10.1007/978-981-10-0983-9_67)。de Bono 公式の研究ページは当事者運営で独立性なし(「Proof is a lack of imagination」と記載)。[二次・要約] — [debono.com/research](https://www.debono.com/research)
- 「創造性トレーニングの評価」(Birdi 2005)がある、と検索結果の Wikipedia 参照にあるが、本文未確認。

**実践者による利用(証拠ではない)**
- SCAMPER 9 つの型(代替・結合・適用・修正・拡大/縮小・置換・削除・並べ替え・逆)を AI に当てはめる日本語記事。「人間は視点を 1 つに絞りがち、AI は満遍なく探索してくれる」「組織・人の課題など論理だけで解けないテーマで効果が出やすい」と主張(実測データなし)。[実践者] — [ダイヤモンド・オンライン](https://diamond.jp/articles/-/371412)。書名・著者は検索結果から確認できず。
- 第一原理(前提を列挙→不変の事実を特定→再構築)、第二次効果(短期/長期の結果表)、逆転(「どう失敗するか」「逆方向の答え」)の定型プロンプト集。[実践者] — [dev.to](https://dev.to/puritanic/thinking-clearly-with-llms-mental-models-and-cognitive-pitfalls-in-prompt-engineering-3dmm) / [TechRadar "invert" prompt](https://www.techradar.com/ai-platforms-assistants/chatgpt/i-use-the-invert-prompt-to-answer-problems-before-they-arise) / [Tom's Guide](https://www.tomsguide.com/ai/i-built-a-library-of-thinking-prompts-for-claude-these-are-the-ones-i-use-most)。Reddit では「mental models プロンプトは実質バイアスチェッカーで、有意な mental model を使っていない」との批判もある(検索要約)。

**ベストセラー思考書の扱い**
- 本調査では、特定ベストセラー書籍の LLM プロンプトへの効果を検証した独立研究は**見つからなかった**。書籍の売上・知名度は有効性の証拠にならない [推論]。
- 書籍名ごとの推奨状況(『Poor Charlie's Almanack』『Thinking, Fast and Slow』『The Art of Thinking Clearly』『Lateral Thinking』『Creative Confidence』等)について、今回のセッションでは実践者推奨の出典を確認できていない。書名を挙げる場合は「候補・未検証」と明記すること。上の mental models 系記事が第一原理・逆転・第二次思考を紹介しているのみ。
- YouTube の書籍要約動画のトランスクリプトは今回アクセスしていない(未調査)。

**レンズ別プロンプト案([推論]。いずれも検証済みではない)**
- SCAMPER: 「<対象> に SCAMPER の 7 動詞それぞれで 2 案ずつ。各案は他動詞の案と別物になるよう。終わったら最も非自明な 3 案に理由を」
- Six Thinking Hats: 「白(事実)/赤(感情)/黒(リスク)/黄(利点)/緑(新案)/青(進行)の順に、この案を検討し、緑の帽子で出た案だけを新案として列挙」→ 発散より評価・整理向きと見るのが妥当 [推論]。
- 第一原理: 「この課題の前提を 10 個書き、各前提を『本当に必須か』で判定。必須でない前提を外した場合の案を出して」
- 逆転: 「この目標を確実に失敗させる方法を 10 個挙げ、それぞれを反転した案に変換して」
- 水平思考(de Bono のランダム刺激): 「無関係なランダム語 5 個を先に作り、各語から課題への連想を強制して案を出して」
- デザイン思考: 「ユーザー 3 類型の共感マップ→ 'How might we' 質問 5 個 → 質問ごとに案」
- 共通の運用 [推論]: 手法名だけ書かず、**手順を具体化**し、**重複回避条件**と**出力数**を指定する。IDEAFix の結果からは、手法名の羅列より「普通の案を除外」「wild に」の明示指示の併用が効く可能性。

### Inferences
- [推論] 古典的フレームワークの価値は「新規性の魔法」ではなく、**探索空間の網羅的な切り分け**(どの軸を見落としているか)にある可能性が高い。多様性の一部は CoT 型の事前列挙(Q2-A)と同じメカニズムで説明できる。
- [推論] Six Hats のような評価・議論型は、発散より Q4 の選別・批評工程で使う方が筋が通る。
- [推論] ベストセラーを選ぶ基準は、(1)手順に落とせる、(2)他のレンズと軸が直交する、(3)自分のサイトの読者・目的に合う、が妥当で、売上は基準にしない。

### Gaps
- フレームワークをプロンプトに入れた場合/入れない場合の ABテスト(多様性・質の定量比較)は、IDEAFix 以外で見つからなかった。IDEAFix の本文・モデル・効果量は未取得。
- 実践者がどの書籍をレンズ源として挙げているかの網羅的調査(zenn / qiita / note / YouTube)は未実施。日本語検索ではダイヤモンド記事と shift-ai の 2 系統のみ。
- 書籍要約動画のトランスクリプトは未確認。

---

## Q4. アイデアの評価と選別(新規性 vs 実現性、ペアワイズ比較、審判モデル)

### Takeaway
LLM 審判は新規性の順位付けにはある程度使えるが、実現性の判断や研究アイデアの最終評価には信頼性が低く、位置バイアスや自己出力選好がある。ペアワイズ(+順序入替・反復)が絶対評価より安定する報告があるが、アイデア段階の高評価が実行後に維持されない事実(Q1)があるため、人間の専門家による確認と実行可能性の検証を残すべき。

### Cited Findings
- Si ら 2024: 最良の LLM ペアワイズ・ランカーでも人間専門家のペアとの一致が **53.3%** で、人間レビュアー同士の一致 **56.1%** を下回った。著者は LLM 審判に慎重。Si ら 2024 の枠組みには、人間専門家が再ランクした AI アイデア条件も含まれる。[論文(検索要約)] — [arXiv 2409.04109](https://arxiv.org/pdf/2409.04109)
- Chain of Ideas(arXiv 2410.13185): Likert 型 LLM スコアは人間の選好と相関が弱いとして、**総当たりペアワイズ+Elo** に切り替え。[論文(検索要約)] — [arXiv 2410.13185](https://arxiv.org/pdf/2410.13185)
- 審判のバイアス: 位置バイアスとモデル生成出力への選好(arXiv 2508.05470)。マーケティング創造性ベンチマークでは人間評価との相関が弱く不安定で、プロンプトや審判の小変更で順位が逆転(arXiv 2509.09702)。[論文(検索要約)] — [arXiv 2508.05470](https://arxiv.org/pdf/2508.05470v1) / [arXiv 2509.09702](https://arxiv.org/pdf/2509.09702v2)
- 緩和策: 「Old Ideas, Novel Problems」(arXiv 2610.02022)は各ペアを両順序で、かつ 3 回反復して判定。[論文(検索要約)] — [arXiv 2610.02022](https://arxiv.org/pdf/2610.02022)
- 評価基準の安定性: 5 審判モデルの創造性研究では**新規性評価の一致が最も高い**(arXiv 2611.34760)。ビジネスアイデア研究(ACL 2026 industry)では同一ルーブリックでも専門家間で新規性と実現性の重み付けが割れる。ML エンジニアリング課題では LLM 審判が人間注釈と良く相関し、文脈長で劣化しない(arXiv 2608.30047)と、条件によって結果が分かれる。[論文(検索要約)] — [arXiv 2611.34760](https://arxiv.org/pdf/2611.34760) / [ACL 2026 industry.61](https://aclanthology.org/2026.acl-industry.61.pdf) / [arXiv 2608.30047](https://arxiv.org/pdf/2608.30047)
- Artificial Hivemind: LM 審判・報酬モデルは、注釈者の好みが割れる出力で人間評価との較正が悪い。多様性を上げた出力ほど審判が評価しづらい恐れ。[論文] — [NeurIPS](https://neurips.cc/virtual/2025/oral/121422)
- 実行後の逆転(Ideation-Execution Gap, Q1)。[論文] — [ICLR 2026](https://iclr.cc/virtual/2026/poster/10010564)

**プロンプト/運用パターン([推論])**
- 選別は 3 段: (1) 重複排除・クラスタリング(意味的に近い案をまとめ代表だけ残す) → (2) 新規性と実現性を別々に採点(合算しない。2 軸の散布で「新規かつ実現可能」の象限を取る) → (3) 上位をペアワイズ(A/B を入れ替えて 2 回、別モデルで判定)。
- 審判プロンプト例: 「案 A と案 B を比べ、(a)既存の類似案を知っているか(あれば名前)、(b)実現に必要な前提 3 つ、(c)最も壊れやすい前提を挙げた上で、新規性は A/B どちらが高いか、実現性は A/B どちらが高いか別々に答えて」
- 実行後の逆転対策: 上位案に pre-mortem(「半年後に失敗した。原因は?」)を行わせ、壊れやすい前提を実験・調査で潰す。

### Inferences
- [推論] 審判モデルは「生成に使ったモデルと別」にする(自己出力選好の回避)。同一モデルファミリ内の評価は甘くなりうる。
- [推論] サイト運営の文脈では、最終選択は人間(ユーザー)が行う。LLM 審判は一次スクリーニング(足切り・クラスタ代表選出)に限定するのが安全。
- [推論] 多様性を保つには、スコア上位 N 個の単純抽出でなく「各クラスタ代表から上位」を採る(選別で再び均質化しないため)。

### Gaps
- 新規性 vs 実現性のトレードオフを定量化する、確立された選別アルゴリズム(例: Pareto 選択)の LLM アイデア生成への適用実験は今回見つからず。
- Claude 系を審判に使った場合の信頼性データは未確認。
- 各審判論文の相関係数・一致率の数値は 2409.04109 の 53.3%/56.1% 以外は未取得。

---
