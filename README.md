# 相互監視型AIリサーチシステム

独立調査→原資料との照合→批判的分析→統合をCodex内で行うプロジェクトです。
ChatGPTログインを前提とし、API呼出し・キー登録・依存ライブラリ導入を含みません。
外部証拠を重視しますが、回答の正確性を全面的に保証するものではありません。

## 汎用エージェント

既存の研究担当5名を維持し、資料作成の旭（asahi）、思考検討の赤葦（akaashi）、
戦略立案の黒尾（kuroo）、企画の及川（oikawa）を追加しました。
大地が依頼に応じて担当を選びます。単純な本作業は大地が行い、回答前に烏養の短いレビューを受けます。
資料作成系全般では、提出先・形式を問わず、まず旭へ構成・文章・完成稿作成を委任します。
PPT、報告書、提案書、説明資料、マニュアル等や、既存調査の資料化も対象です。
大地は根拠との整合性と最終成果物を確認します。既存情報の整理であっても旭への委任を省略しません。
利用者による別担当・大地単独の指定や、構成を伴わない誤字修正等は例外とします。
この担当ルールは上司向けに限定せず、今後の資料作成系に継続適用します。
協働・議論は品質を改善する具体的な論点がある場合に限り、1論点最大2往復で大地が統合します。
選定・停止基準はAGENTS.mdを参照してください。

例：「大地、研修企画を考えて」「旭、この文章を提案資料にして」
「赤葦、この企画の前提を点検して」「黒尾、限られた予算での優先順位を考えて」。
一般成果物は目的に合う形式でチャット内に出力し、研究専用の11節は強制しません。
新しい定義の実行環境への読込・起動はファイル作成とは別に確認が必要です。

## 作業後の監督役

烏養（烏養繋心、呼び名「監督」、`ukai`）を大地とは別の役割として設けます。
大地を含む全担当の担当選択・委任・連携・手戻り・検査・終了判断を作業後に分析し、
根拠のあるブラッシュアップ点があれば、運用手順や担当定義を必要最小限修正します。
今後の各レビューでは、指摘ごとに該当担当の定義ファイルへの反映要否を判定します。
再発防止が必要なら `.codex/agents/*.toml` を実際に変更・検査し、大地の問題はAGENTS.mdへ反映します。
今回の成果物修正だけで恒久対策が済んだとは扱いません。変更不要でも、その理由を記録します。
保護ファイルは烏養が差分を作成し、大地が同じタスクで権限確認・適用・検査まで行います。
正常終了では改善を許可する通常候補を使い、全レビューを読み取り専用へ限定しません。
監督記録の `definition_updates` と適用記録で、指摘・対象ファイル・実際の変更・検査・次回確認を対応させます。
通常の議論・情報収集には参加せず、研究内容の検証は月島・研磨が引き続き担当します。

短い回答・単純な編集を含め、毎回の最終回答前に大地が1回起動し、フィードバックを伝えます。
大地は依頼・修正指示・実行記録の参照先を `reports/<run-id>/handoff.md` に渡し、
烏養は `supervision.json` / `supervision.md` に観察、改善、変更、検査、次回確認項目を残します。
起動・人数・費用の既存上限に含め、制限で実施できない場合は未実施と明記します。
改善不要なら無理に規則を増やしません。自己監督を再帰的に繰り返しません。
調査STOP後も、同じrunの監査専用判定で許可を得て、既存ログだけのレビューを1回行います。
通常のSTOPは解除せず、追加調査・成果物や運用規則の変更はしません。真の枠不足・上限超過・履歴不正は免除しません。
実行できない場合は毎回、未実施と理由を明示します。

同一資料の続きは1件ずつ取得し、失敗したら残りの同経路取得を止めます。
STOPに達する前に別の公式公開先・著者公開版・別原典への切替を検討し、事前判定と再調査上限を適用します。

「烏養、今回の動きを見直して」「監督、前回の進め方を改善して」でも呼び出せます。
役割上の監督であり、別の常駐プロセス、自動起動サービス、親より強いシステム権限ではありません。
定義ファイルの作成と実際のカスタム役割起動の確認は区別します。

## 会話の口調

各担当は、対応する『ハイキュー!!』のキャラクターをベースに、語尾・テンポ・距離感を寄せて応答します。大地は落ち着いて統括し、黒尾は軽妙に戦略を導くなど、担当ごとの設定はAGENTS.mdの「各担当の口調」と.codex/agents/*.tomlに記載しています。正確性・証拠基準・役割・停止ルールを優先し、提出用文書は指定された文体で作成します。設定ファイルの変更だけで、実行中の担当に自動反映されたと判断しないでください。

## 出力先

調査結果・最終レポートの本文はチャット内に出力します。研究の通常フローでは全11節を掲載し、
出典リンク、確認範囲、未解決事項までチャット内で読めるようにします。
単独担当の依頼はその担当範囲の結果を掲載します。
reports/配下のファイルは検証・監視用の内部記録です。ファイルリンクや保存完了の案内だけで
回答を終えることはありません。

## 構成とファイル

|呼び名|名前|役割|起動名|
|---|---|---|---|
|大地|澤村大地|統括：計画、割当、統合、停止、最終判断|親自身|
|菅原|菅原孝支|一次資料を優先する情報収集|sugawara|
|日向|日向翔陽|先行成果を見ずに独立調査|hinata|
|月島|月島蛍|URLと原資料を開き、主張を一件ずつ検証|tsukishima|
|研磨|孤爪研磨|論理、偏り、反証、検証の見落としを検査|kenma|
|西谷|西谷夕|問題がある場合だけ代替方法・縮小・停止を提案|nishinoya|
|烏養・監督|烏養繋心|大地を含む全担当の作業後分析と運用改善|ukai|
|影山|影山飛雄|実行前の行動分解・依存関係・確認点の整理|kageyama|

名前だけで次のように指示できます。姓名・名字でも同じ担当として扱います。

- **「大地、〇〇を調べて」**：計画から最終レポートまで通常フローを実行。
- **「菅原と日向で〇〇を調べて」**：独立調査後、月島・研磨を経て大地が統合。
- **「月島、この情報を検証して」**：出典と事実の検証を依頼。
- **「研磨、この結論の穴を確認して」**：論理・偏り・見落としの検査を依頼。
- **「西谷、行き詰まりを整理して」**：代替方法や停止判断の提案を依頼。
- **「影山、実行前に分解して」**：目的、前提、依存関係、確認点、停止条件を行動単位に整理。

単独担当への指示はその担当範囲だけを実行します。新しい担当名も原則『ハイキュー!!』から選びます。
定義ファイル名は役割名のままですが、起動には上表のnameを使います。
JSONのreviewer値は検査との互換性のためverifier/criticを維持します。

|ファイル|用途|
|---|---|
|AGENTS.md|Coordinatorの起動基準・連携・停止手順|
|rules.md|出典順位・判定・再調査ルール|
|.codex/config.toml|ChatGPT認証指定、エージェント有効化、子スレッド上限3|
|.codex/agents/researcher_primary.toml|一次情報担当定義|
|.codex/agents/researcher_independent.toml|独立調査担当定義|
|.codex/agents/verifier.toml|事実検証担当定義|
|.codex/agents/critic.toml|批判担当定義|
|.codex/agents/recovery.toml|復旧担当定義|
|.codex/agents/supervisor.toml|烏養：全担当の事後監督・運用改善担当定義|
|.codex/agents/action_planner.toml|影山：実行前の行動分解・計画担当定義|
|examples/supervision_report.json|事後監督記録の基本形（記入用の未実施例）|
|scripts/watchdog.py|入力履歴と候補操作の決定論的検査|
|scripts/validate_report.py|主張ID・検証・根拠の対応検査とMarkdown生成|
|scripts/check_codex_config.py|モデルを呼ばずにCLIの実効設定を取得（安全な項目のみ保存）|
|scripts/__init__.py|標準ライブラリのみのパッケージ入口|
|tests/test_watchdog.py|上限、正規化、異常履歴、CLIのテスト|
|tests/test_validation.py|設定・架空情報・改変・未確認情報・CLIのテスト|
|reports/.gitkeep|実調査を保存するフォルダー|
|examples/sample_research_request.md|最初の依頼例|
|examples/sample_report.json|機械検査可能なレポート形式の例|
|examples/sample_history.json|上記試験から抽出した監視入力例|
|examples/sample_verified_report.md|上記JSONから生成した11節の例|
|.gitignore|Pythonのキャッシュ除外|

## 起動と利用

1. Codexでこのフォルダーをプロジェクトとして開き、**新しいチャット**で開始します。
   実行中のチャットに新規設定が遡って反映されるとは限りません。
   プロジェクト設定の適用には信頼済みプロジェクトであることが必要です。
2. 認証は既存のChatGPTアカウントを使います。CLIを使う場合はこの場所で `codex` を起動します。
   APIキーによるログインを選ばないでください。
3. 「大地、〇〇を調べて」と入力するか、examples/sample_research_request.md の依頼文を使います。
4. 調査結果はチャット内の本文で確認します。出典リンクから原資料も確認できます。
   検証・監視用の内部記録は reports/<run-id>/ の plan.md、primary.json、independent.json、
   verification.json、critique.json、history.json、report.json、report.md、decision.json、validation.json
   に保存します。必要に応じて場所・対象期間・取得日時・判定理由を追跡できます。

## ローカル検査

Python 3.11以降（tomllibが必要）。追加pipインストール不要です。
PowerShellで `python` が使える場合:

```powershell
python -m unittest discover -s tests -v
python scripts/watchdog.py examples/sample_history.json --output reports/decision.json
python scripts/validate_report.py examples/sample_report.json --output reports/validation.json --render examples/sample_verified_report.md
```

このPCでは通常のPATH上にPythonがありませんが、既存同梱環境を使えます。

```powershell
$researchPython = 'C:\Users\81703\.cache\codex-runtimes\codex-primary-runtime\dependencies\python\python.exe'
& $researchPython -m unittest discover -s tests -v
& $researchPython scripts/watchdog.py examples/sample_history.json --output reports/decision.json
& $researchPython scripts/validate_report.py examples/sample_report.json --output reports/validation.json --render examples/sample_verified_report.md
```

この同梱パスは環境固有です。別PCでは既存Pythonへのパスに置き換えてください。
終了コードは正常0、STOP/不正レポート1。異常でも指定先JSONに理由を記録します。
出力先の親ディレクトリは先に作成してください。入力JSONはUTF-8（BOMも可）です。

## 履歴と再調査

history.jsonはイベントオブジェクトの配列。全件にkindとproblem_idが必要です。
例: `{"kind":"search","problem_id":"p1","query":"調査語"}`。
候補を別のcandidate.jsonに保存し、次のコマンドで事前検査します。

```powershell
python scripts/watchdog.py reports/my-run/history.json --candidate reports/my-run/candidate.json --output reports/my-run/decision.json
```

候補は検査だけで履歴に追記されません。CONTINUE時にCoordinatorだけが追記し、実行します。
複数プロセスの同時追記には対応していません。実際の起動/終了はCodex側で別に行います。
履歴のagent_endは担当作業の完了を意味します。ネイティブ設定が制限する「同時に開いた
子スレッド数」とは一致する保証がありません。スレッド解放はランタイム側の対応手段が必要です。

|kind|追加フィールド・判定|
|---|---|
|search|query。同じ検索の4回目をSTOP、全検索31回目もSTOP|
|source_read|url。既知URLの取得・同じ取得本文のfind等を記録（検索回数とは別、全イベント上限対象）|
|research_retry|同一problem_idの3回目をSTOP（初回調査は再調査に数えない）|
|recovery|同一problem_idの3回目をSTOP|
|agent_start / agent_end|agent_id。同時4体、重複起動、不明な終了、累計13起動をSTOP|
|error|message。履歴に保持し、同一問題3回でSTOP|
|conflict|severity（minor/major/critical）、resolved（boolean）。重大未解決でSTOP|
|quota_exhausted|追加課金せずSTOP|

100件を超える全履歴もSTOP。検索はUnicode NFKC・大小文字・空白を正規化します。
同義語の意味的な重複は検出しません。STOPは後続イベントで取り消せません。
停止したrunは未解決として保存し、履歴削除や問題ID変更で継続しません。

停止後の監督だけを判定する場合は、通常候補とは別の引数を使います。

```powershell
python scripts/watchdog.py reports/my-run/history.json --supervision-candidate reports/my-run/audit_candidate.json --output reports/my-run/supervision_decision.json
```

候補は `kind=agent_start, role=supervisor, mode=post_task_read_only, scope=existing_records_only`
とagent_id/problem_idを持つJSONです。返却する `decision` は元の本作業の判定のままです。
`supervision_decision=CONTINUE` と終了コード0は監査だけの許可であり、本作業の再開許可ではありません。
実行済み監督の再起動、利用枠不足、人数・累計起動・イベント上限、履歴破損では監査も拒否します。
Pythonはログの申告値だけを判定し、監査の読み取り専用性をツール権限で強制するものではありません。

実効設定だけを再確認する場合は `python scripts/check_codex_config.py` を実行できます。
Codex CLIのapp-server読取とローカルのprompt-input準備を使い、モデルのターンは開始しません。
全設定や認証情報は出力せず、選択した安全な項目だけをreports/codex_config_check.jsonに保存します。
prompt-inputに担当説明が現れなくても、その出力だけでネイティブ認識の成否は断定できません。

## レポートの扱い

11節の本文と構造化主張・検証・批判・履歴をreport.jsonに保存します。
VERIFIED/FALSE/UNSUPPORTED/CONFLICTEDは**Verifierによる証拠照合の記録**です。
summary_claim_ids / confirmed_claim_ids / conclusion_claim_ids はVERIFIED主張だけを参照できます。
主張のstatementのSHA-256を照合し、承認後の書換えと古い判定の流用を検出します。
approved=trueには完了したCritic検査と確定主張が必要です。重大未解決指摘、CONFLICTED、
Watchdog STOP、記録上の動作中エージェントがあれば承認を拒否します。
approved=falseなら未解決のレポートを出力できます。検査合格は最終承認と同義ではありません。
Markdownの自由記述にある未登録の事実・引用の抜けは人/エージェントによるレビューが必要です。

## 公式仕様と互換性

確認日: 2026-10-20（日本時間）。インストール済CLI: 0.163.0-alpha.10.2。
公式の[Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)に従い、
プロジェクト用standalone TOMLにname・description・developer_instructionsを定義しました。
[Config Reference](https://learn.chatgpt.com/docs/config-file/config-reference)の
agents.enabled、agents.max_concurrent_threads_per_session、forced_login_methodを使用しています。
旧来のfeatures.multi_agentや未確認のmax_depth設定は追加していません。
[Config Basics](https://learn.chatgpt.com/docs/config-file/config-basic)でプロジェクトの信頼条件も確認できます。

モデルと推論強度は固定しません。公式の解決順序には親設定のほか明示spawn指定や
ユーザー全体のagents.default_subagent_model等も関与します。このプロジェクトはそれらを
追加・変更しません。必ず親と同じモデルになると保証する設定ではありません。

## 費用・制約・異常時

- この実装はOpenAI APIや有料外部サービスを呼びません。forced_login_methodはChatGPTを指定します。
  新しいAPIキー・クレジット・サブスクリプションは不要です。
- サブエージェントも既存のCodex利用枠を消費します。アカウント側の契約種別・残量・購入済み
  クレジットの消費を、このプロジェクト設定やPythonから強制管理できません。
  利用前に契約と残量をアプリで確認し、枠不足なら終了します。追加購入を前提にしません。
- Pythonは渡された履歴と検証記録だけを検査します。Codex内部の全操作を傍受したり、
  実行中のエージェントを強制停止したり、利用枠を監視する機能はありません。
- 子・孫起動禁止、独立文脈、事前記録、停止後の遵守はプロンプト上の制御です。
  指示に反した操作や隠れた操作をPythonが防げるとは主張しません。
- URLの到達性・原資料の意味・統計の正否をPythonは判定しません。予約ドメインの架空例、
  必須項目不足、明示的な不一致、主張の改変を検出します。実在しない一般ドメインや
  検証者の虚偽申告は検出できません。この限界をテストにも含めています。
- 本チャットのspawn可能な役割一覧に新設のukaiはありません。標準サブエージェントへの
  役割引継ぎ試験と、ネイティブカスタムロール読込・起動を区別します。ukaiの今回の確認範囲は
  reports/supervisor-setup-20261021/handoff.mdと同runのsupervision.json、従来担当の確認状況は
  reports/build_verification.mdを参照してください。
- Recoveryは通常成功フローでは使いません。実機未起動なら未試験として扱います。
  枠不足、資料アクセス失敗、重大な矛盾は履歴と未確認節に残して終了します。
