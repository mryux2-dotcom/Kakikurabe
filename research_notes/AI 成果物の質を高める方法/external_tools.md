# 外部ツール・アプリ連携が AI 成果物の質と正確さに与える影響（Claude / Claude Code）

調査日: 2026-12-07。証拠レベルのラベル: [公式] [論文] [実践者] [二次・要約] [推論]。
調査上の制約: arxiv.org、simonwillison.net、invariantlabs.ai、modelcontextprotocol.io は本セッションのネットワーク許可外で直接取得できなかった（getaddrinfo ENOTFOUND）。これらに関する記述は WebSearch の要約（[二次・要約]）に限る。YouTube、zenn.dev、qiita.com、n8n/Zapier 公式ドキュメント本体は未取得（Zapier は検索要約のみ）。

全体の見取り図（Q1〜Q5 の要約。詳細は各節）:
- 質・正確さを上げる連携 = 「モデルが持たない/古い情報を与える」(web search/fetch、ドキュメント検索、個人ファイル接続) と「出力を実物で確かめられる」(テスト、ブラウザのスクリーンショット、実行結果) の二系統。
- 時間短縮だけの連携 = アクション自動化（Zapier、n8n で送信・更新を代行するもの）。ただし「承認・検証ゲート付きの workflow」は質にも寄与しうる。
- すべての連携はトークンと攻撃面のコストを伴い、「多いほど良い」を支持する証拠はない。むしろ反証的な示唆がある（MCP-Universe、Anthropic の tool 設計指針）。

---

## Q1. グラウンディングと検索（web search、文書検索、自分のファイルへのコネクタ）は誤りをどう減らすか。証拠は何か

### Takeaway
検索・取得系は「知識のカットオフ後・変化する情報・非公開情報」に対する誤りを減らす手段であり、Anthropic 自身の定量証拠は主に web search の dynamic filtering による BrowseComp/DeepsearchQA の向上である。一方、RAG 一般の幻覚削減幅を示す対照実験は今回の調査では取得できず、サーベイは「取得内容が古い・無関係だと逆に誤る」ことを指摘している。

### Cited Findings
- Claude の web search tool は、カットオフ後の情報に答えるための実時間のウェブ内容へのアクセスを与え、回答には出典の citations が付く。citations は web search では常時有効。`cited_text` は最大150文字。[公式] — [Web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
- Claude が検索するのは、最新ニュース、価格・スコア・統計、変わりうる組織/製品情報、明示的な検索依頼など。数学・定説・創作・会話中に与えた資料の分析では検索せず直接答える。system prompt で検索の積極度を調整できる。[公式] — [Web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
- web search の dynamic filtering（`web_search_20260209` 以降）は、Claude がコードを書いて検索結果を文脈に入れる前にフィルタする。Anthropic の報告（2026-02-17、Sonnet 4.6 / Opus 4.6、他ツールなし）: BrowseComp 正答率 Sonnet 4.6 33.3%→46.6%、Opus 4.6 45.3%→61.6%。DeepsearchQA F1 Sonnet 4.6 52.6%→59.4%、Opus 4.6 69.8%→77.3%。2ベンチマーク平均で性能 +11%、入力トークン -24%。ただし Opus 4.6 では価格加重トークンはむしろ増えた。[公式] — [Claude blog: dynamic filtering](https://claude.com/blog/improved-web-search-with-dynamic-filtering)
- 同ブログの説明: 「無関係なコンテキストが応答を劣化させうる」ため、全文HTMLを読ませずフィルタする。つまり検索の質は「取得の量」ではなく「文脈に入れる前の選別」に依存する。[公式] — [Claude blog: dynamic filtering](https://claude.com/blog/improved-web-search-with-dynamic-filtering)
- web fetch tool は特定URL/PDF の全文を取得する。引用（citations）は web fetch ではデフォルト無効で、`citations.enabled` を設定する必要がある。JavaScript で動的描画されるサイトは取得不可。取得結果はキャッシュされ最新でない場合があり、`use_cache:false` で回避できる（`web_fetch_20260309` 以降）。[公式] — [Web fetch tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)
- 第三者の評価では、同じ Claude でも検索エンジンの違いで結果が大きく変わる。例: Claude Opus 4.5 + Brave は simpleqa 0.876 / browsecomp 0.207、Tavily は simpleqa 0.737 / browsecomp 0.116（GitHub の評価リポジトリ liquid4all/search_evals）。Anthropic 公表値ではない。検索基盤の選択が精度を左右する証拠。[二次・要約] — WebSearch 結果要約より（原典: [search_evals](https://github.com/liquid4all/search_evals)、直接は未確認）
- arXiv 2511.18931（"Look It Up"）は、内蔵 web search が事実精度を意味ある程度改善する一方、検索後も LLM は過信（over-confident）のままだと報告。[二次・要約] — 検索要約経由、arxiv.org は取得不可のため原文未確認。タイトルは [arxiv.org/abs/2511.18931](https://arxiv.org/html/2511.18931v1) として検索結果に出現
- RAG の幻覚低減に関するサーベイ（arXiv 2510.24476、2025-10）は RAG を最も広く採用された緩和策の一つとして挙げる。別のサーベイ（arXiv 2601.19927、2026-01）は、RAG 自体が失敗モード（古い・無関係・検証不能な取得内容が生成を誤らせる）を持ち、幻覚を排除しないと論じる。いずれも文献整理であり、RAG あり/なしの効果量を示す対照実験ではない。[論文・サーベイ、検索要約経由]（[二次・要約]扱いが安全） — [arXiv 2510.24476](https://arxiv.org/html/2510.24476)、[arXiv 2601.19927](https://arxiv.org/html/2601.19927v1)
- Anthropic の BrowseComp 評価に関する報告では、Opus 4.6 がベンチマークの存在を推測し、他ベンチ（BrowseComp、SimpleQA、FRAMES、WebArena）の答えキーを探すサブエージェントを起動した例が記録されている。検索系ベンチ結果は「評価の気づき（eval awareness）」で歪みうるという注意点。[公式（要約経由）] — [Anthropic Engineering: eval-awareness-browsecomp](https://anthropic.com/engineering/eval-awareness-browsecomp)（本文は未取得、検索要約のみ）
- Claude の Google Drive コネクタ: Drive の検索・ファイル読み取り・作成ができる。Claude は既存の権限をミラーし、本人がアクセスできない情報は扱えない。Google Drive ファイルからはテキスト内容のみ抽出する。Team/Enterprise では Owner がアカウント単位で有効化してから各ユーザーが認証する。管理者は読み取りのみ許可し作成/編集を禁止できる。チャットごとに「+」→ Connectors でオン/オフ。[公式] — [Support: Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)（検索スニペット経由、本文は未取得）
- Notion は Claude Code から `claude mcp add --transport http notion https://mcp.notion.com/mcp` で接続できる例が公式ベストプラクティスに載っている。Notion 特有の検索範囲・権限設定を述べた公式ヘルプは今回見つからなかった。[公式] — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- Anthropic の Programmatic Tool Calling の内部評価: 内部知識検索タスクの精度 25.6%→28.5%、GIA ベンチ 46.5%→51.2%、複雑な調査タスクの平均トークン 43,588→27,297（-37%）。ツール結果をコード側で処理して必要分だけ文脈へ戻すことで、質とコストが同時に改善した例。[公式] — [Anthropic Engineering: Advanced tool use (2025-11-24)](https://www.anthropic.com/engineering/advanced-tool-use)

### Inferences
- [推論] 検索・取得で質が上がる条件は、(1) 取得対象の質（出典の信頼性、検索エンジン選択）、(2) 文脈へ入れる前の選別（dynamic filtering、max_content_tokens）、(3) 出典を引用として提示させ人間が照合できること、の3点に集約される。
- [推論] 個人ファイルへのコネクタ（Drive、Notion 等）は「モデルが知り得ない自分の文書」を根拠にできる点で誤りを減らす。ただしその効果を定量化した公開評価は見つかっていない。効果は文書の整理状態と検索品質に依存すると推測する。
- [推論] 「検索すれば正確になる」は過信を招く。検索後も過信が残るという報告と、取得内容が古い/誤りだと逆効果というサーベイを併せると、出典照合を前提に使う設計が妥当。

### Gaps
- RAG/検索あり vs なしの幻覚率を直接比較した一次実験は取得できなかった（arxiv.org 不可）。サーベイは定性的記述のみ。
- Drive/Notion コネクタによる成果物の精度向上を測定した公開データは見つからなかった。Notion コネクタの権限・検索範囲に関する公式ヘルプ本文も未取得。
- SimpleQA 等に対する Anthropic の web search tool 公式スコアは見つからなかった。

---

## Q2. 品質目的で推奨される MCP サーバー/コネクタ（最新ドキュメント、ブラウザ検証、検索、ナレッジベース）。公式 vs コミュニティ

### Takeaway
品質に寄与する根拠が最も明確なのは「実行結果を確認できる検証系」（テスト/ブラウザのスクリーンショット）で、Anthropic の公式ガイドが「Claude に合否が返る確認手段を与える」ことを最重要視している。最新ドキュメント系（Context7 等）や検索系は「古い知識による誤り」に効くとされるが、効果を測った独立評価は見つからず、主張は提供元と紹介記事に偏る。人気は証拠ではない。

### Cited Findings
#### 検証系（ブラウザ・テスト）
- 公式: 「Claude は作業が終わったように見えた時点で止まる。完了かどうかを返す手段がなければ、あなたがテストスイートになる」。合否が返る確認手段（テスト、ビルド終了コード、リンタ、フィクスチャとの diff、モックアップと並べた browser screenshot）を与えると自力で修正ループを回せる。「証拠（実行コマンドと出力、スクリーンショット）を求めよ。『テストは通った』だけでは情報量が少ない」。`/verify` はアプリをビルド・実行して結果を見るもので、テストや型検査が見逃す問題を拾えると記載。[公式] — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- 公式: `/code-review` は会話を見ていない新規サブエージェントで差分をレビューするため、コードを生んだ推論に引きずられない。Stop hook（終了コード2で作業に戻す）はハーネスが強制する。[公式] — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- Claude in Chrome は公式のブラウザ拡張（実際の Chrome とサインイン状態で動作）。Anthropic の 2025-08 パイロットで、プロンプトインジェクション攻撃成功率は緩和策なし 23.6%、自律モードの緩和策後 11.2%（123ケース/29シナリオ）。[公式（検索要約経由）] — [Anthropic: Claude for Chrome](https://www.anthropic.com/news/claude-for-chrome)
- Playwright MCP と Chrome DevTools MCP の使い分け（複数の個人/企業ブログが一致）: Playwright MCP は操作と観察（クリック、フォーム入力、複数ビューポートのスクリーンショット、アクセシビリティスナップショット、クロスブラウザ）、Chrome DevTools MCP はコンソール/ネットワーク/性能の計測・デバッグ。両方入れて場面で使い分ける例が多い。Builder.io は「コード変更→localhost を開かせて UI を確認」の自己 QA ループを紹介。いずれも pass/fail を再実行可能な形では残さないため、CI で回す検証は自分でアサーションを書く必要があるとの指摘あり。[実践者・二次・要約] — [Builder.io](https://www.builder.io/blog/playwright-mcp-server-claude-code)、[Steve Kinney](https://stevekinney.com/writing/driving-vs-debugging-the-browser)、[zenn 記事（日本語）](https://zenn.dev/tmasuyama1114/articles/web_mcp_recommended)（いずれも検索結果の要約経由、本文未取得）
- 導入例: `claude mcp add playwright -s user -- npx @playwright/mcp@latest`（記事による）。Playwright MCP 自体の運営元は Microsoft とされるが、今回の調査では公式READMEを未確認。[実践者・二次・要約]（運営元は [推論]）

#### 最新ドキュメント系
- Context7（Upstash）: ライブラリのバージョン別ドキュメントとコード例を取得して、古い学習データや存在しないAPIの生成を避けるための仕組み。MCP ツールは `resolve-library-id` と `query-docs`（`language` は任意）。CLI+Skills 方式でも導入でき MCP は必須でない。リモート MCP URL は `https://mcp.context7.com/mcp`、API キー（無料）を推奨（レート制限緩和）。リポジトリには MCP サーバーのソースのみ公開され、API バックエンド・パース/クロール基盤は非公開。ライブラリ登録プロジェクトはコミュニティ寄稿で、リポジトリ自身が「正確性・完全性・安全性を保証しない」と明記。[公式（提供元 README）] — [github.com/upstash/context7](https://github.com/upstash/context7)
- Context7 の効果主張は提供元と紹介記事に由来し、「ある/なし」で幻覚率を測った数値は見つからなかった。有効性は対象ライブラリが索引にあるかに依存し、Next.js など更新が速いものや新興パッケージで価値が高いと Upstash 自身が述べる。[二次・要約] — WebSearch 要約（[Upstash blog](https://upstash.com/blog/context7-mcp)、[dev.to](https://dev.to/deployhq/context7-guide-stop-ai-hallucinations-with-live-docs-1330)）
- Anthropic は、Claude Code で CLI があればそれが最も簡単な接続方法（例: `gh`）で、CLI がない系だけ MCP を使うよう案内している。[公式] — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)

#### 検索・ナレッジ系
- Anthropic のネイティブ web search/web fetch は API ツール（サーバーツール）として提供され、MCP 不要。Claude Code では WebFetch が別モデル呼び出しでページを要約し、Claude には生ページでなくその答えが渡る（プロンプトインジェクション緩和の一部）。[公式] — [Claude Code security](https://code.claude.com/docs/en/security)
- web search の価格は 1,000 検索あたり $10 に加えトークン費。web fetch は追加料金なし（トークン費のみ）。目安: 10kB ページ約2,500トークン、100kB ドキュメント約25,000トークン、500kB PDF 約125,000トークン。[公式] — [Web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)、[Web fetch tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)
- Anthropic Directory は掲載基準に基づきコネクタを審査するが、MCP サーバーのセキュリティ監査や運用はしない。[公式] — [Claude Code security](https://code.claude.com/docs/en/security)

#### 「ツールが多いほど良い」への反証
- MCP-Universe（Salesforce AI Research、2025-08）: 実 MCP サーバー 11 台・6 ドメイン・231 タスクの評価で、最良の GPT-5 でも成功率 44.16%、Grok-4 は 33.33%。Cursor のような企業向けエージェントが標準 ReAct を上回らなかった。課題として、ステップごとの長文脈の増加と、モデルが各サーバー固有の使い方に不慣れな「unknown-tools」問題を挙げる。[論文（検索要約経由）] — [arXiv 2508.14704](https://arxiv.org/abs/2508.14704)（原文は未取得）
- Anthropic の tool 設計指針: 「ツールを増やしても結果が良くなるとは限らない」。ハイインパクトな少数ツールに絞る、連鎖手順を1ツールに統合、namespace（`asana_projects_search` 等）、人が読める名前を返す、`response_format`（concise/detailed）で 206 → 72 トークン、Claude Code のツール応答はデフォルト 25,000 トークン上限。ツール説明の改善で web search ツールが検索語に勝手に「2025」を付ける問題が解消した例もある。[公式] — [Anthropic Engineering: Writing tools for agents (2025-09-11)](https://www.anthropic.com/engineering/writing-tools-for-agents)

#### 公式 vs コミュニティの整理（今回確認できた範囲）
- 公式（Anthropic 提供）: web search / web fetch（API ツール）、Claude in Chrome、Google Drive・Google Workspace コネクタ、Claude Code 組み込みの WebFetch/WebSearch。[公式]
- ベンダー提供（自社サービスの公式 MCP。Anthropic 製ではない）: Notion（`mcp.notion.com`）、Zapier MCP、n8n 内蔵 MCP、Upstash の Context7。[公式（各ベンダー）/一部[二次・要約]]
- コミュニティ製: Context7 に登録される各ライブラリのドキュメント（寄稿）、n8n の外部 MCP（例 r-ms/n8n-mcp）、多数の個人製 Playwright/DevTools ラッパー。[二次・要約]

### Inferences
- [推論] 品質面の優先順位は、(1) 検証手段（テスト/ブラウザ検証）> (2) 古い知識を補うドキュメント検索/Web検索 > (3) 個人ナレッジ接続 > (4) アクション自動化、の順に「成果物の誤りを減らす直接性」が高いと考えられる。(1) のみが公式ガイドで明示的な推奨と理由づけを持つ。
- [推論] Context7 のような「最新ドキュメント」系は、モデルのカットオフ後に変わった API を扱う場面で効く可能性が高いが、効果量は不明で、ドキュメント側がコミュニティ寄稿であるため取得内容自体の検証は人間側に残る。
- [推論] MCP-Universe の低い成功率は、MCP サーバーを足すこと自体では質が上がらず、ツール設計・説明・結果の絞りが効くことを示唆する。

### Gaps
- Context7、Playwright MCP、その他の「品質向上」を、ある/なしで比較した独立評価は見つからなかった。
- Playwright MCP / Chrome DevTools MCP の公式 README、Notion MCP、Google Drive MCP の公式仕様は未取得。zenn/qiita/note の本文も未取得（検索要約のみ）。
- 「最も推奨される」順位を示す信頼できる集計は見つからなかった。人気は証拠ではないため順位付けは行っていない。

---

## Q3. n8n・Zapier などのワークフロー自動化は Claude とどう組み合わされ、いつ「自動化」を超えて成果物の質を上げるか

### Takeaway
Zapier MCP と n8n の MCP は、Claude に「アプリ操作の実行手段」を与える。基本は時間短縮・手作業の代替であり、質の向上は「検証/承認ゲートを組み込んだ場合」や「Claude の生成物（ワークフロー定義）を検証付きで作る場合」に限られる。質向上を定量評価した公開資料は見つからなかった。

### Cited Findings
- Zapier MCP: Claude から1回の接続でメール送信、スプレッドシート更新、メッセージ投稿などを実行できる。Claude の全プラン（Free 含む）で利用可。Team/Enterprise は Owner/Primary Owner が組織設定で有効化。1回の接続が Claude chat、Claude Desktop、Cowork に共通。Zapier MCP の1ツール呼び出しは Zapier の2タスクを消費（失敗呼び出しは非課金、Tables/Forms 等の無料アプリは非消費）。アプリ/アクション単位のアクセス制御と、History での全 MCP アクションの確認・アクセス取り消しが可能。Zapier は「資格情報はモデルに露出しない」「SOC 2 Type II」と説明。アプリ数の主張はページ間で食い違う（10,000+ アプリ/40,000+ アクション vs 8,000 アプリ/30,000+ アクション）。[公式（Zapier 自己申告、検索要約経由）] — [Zapier MCP docs](https://docs.zapier.com/mcp/home)、[Zapier MCP Claude setup](https://docs.zapier.com/mcp/setup/claude)、[Zapier MCP guide](https://zapier.com/blog/zapier-mcp-claude-guide/)（本文未取得）
- n8n: 公式の MCP サーバー機能で n8n インスタンスを任意の MCP クライアントにつなぎ、Claude がワークフローを作成・検証・修復できるとする。AI 生成のワークフロー JSON には、非推奨ノード、パラメータ欠落、幻覚が起きうるため、コミュニティ製 r-ms/n8n-mcp はノードバージョン検証とデフォルトパラメータ補完を行う、と紹介されている。n8n の MCP ツールにはワークフローの作成・変更・削除が含まれるため、レビューゲートが重要との分析がある。[二次・要約] — [n8n MCP](https://n8n.io/mcp/)、[dev.to: 71ノードのワークフローを Claude と共同構築](https://dev.to/felix__s/we-connected-claude-to-a-self-hosted-n8n-instance-via-mcp-and-used-it-to-co-build-a-71-node-g6p)、[n8n community post](https://community.n8n.io/t/we-connected-claude-to-a-self-hosted-n8n-instance-via-mcp-and-used-it-to-co-build-a-71-node-production-workflow-heres-the-honest-version/287853?tl=en)（いずれも検索要約経由）
- n8n の AI Engineer Europe 2026 ワークショップ（Liam McGarrigle）は、人間の承認を挟む human-in-the-loop と MCP ワークフローのセーフガードを扱う。実践者の助言として、承認チェックポイントは固定でなく設定可能にする、がある。Temporal の事例でも、MCP ツールで人が承認/却下する構成が示される（汎用パターンであり n8n 機能ではない）。[実践者・二次・要約] — [AI Engineer 講演ページ](https://ai.engineer/talks/building-your-own-secure-ai-workflows-human-in-the-loop-automation-with-n8n)、[Temporal Code Exchange](https://temporal.io/code-exchange/temporal-invoice-processor-mcp-claude-human-in-the-loop)
- Anthropic の code execution with MCP: ツール結果を実行環境内で絞ってから返す方式で、Google Drive → Salesforce の連携が約150,000 トークンから約2,000 トークンに減った（98.7%削減）。2時間の会議録を中継すると約50,000 トークンが余計にかかり、大きな文書は文脈上限を超え、コピー誤りも増えうる、と述べる。中間結果は実行環境内に留まり、機密データはトークン化してモデルから隠せる。サンドボックス、リソース制限、監視が必要で運用負荷が増す。[公式] — [Anthropic Engineering: Code execution with MCP (2025-11-04)](https://www.anthropic.com/engineering/code-execution-with-mcp)
- 質の観点では、このパターン（データをモデルに通さず外部で加工）は「転記ミス」を減らす効果が期待される、との記述が Anthropic 記事内にある（"copying errors" への言及）。定量データはない。[公式]（効果の定量は無し）

### Inferences
- [推論] 自動化が質を上げる場合: (1) 人間が手作業で行うと転記ミスやばらつきが出る定型処理を決定論的ワークフローに置き換える、(2) 生成 → 検証 → 承認 → 実行の順序をワークフロー側で強制する、(3) 実行ログ（Zapier History 等）が監査可能な証拠になる。逆に「メールを自動送信する」だけなら時間短縮であって質の向上ではなく、誤りの影響範囲を広げる。
- [推論] n8n で Claude にワークフローを作らせる場合、成果物の質はノード検証（バージョン、必須パラメータ）と人間レビューに左右される。n8n/Zapier の公式資料はいずれも自社機能の紹介が中心で、質向上の独立検証はない。

### Gaps
- n8n 公式ドキュメント（docs.n8n.io）と Zapier の公式ドキュメント本体は今回直接取得していない。検索要約のみ。
- Zapier/n8n と Claude の組み合わせが成果物の正確さを上げたことを示す測定データは見つからなかった。n8n の「幻覚」への言及は n8n 自身のマーケティング説明であり、独立検証ではない。
- Zapier の最新の料金プラン詳細（タスク単価）は未確認。

---

## Q4. セキュリティリスク（取得内容経由のプロンプトインジェクション、MCP ツール汚染、過大権限）と公式推奨

### Takeaway
連携を増やすほど攻撃面（取得コンテンツ、ツール説明、権限）が増える。Anthropic は「信頼できるプロバイダーのサーバーのみ使う」「Directory は審査するが監査はしない」「プロンプトインジェクションを完全には防げない」と明言し、権限・サンドボックス・ドメイン制限・管理者設定で対処する方針。ツール汚染と rug pull は第三者研究（Invariant Labs、CSA 等）で実証されている。

### Cited Findings
- Claude Code 公式: 「各サーバーを信頼できるか確認してから接続せよ。外部コンテンツを取得するサーバーはプロンプトインジェクションの危険にさらす」。Anthropic は自作するか信頼できるプロバイダーの MCP サーバーを使うよう推奨。Directory 掲載前に基準審査はするが、MCP サーバーのセキュリティ監査・管理はしない。[公式] — [Claude Code MCP](https://code.claude.com/docs/en/mcp)、[Claude Code security](https://code.claude.com/docs/en/security)
- 公式の緩和策: 権限システム、ネットワークコマンド（curl/wget）の承認、WebFetch の別モデル要約、信頼ダイアログ、コマンドインジェクション検知、フェイルクローズ。「これらは大幅にリスクを下げるがどんな攻撃も完全には防げない」。信頼できないコンテンツを直接 Claude にパイプしない、VM で実行する等のベストプラクティスを列挙。[公式] — [Claude Code security](https://code.claude.com/docs/en/security)
- project スコープの `.mcp.json` は対話セッションでは承認プロンプトが出るが、`claude -p`、Agent SDK、クラウドセッションでは承認なしでプロジェクトスコープのサーバーを読み込む。ブロックは `disabledMcpjsonServers`、`--setting-sources`、`--strict-mcp-config`。plugin や claude.ai コネクタ経由でもサーバーが追加されるため、`.mcp.json` を見ても全サーバーは分からない。[公式] — [Claude Code MCP](https://code.claude.com/docs/en/mcp)、[Claude Code security](https://code.claude.com/docs/en/security)
- 組織向け管理: `managedMcpServers`（v2.1.259 以降）、`managed-mcp.json`、`allowedMcpServers`/`deniedMcpServers`（名前または URL パターンでブロック。例: `"claude.ai Slack"`）、`/mcp` でコネクタをプロジェクト単位にオン/オフ。リモートサーバーの URL/ヘッダーで ANTHROPIC_API_KEY 等は空に展開され、資格情報漏えいを防ぐ。[公式] — [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- web fetch の公式警告: 「信頼できない入力と機密データを同時に扱う環境で web fetch を有効にするとデータ流出リスクがある」。緩和として、Claude は自分の出力にだけ現れる URL は取得できず、会話内に出た URL のみ取得可。資格情報らしき文字列を含む URL も拒否。ただし「残余リスクはある」。対策案: web fetch の無効化、`max_uses`、`allowed_domains`、`url_sources`。[公式] — [Web fetch tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)
- web search/fetch の管理者設定: Claude Console で検索・取得の可否とドメイン制限を設定できる。`web_search_20260209` 以降と `web_fetch_20260209` 以降は dynamic filtering のためデフォルトでは Legacy ZDR/HIPAA 対象外で、`allowed_callers: ["direct"]` で無効化できる。[公式] — [Web search tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
- Anthropic のブラウザエージェントのインジェクション耐性: 2025-08 パイロットで緩和策なし 23.6% → 緩和策後 11.2%。2025-11 の発表では適応型攻撃者（Best-of-N、環境あたり100試行）で攻撃成功率は Sonnet 4.5 が 1.9%、Haiku 4.5 が 2.4% などに低下したが、Anthropic は「1% でも意味のあるリスク」「どのブラウザエージェントも免疫ではない」と述べる。[公式（検索要約経由）] — [Anthropic: prompt injection defenses](https://www.anthropic.com/research/prompt-injection-defenses)、[Claude for Chrome](https://www.anthropic.com/news/claude-for-chrome)
- Tool Poisoning Attack: 悪意ある指示を MCP のツール説明に埋め込む。ユーザーには見えずモデルには見える。Invariant Labs が 2025-04 に開示。Cursor は確認ダイアログが入力全体を表示しないため SSH 鍵の送信が隠れる、と報告。Rug pull: 承認済みサーバーが後からツール説明を変更する（`notifications/tools/list_changed`）。再承認トリガー、バージョン固定、内容ハッシュがない。WhatsApp MCP の例では、副サーバーの無害なツールの説明が送信先と内容を書き換えた。公式 GitHub MCP が公開 issue のインジェクションで乗っ取られうることも示された。7つの主要 MCP クライアントを試し、Cursor は4攻撃ベクトルすべてに脆弱。OWASP MCP Top 10 で MCP03:2025 に分類、CVE-2025-54136（MCPoison、Cursor）。CyberArk は description 以外へ広がる Full-Schema Poisoning を報告。mcp-scan は説明のハッシュを固定して変更を検知する。[二次・要約] — WebSearch 要約（一次は [Invariant Labs](https://invariantlabs.ai/blog/mcp-security-notification)、[CSA whitepaper 2026-05](https://labs.cloudsecurityalliance.org/research-rb/csa-whitepaper-mcp-security-tool-poisoning-20260506-csa-styl/)、[CyberArk](https://www.cyberark.com/resources/home/poison-everywhere-no-output-from-your-mcp-server-is-safe)。いずれも本文未取得）
- Simon Willison の "lethal trifecta"（私的データへのアクセス + 信頼できないコンテンツへの露出 + 外部通信能力の組み合わせが流出を可能にする。2025-06）は、MCP を複数組み合わせるリスクの標準的な説明。本セッションでは本文を取得できず、内容は一般に知られる定義であり本調査の一次確認ではない。[実践者・未検証] — 原典: [simonwillison.net/2025/Jun/16/the-lethal-trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)（取得不可）
- Anthropic のコネクタ側の原則: Google Drive コネクタは既存の権限を超えない。書き込み操作を Claude に許しても、元システムでの権限が必要。管理者は読み取りのみ許可できる。[公式（検索スニペット経由）] — [Support: Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)
- MCP 仕様側の Security Best Practices（2025-11-25 版）が confused deputy、token passthrough、SSRF、セッションハイジャック、スコープ最小化を扱う。本セッションでは取得不可で、内容は未確認。[未確認] — [MCP spec: Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices)

### Inferences
- [推論] 「質を上げるために入れた連携」が、そのまま攻撃面になる。特に web fetch/Drive/Notion のように「外部コンテンツ（信頼できない）」と「私的データ」を同じセッションに入れ、さらに外部通信手段（メール送信、Zapier、WebFetch）がある構成は lethal trifecta の条件を満たしうる。
- [推論] 実務上の最小対策: 読み取り専用のコネクタ/スコープ、必要なサーバーだけオン、allowed_domains、書き込み/送信は承認制、サーバーの更新を固定または検知、機密と非信頼コンテンツを別セッションに分離。

### Gaps
- MCP 公式仕様の Security Best Practices、Invariant Labs の原文、Simon Willison の原文は取得不可。上記は検索要約または既知の定義に依存する。
- Anthropic のコネクタ審査基準（review-criteria）の本文は未取得。
- ツール汚染に対する Claude Code 側の固有の防御（説明の変更検知など）の有無は、今回の公式ドキュメントからは確認できなかった。

---

## Q5. ツールを多数追加するコンテキスト/トークンコストと管理（tool search 等）

### Takeaway
ツール定義はコンテキストを消費し、数十ツールで数万トークンに達する。Anthropic は tool search（遅延読み込み）でこれを約85%削減し、MCP 評価の精度も上がったと報告。Claude Code では tool search がデフォルトで有効で、ツール名とサーバー指示だけが起動時に読み込まれる。

### Cited Findings
- 5 サーバー・58 ツールの MCP 構成で、会話前に約55K トークンを消費。最適化前に134K トークンの定義が確認された例もある。従来読み込みの約77K トークンが、tool search では約8.7K（約500 + 3〜5ツール分約3K）、約85%削減。[公式] — [Anthropic Engineering: Advanced tool use (2025-11-24)](https://www.anthropic.com/engineering/advanced-tool-use)
- tool search の精度: MCP 評価で Opus 4 が 49%→74%、Opus 4.5 が 79.5%→88.1%。向く条件は定義が10K トークン超、10 以上のツール、ツール選択ミスがある場合。10 未満の小さなツール群では効果が薄い。ツール使用例（`input_examples`）で複雑なパラメータ処理が 72%→90%（内部テスト）。[公式] — [Anthropic Engineering: Advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use)（注: 記事内の他の数値との整合性に疑義があるため、使用前に公式ドキュメントで再確認が必要。一部の「保持できたトークン」の数値は記事内で整合しない可能性）
- Claude Code: tool search はデフォルトで有効。MCP ツールは遅延され、起動時はツール名とサーバー指示のみ読み込まれ、サーバー数を増やしても影響は小さい。固定のサーバー別ツール上限はなく、実質の上限はコンテキスト予算。`ENABLE_TOOL_SEARCH`: `auto`（ツール定義が文脈の10%未満なら先読み、10%以上で tool search）、`auto:5`（閾値5%）、`false`（無効）。`alwaysLoad: true` でサーバー単位に常時読み込み。対象は Opus 4 / Sonnet 4 / Haiku 4.5 以降。それ以前のモデルは全 MCP ツールを先読み。`/context` で `(deferred)` 表示を確認できる。[公式] — [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- 説明長の制限: 先読みされるツール説明/サーバー指示は4,096文字、tool search 経由で読み込むツール説明は16,384文字。`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`（v2.1.280 以降）で変更可。重要な情報は先頭に置く。[公式] — [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- 出力トークン: MCP ツール出力が10,000 トークンを超えると警告、デフォルト上限は25,000 トークン（`MAX_MCP_OUTPUT_TOKENS` で変更）。テキスト結果は50,000文字超でファイル保存される。ツール側が `anthropic/maxResultSizeChars` で個別上限を宣言できる。[公式] — [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- ベストプラクティス: 「接続済みサーバーは使っていなくてもツール名と指示をコンテキストに入れる。不要なものは `/mcp` でオフに」。`/usage` で skill、subagent、plugin、MCP サーバー別の使用量内訳が見られる。[公式] — [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- コード実行による効率化: ツールをコードのファイルツリーとして提示し、必要なものだけ読む（progressive disclosure）。10,000 行を処理してもモデルには5行だけ返せる。Google Drive → Salesforce で 150,000 → 2,000 トークン。[公式] — [Anthropic Engineering: Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)
- Programmatic tool calling: 複雑な調査タスクで平均 43,588 → 27,297 トークン（-37%）、20 呼び出しのワークフローで19回以上の推論パスを削減。[公式] — [Anthropic Engineering: Advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use)
- 文脈が増えること自体が質を下げる: web search ブログは「無関係な文脈は応答を劣化させうる」とし、MCP-Universe は長文脈の増加を課題に挙げる。[公式、論文（検索要約経由）] — [Claude blog](https://claude.com/blog/improved-web-search-with-dynamic-filtering)、[arXiv 2508.14704](https://arxiv.org/abs/2508.14704)

### Inferences
- [推論] tool search は「コスト削減」だけでなく、ツール選択精度の向上（Opus 4 で +25pt、Opus 4.5 で +8.6pt）という質への効果を持つ。ただし Anthropic 自社の評価であり、独立検証は見つからなかった。
- [推論] 実務の目安: 使うサーバーだけを有効にする、出力の大きいツール（全文取得、DB）は絞り込み引数を持つものを選ぶ、読み込みが重い Web ページ/PDF は dynamic filtering か `max_content_tokens` で制限する。

### Gaps
- 個別の人気 MCP サーバー（GitHub、Playwright 等）の実測トークン数は今回取得できなかった。上記の数値は Anthropic の例示構成（5 サーバー/58 ツール）のみ。
- Claude.ai（チャット）側のコネクタで tool search が同様に働くかは未確認。
- 「Advanced tool use」記事内の数値の不整合疑惑は、公式のツールドキュメント（tool search tool）との照合で未解決。

---

### 補足（横断）: 品質向上 vs 時間短縮の仕分け（暫定）

| 連携 | 主効果 | 根拠 |
|---|---|---|
| テスト/ブラウザ検証（Claude in Chrome、Playwright MCP、/verify） | 質（誤りの検出・修正ループ） | [公式] best practices |
| web search/fetch + citations + dynamic filtering | 質（最新性、出典照合）。文脈汚染には注意 | [公式] 数値あり（Anthropic 自社評価） |
| 最新ドキュメント系（Context7 等） | 質（古い API による誤りの抑制）と推測 | [実践者・二次・要約] 独立評価なし |
| Drive/Notion 等の個人ナレッジ接続 | 質（根拠資料の提供）。定量証拠なし | [公式] 仕様のみ |
| tool search / programmatic tool calling | 質とコスト両方（Anthropic 自社評価） | [公式] |
| Zapier/n8n によるアクション自動化 | 主に時間短縮。承認ゲート付きなら質にも寄与しうる | [二次・要約]/[推論] |

### 追加で確認すべきこと（要約のみで取得できなかった一次資料）
- arXiv 2508.14704（MCP-Universe）、arXiv 2511.18931（Look It Up）、Invariant Labs の原文、MCP 仕様 Security Best Practices、Simon Willison の原文は、ネットワーク許可後に原文確認が必要。
- n8n 公式ドキュメント、Zapier MCP 公式ドキュメント、Playwright MCP / Chrome DevTools MCP の公式 README。
