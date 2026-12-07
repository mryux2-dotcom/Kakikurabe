# LLMのアイデア生成・多様性・評価に関する数値の原典検証（10件）

検証日: 2026-12-07。方法: arXivの抄録ページ（HTMLのメタデータ）と全文PDF（pdftotextで抽出）をcurlで取得して照合した。
判定の凡例: 確認 = 原典と一致 / 修正 = 原典は異なることを述べている（正しい数値を併記） / 確認不可 = 原典に到達できず検索結果の二次情報のみ。
到達できなかったホスト（プロキシが403を返した）: www.nature.com, papers.ssrn.com, pmc.ncbi.nlm.nih.gov, pubmed.ncbi.nlm.nih.gov, www.science.org, mackinstitute.wharton.upenn.edu, knowledge.wharton.upenn.edu, axios.com, api.crossref.org, ebi.ac.uk(Europe PMC), ore.exeter.ac.uk, discovery.ucl.ac.uk, psychologie.uzh.ch。WebFetchはarxiv.org・nature.com・PMCのいずれも名前解決に失敗した。取得したファイルは `/tmp/claude-0/s/227707196766/scratchpad/verify_ideas/` にある。

判定一覧（詳細は各節）:

| # | 主張 | 判定 |
|---|---|---|
| 1 | Si et al. 2024（アイデアの新規性・79名・53.3% vs 56.1%） | 確認（ただし「79名」はレビュー担当者の数、53.3%は「上位・下位25%」の2値分類での一致率という条件付き。実行可能性の差は有意ではない） |
| 2 | Ideation-Execution Gap（43名） | 確認（ただし新規性の逆転は統計的に有意ではない。有意なのは「事前→事後の低下幅」の差） |
| 3 | Meincke et al. 2024（CoTが最高多様性、人間群には及ばない） | 一部修正（抄録は "highest" だが本文は "one of the highest" / 「人間群に次ぐ2位」。CoTだけ別モデルで生成された。「人間群を下回る」は確認。わずかな差） |
| 4 | Verbalized Sampling（1.6-2.1x、強いモデルほど大きい） | 確認（指標は埋め込みベースの意味的多様性。大モデルの利得は小モデルの1.5-2倍） |
| 5 | Artificial Hivemind | 確認 |
| 6 | IDEAFix（SCAMPER/C-K/TRIZは新規性を確実に上げず、単純な指示が優位） | 一部修正（TRIZは対照より新規性が有意に高い。効果量は報告なし。「単純な指示が優位」は著者の仮説） |
| 7 | arXiv 2602.20408（persona+CoTが最高、人間超え） | 確認（ただし「人間超え」はアイデアのカテゴリ組合せ数など一部指標。総カテゴリ数は人間がわずかに上） |
| 8 | Meincke et al. 2025 NHB（45件中37件） | 確認不可（原典に到達できず。二次情報は一致） |
| 9 | Doshi & Hauser 2024 | 一部確認（arXiv版で確認。Science Advances版の本文・巻号は原典未取得） |
| 10 | MT-Bench 80%超 / Panickssery 自己認識と自己選好 | 確認（80%超は非同点票の条件。同点を含めると66%。自己選好の線形相関はファインチューニング実験での結果） |

## 1. Si, Yang, Hashimoto 2024「Can LLMs Generate Novel Research Ideas?」の数値

### Takeaway
抄録・本文とも主張とおり。LLMのアイデアは新規性で有意に高く（p<0.05）、実行可能性は「わずかに弱い」と評価された。レビュー担当は79名、最良のLLM評価器（Claude-3.5のペアワイズ）の一致率は53.3%で、人間同士の56.1%を下回った。

### Cited Findings
- 書誌: 論文名 "Can LLMs Generate Novel Research Ideas? A Large-Scale Human Study with 100+ NLP Researchers"。著者 Chenglei Si, Diyi Yang, Tatsunori Hashimoto（Stanford University）。arXiv 2024年9月6日投稿（v1のみ）。arXivページに掲載会議の記載なし（今回は会議名を原典で確認できていない）。 — [arXiv abs](https://arxiv.org/abs/2409.04109)
- 抄録の原文: "we find LLM-generated ideas are judged as more novel (p < 0.05) than human expert ideas while being judged slightly weaker on feasibility." — [arXiv abs](https://arxiv.org/abs/2409.04109)
- 参加者: アイデア執筆49名、レビュー79名（"we recruited N = 49 experts for writing ideas, and N = 79 experts for reviewing ideas. Note that 24 out of the 79 reviewers also participated in the idea writing"）。79名のうち72名が主要AI会議・論文誌のレビュー経験あり。条件は人間アイデア、AIアイデア、AIアイデア+人間再ランク（各49件）。 — [PDF](https://arxiv.org/pdf/2409.04109)
- 新規性スコア（1-10、レビュー単位, Test 1, Table 7）: 人間 4.84（n=119）、AI 5.64（n=109, p=0.00**）、AI+人間再ランク 5.81（n=109, p=0.00***）。アイデア単位（Test 2, n=49）でも AI 5.62 / 5.78 vs 人間 4.86 で p<0.05。3種の検定すべてでAIが新規性で優位。 — [PDF](https://arxiv.org/pdf/2409.04109)
- 実行可能性（Table 7）: 人間 6.61、AI 6.34、AI+再ランク 6.44。いずれも p=1.00 で有意差なし。本文は "AI ideas are judged as significantly better than human ideas in terms of novelty and excitement while being comparable on all other metrics" と述べる。つまり「わずかに低い」は平均値の方向であり、有意な差ではない。 — [PDF](https://arxiv.org/pdf/2409.04109)
- 一致率（Section 7.2, Table 11）: "Even the best LLM evaluator — our own Claude-3.5 pairwise ranker — only achieves an accuracy of 53.3%, lower than our inter-reviewer consistency of 56.1%." 他の評価器: GPT-4o Direct 50.0、GPT-4o Pairwise 45.0、Claude-3.5 Direct 51.7、"AI Scientist" Reviewer 43.3。参考値: ランダム 50.0、NeurIPS'21 66.0、ICLR'24 71.9。 — [PDF](https://arxiv.org/pdf/2409.04109)
- 一致率の測定条件: レビュー平均点で全アイデアの上位・下位25%をラベル化し、LLMの予測スコアの中央値を閾値にした均衡データでの精度。人間側の56.1%は、各アイデアのレビュアーを半分に分け、片方の上位・下位25%判定と他方の一致を測る方式。 — [PDF](https://arxiv.org/pdf/2409.04109)
- 使用モデル: アイデア生成エージェントのバックボーンは claude-3-5-sonnet-20240620。評価器の比較にGPT-4oとClaude-3.5。 — [PDF](https://arxiv.org/pdf/2409.04109)
- レビューと各指標の相関: 総合スコアは新規性(r=0.725)・興奮度(r=0.854)と強く相関し、実行可能性とはほぼ無相関(r<0.1)。 — [PDF](https://arxiv.org/pdf/2409.04109)

### Inferences
- 「約79名」は正確には「レビュー担当79名」。アイデア執筆の49名と混同しない方がよい。
- 53.3%と56.1%は「上位25%・下位25%のみを対象にした均衡2値分類」での数値であり、一般的な「人間との一致率」ではない。引用時は条件を併記する。

### Gaps
- 掲載会議名（ICLR 2025とされるが）はarXivページに記載がなく、今回の取得範囲では原典で確認していない。

## 2. 「Ideation-Execution Gap」研究（arXiv 2506.20803）

### Takeaway
43名の研究者が実行した結果、LLMアイデアの新規性などの評価は実行後に有意に大きく低下し、事前の差が縮小した。実行後の集計では人間アイデアが上回る指標が多いが、アイデア単位（N=43）では有意でない。

### Cited Findings
- 書誌: "The Ideation-Execution Gap: Execution Outcomes of LLM-Generated versus Human Research Ideas"。著者 Chenglei Si, Tatsunori Hashimoto, Diyi Yang。arXiv 2025年6月25日投稿（v1）。掲載会議の記載なし。 — [arXiv abs](https://arxiv.org/abs/2506.20803)
- 抄録の原文: "we conduct an execution study by recruiting 43 expert researchers to execute randomly-assigned ideas ... the scores of the LLM-generated ideas decrease significantly more than expert-written ideas on all evaluation metrics (novelty, excitement, effectiveness, and overall; p < 0.05), closing the gap between LLM and human ideas observed at the ideation stage. ... for many metrics there is a flip in rankings where human ideas score higher than LLM ideas." 各参加者は100時間超を費やし、4ページの短い論文を書いた。 — [arXiv abs](https://arxiv.org/abs/2506.20803)
- 事前→事後の変化（Table 5, FDR補正済み）: 人間アイデアの変化は 新規性 -0.010 / 興奮度 +0.078 / 有効性 -0.052 / 総合 -0.628。AIアイデアは -1.049 / -1.760 / -1.879 / -1.976。差(人間-AI)は 1.039 / 1.835 / 1.827 / 1.348（p = 0.025 / 0.001 / 0.003 / 0.004）。 — [PDF](https://arxiv.org/pdf/2506.20803)
- 平均スコア（Table 4, アイデア単位 人間19・AI24）: 新規性は実行前 人間4.912 vs AI5.778（p=0.035）、実行後 人間4.903 vs AI4.729（p=0.586）。興奮度は実行後 4.482 vs 3.896、有効性 4.782 vs 4.125、総合 3.968 vs 3.406。いずれもアイデア単位では有意でない。 — [PDF](https://arxiv.org/pdf/2506.20803)
- 本文の但し書き: "we see a case where the rankings flip, and AI ideas score below human ideas after execution on all metrics ... However, we note that such differences are not statistically significant due to the small sample size when treating each idea as an independent data point (N = 43)." 事前登録した仮説（実行後スコアに人間とAIで差がある）は検出力不足で確認できなかったと著者が認めている。 — [PDF](https://arxiv.org/pdf/2506.20803)
- レビュー単位（N=181, 片側t検定, Table 3）: 新規性は 人間4.93 vs AI4.73 で p=0.21（有意でない）。興奮度・有効性・soundness・総合は人間が有意に高い（p=0.01）。 — [PDF](https://arxiv.org/pdf/2506.20803)
- 使用モデル: AIアイデアは Claude-3.5-Sonnet ベースのエージェントが生成。実行者は平均103時間を費やした（人間アイデア112.6時間、AIアイデア93.7時間）。実行者の所属は40機関。 — [PDF](https://arxiv.org/pdf/2506.20803)

### Inferences
- 「新規性の優位が消えた」は正しいが、「逆転した」は点推定の向きであり統計的に支持されていない。正確な表現は「低下幅が有意に大きく、実行後の差は有意でなくなった」。

### Gaps
- 掲載会議は原典で確認できず。

## 3. Meincke, Mollick, Terwiesch「Prompting Diverse Ideas: Increasing AI Idea Variance」

### Takeaway
抄録は "Chain-of-Thought (CoT) prompting leads to the highest diversity of ideas of all prompts we evaluated and was able to come close to what is achieved by groups of human subjects" と述べ、主張の核は確認できる。ただし本文は「one of the highest」「人間群に次ぐ2位」と書いており、抄録より控えめ。CoTのみ別モデルで生成した点も留意。

### Cited Findings
- 書誌: "Prompting Diverse Ideas: Increasing AI Idea Variance"。著者 Lennart Meincke, Ethan R. Mollick, Christian Terwiesch（Wharton School, Working Paper）。arXiv投稿 2024年1月27日。査読付き掲載の記載なし。 — [arXiv abs](https://arxiv.org/abs/2402.01727)
- 抄録: "(3) Chain-of-Thought (CoT) prompting leads to the highest diversity of ideas of all prompts we evaluated and was able to come close to what is achieved by groups of human subjects. It also was capable of generating the highest number of unique ideas of any prompt we studied." — [arXiv abs](https://arxiv.org/abs/2402.01727)
- 本文の導入（異なる表現）: "CoT prompting leads to one of the highest diversity of the idea pools of all prompts we evaluated and was able to obtain a diversity nearly as high as groups of humans." 結果節: "the highest variance for ideas is still achieved by groups of students, with CoT coming in at a close second." — [PDF](https://arxiv.org/pdf/2402.01727)
- 数値（Table 2, コサイン類似度。低いほど多様）: 学生グループ 0.243、CoT (gpt4-1106-preview) 0.255、Creative Entrepreneur 0.348、Steve Jobs 0.368、ベースプロンプト 0.377、HBR記事 0.387、Cosine Information 0.432。GPT-4生成プールの範囲は "0.255 - 0.432"。比較したプロンプトは35種。 — [PDF](https://arxiv.org/pdf/2402.01727)
- ユニークなアイデア数: CoTで約4700、ベースで約3700（"from around 3700 for the base prompt to 4700"）。 — [PDF](https://arxiv.org/pdf/2402.01727)
- 使用モデルと交絡: "Unless otherwise stated, we used gpt4-0314"（temperature 0.7, top P 1.0）。CoTは gpt4-0314 の文脈長では実行できず gpt4-1106-preview で実行した（Appendix A）。ベースとCoTのモデルが異なる点は比較上の交絡になりうる。 — [PDF](https://arxiv.org/pdf/2402.01727)
- 課題領域: 50ドル未満の大学生向け新製品。人間側は「個別に作業した個人の出力を集約した」プールで、著者自身が "likely to have created a much more diverse idea pool than any human individual or brainstorming team would have been capable of producing" と限界を認めている。 — [PDF](https://arxiv.org/pdf/2402.01727)
- 著者の注意: 結果は "GPT-4 specific" の可能性があり、他の領域ではプロンプトの順位が変わりうる。 — [PDF](https://arxiv.org/pdf/2402.01727)

### Inferences
- 「CoTが最高」は抄録の記述どおりだが、本文の数値（0.255 vs 学生0.243）を見ると「人間群に近いがわずかに下回る」が正確。

### Gaps
- なし（人間群の規模などの細部は未確認）。

## 4. Verbalized Sampling（arXiv 2510.01171）

### Takeaway
抄録の原文に "in creative writing, VS increases diversity by 1.6-2.1x over direct prompting" と "more capable models benefit more from VS" がある。主張どおり。

### Cited Findings
- 書誌: "Verbalized Sampling: How to Mitigate Mode Collapse and Unlock LLM Diversity"。著者 Jiayi Zhang, Simon Yu, Derek Chong, Anthony Sicilia, Michael R. Tomz, Christopher D. Manning, Weiyan Shi。arXiv 2025年10月1日投稿、最新はv4（2026年7月15日改訂）。arXivページに会議名の記載なし（PDFはICML書式）。 — [arXiv abs](https://arxiv.org/abs/2510.01171)
- 抄録の原文: "in creative writing, VS increases diversity by 1.6-2.1x over direct prompting. We further observe an emergent trend that more capable models benefit more from VS." — [arXiv abs](https://arxiv.org/abs/2510.01171)
- 本文: 1.6-2.1×は図3、人間評価は25.7%向上（Table 2）、基底モデルの多様性の66.8%を回復（図4）。 — [PDF](https://arxiv.org/pdf/2510.01171)
- 多様性の指標: 埋め込み（OpenAI text-embedding-3-small）に基づくペアワイズの意味的多様性（負の類似度は0に切り上げ、%表示）と語彙的多様性。つまり1.6-2.1×は埋め込み指標上の倍率。 — [PDF](https://arxiv.org/pdf/2510.01171)
- 「強いモデルほど大きい」の根拠: "larger models (GPT-4.1, Gemini-2.5-Pro) achieve diversity gains 1.5 to 2 times greater than smaller models (GPT-4.1-Mini, Gemini-2.5-Flash)." — [PDF](https://arxiv.org/pdf/2510.01171)
- 試験モデル: GPT-4.1-mini, GPT-4.1, Gemini-2.5-Flash, Gemini-2.5-Pro, Claude-3.7-Sonnet, Claude-4-Sonnet, Llama-3.1-70B-Instruct, Qwen3-235B-A22B-Instruct-2507, OpenAI o3, DeepSeek R1。創作3課題（詩・物語・ジョーク）は各100件のプロンプト、k=5候補、1件あたり計N=30サンプル。 — [PDF](https://arxiv.org/pdf/2510.01171)
- 手法の要点: 「確率付きで5つ生成せよ」のようにモデルに応答の確率分布を言語化させる訓練不要のプロンプト。 — [arXiv abs](https://arxiv.org/abs/2510.01171)

### Inferences
- 1.6-2.1×は創作文章タスクの話であり、アイデア生成（研究・製品アイデア）への直接の効果量ではない。サイトで引用する場合は適用範囲を明示する。

### Gaps
- 1.6-2.1×がどのVS変種・どのモデルの範囲かの内訳は、図3から個別には読み取っていない。

## 5. Artificial Hivemind（arXiv 2510.22954）

### Takeaway
LM内の反復（intra-model）とLM間の均質性（inter-model）の両方を報告しており、主張どおり。著者らは後者を「より顕著」と述べる。

### Cited Findings
- 書誌: "Artificial Hivemind: The Open-Ended Homogeneity of Language Models (and Beyond)"。著者 Liwei Jiang, Yuanjun Chai, Margaret Li, Mickel Liu, Raymond Fok, Nouha Dziri, Yulia Tsvetkov, Maarten Sap, Alon Albalak, Yejin Choi。arXiv 2025年10月27日、v2は2026年10月6日改訂。コメント欄: "NeurIPS 2025 D&B Paper (Oral); Camera-Ready Version"。 — [arXiv abs](https://arxiv.org/abs/2510.22954)
- 抄録: "a pronounced Artificial Hivemind effect in open-ended generation of LMs, characterized by (1) intra-model repetition, where a single model consistently generates similar responses, and more so (2) inter-model homogeneity, where different models produce strikingly similar outputs." データセットは Infinity-Chat（実世界のオープンエンド質問26K、人手アノテーション31,250件）。 — [arXiv abs](https://arxiv.org/abs/2510.22954)
- 規模: 質問26,070件（オープンエンド）と8,817件（クローズド）。70以上のLMを調査し、本文では主要ファミリーの最強・最大モデル25種を詳述。100件のオープンエンド質問×各50応答で分析。 — [PDF](https://arxiv.org/pdf/2510.22954)
- モデル内の反復: top-p=0.9, temperature=1.0 でも、同一プロンプトへの応答の平均ペアワイズ類似度は典型的に0.8超（"typically exceeds 0.8"）。min-p（temperature=2.0）でも応答ペアの81%が類似度0.7超、61.2%が0.8超。 — [PDF](https://arxiv.org/pdf/2510.22954)
- モデル間の均質性: 異なるモデル間の平均ペアワイズ類似度は71%〜82%（例: DeepSeek-V3とqwen-max-2025-01-25が0.82、DeepSeek-V3とgpt-4o-2024-11-20が0.81）。最も類似する上位50応答に含まれる異なるモデル数は平均約8。 — [PDF](https://arxiv.org/pdf/2510.22954)
- 評価に関する知見: "LMs, reward models, and LM judges are less well calibrated to human ratings on model generations that elicit differing idiosyncratic annotator preferences" — [arXiv abs](https://arxiv.org/abs/2510.22954)

### Inferences
- 類似度はOpenAI系の文埋め込みに基づくため、「0.8」は意味的近さの目安であり、文面の一致率ではない。

### Gaps
- 特になし。

## 6. IDEAFix（arXiv 2606.00875）

### Takeaway
大筋では「SCAMPER・C-Kは新規性を確実に高めず、『think outside the box』のような単純な指示が優れる」と読めるが、一部修正が必要。TRIZは新規性で対照条件より有意に高く、「単純な指示が優位」は著者の仮説（hypothesize）であって直接検定した結果ではない。効果量（Cohen's d等）は報告されておらず、p値と指標の平均値のみ。

### Cited Findings
- 書誌: "IDEAFix: Evaluation Framework for Creative Defixation Prompting in LLMs"。著者 F. Carichon, S. Sharma, M. Girard, R. Rampa, G. Farnadi（McGill/Mila/Concordia/ETS）。arXiv 2026年5月30日（v1）。掲載会議の記載なし。 — [arXiv abs](https://arxiv.org/abs/2606.00875)
- モデル（5種）: Meta-Llama-3.1-70B-Instruct, Qwen3-30B-A3B-Instruct-2507, Gemini-2.5-Flash, GPT-4o, Grok-4.1-fast-reasoning。温度はQwenとGrokが0.7、他は1.0。各モデル3回生成して平均。 — [PDF](https://arxiv.org/pdf/2606.00875)
- 設計: 25種の構造化プロンプト（ブレインストーミング3、C-K 4、TRIZ 4、デザイン思考4、シナリオ3、SCAMPER 1、AI特化4、対照2）。指標は fluency, diversity, novelty, rarity, overlap, perplexity。 — [PDF](https://arxiv.org/pdf/2606.00875)
- 本文の結論の原文: "prompt strategies inspired by complex methods such as C-K theory or SCAMPER do not necessarily improve the novelty of LLM-generated ideas" と、"we hypothesize that novelty is primarily driven by explicit instructions to 'think outside the box,' or keywords such as 'wild' or 'unconventional' ... Interestingly, simpler prompts emphasizing such cues tend to outperform more complex, method-based prompts." — [PDF](https://arxiv.org/pdf/2606.00875)
- 対照との検定（Table 9, 各手法の最良の代替案 vs 対照, t検定）: 新規性のp値は AI特化 1.16×10^-34、TRIZ 2.24×10^-44、シナリオ 1.18×10^-2、デザイン思考 2.16×10^-2、ブレインストーミング 8.18×10^-2、C-K 1.04×10^-1、SCAMPER 2.81×10^-1。つまりC-K、SCAMPER、ブレインストーミングは新規性で有意差なし、TRIZは有意。本文の補足: "several methods—such as Design Thinking, C-K theory, and SCAMPER—struggle to significantly outperform simple prompting formulations". ※列順は表見出しの "Fluency, Novelty, Diversity, Rarity, Overlap, Perplexity" に従って読んだ。PDFテキストの指数が行からずれて抽出されているため、読み取りは要確認。 — [PDF](https://arxiv.org/pdf/2606.00875)
- 平均値（Table 8, 新規性。括弧内はTop5）: 対照 0.468(0.586)・0.474(0.571)、C-K 0.472〜0.496、TRIZ 0.490〜0.542（Alt.2が0.542）、SCAMPER 0.494(0.554)、AI特化 0.499〜0.525（Alt.3が0.525, Top5 0.633）、ブレインストーミング Alt.3 0.498(0.616)。 — [PDF](https://arxiv.org/pdf/2606.00875)
- 本文: "Only the TRIZ method appears to come close to, or even exceed, their scores based on the novelty metric relative to the baseline."（ブレインストーミングとAI特化が高新規性という文脈）。また「単一の手法がfluency・新規性・rarity・diversityを同時に最大化することはない」。 — [PDF](https://arxiv.org/pdf/2606.00875)
- 均質化: 全モデルの出力は類似し、デジタル・技術系に偏る。"these results align with the notion of an 'LLM hivemind' (Jiang et al., 2025a)"。抄録も "persistent output homogenization across models" と述べる。 — [PDF](https://arxiv.org/pdf/2606.00875)
- 効果量: Cohen's d等の効果量は本文・付録に見当たらず（検索語で確認）。報告されているのは指標の平均値、p値、Figure 4bの上位5アイデアの新規性・rarityの増加率（例: デザイン思考 +19.15% / +30.92%、ブレインストーミング +23.6% / +41.36%、対照 +22.93% / +40.314%）。 — [PDF](https://arxiv.org/pdf/2606.00875)
- 例示プロンプト（Figure 7）に "Let's think outside the box, meaning let's go outside conventional categories of ideas." を含む単純な指示が載っている。 — [PDF](https://arxiv.org/pdf/2606.00875)

### Inferences
- 「単純な指示のほうが良い」は著者の事後的な仮説であり、対照実験で検証されていない。サイトで使う場合は「示唆された」程度に留めるのが安全。
- 対照プロンプト自体も新規性0.47前後であり、手法プロンプトとの差は小さい（例: C-Kは0.472〜0.496、SCAMPERは0.494）。

### Gaps
- 効果量が報告されていないため、数値としての大きさは平均値差から読むしかない。
- Table 9のp値の列対応は、PDF抽出の崩れのため原本の表で再確認するのが望ましい。

## 7. arXiv 2602.20408（Deng, Brucks, Toubia）

### Takeaway
抄録は "combining both strategies produces the highest idea diversity, outperforming humans" と述べ、主張は確認できる。ただし「人間超え」は指標に依存する。ペルソナ+CoTの条件が人間を上回るのは、ユニークなカテゴリ組合せ数とペアワイズ距離などで、総カテゴリ数では人間と同水準だった。

### Cited Findings
- 書誌: "A Cognitive Framework for Idea Diversity in Large Language Models"。著者 Yuting Deng, Melanie Brucks, Olivier Toubia（Columbia Business School）。arXiv 2026年2月23日（v1）、2026年11月2日にv2へ改訂。掲載誌の記載なし。 — [arXiv abs](https://arxiv.org/abs/2602.20408)
- 抄録: "Persona modifiers based on ordinary individuals improve knowledge partitioning but amplify fixation. This fixation can be mitigated by using chain-of-thought (CoT) prompting, and combining both strategies produces the highest idea diversity, outperforming humans." — [arXiv abs](https://arxiv.org/abs/2602.20408)
- 設計: 課題はフィットネス製品のアイデア10個を順に出す。人間はProlific（Study 1は121名募集、外部参照を除外して99名。Study 2のHuman CoTは83名）。LLM条件はGPT-4o（gpt-4o-2024-11-20）で各条件に99の独立セッション。再現にgemini-3.1-pro-previewとgpt-5.6-solを使用。分類にClaude（claude-3-5-sonnet-20241022）とGPT-4oを使い、gemini-2.5-flashで再現。 — [PDF](https://arxiv.org/pdf/2602.20408)
- Study 1: 人間は LLM Default より多様（総カテゴリ 28 vs 23、ユニーク組合せ 208 vs 89）。通常人物のペルソナで27カテゴリ・208組合せとなり人間に並ぶ。創造的ペルソナは27・164。ブートストラップ（10人×10アイデア）では、人間 26.34カテゴリ / 59.22組合せ / 距離2.40、LLM Default 18.76 / 39.54 / 2.05、通常ペルソナ 24.35 / 57.37 / 2.36。 — [PDF](https://arxiv.org/pdf/2602.20408)
- Study 2（83名分に揃えた比較）: CoTを加えたLLM Defaultは総カテゴリ 23→27、組合せ 85→152（人間の196には届かず）。通常ペルソナ+CoTは27カテゴリ・240組合せで、人間の196を22%上回る。人間にCoTを課すと組合せは196→184とやや低下。 — [PDF](https://arxiv.org/pdf/2602.20408)
- ブートストラップ平均（図7）: 通常ペルソナ+CoT は カテゴリ 26.5、組合せ 64.2、ペアワイズ距離 2.47（いずれも対応するCoTなし条件より有意）、人間は 26.3 / 59.2 / 2.40。 — [PDF](https://arxiv.org/pdf/2602.20408)
- 一般考察: "Combined, the two produced the highest diversity on every metric and exceeded the human benchmark." 新しいモデルでは通常ペルソナの優位が縮小し、順序は維持（"does not reverse"）。 — [PDF](https://arxiv.org/pdf/2602.20408)

### Inferences
- 抄録の「outperforming humans」は集約したプールの多様性での結果。個人の生成能力や品質の評価ではない。また本研究のLLMは「独立セッション×ランダムなペルソナ」という構成で、人間集団の多様性をシミュレートする設計。

### Gaps
- 掲載誌は不明。v2の改訂内容（v1との差）は確認していない。

## 8. Meincke, Nave, Terwiesch 2025（Nature Human Behaviour）

### Takeaway
確認不可。nature.com、SSRN、Wharton Mack Instituteは本セッションのプロキシで403となり、arXiv検索（"ChatGPT decreases idea diversity"）では該当論文を見つけられなかった。45件中37件という数値は、検索結果のWebSearch要約（二次情報）でのみ確認した。

### Cited Findings
- 二次情報（Wharton Mack Institute、Axios等の記事を要約した検索結果）: 論文名 "ChatGPT Decreases Idea Diversity in Brainstorming"。著者 Lennart Meincke, Gideon Nave, Christian Terwiesch。誌名は Nature Human Behaviour。5つの実験で、ChatGPT支援のブレインストーミングは一貫してアイデアの集合が狭かった。"In 37 of 45 statistical comparisons, the drop in diversity was significant." 1つの実験は明確な多様性低下を示さなかった。レンガとファンで作る玩具の課題。ChatGPT利用者のアイデアの94%が重複概念を共有。GPT-3.5とGPT-4を使用し、GPT-4のほうがGPT-3.5より多様だが人間には及ばない、との記述あり。 — [Mack Institute記事](https://mackinstitute.wharton.upenn.edu/2025/new-in-nature-chatgpt-decreases-idea-diversity-in-brainstorming/), [Axios](https://www.axios.com/2025/06/18/ai-chatgpt-research-creativity-brainstorming)（いずれも本文は取得できておらず、WebSearchの要約経由）
- 参考（原典）: 本検証の対象論文2602.20408（Deng et al.）の参考文献に "Meincke, Lennart, Gideon Nave, and Christian Terwiesch (2025), 'ChatGPT Decreases Idea Diversity in Brainstorming'" が載っており、論文の存在と書誌は原典側でも確認できる（巻号・ページは未確認）。 — [PDF](https://arxiv.org/pdf/2602.20408)

### Inferences
- 「37/45」は二次情報で一貫しているが、「何を45件と数えるか」（実験×指標×比較の組合せ）は原典で確認できていない。引用するなら「著者らの45の統計比較のうち37で有意」という二次情報の言い方に留め、原典未確認と注記する。

### Gaps
- 原典の抄録・本文・巻号・DOIを取得できなかった。nature.com（および代替のSSRN）がセッションのネットワーク許可に含まれれば再検証できる。

## 9. Doshi & Hauser 2024（Science Advances）

### Takeaway
arXiv版（プレプリント）で主張の内容を確認した。GPT-4のアイデアにアクセスできた書き手の物語は評価者から高く評価され（新規性+6.7%、有用性+6.4%）、物語同士は類似度が高くなった。Science Advances版の本文は取得できず、書誌は検索結果の二次情報のみ。

### Cited Findings
- arXiv版: 論文名（arXiv）"Generative artificial intelligence enhances creativity but reduces the diversity of novel content"。著者 Anil R. Doshi, Oliver P. Hauser。arXiv 2023年12月1日投稿、v3は2024年3月14日改訂。抄録: "Access to GenAI ideas causes an increase in the writer's creativity with stories being evaluated as better written and more enjoyable, especially among less creative writers. However, GenAI-enabled stories are more similar to each other than stories by humans alone." — [arXiv abs](https://arxiv.org/abs/2312.00506)
- 設計: 書き手293名、8文の短い物語。3条件（人間のみ / GPT-4のアイデア1つ / 最大5つ）。評価者600名。 "OpenAI's GPT-4 model" を使用。 — [PDF](https://arxiv.org/pdf/2312.00506)
- 創造性: AIアイデアの提供で新規性 +6.7%（b=0.259, p=0.001, 人間のみの平均3.85）、有用性 +6.4%（b=0.319, p<0.001, 平均5.02）。書き手の自己評価には有意差なし。 — [PDF](https://arxiv.org/pdf/2312.00506)
- 類似度（OpenAI埋め込みのコサイン類似度×100）: AIアイデアへの類似度は人間のみ平均82.85に対し +4.29（5.2%, p<0.001）/ +4.11（5.0%, p<0.001）。同一条件内の他の物語の平均埋め込みとの類似度は、1アイデア条件でb=0.871（p<0.001）、5アイデア条件でb=0.718（p=0.003）上昇。 — [PDF](https://arxiv.org/pdf/2312.00506)
- 異質性: 高DATスコア（もともと創造的な書き手）では、AIアイデアの効果は小さい。 — [PDF](https://arxiv.org/pdf/2312.00506)
- Science Advances版の書誌（二次情報）: 2024年7月12日、vol.10, issue 28, eadn5290, DOI 10.1126/sciadv.adn5290。データ・コードはDryad。誌上の題名は "Generative AI enhances individual creativity but reduces the collective diversity of novel content"。 — WebSearch要約（出典: [PubMed](https://pubmed.ncbi.nlm.nih.gov/38996021/), [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11244532)。いずれも本文は取得できず）

### Inferences
- 個人の創造性向上は第三者評価に基づく結果。書き手の自己評価では差が出ていない点は引用時に留意。「物語が似る」は埋め込み類似度の差としては小さい（5%程度）が、著者は条件内の分布の広さ（17.67点）に照らして大きいと位置づけている。
- arXiv版とSciAdv版で題名が異なる。数値がSciAdv版でも同じかは未確認。

### Gaps
- Science Advances版の本文（最終版の数値、題名）に到達できなかった。

## 10. LLM-as-judge: MT-Bench（Zheng et al.）と自己選好（Panickssery et al.）

### Takeaway
どちらも原典で確認できた。ただしMT-Benchの「80%超」は非同点票のみを対象にした条件で、同点を含むと一致率は66%。Panickssery et al.の「線形相関」はファインチューニングで自己認識を変えた実験で得られた結果。

### Cited Findings
- MT-Bench書誌: "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"。著者 Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, Zhuohan Li, Dacheng Li, Eric P. Xing, Hao Zhang, Joseph E. Gonzalez, Ion Stoica。arXiv 2023年6月9日、v4は2023年12月24日。コメント: "NeurIPS 2023 Datasets and Benchmarks Track"。 — [arXiv abs](https://arxiv.org/abs/2306.05685)
- 抄録: "strong LLM judges like GPT-4 can match both controlled and crowdsourced human preferences well, achieving over 80% agreement, the same level of agreement between humans." — [arXiv abs](https://arxiv.org/abs/2306.05685)
- MT-bench（Section 4.2, Table 5）: "The agreement under setup S2 (w/o tie) between GPT-4 and humans reaches 85%, which is even higher than the agreement among humans (81%)." S1（同点・位置バイアスによる不整合を含む、ランダム=33%）では、1ターン目でGPT-4(ペア)と人間が66%、GPT-4(単一採点)と人間が60%、人間同士が63%（2ターン目はそれぞれ66%、59%、67%）。S2（非同点のみ、ランダム=50%）ではGPT-4(ペア)-人間 85%、GPT-4(単一)-人間 85%、人間同士 81%（2ターン目は85%、84%、82%）。 — [PDF](https://arxiv.org/pdf/2306.05685)
- Chatbot Arena（Table 6）: GPT-4(ペア)と人間の一致は S1 64%、S2 87%。 — [PDF](https://arxiv.org/pdf/2306.05685)
- 付加的知見: モデル対の勝率差が大きいほど一致が高い（70%から100%近くまで）。人間がGPT-4の判断に異議を持っても、75%のケースでGPT-4の判断は妥当と認められ、34%で人間が判断を変更した。 — [PDF](https://arxiv.org/pdf/2306.05685)
- 位置・冗長性・自己強化のバイアスがあることも抄録で述べられている（"position, verbosity, and self-enhancement biases"）。 — [arXiv abs](https://arxiv.org/abs/2306.05685)
- Panickssery書誌: "LLM Evaluators Recognize and Favor Their Own Generations"。著者 Arjun Panickssery, Samuel R. Bowman, Shi Feng。arXiv 2024年4月15日。NeurIPS 2024（Main Conference Track、オーラル）掲載は、WebSearchの結果一覧（nips.cc / papers.nips.cc / proceedings.neurips.cc のURL）で確認した。arXivのページとPDFには会議名の記載なし。 — [arXiv abs](https://arxiv.org/abs/2404.13076), [NeurIPS proceedings（検索結果のURL、本文は未取得）](https://papers.nips.cc/paper_files/paper/2024/hash/7f1f0218e45f5414c79c0679633e47bc-Abstract-Conference.html)
- Panickssery抄録: "By fine-tuning LLMs, we discover a linear correlation between self-recognition capability and the strength of self-preference bias; using controlled experiments, we show that the causal explanation resists straightforward confounders." — [arXiv abs](https://arxiv.org/abs/2404.13076)
- 本文: 評価モデルはGPT-3.5 Turbo、GPT-4、Llama 2（Llama-2-7b-chat）。課題は要約（XSUMとCNN/DailyMail）。そのままで3モデルとも自己認識は50%超、GPT-4は他の2つのLLMと人間から自分を見分ける精度73.5%。GPT-3.5とLlama 2は500例のファインチューニングで90%超の自己認識精度に。自己選好の強さは自己認識と線形に相関（図1、ファインチューニングで自己認識を増減）。事例単位の相関はKendallのτ=0.41（GPT-3.5, XSUM, ファインチューニング前）。長さ・母音数・可読性の統制課題で交絡を確認。 — [PDF](https://arxiv.org/pdf/2404.13076)

### Inferences
- 「GPT-4の判定は人間と80%超一致」は、同点を除いた2択の一致率での話。同点を含めた設定では66%（人間同士63%）で、「人間並み」であることが要点であって、絶対値が高いわけではない。
- 自己選好と自己認識の関係は、自然状態の相関ではなくファインチューニングで操作した条件下の関係。抄録も "using controlled experiments" で因果的説明が単純な交絡では説明されない、と述べる程度。

### Gaps
- NeurIPS 2024掲載の確認は検索結果一覧のURLに基づく。proceedingsの本文ページは取得していない。
