# 一次情報による主張の検証（Gemini API 規約、OpenAI、実務家ソース）

調査日: 2026-12-07。取得は Bash の curl で行い、保存先は /tmp/claude-0/s/227707196766/scratchpad/verify_docs/ 。

総括:

| # | 主張 | 判定 | 要点 |
|---|------|------|------|
| 1 | Gemini API 規約: 無料/有料のデータ利用 | 確認不可 | ai.google.dev は取得できず（下記）。 |
| 2 | API キーの取得方法と保護の推奨 | 確認不可 | 同上。 |
| 3 | 無料枠レート制限・料金 | 確認不可 | 同上。数値は記録できない。 |
| 4 | Gemini CLI の無料枠 | 修正 | 1,000/日と 250/日は repo の docs にあるが、毎分 60/10 は見つからず。README は無料個人利用が 2026-06-18 に Antigravity CLI へ移ったと明記。 |
| 5 | OpenAI の推論モデル向けプロンプト助言 | 確認不可 | developers.openai.com（platform.openai.com の転送先）に到達できず。 |
| 6 | "Why language models hallucinate" | 確認（論文版）。OpenAI ブログ本体は確認不可 | arXiv 版で確認。ただし原因の説明に重要な補足あり。 |
| 7 | Hamel Husain の eval 助言 | 確認（数値は補足あり） | 実トレースのエラー分析、二値 pass/fail、少数例で開始、いずれも本文にあり。 |
| 8 | Willison の lethal trifecta | 確認 | 3 要素とも一致。 |
| 9 | Karpathy の llm-council | 確認 | チェアマン既定は google/gemini-3-pro-preview。保守しないと明記。 |
| 10 | Context7 の免責 | 確認 | README の Disclaimer に記載。 |

## 主張 1〜3: Gemini API の規約・API キー・無料枠（ai.google.dev）

### Takeaway
3 件とも原ページを確認できなかった。ai.google.dev は curl で HTTP 301 を返し、転送先 aistudio.google.com/docs/… はこのセッションのネットワーク許可に含まれず接続が拒否された（プロキシが 403）。WebFetch も ai.google.dev の名前解決に失敗した。検索エンジン要約由来の記述は未検証のまま。

### Cited Findings
- 1. Gemini API Additional Terms of Service: 判定は確認不可。https://ai.google.dev/gemini-api/terms は https://aistudio.google.com/docs/terms へ 301 転送され（2026-12-07 に確認）、転送先に到達できなかった。規約本文・ページ題・最終更新日は取得できていない。 — [Gemini API terms](https://ai.google.dev/gemini-api/terms)（転送のみ確認）
- 2. API キーのページ: 判定は確認不可。https://ai.google.dev/gemini-api/docs/api-key は https://aistudio.google.com/docs/api-key へ 301 転送された。本文は未取得。 — [api-key](https://ai.google.dev/gemini-api/docs/api-key)（転送のみ確認）
- 3. rate-limits と pricing: 判定は確認不可。pricing は https://aistudio.google.com/docs/pricing へ 301 転送された（rate-limits も同様に取得できず）。無料枠の数値・日付は記録できない。 — [pricing](https://ai.google.dev/gemini-api/docs/pricing)、[rate-limits](https://ai.google.dev/gemini-api/docs/rate-limits)（転送のみ確認）
- 参考（間接情報、規約の検証にはならない）: Gemini CLI の README は API キーの取得先を https://aistudio.google.com/apikey としている。 — [gemini-cli README](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/README.md)

### Inferences
- 転送先ホストを許可すれば検証できる見込みが高い。ただし、検索要約由来の「無料枠は製品改善に利用され人間がレビューしうる」等の記述は、現時点では未確認として扱うべき。

### Gaps
- 主張 1〜3 の原文、ページ題、最終更新日、無料枠の数値（モデル別 RPM/TPM/RPD、料金）は全て未取得。aistudio.google.com（および ai.google.dev）をセッションのネットワーク許可に追加した後で再取得が必要。なお、転送先ホストへ別経路（アーカイブや中継サービス）で迂回する試みは、許可外アクセスとして拒否されたため行っていない。

## 主張 4: Gemini CLI の無料枠

### Takeaway
判定は修正。Google ログインで 1,000 リクエスト/日、API キー（無料）で 250 リクエスト/日という数字は repo の docs と一致する。しかし毎分 60 / 10 という数字は見つからず、docs は「ユーザーあたり毎分で制限される」としか書かない。さらに現在の README は、無料の個人利用が 2026-06-18 に Antigravity CLI へ移り、このリポジトリの Gemini CLI は無料枠を持たないと明記している。

### Cited Findings
- README 冒頭の注意書き（原文）: 「**No free tier or Google AI plans:** Free individual access and **Google AI Pro / Ultra** (Google One) moved to Antigravity CLI on June 18, 2026」。同じ注意書きに「**Enterprise Code Assist only:** Designed for **Gemini Code Assist Standard / Enterprise** licenses and **Code Assist for GitHub** on Google Cloud」とある。ページ題は「Gemini CLI」。README に更新日の表示はない。 — [gemini-cli README](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/README.md)
- docs「Gemini CLI: Quotas and pricing」の表（原文）: Google account / Gemini Code Assist (Individual) は「1,000 requests」、Gemini API key / Free tier (Unpaid) は「250 requests」（列名は「Maximum requests per user per day」）。 — [quota-and-pricing.md](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/resources/quota-and-pricing.md)
- 同 docs の本文（原文）: 「1000 maximum model requests / user / day」（Log in with Google）、「250 maximum model requests / user / day」と「Model requests to Flash model only.」（API キー・無料）。 — 同上
- 同 docs の毎分制限に関する記述は一文のみ（原文）: 「Requests are limited per user per minute and are subject to the availability of the service in times of high demand.」。60/分や 10/分という数値は docs 内に存在しない（"minute" の出現はこの 1 箇所のみ）。 — 同上
- 同 docs には Google AI Pro 1,500、AI Ultra 2,000、Code Assist Standard 1,500、Enterprise 2,000 リクエスト/日の表もある。 — 同上
- 同 docs に日付表示はなく、docs と README の記述は食い違っている（docs は無料枠を現行のように書き、README は 2026-06-18 に移行済みと書く）。どちらが新しいかは、コミット履歴を GitHub API で確認できなかったため（このセッションでは当該 repo への API アクセスが未許可）不明。

### Inferences
- README 冒頭の移行告知は docs より新しい情報とみられるが、確証はない。サイト記事に「Gemini CLI は無料で 1,000/日」と書くなら、README の告知を踏まえ現状では書けない可能性が高い。
- 毎分 60/10 は、古い版の docs または別ページ（Gemini Code Assist の quotas ページ）由来の可能性がある。今回は確認できていない。

### Gaps
- 毎分 60 / 10 の出典は未発見。geminicli.com と developers.google.com/gemini-code-assist は未取得（geminicli.com は接続不可）。
- README と docs の更新日は取得できていない。

## 主張 5: OpenAI の推論モデル向けプロンプト助言

### Takeaway
判定は確認不可。platform.openai.com/docs/guides/reasoning-best-practices は https://developers.openai.com/api/docs/guides/reasoning-best-practices へ 301 転送され、転送先に接続できなかった。cookbook.openai.com も https://developers.openai.com/cookbook へ転送された（同ホスト）。原文は確認できていない。

### Cited Findings
- platform.openai.com の該当ページは developers.openai.com へ転送（2026-12-07 に確認）。本文は取得できていない。 — [reasoning-best-practices](https://platform.openai.com/docs/guides/reasoning-best-practices)（転送のみ）
- cookbook.openai.com は HTTP 308 で https://developers.openai.com/cookbook へ転送。 — [cookbook](https://cookbook.openai.com/)（転送のみ）

### Inferences
- なし。短く直接的な指示、chain-of-thought 促しに関する助言は未検証。

### Gaps
- 「短く直接的な指示」「推論モデルには chain-of-thought 促しが不要（または逆効果）」の原文、ページ題、日付はすべて未取得。developers.openai.com の許可が必要。

## 主張 6: OpenAI「Why language models hallucinate」（2025 年 9 月）

### Takeaway
判定は確認（論文版）。OpenAI のブログ記事（openai.com、cdn.openai.com）には接続できなかったため、同題の論文（OpenAI 所属の著者を含む、arXiv 版）で確認した。主張の方向は合っているが、論文は原因を二段で説明しており、「評価が推測を報いる」だけでは単純化しすぎである。

### Cited Findings
- 論文題「Why Language Models Hallucinate」、著者は Adam Tauman Kalai（OpenAI）、Ofir Nachum（OpenAI）、Santosh S. Vempala（Georgia Tech）、Edwin Zhang（OpenAI）。日付は 2025 年 9 月 4 日（arXiv:2509.04664v1、2025-09-04 投稿）。 — [arXiv 2509.04664](https://arxiv.org/abs/2509.04664)
- Abstract（原文）: 「We argue that language models hallucinate because the training and evaluation procedures reward guessing over acknowledging uncertainty」。 — 同上
- Abstract（原文）: 「Hallucinations need not be mysterious—they originate simply as errors in binary classification.」と「hallucinations persist due to the way most evaluations are graded—language models are optimized to be good test-takers, and guessing when uncertain improves test performance.」。 — 同上
- Abstract（原文）: 「This “epidemic” of penalizing uncertain responses can only be addressed through a socio-technical mitigation: modifying the scoring of existing benchmarks that are misaligned but dominate leaderboards, rather than introducing additional hallucination evaluations.」 — 同上
- 本文（原文）: 「Model B will outperform A under 0-1 scoring, the basis of most current benchmarks.」（常に推測するモデルが、不確実性を示すモデルに 0-1 採点で勝つ）。 — [論文 PDF](https://arxiv.org/pdf/2509.04664)

### Inferences
- 正確な言い方は「事前学習段階の統計的な誤り（二値分類の誤り）が起点で、評価が推測を報いることで、訓練後も幻覚が残る」。「評価方法だけが原因」とは論文は述べていない。

### Gaps
- OpenAI のブログ記事（https://openai.com/index/why-language-models-hallucinate/）本体は未取得。ブログの文言・日付は未確認。

## 主張 7: Hamel Husain の eval 助言

### Takeaway
判定は確認。実データのエラー分析から始める、二値 pass/fail を好む、少数例で始める、のいずれも本人の記事に書かれている。ただし「少数」の具体的な数字は記事ごとに異なる点に注意。

### Cited Findings
- 「AI Evals: Everything You Need to Know」（Hamel’s Blog、公開 2026-09-18、更新 2026-09-21）。原文: 「Error analysis is the most important activity in evals. Error analysis helps you decide what evals to write in the first place.」。手順の 1 は「Gathering representative traces of user interactions with the LLM」。 — [evals-faq](https://hamel.dev/blog/posts/evals-faq/)
- 同ページ、最小構成（原文）: 「Start with error analysis, not infrastructure. Spend 30 minutes manually reviewing 20-50 LLM outputs whenever you make significant changes.」 — 同上
- 同ページ、必要な例の数（原文）: 「Start with 100 diverse traces and annotate at least the first 30 yourself.」。LLM judge の検証には「Label 100 to 200 examples for each failure mode」。評価セットは「often grow to 100 or more examples」。 — 同上
- 同ページ、二値評価（原文）: 「Binary evaluations force clearer thinking and more consistent labeling.」。1-5 点の尺度は「the difference between adjacent points (like 3 vs 4) is subjective and inconsistent across annotators」と説明。代替として「instead of rating factual accuracy 1-5, you could track “4 out of 5 expected facts included” as separate binary checks」。 — 同上
- 「A Field Guide to Rapidly Improving AI Products」（公開 2025-03-24）。見出し「The Most Common Mistake: Skipping Error Analysis」、「Favor Binary Decisions Over Arbitrary Scales」。原文: 「a binary pass/fail forces evaluators to make a clear judgment: did this output achieve its purpose or not?」 — [field-guide](https://hamel.dev/blog/posts/field-guide/)
- 「Your AI Product Needs Evals」の公開日は 2024-03-29（今回は日付のみ確認、本文の個別引用は未実施）。 — [evals](https://hamel.dev/blog/posts/evals/)

### Inferences
- 「少数の例で始める」と書くなら、出典付きの数字は「20-50 件のレビュー」（最小構成）か「100 件のトレースから開始し最初の 30 件は自分で注釈」（誤り発見）で、文脈により違う。数字を一つに丸めない方がよい。

### Gaps
- 「Using LLM-as-a-Judge」の記事（二値判定の元記事）は未取得。

## 主張 8: Simon Willison の lethal trifecta

### Takeaway
判定は確認。3 要素は主張と一致し、日付は 2025 年 6 月 16 日。

### Cited Findings
- 記事題「The lethal trifecta for AI agents: private data, untrusted content, and external communication」、日付「16th June 2025」。 — [simonwillison.net](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- 原文: 「The lethal trifecta of capabilities is: Access to your private data」「Exposure to untrusted content」「The ability to externally communicate in a way that could be used to steal your data」。 — 同上
- 原文: 「If your agent combines these three features, an attacker can easily trick it into accessing your private data and sending it to that attacker.」 — 同上
- 原文: 「LLMs are unable to reliably distinguish the importance of instructions based on where they came from.」。プロンプトで「やるな」と伝える対策については「how confident can you be that your protection will work every time?」と疑問を呈している。 — 同上

### Inferences
- 防御策としては、3 要素のうち少なくとも 1 つを外す設計が示唆される（記事の主旨）。この節の後半の防御策は今回は引用していない。

### Gaps
- 記事の後半（対策の節）は未精読。

## 主張 9: Karpathy の llm-council

### Takeaway
判定は確認。ローカルの Web アプリで、複数 LLM に OpenRouter 経由で質問し、相互に匿名でランク付けさせ、議長 LLM が最終回答を作る。議長の既定は google/gemini-3-pro-preview。保守しないと明記されている。

### Cited Findings
- 概要（原文）: 「a simple, local web app that essentially looks like ChatGPT except it uses OpenRouter to send your query to multiple LLMs, it then asks them to review and rank each other's work, and finally a Chairman LLM produces the final response.」 — [README](https://raw.githubusercontent.com/karpathy/llm-council/master/README.md)
- 3 段階（原文要約）: Stage 1 各 LLM の最初の意見、Stage 2 他の回答をレビューしてランク付け（「the LLM identities are anonymized so that the LLM can't play favorites」）、Stage 3 議長が最終回答に統合。 — 同上
- 設定例（原文）: COUNCIL_MODELS は "openai/gpt-5.1"、"google/gemini-3-pro-preview"、"anthropic/claude-sonnet-4.5"、"x-ai/grok-4"。「CHAIRMAN_MODEL = "google/gemini-3-pro-preview"」。 — 同上
- 保守について（原文）: 「This project was 99% vibe coded as a fun Saturday hack」「I'm not going to support it in any way, it's provided here as is for other people's inspiration and I don't intend to improve it.」 — 同上
- README にコミット日・更新日の表示はない（GitHub API が使えず取得できていない）。

### Inferences
- 既定のモデル名は 2025 年後半の世代で、2026-12 時点では古い可能性がある（README の設定例のモデル名からの推測）。

### Gaps
- 公開日・最終コミット日は未取得。

## 主張 10: Context7 の免責

### Takeaway
判定は確認。README に「Disclaimer」があり、コミュニティ提供であること、正確性などを保証できないことが明記されている。

### Cited Findings
- ページ題「Context7 - Up-to-date Docs for AI Agents」（README）。更新日の表示なし。 — [upstash/context7 README](https://raw.githubusercontent.com/upstash/context7/master/README.md)
- Disclaimer（原文）: 「Context7 projects are community-contributed and while we strive to maintain high quality, we cannot guarantee the accuracy, completeness, or security of all library documentation. Projects listed in Context7 are developed and maintained by their respective owners, not by Context7.」 — 同上
- 同（原文）: 「By using Context7, you acknowledge that you do so at your own discretion and risk.」 — 同上
- 同（原文）: 「This repository hosts the MCP server’s source code. The supporting components — API backend, parsing engine, and crawling engine — are private and not part of this repository.」 — 同上

### Inferences
- 「最新ドキュメントを取り込める」という README の宣伝文句（「Up-to-date Docs」）と免責が併存するため、紹介時は両方を示すのが公平。

### Gaps
- README の更新日は未取得。
