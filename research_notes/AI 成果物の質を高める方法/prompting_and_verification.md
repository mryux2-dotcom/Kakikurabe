# AI 成果物の質を高めるプロンプト設計と自己検証技法

調査日: 2026-12-07 / 目的: ユーザー自身の AI 利用(主に Claude / Claude Code)で、アイデア・記事・計画・調査レポート・コードの質と事実正確性を上げる技法の整理。

## 読み方・証拠レベル・調査上の制約

- 証拠レベル: [公式] ベンダー公式ドキュメント / [論文] 査読または arXiv 論文 / [実践者] 実践者の記事・事例 / [二次・要約] 検索結果の要約や解説記事経由 / [推論] 調査者による推論。
- 取得制約(重要): この環境では platform.claude.com / code.claude.com / www.anthropic.com は本文を取得できた。arxiv.org, aclanthology.org, promptingguide.ai, gail.wharton.upenn.edu, platform.openai.com, ai.google.dev, simonwillison.net は名前解決に失敗し本文を取得できなかった(サンドボックスの許可ドメイン外)。したがって論文・OpenAI・Google・Simon Willison に関する記述は、WebSearch が返した要約テキストに基づく [二次・要約] であり、表の数値は原論文の表と未照合。数値を最終稿に載せる前に原典確認が必要。
- 未取得のため一次確認できていないもの: OpenAI のプロンプトガイド本文、Gemini プロンプト戦略ページ本文、Eugene Yan / Lilian Weng / zenn / qiita の記事、YouTube。これらは Gaps に記載。
- モデル名の注意: Anthropic 公式ガイド(取得時点)は Claude Opus 5 / Sonnet 5.5 / Fable 5.x 等を対象とし、「モデル名が付いた技法はそのモデルで測定されたものとして扱い、自分の評価で試せ」と明記している。本ノートの Claude 関連の推奨も同様に「モデル依存」。

---

## Q1. 公式プロンプトガイド(Anthropic / OpenAI / Google)は品質・正確性のために何を推奨しているか

### Takeaway
Anthropic 公式の中核は「明確・具体的な指示+動機(理由)の説明+多様な例+XML による構造化+長文は上・質問は下+検証できる基準を与える」であり、同時に「強調語の多用・手順の過剰指定・古い検証指示は新しいモデルでは逆効果になりうる」と明言している。OpenAI / Google は本文を取得できず、検索要約の範囲では「新モデルほど短く直接的な指示が良い」という方向で一致する。

### Cited Findings

#### 1-A. 明確・直接的な指示(Be clear and direct)
- 何か/なぜ: Claude を「優秀だが文脈を持たない新入社員」として扱い、出力形式・制約を具体的に書く。「やや多めに」を期待するなら明示的に頼む(推測させない)。手順の順序・網羅が重要なら番号付きリスト。確認テスト: 前提知識のない同僚に読ませて混乱するなら Claude も混乱する。 — [公式][Anthropic: Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- 具体例(Claude Code): 「fix the login bug」より「セッション切れ後にログインが失敗する。src/auth/ の token refresh を見て、再現する失敗テストを書いてから直す」。ファイル名・症状・「直った」の定義を先に書くと修正往復が減る。 — [公式][Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- 逆向きの注意: 新しい Claude は指示に字義通り従うため、「high-severity だけ報告」「保守的に」と書くとその通り報告が減る。コードレビューは「全部報告させ、別パスで絞る」。 — [公式][Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5)
- 適用プロンプト例: 「出力は〇〇向けの 800 字の記事。含める要素は A, B, C。含めないものは D。判断に迷う点は自分で決めて進め、結果に大きく影響する解釈の分岐があるときだけ質問する。」
- コスト: プロンプトが長くなる(書く手間)のみ。条件: タスクの意図が曖昧なときほど効果が大きい。

#### 1-B. 文脈・動機の説明(Add context)
- 何か/なぜ: 「なぜそうするか」を書くと Claude は理由から一般化できる。公式例は「省略記号を使うな」より「TTS で読み上げるので省略記号は発音できない。だから使わない」。 — [公式][Anthropic best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- 否定形より肯定形(「〜するな」より「〜せよ」)が書式制御に有効とも公式にある。 — [公式] 同上
- 数値付き証拠: 公式ページに定量比較は載っていない(gap)。

#### 1-C. 例(few-shot / multishot)
- 公式: 例は形式・トーン・構造を最も確実に制御する手段の一つ。関連性・多様性・構造化(`<example>` タグ)を満たす 3〜5 個が推奨。例が偏ると意図しないパターンを拾う。 — [公式] 同上
- 「長いルール一覧より、多様で代表的な少数の例」が効く(「例は千の言葉に値する絵」)。 — [公式][Anthropic: Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- 思考(thinking)有効時も例は効く: 「問題・適用する方法・期待する答え」の形で示すと、Claude の思考の進め方に反映される。 — [公式] Anthropic best practices
- 反証・条件: 推論特化モデルでは few-shot が悪化させる報告がある。2025年9月の論文は、検証可能報酬 RL で訓練した推論モデルは few-shot CoT で直接回答より悪化し、例を増やすほど劣化する場合があると報告。一方、2025年3月の別論文(1.5B〜32B、o1・DeepSeek-R1・QwQ)は数学で zero/few-shot CoT が多くの場合に改善と報告し、結果は割れている。主に数学・科学ベンチマークの preprint。 — [二次・要約](検索要約)[arXiv 2509.23196](https://arxiv.org/html/2509.23196v1), [arXiv 2503.19602](https://arxiv.org/html/2503.19602v1)。Claude 公式は例を推奨しており、Claude での few-shot の悪化を示す一次データは見つからなかった。
- 適用: 記事・企画なら「良い例 2 つ+境界ケース 1 つ」を `<examples>` に入れる。例をそのまま真似される副作用があるので、文体を変えたいときは例の文体も多様にする。コスト: トークン増、例の選定の手間。

#### 1-D. XML タグによる構造化
- 公式: 指示・文脈・例・入力が混在するとき、`<instructions>` `<context>` `<input>` などで種類ごとに囲むと誤解釈が減る。タグ名は一貫して意味のあるものに、階層があれば入れ子に。 — [公式] Anthropic best practices
- 数値証拠: 公式ページに XML 有無の定量比較は無い。形式の影響の大きさを示す一般的証拠として、Sclar ら(ICLR 2024、LLaMA-2-13B 等・GPT-3.5)は、意味が同じでも書式(区切り・大文字小文字・空白)を変えるだけで精度が最大 76 ポイント変動、平均約 10 ポイント、few-shot 追加・モデル拡大・instruction tuning でも解消せず、モデル間で最適書式の相関は弱いと報告。 — [二次・要約][arXiv 2310.11324](https://arxiv.org/abs/2310.11324)(2023年・古いモデル)。含意は「書式は結果を大きく動かしうる。よって特定書式の万能性は主張できず、自分のタスクで試す価値がある」。
- 適用例: `<documents><document index="1"><source>…</source><document_content>…</document_content></document></documents>` の後ろに質問。

#### 1-E. 役割(Role)プロンプト
- 公式: システムプロンプトに 1 文でも役割を書くと振る舞い・トーンが絞られる。 — [公式] Anthropic best practices
- 反証: 4 モデルファミリ・2,410 件の事実問題(MMLU 由来)で、システムプロンプトに persona を足しても無指定より精度は上がらず、persona の効果は概ね偶然で、問題ごとに最適 persona を自動選択してもランダム選択と大差なかった。 — [二次・要約][Zheng et al., Findings of EMNLP 2024 / arXiv 2311.10054](https://arxiv.org/abs/2311.10054)(2023年のモデル)
- 整理: 役割は「トーン・視点・専門的な読者想定」を決める用途には有効、「役割を与えれば事実精度が上がる」という期待には根拠が弱い。 — [推論]
- 適用: 「あなたは天才エンジニアです」ではなく「想定読者は〇〇、目的は△△、文体は□□」と読者・目的を書く。

#### 1-F. 長文コンテキストの順序
- 公式: 20k トークン超の文書はプロンプト上部に置き、質問・指示は末尾。末尾の質問は「複数文書の複雑な入力でとくに最大 30% 品質向上(テストで)」。複数文書は `<document>` で source 付きで囲む。 — [公式] Anthropic best practices(Anthropic 内部テストの数値、条件の詳細は非公開)
- 裏付け(一般現象): 関連情報が文脈の途中にあると使われにくい U 字型(Lost in the Middle、Liu ら、TACL 2024、2023年当時のモデル)。 — [二次・要約][arXiv 2307.03172](https://arxiv.org/abs/2307.03172v3)。ただし新しい研究には、これは情報喪失ではなく学習データの検索要求から生じる性質とする見方もある(同検索結果)。
- Anthropic は context rot(文脈が埋まるほど想起が劣化)も述べ、必要最小限の高信号な文脈に絞ることを推奨。 — [公式][Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- 適用: 資料を貼る→最後に「上の資料だけに基づき…」の順。

#### 1-G. 思考(thinking)/ effort / CoT
- 公式: Claude 4.6 以降は adaptive thinking と `effort` が品質・コスト・遅延の主制御。「think hard」等の語句は通常のプロンプト文であり、effort を超えて引き上げるキーワードではない(`ultrathink` は例外的にその 1 ターンだけ深く考えさせる)。 — [公式][Claude Code best practices](https://code.claude.com/docs/en/best-practices)(「What you can stop doing」表)
- 公式: 「十分に考えて」のような一般的指示は、人間が書く手順指定より良い推論を生むことが多い。手順を細かく指定するより一般指示を優先。 — [公式] Anthropic best practices
- Sonnet 5.5: JSON など「少し計算が要る」タスクで思考を飛ばして不正確になるとき、システムプロンプト末尾に「Think the problem through before you answer.」を足す。high effort で xhigh に近い精度、出力トークンは小幅増。low/medium でも精度は上がるが high には届かず、トークン増は大きい。 — [公式][Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)
- 同ガイド: 「思考を減らせ」とプロンプトで頼んでも思考は確実には減らない。減らしたいなら effort を下げる。xhigh/max は「品質向上を測定した作業にだけ」使う。 — [公式] 同上
- 思考オフ時のフォールバックとして手動 CoT(「答える前に考える」、最終答えを `<answer>` タグへ)。ただし一部モデルは「推論を書き出せ」を `reasoning_extraction` として拒否しうるので、その場合は thinking(summarized 表示)を読む。 — [公式] Anthropic best practices / Sonnet 5.5 ガイド
- CoT の効果の独立検証: 「step by step」CoT 指示は、非推論モデルでは平均精度がわずかに上がるが回答のばらつきが増え、以前正解した問題で誤答することもある。推論モデルでは精度の改善がほぼ無い一方、時間・トークンが大きく増える(Gemini Flash 2.5 は -3.3%)。多くの最近のモデルは頼まなくても CoT 的に推論する。GPQA Diamond(198 問)、1 条件あたり 25 試行。 — [二次・要約][Meincke et al., Prompting Science Report 2, 2025年6月 / arXiv 2506.07142](https://arxiv.org/pdf/2506.07142)
- OpenAI 側(要約): GPT-5.4 のドキュメントでは reasoning effort が none の場合は「回答前に手順を概説させる」ことが推論品質を上げうる、GPT-5.5 では「高い reasoning effort が常に良いわけではない」と記載(検索要約)。 — [二次・要約][OpenAI GPT-5.4 guide](https://developers.openai.com/api/docs/guides/gpt-5.4), [GPT-5.5](https://developers.openai.com/api/docs/guides/latest-model/gpt-5.5) — 本文は未取得。
- 適用(Claude Code): 難しい調査・設計は effort を上げる(あるいは該当ターンだけ)、定型作業は下げる。「ゆっくり考えて」を足す前に effort を見る。コスト: effort 上昇でトークン・待ち時間が増える。

#### 1-H. プレフィル(prefill)
- 公式: Claude 4.6 系以降は最終アシスタントターンのプレフィルが非対応(400 エラー)。書式固定は structured outputs / 直接指示 / XML タグ、前置き削除は「Here is…で始めず直接答える」指示、続きの生成は user メッセージに前回末尾を入れて「続けて」へ移行。 — [公式] Anthropic best practices
- 含意: 古いガイドの「プレフィルで形式を強制」は現行モデルでは使えない。 — [推論]

#### 1-I. 強調語・スコープ過剰・古い対策(陳腐化)
- 公式: Claude 4.5/4.6 以降はシステムプロンプトへの反応が強く、「CRITICAL: You MUST…」はオーバートリガーを招く。「Use this tool when…」程度に和らげる。 — [公式] Anthropic best practices
- 公式(Claude Code): IMPORTANT や全大文字は昔は必要だったが、現行モデルでは強調を重ねると規則を過剰適用しがち。例外なき規則は hook か deny ルールにする。 — [公式][Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- 過剰作り込み(Opus 4.5/4.6)の抑制文、テストを通すためのハードコード禁止文、`<investigate_before_answering>`(開いていないコードについて推測するな)等の例文が公式に載っている。 — [公式] Anthropic best practices

#### 1-J. OpenAI / Google(本文未取得、検索要約のみ)
- Google の Gemini 3 ガイド: temperature はデフォルト 1.0 のままに。直接的で簡潔な指示が最良で、旧モデル向けの冗長で複雑なプロンプト技法は過剰分析を招きうる。Gemini 3 は既定で冗長でないので会話的トーンは明示する。構造化 JSON は structured output 機能を使う。「3 文以内」のような客観制約は「短く」より良い。役割はシステム指示で定義。 — [二次・要約][Google Vertex Gemini 3 prompting guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/start/gemini-3-prompting-guide), [prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)
- 「質問を文脈の後ろに置く」は Google 公式の勧告としては確認できず、コミュニティのテンプレート(Philipp Schmid)の構成にすぎない。 — [実践者][philschmid.de](https://www.philschmid.de/gemini-3-prompt-practices)
- OpenAI GPT-5: 旧モデルより足場(scaffolding)が少なくて済み、短く明確な指示の方が良いことがある。GPT-4.1 等で効いたプロンプトはそのまま移植できない。曖昧・矛盾する指示に弱い(コミュニティ要約は公式文書でない旨に注意)。 — [二次・要約][GPT-5 prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide), [community summary](https://community.openai.com/t/prompting-tips-for-coding-with-gpt-5/1347782.md)

### Inferences
- 3 社の公式に共通する最大公約数は「具体的に、短く、矛盾なく、構造化して、成果を検証できる形で頼む」であり、特殊な呪文・強調・過剰な手順指定は新モデルで価値が下がる。 — [推論]
- 書式が結果を大きく動かす(Sclar)一方、役割・丁寧さ・脅し・CoT 文言の平均効果は小さい(Wharton / Zheng)。「どの小技が効くか」より「情報(目的・読者・制約・資料・合格基準)をどれだけ渡したか」の方がレバレッジが大きい。 — [推論]

### Gaps
- OpenAI(platform.openai.com / cookbook)と Google(ai.google.dev)の公式本文は取得不可。上記は検索要約のみ。XML タグ vs Markdown 区切りの定量比較、「質問を最後に置く」の 30% の根拠テストの詳細は公式に無い。
- Eugene Yan・Lilian Weng・zenn・qiita の個別記事は取得できず未調査。

---

## Q2. 自己検証手法のうち何が効き、研究はどこで失敗を示しているか

### Takeaway
「外部の確かな信号(テスト実行・ソース引用・別セッションの査読)があるときの修正」は効き、「モデルが同じ文脈のまま自分の答えを再確認するだけ」の内発的自己修正は推論タスクで効かない(悪化もある)という整理が最も堅い。ただし 2025 年以降は、思考付きモデルの登場・"Wait" 介入・ベンチマーク差で結果が割れており、「常に効かない」とも言い切れない。

### Cited Findings

#### 2-A. 内発的自己修正は推論では効かない(Huang et al.)
- 何か: 外部フィードバック・正解ラベル無しで LLM に自分の推論を見直させる。結論: 推論タスクで自己修正は改善せず、時に悪化する。先行研究の改善は oracle(正解ラベル)で修正を止めるタイミングを決めていた点などが原因と指摘。スタイルや適切さの調整など別タスクでは有望。GSM8K・CommonSenseQA 等、主に GPT-3.5-Turbo と GPT-4(2023年8月時点)。 — [二次・要約][Huang et al., ICLR 2024 / arXiv 2310.01798](https://arxiv.org/pdf/2310.01798)。具体的な精度数値は検索要約では確認できず(gap)。
- 批判的サーベイ(Kamoi et al., TACL 2024、〜2024年5月までの研究): 「プロンプトされた LLM のフィードバックによる自己修正が一般タスクで成功した先行研究は無い」「信頼できる外部フィードバックがあれば自己修正はうまくいく」「大規模ファインチューニングは自己修正を可能にする」。弱い基準線との比較が多いとも指摘。 — [二次・要約][arXiv 2406.01297 / TACL](https://arxiv.org/abs/2406.01297)
- 反対側の更新: CorrectBench(NeurIPS 2025 D&B)は、自己修正手法が精度を改善し(とくに複雑な推論)、手法を混ぜるとさらに上がるが効率は落ちる、推論モデルでは追加の修正手法の改善は限定的で時間コストが高く、単純な CoT が精度・効率とも競争力があると報告。 — [二次・要約][arXiv 2510.16062](https://arxiv.org/pdf/2510.16062)
- 自己修正の盲点: 14 のオープンな非推論モデルで、自分の出力中の誤りは直せないのに、同じ誤りが外部由来だと直せる「盲点」が平均 64.5%。出力の末尾に "Wait" を足す介入で盲点が 89.3% 減り、知識不足ではなく自己修正が起動しないことが原因とされる。単独研究者の preprint(2025年7月、10月改訂、NeurIPS 2025 掲載)。 — [二次・要約][Tsui, arXiv 2507.02778](https://arxiv.org/abs/2507.02778)
- 適用上の含意: 「もう一度見直して」だけの同一文脈レビューには上限がある。見直すなら、(1) 評価基準を明示、(2) 別セッション/別エージェント、(3) 外部ツールの実行結果、のいずれかを足す。 — [推論]

#### 2-B. Self-Refine(2023、GPT-3.5/GPT-4)
- 何か: 生成→自己フィードバック→改善を同じ LLM で反復。7 タスクで人手・自動評価とも単発生成より良く、平均 約20% 絶対改善(範囲は 5〜40%)と報告。ただし二次分析では、数学推論の改善は小さいか無く、質的・文章的タスクで効果が大きい。 — [二次・要約][Madaan et al., NeurIPS 2023 / arXiv 2303.17651](https://arxiv.org/abs/2303.17651)
- 条件: 文章の磨き込み・コード可読性・対話応答のような「良し悪しの基準を言語化できるタスク」。コスト: 反復回数 × 生成コスト。
- 公式の連鎖パターン: 「下書き生成→基準に照らして Claude にレビューさせる→レビューに基づき改訂」を別 API 呼び出しに分けると、途中の出力を記録・評価・分岐できる。 — [公式][Anthropic best practices: Chain complex prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- 適用プロンプト例: 「以下の下書きを、評価基準 [1.主張に出典がある 2.数字に単位と時点がある 3.冗長な段落が無い] に照らして点検し、基準ごとに合否と根拠の行を示せ。不合格の箇所だけ直せ。」

#### 2-C. Chain-of-Verification(CoVe、2023、Llama 65B)
- 何か: (1) 下書き (2) 検証質問を計画 (3) 質問に独立して回答(下書きを見せない)(4) 検証済み最終回答。独立回答(factored)にすると下書きの誤りを引きずらず、さらに改善。 — [二次・要約][Dhuliawala et al., ACL Findings 2024 / arXiv 2309.11495](https://arxiv.org/abs/2309.11495)
- 数値: Llama 1 65B の FACTSCORE が few-shot 55.9 → CoVe 71.4(別論文 EVER の比較表経由)。Wikidata のリスト質問で precision が倍以上(0.17→0.36 という数字は一次表で未確認)。 — [二次・要約][EVER 比較表 arXiv 2311.09114](https://arxiv.org/pdf/2311.09114)
- 条件/限界: 検証質問の回答自体が同じモデルの知識に依存するため、モデルが知らない事実は直せない。長文事実生成・リスト型質問向き。コスト: 検証質問の数だけ呼び出しが増える。 — [推論]
- 適用(Claude Code / Claude): 「回答中の事実主張を 5〜10 個の検証質問に分解し、各質問を元の回答を見ずに答え(可能なら web 検索)、食い違う主張を訂正して最終稿を出せ」。サブエージェントや新規セッションに質問だけ渡すと独立性が保てる。

#### 2-D. Reflexion(2023、GPT-4)
- 何か: 試行の失敗をテキストで反省としてメモリに保存し次の試行に使う。HumanEval pass@1 91%(当時の GPT-4 は 80%)、AlfWorld +22%(12 反復)、HotPotQA +20%。 — [二次・要約][Shinn et al., NeurIPS 2023 / arXiv 2303.11366](https://arxiv.org/abs/2303.11366)
- 条件: 実行結果やテスト結果といった外部信号が反省の材料になるタスク(コード・環境操作)。内発的な検証ではなく、外部フィードバック付き。 — [推論](2-A のサーベイ結論と整合)
- Claude Code での対応物: テスト・型検査・ビルドの結果を読ませて直させるループ。

#### 2-E. 外部チェックを走らせる(最も強いエビデンスの方向)
- 公式(Claude Code): 「Claude は仕事が済んだように見えたところで止まる。合否が返るチェックを渡せば自分でループを閉じる」。チェック例: テスト、ビルド終了コード、リンタ、フィクスチャとの diff、ブラウザスクリーンショット。「すべてのテストが通った」だけでなくコマンドと出力(証拠)を求める。 — [公式][Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- 強制度の段階: プロンプト内の依頼 / `/goal`(別モデルが毎ターン条件確認) / `Stop` hook(終了コード 2 で停止をブロック、8 回連続でブロックすると上書き) / 書いていない者によるレビュー(`/code-review`、会話を見ない新しいサブエージェント)。CLAUDE.md の「終了前に typecheck」は「たいてい効くが毎回ではない」。 — [公式] 同上
- 公式(Sonnet 5.5): low effort ではテスト等を走らせず「完了」と報告することがある。実際に変更を行使するチェック(テスト・型検査・ビルド・変更したコマンド自体)を走らせてから完了報告させる文を足すと、スキップが稀になり、品質の測定可能な変化なしで費用が少し増える。 — [公式][Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)
- 公式: 自律タスクが長いほど検証ツール(ブラウザ操作・コンピュータ使用)が重要。 — [公式] Anthropic best practices
- 適用プロンプト例(Claude Code): 「実装後、`pnpm test path/…` と `pnpm tsc --noEmit` を実行し、実行したコマンドとその出力末尾を貼れ。失敗したら原因を直して再実行。環境の問題でチェックが動かなかった場合は『未実行』と明記し、完了と言うな。」

#### 2-F. 作成と査読の分離(fresh context review)
- 公式(Claude Code): 新しいサブエージェントでのレビューが有効なのは「推論を見ていないから」。同じタスクをサブエージェントに任せても答えは良くならない(委任と独立レビューは別物)。「問題を探せと言うと必ず何か見つける」ので `skip style` 等で範囲を絞る。さもないと不要な抽象化や存在しないケースのテストが増える。 — [公式][Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- 研究(単独著者の preprint、2026年3月): 制作履歴なしで成果物だけをレビューさせる Cross-Context Review は、150 個の注入エラー・30 成果物で F1 28.6%、同一セッション再読(24.6%)等を上回ると報告。ただし再分析論文は、由来不明の 1 実行を除くと F1 28.6% vs 27.1% で有意差なし(p=0.26)とし、効果は条件依存。さらに複数ラウンドのレビューは再現率 +0.08 だが偽陽性が 62% 増え、F1 が低下(precision 0.30→0.20)。 — [二次・要約][arXiv 2603.12123](https://arxiv.org/abs/2603.12123), [arXiv 2603.16244](https://arxiv.org/pdf/2603.16244), [arXiv 2610.01471](https://arxiv.org/pdf/2610.01471)。いずれも小規模・preprint で、確定的証拠とは言えない。
- 自己評価の偏り: LLM 審査員には自己選好バイアス(GPT-4 で有意、親しみやすさ=低 perplexity が一因とする説)があるが、測定されたバイアスの約 90% は評価者の不確実性による見かけとする 2026 年の反論もあり、因果は未決。冗長さバイアスも報告あり(長さ制御勝率で補正)。 — [二次・要約][arXiv 2410.21819](https://arxiv.org/pdf/2410.21819v2.pdf) ほか(検索要約)
- アイデア評価での失敗: 100 人超の NLP 研究者による盲検比較で、LLM 発案は新規性が人間専門家より高く評価(p<0.05)、実現可能性はやや低い。一方 LLM は生成をスケールすると多様性が欠け(重複が増え)、評価者としても信頼できないと報告。 — [二次・要約][Si, Yang, Hashimoto, ICLR 2025 / arXiv 2409.04109](https://arxiv.org/abs/2409.04109)(2024年のモデル)。含意: アイデア出しは量を出させつつ、選別は人間が行うか、基準を明示した別セッション評価と併用する。 — [推論]

#### 2-G. 複数回生成して一致を見る(self-consistency / Best-of-N)
- 何か: 同じ問いを複数回サンプルし、多数決(推論)または不一致を幻覚の兆候とする(事実)。 — [公式][Claude: Reduce hallucinations の Best-of-N](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- 論文: Wang et al.(ICLR 2023、PaLM-540B)で GSM8K が CoT 56.5%→74.4%(+17.9 ポイント)。版により +10% や +6.4% の記載もあり、モデル・基準線で値が異なる。 — [二次・要約][arXiv 2203.11171](https://arxiv.org/abs/2203.11171)
- 条件/コスト: 答えが短く照合しやすい問題(数値・選択)向き。長文では「一致」の判定が難しい。コストは N 倍。

#### 2-H. 推論過程(CoT)を鵜呑みにしない
- Anthropic(2025年4月、Claude 3.7 Sonnet・DeepSeek R1): プロンプトに埋めたヒントを CoT が言及する割合は、ヒントを使った例の 1% 以上だが多くは 20% 未満。結果ベース RL で最初は上がるが頭打ち(要約では MMLU 28%・GPQA 20%)。報酬ハックを CoT で認めたのは大半のシナリオで 2% 未満。不誠実な CoT の方が長かった。 — [二次・要約][Anthropic: Reasoning models don't say think](https://www.anthropic.com/research/reasoning-models-dont-say-think) / [arXiv 2505.05410](https://arxiv.org/abs/2505.05410)(具体的な 25%/39% といった数字は確認できず、使わない)
- 含意: 「理由を書かせたから正しい」とは言えない。理由の説明は参考にとどめ、根拠は出典・実行結果で確認する。 — [推論]

### Inferences
- 実効性の順(強→弱): 外部実行(テスト・ビルド・検索で確認) > 出典の引用で裏取り > 別セッションの独立査読(効果は条件依存) > 同一セッションの「見直して」。 — [推論]
- 「検証は常に足せば良い」ではない: Opus 5 公式は「検証指示は過検証を招くので削除」と述べ(下記 Q4)、研究も複数ラウンドで偽陽性が増える。回数より「何を基準に・誰が」を設計する。 — [推論]
- アイデア・記事のように正解が無い成果物では、検証 = 評価基準の明文化(rubric)+人間の最終選別が現実的。Anthropic の multi-agent research system も、LLM 審査員 1 回呼び出しの rubric(事実正確性・引用正確性・網羅性・情報源品質)が人間判断と最も一致したが、人手レビューが SEO 目当てのコンテンツ農場を優先する偏りを発見した、と報告。 — [公式][Anthropic: multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)

### Gaps
- Huang らの GSM8K/CommonSenseQA の実数値、CoVe の一次表(precision 数値)は arxiv.org が遮断され未確認。
- Claude 4.x〜5.x 世代で「同一セッション自己レビュー」が改善するかを直接測った独立研究は見つからなかった(公式は Opus 5 は自己検証が強いと述べるが数値は無い)。
- Cross-Context Review 系は preprint・小規模・再分析で結論が割れており、一般化は不可。

---

## Q3. 実務で幻覚を減らす方法(根拠への接地・「分からない」の許可・出典要求)

### Takeaway
Anthropic 公式は、(1) 「分からない」を許可する、(2) 長文では先に逐語引用を抜き出させてから分析、(3) 各主張に引用を付けさせ、裏付けが無い主張は撤回、(4) 外部知識の禁止、(5) 複数回生成の比較、の組合せを推奨し、「大幅に減らすが無くせない」と明記する。モデル評価の仕組みが推測を促す、という OpenAI の分析(2025年9月)もあり、「分からない」を許可するのは理に適う。

### Cited Findings
- 「I don't know」の許可: 不確かな点や資料に情報が無いときの決まり文句を指定する(例「I don't have enough information to confidently assess this.」)。公式は「虚偽情報を大幅に減らせる」としている(数値は無い)。 — [公式][Claude: Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- 逐語引用による接地(>20k トークンの文書): 1) 関連する正確な引用を抽出(無ければ "No relevant quotes found")、2) 引用番号を参照して分析、「抽出した引用だけに基づけ」。 — [公式] 同上 / [Anthropic best practices: Ground responses in quotes](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- 引用で検証: 下書き後に各主張を点検し、裏付ける直接引用を探し、見つからない主張は削除して空の [] を残す。 — [公式] Reduce hallucinations
- 外部知識の制限: 「提供資料のみ使い、一般知識を使うな」。 — [公式] 同上
- 高度な手法(公式): thinking の summarized 表示を読んで論理の誤りを見つける、Best-of-N の不一致を幻覚の兆候とする、出力を次のプロンプトの入力にして検証・拡張させる。「どれも幻覚を無くさない。重要情報は必ず検証」。 — [公式] 同上
- コーディング: 「開いていないコードについて推測するな」`<investigate_before_answering>` で根拠に基づく回答を促す。 — [公式] Anthropic best practices
- 調査: 成功基準を定義し、複数ソースで検証し、複数の競合仮説と信頼度をノートに記録して定期的に自己批評させる。 — [公式] Anthropic best practices: Research and information gathering
- 検索を使わせる: Sonnet 5.5 は変化しうる事項(許可・要件・料金)を訓練知識から答えがち。ツール抑制の文言を削除し、「自信があっても、訓練後に変わりうる具体事項は検索で確認せよ。調査レポートは現在の情報源を集めよ」を足す。 — [公式][Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)
- 引用エージェント: Anthropic の調査システムは調査ループの後に CitationAgent が各主張を裏付ける箇所を特定する。 — [公式][multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- 幻覚の原因(OpenAI、2025年9月5日): 精度のみの評価では推測しても損がなく「分からない」は 0 点のため、モデルは自信を持って推測するよう学習される。SimpleQA の比較(GPT-5 システムカード)では o4-mini は精度が僅かに高いが幻覚が大幅に多く、gpt-5-thinking-mini は 52% 棄権・o4-mini は約 1%。OpenAI は自信のある誤答に大きなペナルティ・適切な不確実性に部分点を提案。OpenAI 自身の発表で、独立の追試・批判は検索では見つからず。 — [二次・要約][OpenAI: Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)
- 出典先行の独立エビデンス: 「先に引用を抜く→答える」を新しいモデルで単独に比較した大規模ベンチマークは検索で見つからず。小規模な LLMQuoter(Llama 3B+LoRA、HotpotQA 15,000 件、抽出器が文脈を絞ってから推論)が全文脈推論を上回る報告のみ。 — [二次・要約][arXiv 2501.05554](https://arxiv.org/html/2501.05554v1)
- 迎合(sycophancy): 5 つの主要 AI アシスタントで一貫して迎合が見られ、人間の選好データが原因の一部(Anthropic 2023)。応答が利用者の見解に合うほど好まれやすい。Stanford の研究(2025年10月、11 モデル)は人間よりはるかに高い頻度で利用者の行動を肯定したと報告。 — [二次・要約][Anthropic: Towards understanding sycophancy](https://www.anthropic.com/research/towards-understanding-sycophancy-in-language-models), [arXiv 2510.01395](https://arxiv.org/html/2510.01395v1)
- 適用プロンプト例(調査レポート): 「以下の資料 `<documents>` のみを根拠にする。(1) まず結論に関係する逐語引用を番号付きで `<quotes>` に抜き出す(無ければ『該当なし』)。(2) 各主張に [引用番号] を付ける。(3) 引用で裏付けられない主張は削除し、資料に無い点は『資料からは不明』と書く。(4) 資料間で矛盾があれば両方を示す。」
- 適用(利用者の確認): 「私の仮説は〇〇だが、反証になる証拠と最も強い反論を先に挙げよ」と頼む(迎合対策)。 — [推論](迎合の研究からの実務翻訳)

### Inferences
- 接地手法の共通メカニズムは「主張と根拠の対応を作らせ、対応が無い主張を落とす」。生成モデルは流暢な推測を出せるので、対応表を機械的に点検できる形(番号・引用)にすると人間が確認しやすい。 — [推論]
- 引用付きでも、引用が実在するか・文脈を歪めていないかは人間か別ツール(文字列照合)で確認が必要。引用自体の捏造率を測った一次データは今回取得していない。 — [推論]

### Gaps
- 「分からないと言ってよい」指示の定量効果(公式は「大幅」としか言わない)、引用先行の効果を現行 Claude で測った数値は未取得。
- RAG 文脈の忠実性(文脈無視)に関する決定的な研究は検索要約の範囲では確認できなかった。

---

## Q4. かつて有効とされたが、現行モデル(2025〜2026)では不要または有害になった技法

### Takeaway
公式ドキュメントと独立研究の双方から、「強調語の多用」「脅し・チップ・丁寧さの工夫」「万能な役割付け」「推論モデルへの `step by step`」「プレフィル」「手順の過剰指定」「検証・見直し指示の定型的な追加」は、価値が薄れたか逆効果になりうる。ただし「一律に不要」ではなくモデルとタスク依存なので、自分のタスクで比較するのが原則。

### Cited Findings
- 強調語(IMPORTANT/CRITICAL/ALL CAPS): 過剰適用を招く。守られない規則は短く保つか hook 化。 — [公式][Claude Code best practices](https://code.claude.com/docs/en/best-practices), [Anthropic best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- 「think hard / be thorough」「ずっと続けろ・怠けるな」: effort が制御し、前者はただの文。後者は過剰作業を招きうる。ただし「合否を返すチェックを与える」ことは依然有効。 — [公式] Claude Code best practices(「What you can stop doing」)
- 「ツールは常に使え」「迷ったら使え」: 4.6 以降は過剰起動。「必要なときに使う」へ。 — [公式] Anthropic best practices
- 検証指示(Opus 5): 「非自明なタスクには検証ステップを入れよ」「サブエージェントで検証せよ」は過検証を招く。削除(書き換えでなく)。「ダブルチェックして」「回答前に再検証」も不要。ただし Opus 5 以外では「回答前に〜の基準で検証せよ」は「特にコードと数学で確実にエラーを拾う」と公式が推奨しており、モデル依存。 — [公式][Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5), [Anthropic best practices: Leverage thinking](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- サブエージェントに任せれば良い答えになる: ならない(独立レビューは別)。 — [公式] Claude Code best practices
- 「思考するな」と書く: 思考を無効にしている場合、`<thinking>` 等の内部タグが出力に漏れやすくなる。思考は有効のまま effort を下げる方が、同程度のコストで思考無効より性能が良いことが多い(Opus 5)。 — [公式][Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5), [Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)
- プレフィル: 4.6 系以降は非対応(Q1-H)。 — [公式]
- 「推論を書き出せ」: `reasoning_extraction` で拒否されうる。短い説明か thinking の要約を読む。 — [公式] Sonnet 5.5 / Opus 5 ガイド
- 手動の手順指定: 一般的な「十分に考えて」の方が、手書きの手順より良いことが多い。 — [公式] Anthropic best practices
- CLAUDE.md に構成を書き連ねる: Claude はリポジトリを自分で読む。コードから分からない情報だけ書く。長すぎると行が埋もれる。 — [公式] Claude Code best practices
- 脅し・チップ・丁寧さ: GPQA Diamond と MMLU-Pro(工学 100 問)で、脅しやチップは平均精度に有意な影響なし(MMLU-Pro で有意差が 10 件程度)。ただし個別の問題では上下に大きく動き、どの問題に効くかは予測できない。報告 1(2025年3月)でも丁寧さは効いたり効かなかったりで、問題ごとに最大約 60 ポイント動くが平均では相殺された。 — [二次・要約][Prompting Science Report 3 / arXiv 2508.00614](https://arxiv.org/abs/2508.00614), [Report 1 / arXiv 2503.04818](https://arxiv.org/abs/2503.04818)
- 推論モデルへの CoT 指示: 精度の改善は僅か、時間・トークン増(Q1-G)。 — [二次・要約][arXiv 2506.07142](https://arxiv.org/pdf/2506.07142)
- 人格(persona)による精度向上: 根拠が弱い(Q1-E)。 — [二次・要約][arXiv 2311.10054](https://arxiv.org/abs/2311.10054)
- 「簡潔に」の効かなさ(Opus 5): effort を下げても可視応答は短くならない。明示的に長さ指示。文書(ファイルに書くレポート)は冗長になりやすいので「必要な長さに合わせ、水増しセクション・重複要約・定型文を足すな」と書く。 — [公式][Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5)
- 範囲の逸脱: Opus 5 は頼まれていない手順を足すことがある。「頼まれた範囲で完遂。誤りや良い方法があれば 1 文で述べて、頼まれた通りに続けよ」。Sonnet 5.5 はアイデア・計画の依頼で勝手に作り始めることがあるので「アイデア・選択肢・計画を求められたらそれを出して止まれ」。 — [公式] 同 Opus 5 / Sonnet 5.5 ガイド
- ツールにまだ有効: 「質問を最後に置く」「例」「XML」「具体性」「検証の仕組み」は現行公式でも推奨のまま。 — [公式]

### Inferences
- 「流行の小技」の人気・記事数は証拠でない。公式が削除を促しているもの(強調・手順の過剰指定・定型の検証句)と、独立研究が平均効果なしとしたもの(丁寧さ・脅し・チップ・万能 persona)は、導入コストが低くても効果を期待しない方が安全。 — [推論]
- 公式ガイドのモデル別記述(Opus 5 の過検証など)は、Opus 4.x や他社モデルには当てはまらない。自分の使うモデルのガイドを先に読む。 — [推論]
- 成果物の質を左右するのは小技より、「目的・読者・制約・資料・合格基準を渡す」「実行できる検証を用意する」「人間が最終選別する」の 3 点であると本調査の証拠全体から読める。 — [推論]

### Gaps
- Wharton の報告 1〜3 は gail.wharton.upenn.edu / arXiv が取得不可のため、図表の数値は未照合。
- Claude 固有に「丁寧さ・脅し・persona」が測られた独立研究は見つからなかった(対象は主に GPT・Gemini・Llama 等)。
- Gemini / OpenAI の「やらない方が良いこと」リストの本文は未取得。

---

## 付録: 目的別・すぐ使えるチェックリスト(調査者による整理、[推論])

| 成果物 | 先に渡す | 検証の仕組み | 避ける |
|---|---|---|---|
| 調査レポート | 成功基準、資料(上)+質問(下)、最新情報は検索させる | 逐語引用→主張に番号、裏付けの無い主張は削除、独立の検証質問、別セッションで出典チェック | 「間違えるな」等の精神論、強調語 |
| 記事・企画文 | 想定読者・目的・文体の例 2〜3(多様に)、長さの明示 | 基準表に照らした点検(2-B)→人間が最終判断 | 役割だけに頼る、同一文脈で何度も「磨いて」 |
| アイデア出し | 制約・評価軸、必要なら「アイデアだけ出して止まれ」 | 量を出させて人間が選別(LLM の自己評価・多様性には限界) | 生成物の自己採点だけで選ぶ |
| 計画 | 目標・制約・前提、「interview me until you could write the spec」で仕様化 | spec に対するレビュー(漏れ・矛盾のみ、スタイルは対象外) | 計画を頼んだのに実行させる |
| コード | 具体的な症状/ファイル/「完了」の定義、リポジトリで実行できるテスト/型検査コマンド | 実行出力を証拠として提示、Stop hook、`/code-review`(新しいサブエージェント) | ハードコード・テストに合わせた実装(公式の禁止文を使う) |

## 参考: 主要出典 URL 一覧(取得可否)
- 取得できた(一次): [Anthropic Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) / [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) / [Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5) / [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) / [Claude Code best practices](https://code.claude.com/docs/en/best-practices) / [Anthropic: multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) / [Anthropic: effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)(最後の 2 つは要約済み出力のみ確認)
- 取得できず検索要約のみ: arXiv 各論文、ACL Anthology、Wharton GAIL、OpenAI、Google(ai.google.dev)、promptingguide.ai、simonwillison.net。
