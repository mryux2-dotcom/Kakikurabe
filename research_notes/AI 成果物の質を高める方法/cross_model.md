# Claude と他モデル(Gemini / GPT)の併用による成果物の質向上

> 調査日: 2026-12-07。証拠レベル: [公式] [論文] [実践者] [二次・要約] [推論]。
> 重要な制約: この環境では WebFetch が arxiv.org と ai.google.dev に接続できず(allowed network 外、DNS 解決失敗)、一次ページの本文を直接読めなかった。以下の記述は WebSearch が返した要約(検索結果の抜粋)に基づく。URL が公式ドメインでも、本文を自分で確認していないものは「[公式(検索要約経由・未確認)]」と記す。数値・モデル名・価格・上限は必ず公式の最新ページで再確認すること。arxiv.org / ai.google.dev を許可すれば追加確認できる。

## 1. 異なるモデルファミリーを組み合わせると品質は上がるか(同一モデルの複数回利用との比較、効かない場面)

### Takeaway
証拠は割れている。Mixture-of-Agents (MoA) の原論文は「異種モデルの混合が有益」と主張するが、追試(Self-MoA)は「最良モデル1つを複数回サンプリングする方が多くの場面で上」と報告している。クロスモデルのレビューは「誤りの重なりが部分的(Jaccard 41.2%)なので補完にはなる」が、「同一モデルを新しいセッションでレビューさせた場合と有意差なし」という統制実験もあり、万能ではない。

### Cited Findings
- MoA(Wang ら, ICLR 2025)は、各層に複数 LLM を置き前層の出力を補助情報として次層が統合する構成。AlpacaEval 2.0 で オープンソースのみの混合が 65.1% を出し GPT-4o の 57.5% を上回ったと報告。「異種モデルの応答は同一モデルの応答より寄与が大きい(collaborativeness)」と主張。 [論文] — [ICLR 2025 poster](https://iclr.cc/virtual/2025/poster/28787), [arXiv 2406.04692](https://arxiv.org/html/2406.04692v1)(検索要約経由)
- MoA は役割を proposer(候補生成)と aggregator(統合)に分け、良い aggregator は自分より質の低い入力が混じっても品質を維持・向上させるべきとする。 [論文] — [ICLR 2025 proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5434be94e82c54327bb9dcaf7fca52b6-Abstract-Conference.html)
- 反証: Li ら「Rethinking Mixture-of-Agents: Is Mixing Different LLMs Beneficial?」(arXiv 2502.00674、TMLR 2026 掲載との記載あり)は、単一の最良モデルから複数出力を集約する Self-MoA が多くの場面で通常の MoA を上回ると報告(AlpacaEval 2.0 で +6.6% との要約)。サブタスクごとに得意なモデルが異なる構成の課題でも、混合戦略が Self-MoA を上回ったのは2つだけで差は 0.17% と 0.35%。 [論文(検索要約経由)] — [arXiv 2502.00674](https://arxiv.org/html/2502.00674v1), [Emergent Mind](https://www.emergentmind.com/papers/2502.00674)
- 2026年の別論文(arXiv 2603.20324)は、合成(synthesis)型の集約では同質の Self-MoA チームがしばしば勝つが、異種チームも単一モデルには勝ちうると報告。 [論文(検索要約経由)] — [alphaxiv 2603.20324](https://www.alphaxiv.org/abs/2603.20324.md)
- Multi-agent debate: Choi ら「Debate or Vote」は、7つのベンチマークで多数決が debate と同等で、異種エージェント集団でも多数決が debate 各種とほぼ並ぶと報告(debate の利得の大半は多数決で説明できる)。 [論文(検索要約経由)] — [arXiv 2508.17536](https://arxiv.org/pdf/2508.17536)
- Zhang ら(Stop Overvaluing Multi-Agent Debate)は、MAD が CoT や Self-Consistency に確実には勝てないと報告。Wynn ら「Talk Isn't Always Cheap」は、debate が多数決より悪化しうり、特に異種 LLM で顕著と報告。 [論文(検索要約経由)] — [arXiv 2502.08788](https://arxiv.org/pdf/2502.08788), [arXiv 2509.05396](https://arxiv.org/html/2509.05396v2)
- 異種性の効果は一様でない: PACE 論文では、より良い単一モデル版と比べた効果の符号がフレームワークごとに異なり、単一モデル版を下回る例もある。同じ多様なチームが多数決では利点を示さないとする2026年論文もある。 [論文(検索要約経由)] — [PACE arXiv 2611.17610](https://arxiv.org/pdf/2611.17610)
- クロスモデルレビュー: 「When Does a Second Model Help? Cross-Model Review in LLM Verification」(arXiv 2610.01471)。30 成果物・150 個の仕込み誤り・10 条件・900 レビューの統制実験。上位クラスの別モデルのレビューと「同一モデル・新規セッション」のレビューの F1 に有意差なし。両者が見つける誤りは部分的に異なる(Jaccard 重複 41.2%)。同一モデル+別モデル各1回で 85/150 (56.7%)、同一モデル2回で 64/150 (42.7%)。ただしこの差は「別モデル(上位)を2回」と明確には分離されていない。軽量な別モデルのレビューは同一モデルのレビューより良くない。 [論文(検索要約経由)] — [arXiv 2610.01471](https://arxiv.org/pdf/2610.01471)
- 同論文の二次要約によれば、コードは生成モデル自身を新規セッションでレビュー、散文は別ベンダーに回す、3人目のレビューアは +1.3pt のみで2人で止める、という運用則が示唆される(文書では順位が逆転との記述もあり)。この部分は二次要約で原論文未確認。 [二次・要約] — [agentpatterns.ai](https://agentpatterns.ai/verification/cross-model-review-independence/)
- 関連: 「Review Rarely Beats the Stronger Model」(arXiv 2610.15897)は、レビューは強い方のモデルに勝ちにくいと示唆するタイトル。内容は未確認。 [論文(タイトルのみ確認)] — [arXiv 2610.15897](https://arxiv.org/pdf/2610.15897)
- LLM 同士の誤りは独立でない: 「Correlated Errors in Large Language Models」(arXiv 2506.07962)は、LLM-as-judge ではモデル・ジャッジの組ごとに正解データで誤り指標を較正すべきと指摘。別の論文は、ジャッジと対象モデルの一致を独立な検証と解釈できないとする。 [論文(検索要約経由)] — [arXiv 2506.07962](https://arxiv.org/pdf/2506.07962), [arXiv 2604.07650](https://arxiv.org/pdf/2604.07650)
- 自己選好バイアス: 判定者の「自己選好」は判定精度と交絡している(誤例への偽陽性が原因)との指摘。より強いモデルは誤ったときの有害な自己選好が顕著で、長い CoT が緩和するとの報告。 [論文(検索要約経由)] — [arXiv 2504.03846](https://arxiv.org/html/2504.03846v3)
- 実践者の主張: 同一モデルによる自己レビューより敵対的なクロスモデルレビューが良い、という趣旨のブログがある(定量根拠は未確認)。 [実践者] — [dev.to](https://dev.to/john_wade_dev/when-one-model-reviews-its-own-work-the-case-for-adversarial-cross-model-review-37k1)

### Inferences
- [推論] 効果が出やすい条件は、(a) 各モデルが「異なる種類の誤り」を出す検証・レビュー用途、(b) 弱い方のレビューアにしない(上位モデル同士)、(c) 2者程度で止める、の3点に見える。生成の合成(MoA 的な混ぜ合わせ)は、最良モデル1つの複数サンプルに負けうる。
- [推論] 「別ファミリーなら独立な目が得られる」とは言えない。誤りは相関し、自己選好もある。別モデルは「別の見落としを拾う確率が上がる」程度に期待し、正しさの保証とは扱わない。
- [推論] 日本語の散文成果物(ブログ・文章)については、直接の実証研究を見つけられなかった。実験対象の多くは数学・コード・計画的誤りの検出である。

### Gaps
- 一次ページ(arXiv 本文)を開けず、数値は検索要約経由。特に 2610.01471 の運用則と 2610.15897 の結論は未確認。
- 散文・文章品質に関するクロスモデルレビューの査読済み証拠は見つからなかった。
- 論文の arXiv ID(2603〜2611)は2026年後半のものが多く、査読状況は未確認。

## 2. Claude / Gemini / GPT の現時点での相対的な強み(公式情報と信頼できる評価)

### Takeaway
今回の調査では公式ベンダー資料の本文を取得できず、確認できたのは実践者ブログの比較のみ。それらは相互に矛盾し、旧バージョンの比較も混じるため、「どれが総合最強」とは言えない。大まかな傾向(Claude=大規模コードの多ファイル作業・レビュー、GPT=速度・ターミナル系エージェント、Gemini=長コンテキストと価格)は実践者の間で比較的一致するが、ベンチマーク根拠としては弱い。

### Cited Findings
- 2026年3月時点の比較記事は、先頭集団は拮抗しどのベンチマークを見るかで結論が変わると述べる。結果はモデルだけでなくエージェント実装にも依存する。 [実践者] — [dev.to: AI coding war](https://dev.to/pudgycat/the-ai-coding-war-is-over-nobody-won-52g)
- Claude: 大規模コードベース・複雑なリファクタリング・コードレビューに強いとする記述が複数(例: Claude Opus 4.6 を長文・大規模コード向けとする)。 [実践者] — [dev.to](https://dev.to/lemondata_dev/claude-opus-46-vs-gpt-5-vs-gemini-25-pro-which-flagship-ai-model-wins-in-2026-5eli), [dev.to](https://dev.to/sean_2148a807e8325f444e21/i-tested-gpt-54-vs-claude-opus-46-vs-gemini-31-pro-on-5-real-coding-tasks-15ob)
- GPT: 低レイテンシ(特に短いプロンプト)、ターミナル自動化(GPT-5.3-Codex)に向くとの記述。 [実践者] — [dev.to](https://dev.to/lemondata_dev/claude-opus-46-vs-gpt-5-vs-gemini-25-pro-which-flagship-ai-model-wins-in-2026-5eli)
- Gemini: 1M トークンのコンテキスト、長文書処理、価格面の優位とする記述。 [実践者] — [dev.to](https://dev.to/johalputt/2026-llm-context-window-benchmark-claude-4-vs-openai-o3-vs-gemini-3-for-100k-token-code-files-3amp)
- 矛盾: ある記事は Gemini 3 Flash が SWE-Bench Verified で 94%(Claude Opus 4.5 は 91%、GPT-5.2 は 87%)とするが、別記事は Gemini が純粋なコーディングで劣ると述べる。モデル名・世代が混在し、数値の出典も不明。 [実践者] — [dev.to](https://dev.to/pockit_tools/gpt-5-vs-claude-opus-45-vs-gemini-3-the-2026-ai-coding-model-showdown-2ofa)
- 多数の記事が「1つに決めずタスクごとに使い分けよ」と推奨している。 [実践者] — 上記各記事
- 検索グラウンディング: Gemini API の料金表では Grounding with Google Search が無料枠で 1日 500 リクエストまでと読める(検索要約)。 [公式(検索要約経由・未確認)] — [ai.google.dev pricing](https://ai.google.dev/gemini-api/docs/pricing)

### Inferences
- [推論] 「長大な資料の一括読み込み」「Google 検索での根拠取得」「画像・動画・音声の入力」は Gemini を補助に使う理由として最も筋が通る(コンテキスト長とグラウンディングは仕様として確認しやすい項目)。ただし公式の最新仕様を未確認。
- [推論] 文章(日本語の文体など)の優劣を示す信頼できる比較は見つからなかった。使い分けの根拠にするなら、自サイトの実タスクで少数の盲検比較をするのが確実。

### Gaps
- Anthropic / Google / OpenAI の公式モデル比較・モデルカード・リリースノートの本文を取得できなかった(ai.google.dev・arxiv.org に接続不可、他ドメインは未試行)。
- LMArena 等の第三者評価、Artificial Analysis などの独立評価は今回未調査。
- 現行モデル名(Claude の最新世代、Gemini 3 系、GPT-5 系)の正確な一覧は未確認。検索結果には Gemini 3.1 / 3.5 / 3.7 など互いに整合しない名称が出た。

## 3. Claude / Claude Code を他モデルにつなぐツール(設定方法とリスク)

### Takeaway
接続方法は(1) Gemini CLI を呼ぶ MCP サーバー、(2) Gemini API キーで直接呼ぶ MCP サーバー、(3) OpenRouter 経由の「LLM Council」型、(4) 自作の簡単なスクリプト、に大別できる。ほとんどが個人開発の第三者製で、Anthropic は MCP サーバーを管理・監査しないと明記している。人気やスター数は品質の証拠ではない。

### Cited Findings
- Gemini CLI を包む MCP サーバー群(ask-gemini-mcp、jamubc/gemini-mcp-tool など)は、前提として `npm install -g @google/gemini-cli` と認証が必要。登録は `claude mcp add gemini-cli -- npx -y ask-gemini-mcp` のような形。Claude Code 内で `/mcp` により有効性を確認できる。 [実践者(READMEの検索要約)] — [mcpservers.org](https://mcpservers.org/servers/lykhoyda/ask-gemini-mcp), [jamubc README](https://raw.githubusercontent.com/jamubc/gemini-mcp-tool/HEAD/README.md)
- API キー方式のサーバー(Raydius/gemini-for-claude-mcp)は環境変数 `GEMINI_API_KEY` を使う。 [実践者(掲載ページの検索要約)] — [glama.ai](https://glama.ai/mcp/servers/@Raydius/gemini-for-claude-mcp/tree/19024b91b65c0c74574454587420cbd734fdd176)
- 「Claude が迷ったとき自動で別モデルに相談する」構成のgistがあるが、ホスト側の設定が多い。 [実践者] — [gist (AndrewAltimit)](https://gist.github.com/AndrewAltimit/fc5ba068b73e7002cbe4e9721cebb0f5)
- Gemini CLI の無料枠: Google アカウントログイン(Gemini Code Assist for individuals)で 1日 1,000 リクエスト・毎分 60。Gemini API キー(無料)では 1日 250・毎分 10 で Flash 系のみ、と公式クォータ文書にあるとの検索要約。エージェント動作では1プロンプトが複数リクエストになりうる。公式ドキュメントの版や転載で数値が違うため要再確認。 [公式(検索要約経由・未確認)] — [geminicli.com quota](https://geminicli.com/docs/resources/quota-and-pricing), [Google Code Assist quotas](https://developers.google.com/gemini-code-assist/resources/quotas)
- Karpathy の llm-council: ローカル Web アプリ。OpenRouter 経由で複数モデルに同じ質問を投げ、(1)各自回答 (2)匿名化して相互ランク付け (3)議長(chairman)モデルが最終回答を作成、の3段階。既定の議長は `google/gemini-3-pro-preview`。OpenRouter API キーが必要で、ソフトは無料だがモデル利用料がかかる。Karpathy は保守しないと表明しており、フォークが多数ある。 [二次・要約] — [GitHub karpathy/llm-council](https://github.com/karpathy/llm-council), [VentureBeat](https://venturebeat.com/ai/a-weekend-vibe-code-hack-by-andrej-karpathy-quietly-sketches-the-missing), [Analytics Vidhya](https://www.analyticsvidhya.com/blog/2025/12/llm-council-by-andrej-karpathy/)
- 相互ランク付けには冗長な回答を好む偏りがあり、長いが曖昧な回答が短く正確な回答より上位になりうるとの指摘。 [二次・要約] — Analytics Vidhya(上記)
- OpenRouter: プロンプト/補完のログは既定でオフ(メタデータは保持)。ZDR(Zero Data Retention)をグローバル・リクエスト単位で強制可能。ただし上流プロバイダの保持が変数で、ZDR でない「Safety Retention」層もある。BYOK の手数料は、公式料金ページの記述と別資料の記述(最初の100万リクエスト無料/超過後5%)で食い違う。クレジット購入にも手数料(Standard プランで 5.5% との資料)。 [公式(検索要約経由・未確認)] — [OpenRouter ZDR](https://openrouter.ai/docs/features/zdr), [pricing](https://openrouter.ai/pricing), [FAQ](https://openrouter.ai/docs/faq), [capitalandcompute.net(二次)](https://capitalandcompute.net/md/openrouter-ai.md)
- セキュリティ: Anthropic の Claude Code 文書は、MCP サーバーを設定できるが Anthropic は管理・監査しない、自作か信頼できる提供元を使うよう勧める、サーバーごとに許可を設定できる、と述べる。 [公式(検索要約経由)] — [Claude Code security](https://docs.anthropic.com/en/docs/claude-code/security)
- MCP ツール説明は命令としてモデルに読まれるため、tool poisoning や prompt injection の攻撃面になる。7つの MCP クライアント(Claude Code 含む)でツール汚染による prompt injection を調べた論文がある。ファイルシステム/Web 系 MCP とシェル実行の併用は危険を高める。最小権限が推奨される。 [論文/二次] — [arXiv 2603.21642](https://arxiv.org/html/2603.21642), [Socket](https://socket.dev/glossary/mcp-security.md), [Snyk](https://snyk.io/jp/articles/mcp-security-whats-old-is-new-again/)
- 注意: 「OX Security が Claude Code のゼロクリック prompt injection を報告」という dev.to 記事は二次情報で原典未確認。多くの MCP セキュリティ記事は自社スキャナの宣伝を兼ねる。 [実践者] — [dev.to](https://dev.to/techsifted/anthropics-mcp-has-a-security-flaw-heres-what-developers-need-to-know-25hd)

### Inferences
- [推論] 別モデルに渡すのは「作業ディレクトリの内容そのもの」になりやすく、MCP ラッパーがローカルファイルを丸ごと外部に送る可能性がある。送信範囲(どのファイル・どの文章)を制御できる構成が望ましい。
- [推論] 依存を減らすなら、MCP サーバーを入れず、Gemini API を呼ぶ数十行のスクリプトを自作し、レビュー対象テキストだけを渡す方法が最も監査しやすい(Anthropic の「自作か信頼できる提供元」の方針とも整合)。
- [推論] 日本語サイトの文章レビューでは、LLM Council のように常時多数モデルを回すより、「主モデルが書き、別ファミリー1つが批判的にレビュー」の2者構成の方がコスト・手間に見合う。Q1 のレビュー証拠とも合う。

### Gaps
- Codex CLI(OpenAI)や GPT API を Claude Code から呼ぶ MCP/スクリプトは今回具体的に調べていない。
- 各 GitHub リポジトリのコード・README・最終更新・メンテ状況・Issue は直接確認できていない(検索要約のみ)。
- Simon Willison、Zenn、Qiita、note、YouTube などは今回調べていない(日本語の実践記事は未確認)。

## 4. Gemini API キーの取得・無料枠・料金・データ利用規約・キー保管

### Takeaway
キーは Google AI Studio で作成でき、新規は無料枠(Free Tier)から始まる。無料枠は入出力が製品改善に使われ人手レビューの対象になりうるため、機密・個人情報は送らない。課金(Cloud 請求アカウント連携)した有償枠では製品改善に使われない。具体的な上限値・価格は変動が大きく資料間で食い違うため、AI Studio と公式料金ページで確認する。

### Cited Findings
- 無料枠は「テスト目的の低いレート上限」で、AI Studio の利用自体は提供国で無料。有償枠は高いレート上限・追加機能・異なるデータ取扱い。新規アカウントは無料枠から始まり、請求アカウントを連携して前払いすると有償枠に移る。 [公式(検索要約経由・未確認)] — [Gemini API billing](https://ai.google.dev/gemini-api/docs/billing), [pricing](https://ai.google.dev/gemini-api/docs/pricing)
- 料金表には「Used to improve our products」の項目があり、無料は Yes、有償は No(例: Live API の表)。課金文書は、有償枠ではプロンプトと応答が Google 製品の改善に使われないと述べる。 [公式(検索要約経由・未確認)] — [pricing](https://ai.google.dev/gemini-api/docs/pricing), [billing](https://ai.google.dev/gemini-api/docs/billing)
- Gemini API 追加利用規約: 無料サービス(AI Studio の直接利用、Gemini API の無料枠)は "Unpaid Services"。2025年4〜5月版では、レビュアーが入出力を読み・注釈・処理でき、Google Account・API キー・Cloud プロジェクトとの関連付けを切り離したうえで扱うとされ、機密・個人情報を無料サービスに送らないよう求める。有償と見なされるのは、有効な請求アカウントに紐づく Cloud プロジェクト経由でアクセスした場合。最新版は 2026-03-23 発効と記載されるが、該当節は未確認。 [公式(検索要約経由・未確認)] — [terms 2025-04-03](https://ai.google.dev/gemini-api/terms-archive/terms_04_03_25), [terms 2025-05-20](https://ai.google.dev/gemini-api/terms-archive/terms_05_20_25), [現行 terms](https://ai.google.dev/terms)
- レート上限: プロジェクト単位(キー単位ではない)、日次クォータは太平洋時間 0 時にリセット。モデル別の具体値は公開文書に固定記載がなく AI Studio で確認する(2026-10-17 時点の記述)。サードパーティの数値は食い違い(Gemini 2.5 Pro: 5 RPM/100 RPD、25 RPD、実際は50 RPDとの報告。2025年12月に 250 RPD が 20 RPD に下がったとする記事)。2.5 系は 2026-10-16 に終了、2.0 Flash は 2026-02 に非推奨との第三者記述あり(未検証)。 [公式(検索要約)/実践者] — [rate limits](https://ai.google.dev/gemini-api/docs/rate-limits), [forum](https://discuss.ai.google.dev/t/why-do-i-only-get-50-free-requests-per-day-for-gemini-2-5-pro-instead-of-100/101693), [dev.to cheatsheet](https://dev.to/hiyoyok/gemini-api-cheatsheet-2026-free-tier-limits-models-and-endpoints-in-one-place-2god)
- 有償枠は累積支出とアカウント経過期間で Tier が上がる(Tier 1 に請求上限 $250 との記述)。 [公式(検索要約経由・未確認)] — [billing](https://ai.google.dev/gemini-api/docs/billing)
- 価格例: Gemini 3.1 Flash-Lite が入力 $0.25(テキスト/画像/動画)・$0.50(音声)、出力 $1.50 / 100万トークン(有償)。別のキャッシュ版は異なるモデル名・価格で、2027-01-01 の値上げ予告も表示される。資料間で不整合のため、価格は未確定。 [公式(検索要約経由・未確認)] — [pricing](https://ai.google.dev/gemini-api/docs/pricing)
- キー保管: 環境変数で渡すのが推奨(クライアントライブラリは `GEMINI_API_KEY` または `GOOGLE_API_KEY` を読み、両方あると `GOOGLE_API_KEY` が優先)。本番は Secret Manager。クライアント側コードに埋め込まず、バックエンド経由にする。キーを Gemini API のみに制限し、IP・リファラー等でも制限し、アプリごとに別キー・別プロジェクトにし、定期的に監査・ローテーション。漏洩はクレジットカードと同様に扱い、異常な使用量が兆候。 [公式(検索要約経由・未確認)] — [Using Gemini API keys](https://ai.google.dev/gemini-api/docs/api-key), [Google Cloud blog](https://cloud.google.com/blog/topics/developers-practitioners/api-keys-are-open-secrets?hl=ja)
- キー種別の移行: 標準キーから、Generative Language API に既定で制限される「auth keys」への移行があり、キャッシュ版の文書は標準キーの拒否開始を2026年9月とする(版により期限が異なる)。現状は未確認。 [公式(検索要約経由・要再確認)] — [Using Gemini API keys](https://ai.google.dev/gemini-api/docs/api-key)
- OpenAI API(比較用): API に送ったデータは、明示的にオプトインしない限りモデルの学習・改善に使われない(2023-03-01 から)。ただし乱用監視ログは既定で最大30日保持。ZDR / Modified Abuse Monitoring は事前承認が必要。第三者の MCP サーバーは別サービスで ZDR の対象外。 [公式(検索要約経由)] — [OpenAI your data](https://developers.openai.com/api/docs/guides/your-data), [TechCrunch 2023](https://techcrunch.com/2023/03/01/addressing-criticism-openai-will-no-longer-use-customer-data-to-train-its-models-by-default/)

### Inferences
- [推論] サイトの下書き・非公開原稿・読者情報・認証情報を別モデルに渡す用途では、無料枠は避けるのが安全。公開済みの文章だけを渡すなら無料枠でも影響は小さい。請求連携して有償枠にすれば学習利用を避けられるが、課金上限の設定と請求アラートが必要(キー漏洩時の損失防止)。
- [推論] 無料枠の上限は頻繁に変わるため、個人の少量レビュー用途には足りる可能性が高いが、長期の運用前提にしない方がよい。
- [推論] このキーは `.env` などに置いて git に含めず、Claude Code の作業ディレクトリ外(シェルの環境変数やOSのキーチェーン)に置くと、エージェントがファイルとして読む経路を減らせる。ただしエージェントはシェル経由で環境変数を読めるため、最小権限(Gemini 限定、支出上限)で被害を限定するのが現実的。

### Gaps
- ai.google.dev に接続できず、料金・上限・規約の現行版を直接確認できていない。数値はすべて「検索要約」であり、特に無料枠の日次上限、2026-12 時点の現行モデル名と価格、2027-01-01 値上げ予告の内容は未確認。
- 現行の追加利用規約(2026-03-23 版)の「無料サービス」節の全文は未確認。EEA・英国・スイス向けの扱い(地域による無料枠の取扱い差)も未確認。
- Google AI Pro/Ultra など消費者向けサブスクリプションと API 課金の関係、および Gemini CLI をログイン方式で使った場合のデータ利用条件(API キー方式との差)は未確認。
- OpenAI / Anthropic API の価格・レート上限は今回未調査。
