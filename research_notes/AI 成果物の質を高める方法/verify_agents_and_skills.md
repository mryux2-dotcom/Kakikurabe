# マルチエージェント・モデル混成・スキル・自己検証に関する主張の一次情報での検証

調査日: 2026-12-07。検証方法: arXiv の abs ページ(curl で取得)と PDF 全文(pdftotext で抽出)を直接確認した。検索エンジンの要約は使っていない。以下の「原文」は PDF 全文または abs ページからの引用で、英語のまま記す。
判定の凡例: 確認 = 主張が原典と一致 / 修正 = 原典の記述が主張と異なる(正しい数値・文脈を併記)/ 確認不可 = 原典で見つからない。

判定の一覧:
1. Self-MoA: 確認(数値は一致)。ただし 0.17% / 0.35% の状況の説明は修正が必要
2. Mixture-of-Agents: 確認(見出し数値を取得)。ただし論文内に 65.1% と 65.8% の食い違いがある
3. Debate or Vote: 確認
4. Talk Isn't Always Cheap: 確認(ただし均質な構成でも低下する場合がある)
5. Cross-model review(2610.01471): 数値は確認、ただし条件付きで修正が必要(Jaccard 41.2% は 1 組の値、56.7% vs 42.7% は run 1 の集合 recall、+1.3 点は run 1 の 3 モデル union)
6. Tran & Kiela: 確認(ただしマルチホップ推論に限定、査読前)
7. MAST: 確認
8. Google "Towards a Science of Scaling Agent Systems": 確認、ただし「39-70%」は PlanCraft 1 ベンチマークの値で、+81% は +80.8% の丸め
9. SkillsBench: v1(2026-02-13)では確認。最新版 v4(2026-06-14)では数値が変わっており、主張の数値は旧版のもの
10. スキルのセキュリティ: 修正(42,447 は収集数で、解析は 31,132。157 件は別論文。0.52% は全体ではなく 2,887 組のうち 15 組)
11. Huang et al. 2023: 確認
12. Chain-of-Verification: 確認(71.4 は factor+revise 版)
13. MCP-Universe: 修正(GPT-5 は 43.72%。44.16% は論文中に見つからない)

## 1. Self-MoA(arXiv 2502.00674)の主張は正しいか

### Takeaway
確認(数値は一致)。ただし 0.17% と 0.35% は「強さが混在した設定」ではなく、「各モデルが別々のサブタスクで強い、構成された混合タスク」で、Mixed-MoA の 2 つの構成が Self-MoA(dddddd)をわずかに上回った差である。単一の最強モデルを繰り返しサンプリングする Self-MoA が Mixed-MoA を上回る、という主旨は原典どおり。

### Cited Findings
- 書誌: "Rethinking Mixture-of-Agents: Is Mixing Different Large Language Models Beneficial?" Wenzhe Li*, Yong Lin*, Mengzhou Xia, Chi Jin(Princeton University)。arXiv 2025-02-02(v1 のみ、cs.CL)。abs ページと PDF に学会・ジャーナル名の記載なし(venue は不明) — [arXiv abs](https://arxiv.org/abs/2502.00674) / [PDF](https://arxiv.org/pdf/2502.00674)
- abstract 原文: "Self-MoA outperforms standard MoA that mixes different LLMs in a large number of scenarios: Self-MoA achieves 6.6% improvement over MoA on the AlpacaEval 2.0 benchmark, and an average of 3.8% improvement across various benchmarks, including MMLU, CRUX, and MATH." また "mixing different LLMs often lowers the average quality of the models." — [arXiv abs](https://arxiv.org/abs/2502.00674)
- 6.6 の中身(Table 1): 6 モデル構成の 2-layer MoA(Mixed-MoA)が LC win rate 59.1、2-Layer Self-MoA + WizardLM が 65.7(差 6.6 ポイント)。Qwen1.5-110B-Chat を aggregator として使用。Self-MoA は WizardLM-2-8x22B から 6 出力をサンプリング。個別モデルは WizardLM-2-8x22B 53.1、Qwen1.5-110B-Chat 43.9 など — [PDF](https://arxiv.org/pdf/2502.00674)
- 0.17% / 0.35% の原文(Introduction): "even in a constructed mixture task tailored for Mixed-MoA where each individual model excels in a specific subtask, only two Mixed-MoA strategies slightly outperform Self-MoA by 0.17% and 0.35%." — [PDF](https://arxiv.org/pdf/2502.00674)
- 上の数値の出どころ(Table 6 と本文): Mixed-MoA の mmdddd が 59.86、mmmddd が 60.04、Self-MoA の dddddd が 59.69。差はそれぞれ 0.17 と 0.35(ポイント)。混合タスクは MMLU・CRUX・MATH を均等に混ぜたもの(i=Qwen2-7B-Instruct が MMLU に、d=DeepSeek-Coder-V2-Lite-Instruct が CRUX に、m=Qwen2-Math-7B-Instruct が MATH に強い)。著者の評価は "Given the reported small margin, we argue that Self-MoA is still a very competitive baseline under this setting" — [PDF](https://arxiv.org/pdf/2502.00674)
- 同じ表で、サンプルの出所が分かる前提の Self-MoA(6×TaskBest)は 62.73、TaskBest を aggregator にした場合は 63.81 で、Mixed-MoA の最高(60.04)を上回る。本文は "Self-MoA with TaskBest models achieve an average of 3.8% improvement" と述べる — [PDF](https://arxiv.org/pdf/2502.00674)
- 品質が近い 2 モデルの MMLU 実験(Table 7): Mixed-MoA(iiilll)70.73、Llama-3.1-8B-Instruct 6 本の Self-MoA(llllll)71.27、Qwen2-7B-Instruct 6 本の Self-MoA(iiiiii)69.01 — [PDF](https://arxiv.org/pdf/2502.00674)
- 試験モデル: WizardLM-2-8x22B, Qwen1.5-110B-Chat, Qwen1.5-72B-Chat, LLaMA-3-70B-Instruct, Mixtral-8x22B-Instruct-v0.1, dbrx-instruct, gemma-2-9b-it-WPO-HB, gemma-2-9b-it-SimPO, Qwen2-7B-Instruct, Qwen2-Math-7B-Instruct, DeepSeek-Coder-V2-Lite-Instruct, Llama-3.1-8B-Instruct — [PDF](https://arxiv.org/pdf/2502.00674)

### Inferences
- 「混合が勝った」と書くなら、勝った 2 構成だけが対象で、差は平均精度でそれぞれ 0.17 と 0.35 ポイントであり、しかも別々の得意を持つ小型モデルを意図的に組んだ設定である。「強さがばらばらの設定」とは書かない方が原典に忠実である。
- Self-MoA の優位は主に AlpacaEval 2.0 と単一タスクの結果。Mixed-MoA が有利になりうる条件(品質が近く、モデル間の多様性が大きい)も著者自身が示している。

### Gaps
- 査読を経た venue は arXiv ページ上で確認できなかった(v1 のみ)。

## 2. Mixture-of-Agents(arXiv 2406.04692)の見出し数値と「異種混合が効く」主張

### Takeaway
確認。オープンソースモデルのみの 3 層 MoA が AlpacaEval 2.0 の LC win rate で 65.1%(GPT-4 Omni は 57.5%)。提案論文自身が「異種 LLM の方が同一 LLM の複数サンプルより良い」と報告している(Table 3)。ただし Self-MoA 論文(項目 1)はこの優位が品質低下を伴う混合に依存すると反論している。

### Cited Findings
- 書誌: "Mixture-of-Agents Enhances Large Language Model Capabilities" Junlin Wang, Jue Wang, Ben Athiwaratkun, Ce Zhang, James Zou(Duke University, Together AI ほか)。arXiv 2024-06-07(v1、cs.CL)。venue の記載なし — [arXiv abs](https://arxiv.org/abs/2406.04692) / [PDF](https://arxiv.org/pdf/2406.04692)
- abstract 原文: "MoA models achieves state-of-art performance on AlpacaEval 2.0, MT-Bench and FLASK, surpassing GPT-4 Omni. For example, our MoA using only open-source LLMs is the leader of AlpacaEval 2.0 by a substantial gap, achieving a score of 65.1% compared to 57.5% by GPT-4 Omni." — [arXiv abs](https://arxiv.org/abs/2406.04692)
- AlpacaEval 2.0(Table 2a, LC win rate / win rate): MoA w/ GPT-4o 65.7±0.7 / 78.7±0.2、MoA 65.1±0.6 / 59.8±0.3、MoA-Lite 59.3±0.2 / 57.0±0.7、GPT-4 Omni (05/13) 57.5 / 51.3、GPT-4 Turbo (04/09) 55.0 / 46.1。本文は "7.6% absolute improvement from 57.5% (GPT-4o) to 65.1% (MoA)"、MoA-Lite は "59.3%" で +1.8 と述べる — [PDF](https://arxiv.org/pdf/2406.04692)
- 論文内の食い違い: Introduction には "a new SOTA win rate of 65.8% on AlpacaEval 2.0" とあり、abstract と Table 2 の 65.1%(および MoA w/ GPT-4o の 65.7%)と一致しない — [PDF](https://arxiv.org/pdf/2406.04692)
- MT-Bench(Table 2b, 平均): MoA w/ GPT-4o 9.40±0.06、GPT-4 Turbo 9.31、MoA 9.25±0.10、GPT-4 Preview 9.20、GPT-4 Omni 9.19、MoA-Lite 9.18±0.09。本文は "improvements over the individual models on the MT-Bench are relatively incremental, this is understandable given that current models already perform exceptionally well on this benchmark" と述べる(差は小さい) — [PDF](https://arxiv.org/pdf/2406.04692)
- 使用モデル(既定の MoA): Qwen1.5-110B-Chat(最終層 aggregator)、Qwen1.5-72B-Chat、WizardLM-8x22B、LLaMA-3-70B-Instruct、Mixtral-8x22B-v0.1、dbrx-instruct。3 層、各層同じモデル集合。MoA w/ GPT-4o は最終 aggregator を GPT-4o にした派生。MoA-Lite は 2 層で aggregator が Qwen1.5-72B-Chat — [PDF](https://arxiv.org/pdf/2406.04692)
- 異種混合の効果(Table 3, AlpacaEval 2.0 LC win rate, aggregator は Qwen1.5-110B-Chat, 2 層): multiple-proposer / single-proposer = n=6: 61.3% / 56.7%、n=3: 58.0% / 56.1%、n=2: 58.8% / 54.5%、n=1: 47.8% / 47.8%。原文 "using multiple different LLMs consistently yielded better results." — [PDF](https://arxiv.org/pdf/2406.04692)
- 対立する論点: Self-MoA 論文は「最強モデルの繰り返しサンプリングの方が、同じ設定で 6.6 ポイント高い」と報告 — [Self-MoA PDF](https://arxiv.org/pdf/2502.00674)

### Inferences
- MoA 論文の single-proposer は「n 個の応答を同一 LLM から温度 0.7 で生成」としか書かれておらず、最強モデルを選んだ比較かどうかは本文から読み取れない。Self-MoA 論文との結論の差はここに由来する可能性がある(推測)。

### Gaps
- venue は abs ページに記載なし。MT-Bench の改善幅は小さい。MoA の single-proposer にどのモデルを使ったかは未確認。

## 3. "Debate or Vote"(arXiv 2508.17536): 多数決は議論と同程度か

### Takeaway
確認。多数決だけでマルチエージェント議論(MAD)の改善の大部分を説明できる。理論面では議論が信念の martingale を作るため、議論だけでは期待正答率は上がらない。

### Cited Findings
- 書誌: "Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?" Hyeong Kyu Choi, Xiaojin Zhu, Sharon Li。arXiv 2025-08-24。コメント欄: "NeurIPS 2025 Spotlight" — [arXiv abs](https://arxiv.org/abs/2508.17536) / [PDF](https://arxiv.org/pdf/2508.17536)
- abstract 原文: "we find that Majority Voting alone accounts for most of the performance gains typically attributed to MAD." / "debate alone does not improve expected correctness" / "simple ensembling methods remain strong and more reliable alternatives in many practical settings." — [arXiv abs](https://arxiv.org/abs/2508.17536)
- 本文: "while MAD consistently outperforms the single-agent baseline, it does not reliably surpass the much simpler majority voting strategy. Notably, in most cases, majority voting performs on par with MAD." 設定はエージェント 5 体、2・3・5 ラウンドの議論 — [PDF](https://arxiv.org/pdf/2508.17536)
- 試験モデル: Qwen2.5-7B-Instruct と Llama3.1-8B-Instruct(主比較)、より大きい Qwen2.5-32B-Instruct(第 6 節、GSM8K と HellaSwag)、付録で GPT-4(3 エージェント、4 ベンチマーク)。ベンチマーク: Arithmetics, GSM8K, MMLU Pro Medicine, MMLU Formal Logic, HellaSwag, CommonsenseQA, HH-RLHF — [PDF](https://arxiv.org/pdf/2508.17536)
- 理論の限界: "our theoretical framework relies on the assumption of agent homogeneity and may not directly generalize to heterogeneous settings." — [PDF](https://arxiv.org/pdf/2508.17536)
- 介入すれば議論は改善できる: "targeted interventions, by biasing the belief update toward correction, can meaningfully enhance debate effectiveness" — [arXiv abs](https://arxiv.org/abs/2508.17536)

### Inferences
- 「議論は無意味」ではなく、「単純な議論は多数決の上乗せをほとんど生まない」と読むのが正確。異種モデルへの適用は理論の対象外。

### Gaps
- なし(数値の細部は Table 1 にあるが、主張の確認には十分)。

## 4. "Talk Isn't Always Cheap"(arXiv 2509.05396): 議論は精度を下げうるか、特に異種 LLM で

### Takeaway
確認。ただし低下は異種構成に限らず、同一モデル 3 体の構成でも複数の指標で起きている。論文自身の記述は「議論は有害になりうる、特に異種エージェントで」。

### Cited Findings
- 書誌: "Talk Isn't Always Cheap: Understanding Failure Modes in Multi-Agent Debate" Andrea Wynn, Harsh Satija, Gillian Hadfield。arXiv 2025-09-05。コメント欄: "ICML MAS Workshop 2025"(ワークショップ論文) — [arXiv abs](https://arxiv.org/abs/2509.05396) / [PDF](https://arxiv.org/pdf/2509.05396)
- abstract 原文: "debate can lead to a decrease in accuracy over time - even in settings where stronger (i.e., more capable) models outnumber their weaker counterparts. Our analysis reveals that models frequently shift from correct to incorrect answers in response to peer reasoning, favoring agreement over challenging flawed reasoning." — [arXiv abs](https://arxiv.org/abs/2509.05396)
- 本文: "debate can sometimes harm group performance, particularly with heterogeneous LLM agents engaged in debate." — [PDF](https://arxiv.org/pdf/2509.05396)
- 試験モデル: GPT-4o-mini, Llama-3.1-8B-Instruct, Mistral-7B-Instruct-v0.2。データセット: CommonsenseQA, MMLU, GSM8K。100 サンプル、5 シード — [PDF](https://arxiv.org/pdf/2509.05396)
- 単体精度(Table 1 上部、CSQA / MMLU / GSM8K): GPT-4o-mini 74.8 / 82.6 / 93.2、Llama-3.1-8B 57.0 / 55.6 / 76.4、Mistral-7B 41.6 / 34.0 / 34.2 — [PDF](https://arxiv.org/pdf/2509.05396)
- 異種 2+1 構成の例(Table 1, 議論なしの多数決 → 議論後): 2 モデルの混成で MMLU 40.0 → 28.0(−12.0)、CSQA 53.4 → 46.8(−6.6)。2:1 構成で別の行は MMLU 51.8 → 43.6(−8.2)、GSM8K 82.6 → 75.8(−6.8)。モデルの記号は PDF テキストで欠落しており、どのモデルの組かは表からは抽出できなかった。一方、異種でも向上する行がある(例: MMLU 65.0 → 68.0、GSM8K 88.4 → 92.8) — [PDF](https://arxiv.org/pdf/2509.05396)
- 同一モデル 3 体の行でも低下がある(Table 1 の 3× 行。単体精度との対応からモデルを推定): 3×Mistral 相当の行で CSQA 44.4 → 39.4、MMLU 33.6 → 24.4(−9.2)。3×Llama 相当の行で CSQA 63.0 → 58.6、MMLU 61.6 → 57.8、GSM8K 87.6 → 84.2。3×GPT 相当の行はほぼ横ばい(CSQA 75.6 → 74.8、MMLU 81.4 → 82.2) — [PDF](https://arxiv.org/pdf/2509.05396)
- CSQA について本文は "debate always harms performance"(Table 1 のすべての行で低下)と述べる — [PDF](https://arxiv.org/pdf/2509.05396)

### Inferences
- 「特に異種で」は論文自身の強調だが、データ上は同一モデル群でも低下する行がある。異種に限った現象とは書かない方が安全。同一モデルの行のモデル特定は表の並びからの推定である。

### Gaps
- 表中のモデル記号が PDF 抽出で欠落したため、異種の行ごとの組み合わせは特定できていない。ワークショップ論文であり、査読の水準は主会議より低い可能性がある。

## 5. Cross-model review 研究(arXiv 2610.01471)

### Takeaway
数値は原典にあるが、いずれも条件付きで、主張の書き方には修正が必要である。(a) F1 は「有意差なし」だが同等性は示されていない。(b) Jaccard 41.2% は CCR と XMR-GPT-R の run 1 同士 1 組の値で、他の組では 36.5% や 46.1%。(c) 56.7% vs 42.7% は run 1 の集合レベル recall(150 件中 85 件 vs 64 件)で、トップ級のクロスモデル 2 回との比較では有意でなく、モデルの違いとレビュアーの能力が分離されていない。(d) 第 3 レビュアーの +1.3 点は run 1 の 3 モデル union(58.0%)対 2 モデル union(56.7%)の差。単独著者のプレプリントである。

### Cited Findings
- 書誌: "When Does a Second Model Help? Cross-Model Review in LLM Verification" Tae-Eun Song(単独著者)。arXiv 2026-10-01、abs ページは v2 の内容(コメント: "16 pages, 2 figures, 7 tables. Follow-up to arXiv:2603.12123 and arXiv:2603.21454. v2: corrects two condition labels in Table 1 ... Numbers unchanged except removed B5 percentages")。venue の記載なし。"Records, artifacts, and scripts are available from the author on request." — [arXiv abs](https://arxiv.org/abs/2610.01471) / [PDF](https://arxiv.org/pdf/2610.01471)
- 実験設計: 30 件の成果物、計画的に埋め込んだ誤り 150 件、10 のレビュー条件、900 回のレビューセッション。成果物の生成は Claude Opus 4.6。同一モデルレビュー(CCR)は Claude Opus 4.6 の新規セッション(成果物のみを見る)。クロスモデル(XMR)は GPT-5.4(top-tier)、Gemini 2.5 Pro、Gemini 2.5 Flash。abstract は "three reviewer models from two developers" と記す — [PDF](https://arxiv.org/pdf/2610.01471)
- abstract 原文(F1): "a top-tier cross-model reviewer is not significantly different in F1 from same-model review in a fresh session (CCR), which does not establish equivalence" — [arXiv abs](https://arxiv.org/abs/2610.01471)
- F1(Table 2, %): XMR-GPT 32.3、XMR-GPT-R 32.1、XMR-GePro-R 29.0、CCR 28.6、SR 27.1、XMR-Ge-R 27.0、XMR-GePro 26.8、XMR-Ge 24.0、SA 23.8、SR2 21.7。XMR-GPT と CCR の差は Holm 補正後 p=1.00(run 1 の対応 t 検定は p=0.478)。本文 "without an equivalence test, this is not evidence that the two are equal." — [PDF](https://arxiv.org/pdf/2610.01471)
- 軽量クロスモデルは優位なし: "A lightweight cross-model reviewer scores no higher than same-model review."(abstract) — [arXiv abs](https://arxiv.org/abs/2610.01471)
- Jaccard 41.2%: abstract は "the two find partly different errors (Jaccard 41.2%)"。本文では「CCR と XMR-GPT-R の Jaccard は 41.2%(いずれかが見つけた 85 件のうち両方が見つけたのが 35 件)」で、run 1 同士の集合の値。全 run の組を使った重なり(§5.3)は、同一条件内で CCR 52.2%、XMR-GPT 59.3%、XMR-Ge 55.1%、条件間で CCR vs XMR-GPT 46.1%、CCR vs XMR-Ge 36.5%、CCR vs SR 59.9%。本文: "Within-model session pairs share 52–62% of findings, while cross-model pairs share 37–46%." — [PDF](https://arxiv.org/pdf/2610.01471)
- 56.7% vs 42.7%: abstract 原文 "at two review calls, one CCR plus one cross-model review matches more planted errors than two CCR reviews (56.7% vs. 42.7%; Holm-adjusted p=.006), but not significantly more than two reviews by the top-tier cross-model reviewer, so model difference and reviewer capability are not separated." 本文では run 1 の集合レベルで 85/150 vs 64/150、14.0 ポイント差。3 回の run 全体では、混成 union が 44.7–56.7%、CCR のみ union が 30.0–42.7%("reused runs, not independent replications")。2 回とも XMR-GPT-R の場合との比較(29 件、失敗セッションなし)は 76/145 vs 82/145 で、混成が 4.1 ポイント下回り、調整後 p=.184 — [arXiv abs](https://arxiv.org/abs/2610.01471) / [PDF](https://arxiv.org/pdf/2610.01471)
- 第 3 レビュアー(付録 G.1): "In Experiment A, the three-model union (CCR ∪ XMR-GPT-R ∪ XMR-GePro-R) reaches 58.0% recall (run 1), only 1.3pp over the two-model union (56.7%). In this setting, a third reviewer adds little." — [PDF](https://arxiv.org/pdf/2610.01471)
- 分野別: コード成果物では CCR の F1 が XMR-GPT より高い(40.7% vs 37.2%。カテゴリ別の逆転、§5.4) — [PDF](https://arxiv.org/pdf/2610.01471)
- 著者が述べる限界: 一部の同一モデルのベースライン記録は host セッションが転記したもので、未編集の出力か確認できない。ID が 2610 番台のため、本調査時点(2026-12)から約 2 か月前の新しいプレプリントで、第三者による追試は確認していない — [PDF](https://arxiv.org/pdf/2610.01471)

### Inferences
- 「別モデルでレビューすると別の誤りが見つかる(補完性)」は支持されるが、「別モデルの方が良い」「別モデルでなければならない」は支持されない。F1 に差はなく、混成の優位はトップ級モデル 2 回との比較で消える。
- 生成モデルと CCR が同じ Claude Opus 4.6 である点、単独著者・未査読・データは請求制である点は、引用時に添えるべき留保である。

### Gaps
- 査読の有無・venue は不明(arXiv に記載なし)。第三者の追試は見つかっていない。

## 6. Tran & Kiela(arXiv 2604.02460): 推論トークンを揃えると単一エージェントが同等以上か

### Takeaway
確認。ただし対象はマルチホップ推論タスク(FRAMES と MuSiQue)に限られ、"Preprint. Under review." の段階。理論面では、単一エージェントの文脈利用が劣化する場合や計算量を増やした場合に MAS が競争力を持つとも述べている。

### Cited Findings
- 書誌: "Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets" Dat Tran, Douwe Kiela(Stanford University)。arXiv 2026-04-02。PDF 冒頭は "Preprint. Under review." — [arXiv abs](https://arxiv.org/abs/2604.02460) / [PDF](https://arxiv.org/pdf/2604.02460)
- abstract 原文: "We find that SAS consistently match or outperform MAS on multi-hop reasoning tasks when reasoning tokens are held constant." / "many reported advantages of multi-agent systems are better explained by unaccounted computation and context effects rather than inherent architectural benefits" — [arXiv abs](https://arxiv.org/abs/2604.02460)
- 本文: "under matched thinking token budgets (except for very small budgets, which essentially do not produce any reasoning), SAS is the strongest default architecture for multi-hop reasoning ... SAS is the best-performing system or statistically indistinguishable from the best for all budgets except the lowest one (100 tokens)." SAS は MAS 各種より思考トークンも大幅に少ない — [PDF](https://arxiv.org/pdf/2604.02460)
- 試験モデル: Qwen3-30B-A3B, DeepSeek-R1-Distill-Llama-70B, Gemini-2.5-Flash, Gemini-2.5-Pro。データセット: FRAMES, MuSiQue(4-hop) — [PDF](https://arxiv.org/pdf/2604.02460)
- MAS が競争力を持つ条件(理論の予測): "when a single agent's effective context utilization is degraded, or when more compute is expended" — [arXiv abs](https://arxiv.org/abs/2604.02460)
- 測定上の注意: "We identify significant artifacts in API-based budget control (particularly in Gemini 2.5) and in standard benchmarks, both of which can inflate apparent gains from MAS." — [arXiv abs](https://arxiv.org/abs/2604.02460)

### Inferences
- 「MAS は無意味」とは言えず、「計算量を揃えない比較は MAS に有利に偏る」が正確な要約。コーディングや計画など他のタスクへの一般化は原典では検証されていない。

### Gaps
- 査読結果は未確認(under review)。

## 7. MAST「Why Do Multi-Agent LLM Systems Fail?」(arXiv 2503.13657): 3 カテゴリ 14 の失敗モード

### Takeaway
確認。14 の失敗モードが 3 カテゴリに分類される。カテゴリ別の出現割合は 41.8% / 36.9% / 21.3%(図の表記)。

### Cited Findings
- 書誌: "Why Do Multi-Agent LLM Systems Fail?" Mert Cemri, Melissa Z. Pan, Shuyi Yang, Lakshya A. Agrawal, Bhavya Chopra, Rishabh Tiwari, Kurt Keutzer, Aditya Parameswaran, Dan Klein, Kannan Ramchandran, Matei Zaharia, Joseph E. Gonzalez。arXiv 2025-03-17(v3)。PDF に "39th Conference on Neural Information Processing Systems (NeurIPS 2025) Track on Datasets and Benchmarks" — [arXiv abs](https://arxiv.org/abs/2503.13657) / [PDF](https://arxiv.org/pdf/2503.13657)
- abstract 原文: "This process identifies 14 unique modes, clustered into 3 categories: (i) system design issues, (ii) inter-agent misalignment, and (iii) task verification." 方法: 150 トレースを専門家が注釈して MAST を作成(κ=0.88)、MAST-Data は 7 つの MAS フレームワークから 1600+ トレース — [arXiv abs](https://arxiv.org/abs/2503.13657)
- 内訳: FC1 システム設計の問題 FM-1.1〜1.5(5 件: 仕様違反、役割違反、ステップ繰り返し、会話履歴の喪失、終了条件の不認識)。FC2 エージェント間のずれ FM-2.1〜2.6(6 件: 会話リセット、確認を求めない、タスクの逸脱、情報の抱え込み、他エージェントの入力の無視、推論と行動の不一致)。FC3 タスク検証 FM-3.1〜3.3(3 件: 早期終了、検証なし/不完全、誤った検証)— [PDF](https://arxiv.org/pdf/2503.13657)
- カテゴリ別の割合(図表): System Design Issues 41.8%、Inter-Agent Misalignment 36.9%、Task Verification 21.3% — [PDF](https://arxiv.org/pdf/2503.13657)
- 分析対象モデル: GPT4, Claude 3, Qwen2.5, CodeLlama。タスクは coding, math, general agent — [arXiv abs](https://arxiv.org/abs/2503.13657)

### Inferences
- 検証関連(FC3)が約 2 割を占める点は、検証層を設計に入れる根拠になりうる(推測。割合の分母定義は本調査では詳細確認していない)。

### Gaps
- カテゴリ別割合の分母(失敗トレース全体に対する割合か)は図の説明まで確認していない。

## 8. Google「Towards a Science of Scaling Agent Systems」(arXiv 2512.08296)

### Takeaway
確認。ただし表現に修正が必要である。+80.8%(「+81%」はその丸め)は Finance Agent での Centralized 構成の、単一エージェントに対する相対変化。「39〜70% の低下」は逐次計画タスク PlanCraft 1 ベンチマークの 4 構成の範囲(−39.1% 〜 −70.0%)で、「逐次タスク全般」の値ではない。

### Cited Findings
- 書誌: "Towards a Science of Scaling Agent Systems" Yubin Kim, Ken Gu, Chanwoo Park, Chunjong Park, Samuel Schmidgall, A. Ali Heydari, Zhihan Zhang, Yuchen Zhuang, Yun Liu, Mark Malhotra, Paul Pu Liang ほか(Google Research, Google DeepMind, MIT)。arXiv 2025-12-09。venue の記載なし — [arXiv abs](https://arxiv.org/abs/2512.08296) / [PDF](https://arxiv.org/pdf/2512.08296)
- abstract 原文: "Relative performance change compared to single-agent baseline ranges from +80.8% on decomposable financial reasoning to -70.0% on sequential planning, demonstrating that architecture-task alignment determines collaborative success." 規模: 6 つのエージェント系ベンチマーク、5 つのアーキテクチャ(単一 + Independent/Centralized/Decentralized/Hybrid)、3 つの LLM ファミリー、260 構成。 — [arXiv abs](https://arxiv.org/abs/2512.08296)
- +80.8% の中身: "On Finance Agent, MAS achieve substantial improvements: Centralized reaches +80.8% (mean 0.631 vs. SAS 0.349), Decentralized achieves +74.5% (0.609), and Hybrid reaches +73.1% (0.604)." 本文は Finance Agent の性質を "parallelizable subtask structure" と説明 — [PDF](https://arxiv.org/pdf/2512.08296)
- −39〜−70% の中身: "PlanCraft exhibits universal performance degradation across all multi-agent architectures. Centralized declines to −50.3% (0.282 vs. SAS 0.568), Decentralized to −41.5% (0.332), Hybrid to −39.1% (0.346), and Independent to −70.0% (0.170)." Introduction は "all multi-agent variants universally degrade performance on tasks requiring sequential constraint satisfaction (planning: −39% to −70%)" — [PDF](https://arxiv.org/pdf/2512.08296)
- 他ベンチマーク: BrowseComp-Plus は Decentralized +9.2%、Centralized +0.2%、Independent は約 −35%。Workbench は −11〜+6%程度。SWE-bench Verified は全 MAS で軽微な低下(−15% 付近まで)— [PDF](https://arxiv.org/pdf/2512.08296)
- その他の主要知見(abstract): 単一エージェントの基準性能が一定値を超えると調整の効果は逓減する(本文: 単一エージェント精度が約 45% を超えるタスクで負の効果、β=−0.236, p=0.004)。ツール依存の強いタスクで MAS のオーバーヘッドが大きい。中央集権的な検証を持たない構成は誤りを伝播させやすい(Independent は誤りを 17.2 倍に増幅、Centralized は 4.4 倍)。held-out 構成の 87% で最良アーキテクチャを予測 — [arXiv abs](https://arxiv.org/abs/2512.08296) / [PDF](https://arxiv.org/pdf/2512.08296)
- 試験モデル: OpenAI(GPT-5, GPT-5-mini, GPT-5-nano)、Google(Gemini 2.0 Flash, 2.5 Flash, 2.5 Pro)、Anthropic(Claude Sonnet 3.7, 4, 4.5)。ベンチマーク: BrowseComp-Plus, Finance-Agent, PlanCraft, Workbench, SWE-bench Verified, Terminal-Bench — [PDF](https://arxiv.org/pdf/2512.08296)

### Inferences
- 「並列化できるタスクで効き、逐次タスクで劣化する」は論文の主旨に沿うが、逐次側の数値は PlanCraft 1 つに由来する。引用するときは「ベンチマーク名」と「相対変化率であって絶対ポイントではない」を添えるべき。

### Gaps
- venue は不明。+81% という表記は原典になく、+80.8% の丸めと解釈した。

## 9. SkillsBench(arXiv 2602.12670)

### Takeaway
v1(2026-02-13)では主張の数値がほぼそのまま確認できる。ただしこれは旧版であり、最新の v4(2026-06-14)では対象タスク数・モデル構成・数値が全面的に更新されている(+16.6 ポイント、87 タスク、13/87 が負、自己生成スキルは −8.1〜−11.5 ポイント)。どの版の数値かを明記すべきである。

### Cited Findings
- 書誌: "SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks" Xiangyi Li, Wenbo Chen, Yimin Liu ほか多数(最新版の先頭著者は Xiangyi Li, Yimin Liu, Wenbo Chen, Bingran You, ...)。arXiv 2026-02-13 提出、2026-06-14 に v4 へ改訂。v1 の PDF は "Preprint. February 16, 2026."。venue の記載なし — [v1 abs](https://arxiv.org/abs/2602.12670v1) / [最新 abs](https://arxiv.org/abs/2602.12670) / [v1 PDF](https://arxiv.org/pdf/2602.12670v1)
- v1 abstract 原文: "a benchmark of 86 tasks across 11 domains ... We test 7 agent-model configurations over 7,308 trajectories. Curated Skills raise average pass rate by 16.2 percentage points(pp), but effects vary widely by domain (+4.5pp for Software Engineering to +51.9pp for Healthcare) and 16 of 84 tasks show negative deltas. Self-generated Skills provide no benefit on average ... Focused Skills with 2--3 modules outperform comprehensive documentation, and smaller models with Skills can match larger models without them." — [v1 abs](https://arxiv.org/abs/2602.12670v1)
- v1 本文: Finding 3 "models achieve –1.3pp on average compared to the no-Skills baseline"(Opus 4.6 は +1.4pp、Codex+GPT-5.2 は −5.6pp)。付録 Table 10 の平均行も −1.3、本文の Table 3 の平均行は −1.8(同じ論文内で −1.3 と −1.8 の表記が混在)。キュレート済みスキルの平均は 24.3% → 40.6%(+16.2) — [v1 PDF](https://arxiv.org/pdf/2602.12670v1)
- v1 のドメイン別(Table 4): Healthcare +51.9、Manufacturing +41.9、Cybersecurity +23.2、Natural Science +21.9、Energy +17.9、Office & White Collar +17.8、Finance +15.1、Media & Content Production +13.9、Robotics +7.0、Mathematics +6.0、Software Engineering +4.5 — [v1 PDF](https://arxiv.org/pdf/2602.12670v1)
- v1 の「16 of 84」: "Despite positive domain-level aggregates, 16 of 84 tasks show negative performance." 付録には別の統計として "16 of 84 evaluated tasks (19%) have a 0% pass rate across all models and conditions" もあり、同じ数字が別の意味で出てくるので混同に注意。abstract は 86 タスク、本文は 84 タスクと数が一致しない — [v1 PDF](https://arxiv.org/pdf/2602.12670v1)
- v1 の「2–3 モジュール」: 本文の Table 5 は「スキル数」別で、1 件 +17.8、2–3 件 +18.6、4 件以上 +5.9(Finding 5: "2–3 Skills are optimal")。Table 6 はスキルの複雑さ別で、Detailed +18.8、Compact +17.1、Standard +10.1、Comprehensive −2.9(Finding 6)。abstract の "2--3 modules" は本文では "2–3 Skills" と書かれている — [v1 PDF](https://arxiv.org/pdf/2602.12670v1)
- v1 の試験構成: Claude Code(Opus 4.5, Opus 4.6, Sonnet 4.5, Haiku 4.5)、Gemini CLI(Gemini 3 Flash, Gemini 3 Pro)、Codex(GPT-5.2)。自己生成条件は Claude Code の 4 モデルと Codex の GPT-5.2 のみ(5 構成)— [v1 PDF](https://arxiv.org/pdf/2602.12670v1)
- 最新版(v4)の abstract 原文: "87 tasks across 8 domains ... 18 model-harness configurations. Curated Skills raise the average pass rate from 33.9% to 50.5% (+16.6 percentage points; 25.5% normalized gain), with configuration-level gains ranging from +4.1 to +25.7 pp. Focused Skills with at most three modules outperform larger or exhaustive bundles" — [最新 abs](https://arxiv.org/abs/2602.12670)
- 最新版(v4)本文: "13 of 87 tasks show negative Skills deltas"。自己生成スキルは 3 構成すべてで no-Skills を下回る(Claude Code + Opus 4.7 で −8.1pp、Codex + GPT-5.5 で −11.3pp、Gemini CLI + Gemini 3.1 Pro で −11.5pp)。キュレート済みは同じ構成で +18.2〜+24.8pp — [最新 PDF](https://arxiv.org/pdf/2602.12670)

### Inferences
- 主張の数値セット(+16.2 / +4.5〜+51.9 / 16 of 84 / −1.3 / 2–3 モジュール)は v1 のもので、現行版では +16.6 / 13 of 87 / −8.1〜−11.5 などに置き換わっている。引用するなら版を固定(v1)するか、最新版の数値に更新する必要がある。傾向(キュレートされたスキルは効く、自己生成は効かない、少数・焦点化が良い)は両版で一貫している。
- 「2–3 モジュール」は v1 の本文では「タスクに与えるスキルの個数 2–3」であり、1 つのスキルの内部モジュール数とは読めない。abstract の語と本文の語がずれている。

### Gaps
- v2・v3 の数値は確認していない(v1 と v4 のみ)。venue は不明。

## 10. スキルのセキュリティ研究: 42,447 件 / 26.1% / 157 件 / 0.52%

### Takeaway
修正が必要。主張は 3 本の別論文の数字を 1 つにまとめている。(a)「42,447 件をスキャンし 26.1% に脆弱性」は、収集 42,447 件のうち解析したのは 31,132 件で、26.1% はその 31,132 件に対する割合。(b)「悪意あるスキル 157 件」は別論文(98,380 件を解析)。(c) 0.52% は全 238,180 件の 0.52% ではなく、スキャナが検出した 2,887 の「スキル×リポジトリ」の組のうち 15 組。

### Cited Findings
- (a) 書誌: "Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale" Yi Liu, Weizhe Wang, Ruitao Feng, Yao Zhang, Guangquan Xu, Gelei Deng, Yuekang Li, Leo Zhang。arXiv 2026-01-15。venue の記載なし(PDF に ACM 形式のプレースホルダ DOI) — [arXiv abs](https://arxiv.org/abs/2601.10338) / [PDF](https://arxiv.org/pdf/2601.10338)
- (a) abstract 原文: "collecting 42,447 skills from two major marketplaces and systematically analyzing 31,132 using SkillScan ... 26.1% of skills contain at least one vulnerability, spanning 14 distinct patterns across four categories ... 5.2% of skills exhibit high-severity patterns strongly suggesting malicious intent. ... skills bundling executable scripts are 2.12x more likely to contain vulnerabilities than instruction-only skills" 検出器の性能は precision 86.7%、recall 82.5%。マーケットプレイスは skills.rest と skillsmp.com — [arXiv abs](https://arxiv.org/abs/2601.10338) / [PDF](https://arxiv.org/pdf/2601.10338)
- (b) 書誌: "\"Do Not Mention This to the User\": Detecting and Understanding Malicious Agent Skills in the Wild" Yi Liu, Zhihao Chen, Yanjun Zhang, Gelei Deng, Yuekang Li, Jianting Ning, Leo Yu Zhang。arXiv 2026-02-06。コメント欄: "Accepted to the 35th USENIX Security Symposium (USENIX Security 2026)" — [arXiv abs](https://arxiv.org/abs/2602.06547) / [PDF](https://arxiv.org/pdf/2602.06547)
- (b) abstract 原文: "systematic security analysis of 98,380 skills collected from two major registries ... we identify 157 skills exhibiting confirmed malicious behavior, encompassing 632 distinct vulnerabilities across 13 attack techniques ... Over half of all confirmed cases originate from a single threat actor ... registry maintainers removed all 157 (100%) of the reported skills." — [arXiv abs](https://arxiv.org/abs/2602.06547)
- (c) 書誌: "Context Matters: Repository-Aware Security Analysis of the Agent Skill Ecosystem" Florian Holzbauer, David Schmidt, Gabriel Gegenhuber, Sebastian Schrittwieser, Johanna Ullrich。arXiv 2026-03-17。コメント欄: "AgentSkills '26 Workshop: ACM Conference on AI and Agentic Systems (CAIS), Best Paper Award"(PDF ヘッダーは 2026-05-26, San José) — [arXiv abs](https://arxiv.org/abs/2603.16572) / [PDF](https://arxiv.org/pdf/2603.16572)
- (c) abstract 原文: "scanner reports from individual marketplaces classify up to 46.8% of skills as malicious ... We collect 238,180 unique skills from three major distribution platforms and GitHub ... only 0.52% remain suspicious after repository-aware analysis." — [arXiv abs](https://arxiv.org/abs/2603.16572)
- (c) 0.52% の分母: "Among 2,887 scanner-flagged skill and repository combinations, only 15 remain associated with suspicious repositories, corresponding to 0.52%." マーケットプレイス別の疑わしい割合は 46.8%(ClawHub)、23%(Skills.sh)、6%(SkillsDirectory)— [PDF](https://arxiv.org/pdf/2603.16572)
- 3 論文の関係: (a) の 5.2%(悪意を強く示唆)、(b) の 157 件(確認済み悪意)、(c) の 0.52%(文脈を考慮した後に残る疑わしい組)は、母集団・手法・定義が異なり、直接比較できない。(a)(b) は同じ研究グループ(Yi Liu, Gelei Deng, Yuekang Li ら)。

### Inferences
- 「脆弱性あり 26.1%」と「悪意あり 0.52%/157 件」は別の概念(脆弱なパターン vs. 悪意の確認)で、数字を並べると矛盾して見えるが矛盾ではない。ただしスキャナの偽陽性の大きさ(c)は、(a) の 26.1% が過大評価である可能性を示唆する(推測。(a) は LLM 分類を併用し、precision 86.7% と報告)。

### Gaps
- 元の主張が「42,447 件をスキャンして 157 件が悪意」と 1 本にまとまっていたのか、複数論文の混在なのかは確認できない。157 が出てくるのは (b) のみで、(a) には 157 の記載がない(grep で確認)。

## 11. Huang et al. 2023「Large Language Models Cannot Self-Correct Reasoning Yet」(arXiv 2310.01798)

### Takeaway
確認。外部フィードバック(oracle ラベルなど)なしの intrinsic self-correction は推論の精度を改善せず、多くの場合は低下する。oracle ラベルを使った先行研究の改善は、正解ラベルへの依存によるもの、という指摘が論文の核心。

### Cited Findings
- 書誌: Jie Huang, Xinyun Chen, Swaroop Mishra, Huaixiu Steven Zheng, Adams Wei Yu, Xinying Song, Denny Zhou。arXiv 2023-10-03。コメント欄: "ICLR 2024" — [arXiv abs](https://arxiv.org/abs/2310.01798) / [PDF](https://arxiv.org/pdf/2310.01798)
- abstract 原文: "In the context of reasoning, our research indicates that LLMs struggle to self-correct their responses without external feedback, and at times, their performance even degrades after self-correction." — [arXiv abs](https://arxiv.org/abs/2310.01798)
- 本文: "after self-correction, the accuracies of all models drop across all benchmarks." / "without the use of oracle labels, self-correction consistently results in a decrease in performance." — [PDF](https://arxiv.org/pdf/2310.01798)
- 数値(Table 3, intrinsic self-correction, GSM8K / CommonSenseQA / HotpotQA): GPT-3.5 標準プロンプト 75.9 / 75.8 / 26.0 → 2 回修正後 74.7 / 41.8 / 25.0。GPT-4 標準 95.5 / 82.0 / 49.0 → 2 回修正後 89.0 / 80.0 / 43.0 — [PDF](https://arxiv.org/pdf/2310.01798)
- oracle ラベル使用時(Table 2): GPT-3.5 は GSM8K 84.3、CSQA 89.7、HotpotQA 29.0、GPT-4 は 97.5 / 85.5 / 59.0 と大きく改善。ただし本文は "the results can only be regarded as indicative of an oracle's performance" と指摘 — [PDF](https://arxiv.org/pdf/2310.01798)
- 試験モデル: GPT-3.5-Turbo(gpt-3.5-turbo-0613)、GPT-4(2023/08/29 アクセス)、GPT-4-Turbo(gpt-4-1106-preview)、Llama-2-70b-chat。データセット: GSM8K, CommonSenseQA, HotpotQA — [PDF](https://arxiv.org/pdf/2310.01798)
- 低下の理由(GSM8K の GPT-3.5): 74.7% は最初の答えを維持し、変更する場合は正→誤の方が誤→正より多い。"LLMs cannot properly judge the correctness of their reasoning." — [PDF](https://arxiv.org/pdf/2310.01798)

### Inferences
- 結論は「推論タスクでの内的な自己修正」に限定される。事実性の検証など他のタスクや、外部ツール・別セッション・別モデルによる検証には直接当てはまらない。

### Gaps
- なし。

## 12. Chain-of-Verification(arXiv 2309.11495): Llama 65B で FACTSCORE 55.9 → 71.4

### Takeaway
確認。ただし 71.4 は CoVe の最良変種(factor+revise)で、few-shot の 55.9 との比較は長文生成(伝記の生成)タスクのもの。生成される事実の平均数は 16.6 から 12.3 に減っている。

### Cited Findings
- 書誌: "Chain-of-Verification Reduces Hallucination in Large Language Models" Shehzaad Dhuliawala, Mojtaba Komeili, Jing Xu, Roberta Raileanu, Xian Li, Asli Celikyilmaz, Jason Weston(Meta AI, ETH Zürich)。arXiv 2023-09-20。abs ページと PDF に venue の記載なし — [arXiv abs](https://arxiv.org/abs/2309.11495) / [PDF](https://arxiv.org/pdf/2309.11495)
- 数値(長文生成の表): Llama 65B few-shot 55.9(平均事実数 16.6)、CoVe (joint) 60.8(12.8)、CoVe (factored) 63.7(11.7)、CoVe (factor+revise) 71.4(12.3)。他の行: InstructGPT 41.1、ChatGPT 58.7、PerplexityAI(retrieval-based)61.6、Llama 2 70B Chat zero-shot 41.3 — [PDF](https://arxiv.org/pdf/2309.11495)
- 本文: "FACTSCORE increases 28% (55.9 → 71.4) from the few-shot baseline, with again only a relatively small reduction in average number of facts provided (16.6 → 12.3)." — [PDF](https://arxiv.org/pdf/2309.11495)
- 手法: 初期回答の作成、検証質問の計画、質問への独立した回答(他の回答に引きずられないように)、最終回答の生成。ベースモデルは Llama 65B(greedy decoding)— [arXiv abs](https://arxiv.org/abs/2309.11495) / [PDF](https://arxiv.org/pdf/2309.11495)

### Inferences
- 「検証質問を独立に答えさせる」点が、項目 11(同じ文脈での自己修正が効かない)との違いの要点と考えられる(推測)。
- 事実数が減っているので、FACTSCORE(精度)の上昇には「主張を減らして誤りを避ける」効果が含まれる可能性がある。

### Gaps
- venue は arXiv ページに記載なし。

## 13. MCP-Universe(arXiv 2508.14704): 最良モデル GPT-5 の成功率 44.16%

### Takeaway
修正。論文が報告する GPT-5 の成功率は 43.72%。44.16% は arXiv の論文(v1 のみ)に見つからなかった。

### Cited Findings
- 書誌: "MCP-Universe: Benchmarking Large Language Models with Real-World Model Context Protocol Servers" Ziyang Luo, Zhiqi Shen, Wenzhuo Yang, Zirui Zhao, Prathyusha Jwalapuram, Amrita Saha, Doyen Sahoo, Silvio Savarese, Caiming Xiong, Junnan Li(Salesforce AI Research)。arXiv 2025-08-20(v1 のみ)。venue の記載なし — [arXiv abs](https://arxiv.org/abs/2508.14704) / [PDF](https://arxiv.org/pdf/2508.14704)
- abstract 原文: "even SOTA models such as GPT-5 (43.72%), Grok-4 (33.33%) and Claude-4.0-Sonnet (29.44%) exhibit significant performance limitations." — [arXiv abs](https://arxiv.org/abs/2508.14704)
- 本文の表(Table 2 相当、SR / AE / AS): GPT-5 は SR 43.72、AE 60.23、AS 8.22。Grok-4 は 33.33 / 49.01 / 7.75、Claude-4.0-Sonnet は 29.44 / 50.61 / 7.46。分野別では GPT-5 が Location Navigation 33.33、Repository Management 30.30、Financial Analysis 67.50、3D Designing 52.63、Browser Automation 35.90、Web Searching 45.45 — [PDF](https://arxiv.org/pdf/2508.14704)
- 44.16% の検索: PDF 全文テキストで "44.16" および "44.1" は 0 件。リーダーボード等の更新値の可能性があるが、プロジェクトサイト mcp-universe.github.io には接続できず(接続エラー)、GitHub の README にも 43.72/44.16 の記載はなかった — [PDF](https://arxiv.org/pdf/2508.14704)
- 設計: 6 つの主要ドメイン、11 の MCP サーバー(Location Navigation, Repository Management, Financial Analysis, 3D Design, Browser Automation, Web Searching)。執行ベースの評価(format / static / dynamic evaluator)。"enterprise-level agents like Cursor cannot achieve better performance than standard ReAct frameworks"(本文では Cursor Agent 26.41% vs ReAct の Claude-4.0-Sonnet 29.44%) — [arXiv abs](https://arxiv.org/abs/2508.14704) / [PDF](https://arxiv.org/pdf/2508.14704)

### Inferences
- 44.16% は、43.72% の誤記か、論文より後に更新されたリーダーボード等の値のどちらかだが、後者は確認できていない。論文の数値として引用するなら 43.72% を使う。

### Gaps
- 44.16% の出典は特定できなかった(プロジェクトサイトが取得不能のため、リーダーボードの更新有無は不明)。
