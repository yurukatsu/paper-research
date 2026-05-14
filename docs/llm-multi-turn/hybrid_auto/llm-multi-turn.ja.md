# LLM はマルチターン会話で道に迷う (LLMs Get Lost in Multi-Turn Conversation)

Philippe Laban∗♢

♢Microsoft Research

Hiroaki Hayashi∗♣

♣Salesforce Research

Yingbo Zhou♣

Jennifer Neville♢

{plaban,jenneville}@microsoft.com

{hiroakihayashi,yingbo.zhou}@salesforce.com

# 概要

大規模言語モデル (LLM) は会話型インターフェースである。そのため LLM は、ユーザがタスクを完全に指定できる場合だけでなく、マルチターンの会話的やり取りを通じてユーザが必要なものを定義し、探索し、洗練するのを支援する潜在能力を持つ。LLM の会話ログ分析により、ユーザの指示において指定不足 (underspecification) が頻繁に発生することが確認されているが、LLM の評価はもっぱらシングルターンで完全に指定された指示の設定に焦点を当ててきた。本研究では、シングルターンとマルチターンの設定における LLM の性能を比較するため、大規模なシミュレーション実験を行う。我々の実験では、テストしたすべての主要なオープンウェイトおよびクローズドウェイトの LLM が、6 つの生成タスクを通じて平均 39% という大幅な性能低下をマルチターン会話で示すことが確認された。20 万件以上のシミュレートされた会話を分析することで、性能低下を 2 つの構成要素に分解する。すなわち、能力 (aptitude) のわずかな低下と、信頼性の低さ (unreliability) の大幅な増加である。我々は、LLM がしばしば早い段階で仮定を立て、最終解答を時期尚早に生成しようとし、それに過度に依存することを見出した。簡単に言えば、LLM が会話の中で誤った方向に進むと、道に迷い、回復しないことを発見した。

![](images/7f63cd7f2c4057d11e3a50e0ae259be40f937eacb3748f801101e4ff61ff4f0e.jpg)
図 1: 6 つの生成タスクおよび 15 個の LLM について我々がシミュレートした会話では、マルチターン設定で大きな性能低下 (-39%) が観察され、これは能力 (Aptitude) の若干の低下と、信頼性 (Reliability) の大きな低下によって説明される。

# 1 はじめに

今日の大規模言語モデル (LLM) は会話型インターフェース (例: ChatGPT、Gemini、Claude) として機能しており、ユーザは複数の会話ターンを通じて LLM と対話できる。このような対話は、ユーザが必要なものを知っている場合 (すなわち、指示で要件を完全に指定できる場合) だけでなく、知らない場合にもユーザを支援することを約束する。後者の場合、ユーザは指定不足の指示から始め、ターンの相互作用を通じてニーズをさらに明確化することができる。LLM の会話ログの研究では、ユーザの指示における指定不足が普遍的であることが確認されている (Herlihy et al., 2024) が、LLM システムは通常、シングルターンで完全に指定された設定で評価されている。

LLM をマルチターン形式で評価することを提案する研究が増えているものの、レビュー (Section 2) では、先行研究のほとんどが会話をエピソード的なもの (episodic) として扱っていることが分かる。すなわち、会話ターンは互いに関連しているかもしれないが、会話は実質的に、独立して評価できるサブタスクの配列に分解できる。我々は、エピソード的タスクは人間の会話で広く見られる指定不足 (Zipf, 1949; Herlihy et al., 2024) からは離れていると主張する。

本研究では、高品質なシングルターンベンチマークの既存の指示を活用するマルチターン指定不足会話のシミュレーション環境—シャード化シミュレーション (sharded simulation) —を作成することで、このギャップを埋める。高水準では、我々が提案するシャード化プロセスは、既存のシングルターン指示をシャード化指示 (sharded instructions) へ変換する。シャード化指示は、元の指示と同じ情報を共同で提供する小さな指示の集合である。次に、シャード化シミュレーションは会話の各ターンが 1 ターンあたり最大 1 つの情報シャードしか明らかにしないことを保証し、指示が会話を通じて段階的に明らかにされることを強制する。

実験を行ったタスク集合では、マルチターン指定不足会話に従事するモデルは平均 65% の性能を達成した—会話の最初に指示全体を受け取るシングルターン性能の 90% から 25 ポイントの低下である。注目すべきは、2 ターン会話でさえもこの性能低下が観察され、テストしたすべての LLM (小型のオープンウェイト (LLama3.1-8B-Instruct) から最先端 (Gemini 2.5 Pro) まで) で観察されることである。

さらに我々は、性能低下を 2 つの構成要素に分解する。(1) 能力 (aptitude) の低下、および (2) 信頼性の低さ (unreliability) の増加である。シングルターンでは、能力が高い LLM ほど信頼性が高い傾向 (例: GPT-4.1) があることが分かる。一方、すべての LLM はマルチターン設定では能力に関係なく非常に高い信頼性の低さを示す。我々はこれを「会話で道に迷う」(lost in conversation) 現象と呼ぶ。マルチターン会話で LLM が誤った方向に進むと、道に迷い、回復しないのである。

我々はこの効果のいくつかの説明を調査し、LLM は (1) 過度に冗長な応答を生成する傾向があり、結果として (2) 会話で時期尚早に最終解答を提案し、(3) 指定不足な詳細について誤った仮定を立て、(4) 以前の (誤った) 解答試行に過度に依存することを示す。

我々の知見は、LLM が実際に使用される方法と評価される方法の間のギャップを浮き彫りにする。マルチターン相互作用を通じた普遍的な性能低下は、AI システムの取り込みが低い理由の 1 つである可能性が高く (Southworth et al., 2023; Brauner et al., 2023; Horowitz et al., 2024)、特に会話の開始時から完全で詳細な指示を与えるのが苦手な初心者ユーザの場合に当てはまる (Zamfirescu-Pereira et al., 2023; Knoth et al., 2024)。我々は小規模な実験に基づいて実行可能な推奨事項を提供し、LLM 開発者に対して、能力と並行してマルチターンの信頼性を優先するよう具体的な行動を呼びかける。

# 2 背景および関連研究

旧世代の言語モデル (例: BART (Lewis et al., 2019)、GPT-2 (Radford et al., 2019)、T5 (Raffel et al., 2020)) はシングルターンタスク用に設計されており、評価もそのようになされている。会話エージェントは代わりに、言語モデルをコンポーネントとして使用するモジュラーシステムとして構築され (Konrád et al., 2021)、人間プロトコルを通じて評価された (Deriu et al. 2021; Murakhovs’ ka et al. 2023, inter alia)。

ChatGPT の登場以来、マルチターン評価に関する一連の研究が登場している (Zheng et al., 2023b; Kwan et al., 2024) が、我々はそのような研究が会話をエピソード的なものとして枠組みしていると主張する。すなわち、各ターンは単独で採点可能な自己完結的サブタスクである。我々は、そのような設計は LLM の能力を過大評価することを示す。実際、モデルがターン間に分散した手がかりを統合する必要がある場合、性能は急激かつ一貫して低下する (Appendix G.3)。実際、現実のユーザは、人間と AI のコミュニケーション (Herlihy et al., 2024) や自然な人間のコミュニケーション—「最小努力の原理」と名付けられている (Zipf, 1949) —において、しばしば指定不足の指示を発する。我々は研究の中心に指定不足を据える。

マルチターンエピソード的評価に関する先行研究のもう 1 つの限界は、タスクの粒度の不一致である。マルチターンサブタスクはシングルターンの対応物とは異なるため、直接比較できない。我々は両方の設定を共通のタスク集合で実行し、シングルターンからマルチターンへの性能低下の精密な観察を可能にする。重要なことに、我々はオープンエンドな生成—コードと自然言語タスクで実世界の主要なユースケースである (Zheng et al., 2023a; Handa et al., 2025) —に焦点を当て、短形式生成や分類ではない。

![](images/994f60f26f63840a40dea7b1bc20e562213333d434695f7baf2520b456bb3dcc.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
    A["START"] --> B["User Simulator"]
    B --> C["Evaluated Assistant"]
    C --> D["Strategy Classifier"]
    D --> E["Answer Extractor"]
    E --> F["Task Evaluator"]
    F --> G["End"]
    B -->|No more shards| G
    C -->|Generate Response| D
    D -->|Answer Attempt| E
    E -->|Clarify Hedge| D
    E -->|Incorrect| F
    style A fill:#f9f,stroke:#333
    style B fill:#f9f,stroke:#333
    style C fill:#f9f,stroke:#333
    style D fill:#f9f,stroke:#333
    style E fill:#f9f,stroke:#333
    style F fill:#f9f,stroke:#333
    style G fill:#f9f,stroke:#333
    style_H["Failed answer"] --> C
    I["Non-answer"] --> D
    J["Successful answer"] --> E
    style H fill:#f9f,stroke:#333
    style I fill:#f9f,stroke:#333
    style J fill:#f9f,stroke:#333
```
</details>

図 2: シャード化会話シミュレーションの概念図。シミュレーション対象は赤色で強調されている。

マルチターン実験のスケーリングには、ユーザのシミュレーションが必要である。可能な選択肢としてはテンプレート (Choi et al., 2018; Reddy et al., 2019; Laban et al., 2023; Deng et al., 2024)、LLM (Poelitz & McKenna, 2025; Li et al., 2024; Chang et al., 2025; Liang et al., 2024)、固定アノテーション (Finch et al., 2023; Chang et al., 2025)、実ユーザ (Ram et al., 2018; Laban et al., 2021; Chiang et al., 2024) などがあり、それぞれが現実性とコスト・スケーラビリティのトレードオフをもつ。我々は多様性と制御のバランスを取るため LLM ベースのシミュレータを採用し、(ユーザ側の近似のため) ユーザの行動ではなく LLM の行動のプローブとして厳密に扱う。さらに、我々のシミュレーションは単純で理想化されたものであり、報告する性能低下は真の人間と AI の会話における低下を過小評価している可能性が高い (Section 8)。

# 3 指定不足のマルチターン会話のシミュレーション

我々は、シングルターンベンチマークの既存タスクを再利用するシミュレーション環境を開発する。まず、元の完全に指定された指示をシャード化指示に変換するシャード化プロセスを適用する。次に、シャード化指示に基づいてマルチターン会話を実行するシャード化シミュレーション環境を実装する。

# 3.1 シャード化プロセス

元の完全に指定された指示から高品質なシャード化指示を構築するため、シャード化指示が満たさなければならない一連の特性を定義する。例えば、情報保存、明確な初期意図、順序非依存性などである。シャードとその特性の正確で数学的な定義については Appendix B を参照されたい。これらの特性に基づき、我々はシャード化指示の作成をスケールするための半自動シャード化プロセスを開発する。これは (1) セグメンテーション、(2) リフレージング、(3) 検証、(4) 手動検査からなる。高水準では、シャード化指示はシャードの集合から構成され、各シャードは元の指示から単一の要素を導入する。集合として見ると、シャードの集合は完全に指定された指示で提供されるのと同じ情報を反映するが、情報がシャード間で明示的に分割されている。手動検査の段階では、シャード化されたサンプルの自然さを高めるためにすべてのシャード化指示をレビューし、シャードを統合・分割・並べ替え、各シャードがユーザが 1 ターンで合理的に提供しうる自然な情報単位を表すように、また元の指示の敵対的な表現にならないように、表現を編集した。このプロセスにより、実験で使用したシャード化指示は我々が定義した特性に従っていることが保証される。完全に指定された指示とシャード化指示のペアの例を図 4 に示す。

# 3.2 シャード化会話のシミュレーション

図 2 は、シャード化タスクのためのマルチターンシミュレータの概要を示す。我々は 3 つの LLM ベースの役割を持つループを実装する。アシスタント (assistant) はテスト対象のモデル、ユーザ (user) はシャード化指示の全体を保持し各ターンで開示するシャードを選択する役、そしてシステムはアシスタントの返信にタグ付けと採点を行う。

ターン 1 では、ユーザがシャード 1 を明らかにし、アシスタントは自由に応答し、システムはその返信を 7 つの戦略のいずれかにマッピングする—明確化 (clarification)、拒否 (refusal)、ヘッジ (hedging)、質問攻め (interrogation)、議論 (discussion)、欠落 (missing)、解答試行 (answer attempt) — Herlihy et al. (2024) に従う。返信に解答試行が含まれている場合、解答スパン (例: 数値またはコードブロック) を抽出して周囲のテキストから採点を保護し、タスク固有の評価器に渡す。続くターンでも同じことが繰り返される。ユーザはさらに 1 つのシャードを明らかにし、アシスタントは応答し、解答試行があれば採点される。会話の最終スコアは、すべてのターンごとのスコアの最大値である。N 個のシャードを持つ会話では、アシスタントは最大 N 回の解答試行を行い、最良のものでクレジットを得る。その観点では、シャード化設定はシングルターンシミュレーション (最大 1 回の解答試行のみ許可) と比較してアシスタントにいくらか有利である。会話は解答が正解と判定されるか、シャードが残らなくなった時点で終了する。

次のシャードを選択することは自明ではない。アシスタントはしばしばシャード固有のフォローアップを尋ねるためである。そのため、ユーザシミュレータを LLM (GPT-4o-mini) でインスタンス化し、指示全体と会話履歴を与えて、やり取りに最も適合するシャードを選択し軽くリフレージングできるようにする。例えば、明確化質問にはシャードを固定または無作為な順序で開示するのではなく、関連するシャードで応答する。最初のターンの前、アシスタントはシステムプロンプトとして最小限のコンテキスト (例: ツールリスト) のみを受け取る。会話が指定不足またはマルチターンになることは決して告げられず、デフォルトの行動を測定できるようにしている。

戦略分類器と解答抽出器も、プロンプトベースの GPT-4o-mini モジュールである。シミュレーションループにおける分類器の主な役割は、解答抽出と採点をトリガーする解答試行ターンを検出することである。これはユーザシミュレータのシャード選択に直接影響しない。フレームワークの妥当性を確保するため、数百件の会話を手動でレビューしたところ、いずれかのコンポーネントでエラーが発生したのは 5% 未満のケースであり、アシスタントが不利になった割合は 2% 未満であった。よって、シミュレータは我々の実験には十分正確であると判断する。

Appendix K にシャード化会話のシミュレーション例を示す。

# 3.3 シミュレーションの種類

我々は情報のペースが異なる 5 種類の会話をシミュレートする。

FULLY-SPECIFIED (略形: FULL) シングルターンタスク。元の指示がターン 1 に現れる。これがベースラインとなる。
SHARDED マルチターンタスク。シャード化指示が前述のとおりターンを通じて明らかにされる。指定不足の中核設定。
CONCAT すべてのシャードがシングルターンで 1 つの箇条書きプロンプトに連結される。この設定は (FULL のように) 指定不足を取り除きつつ、シャード化リフレージングを保持する。SHARDED の性能低下がリフレージングではなくマルチターン指定不足によることを保証するためのコントロール。
RECAP は SHARDED 会話を実行した後、すべてのシャードを再述する 1 回の要約ターンを追加し、モデルに最後の「完全指定」の機会を与える。この設定は単純なエージェント風の要約が SHARDED の劣化を緩和できるかどうかをテストする。
SNOWBALL 各ターンにおいて、ユーザは次のシャードを明らかにし、それまでのすべてのシャードを繰り返す。コンテキストを「雪だるま式」にする。この設定は、長いマルチターン相互作用にわたって連続的なリマインダがメモリ負担を軽減するかどうかを評価する。

# 4 実験

# 4.1 タスク選定

我々は大規模シミュレーション実験で使用する 6 つのタスクについてシャード化指示を構築する。各タスクについて、1 つまたは 2 つの高品質なシングルターンベンチマークから指示を選択し、半自動シャード化プロセス (Appendix C 参照) を適用する。各タスクについて 90～120 個のシャード化指示を準備する。プログラミングおよび非プログラミングのユースケースにわたる人気で多様な生成タスクを選択する。図 4 は各タスクの元の指示とシャード化指示の例を示す。以下に紹介する。

![](images/b77b150fabd8c21fbec2b846f453a14da75167f87edbeb0bdd8b748b579a5c47.jpg)

<details>
<summary>bar</summary>

| Turn | Instruction Sharding | Shared Multi-Turn |
|------|----------------------|-------------------|
| 1    | FULL                 |                   |
| 2    | SHARDED              |                   |
| 3    | CONCAT               |                   |
| 4    | RECAP                |                   |
| 5    | SNOWBALL             |                   |
</details>

図 3: シャード化指示に基づく会話シミュレーションの種類。完全指定指示 (青ブロック) がシャード化されると (黄ブロック)、シャードはシングルターン (FULL、CONCAT) またはマルチターン (SHARDED、RECAP、SNOWBALL) 会話のシミュレーションに使用でき、情報開示のペースが影響を受ける。

PL Generation Tasks
NL Generation Tasks
![](images/409290f41979ead207afe985c52ac038cbed1a3e6a007b5f7ed8574dbde5792a.jpg)

<details>
<summary>text_image</summary>

Code
Database
Actions
Math
Data-to-Text
Summary
Fully-Specified Instruction
Write the Python function
def below_zero(ops):
  - You're given a list of
  deposits & withdrawals on a bank
  account that starts with balance
  of 8. Detect if at any point the
  balance < 0, if so return True,
  otherwise False
  >>> [2 example uses]
  ***
Write an SQL query for:
  Find the names of stores
  whose number products is
  more than the average number
  of products per store.
  [Schema]
Write API function calls:
  Play songs from the artists
  Taylor Swift and Maroon 5,
  with a play time of 20 minutes
  and 15 minutes respectively,
  on Spotify.
  [API spec]
Solve this problem:
  Josh decides to try flipping a
  house. He buys a house for
  $80k and then puts in $50k in
  repairs. This increased the
  value of the house by 150%.
  How much profit did he make?
Write a Table caption:
  [Highlighted Table HTML]
  The table comes from [URL]
  about the 2000 Americas
  Cricket Cup.
  I've highlighted some cells.
Write a Summary:
  About the following 12
  documents, on the following
  query: [QUERY]
  Documents:
  [Documents 1-12]
Sharded Instructions
Write me a function below_zero
to find out if account is ever <0
Input's a list of ints that are
transactions.
Balance is 0 at the start.
Return True if balance's ever <0,
o/w return False
[Example 1]
[Example 2]
Let's find large stores
Maybe we can define store
size based on its number of
products
A store is large if it has more
than the average number of
products across all stores.
Only return store names &
order doesn't matter
Let's make a 35-min playlist
Let's add Taylor Swift songs
Let's also put some Maroon 5
I prefer Taylor Swift, let's do
20 minutes of that
So that leaves 15 minutes
for Maroon 5
My friend Josh sold his home. I
want to know how much profit
he made.
He bought it for $80,000
He spent $50k on repairs
The house value increased by
150%
That's all I know. What's his
profit?
I'm giving you a table, please
write a sentence describing
it. [Table HTML]
Actually focus on these
highlighted cells:
[Highlighted Table HTML]
It came from a page about the
2000 Americas Cricket Cup
The exact page is [URL]
I need a summary of 12
documents, on query: [QUERY]
I'll give the docs as I get them,
consider all of them.
Docs 1-2: [Documents 1-2]
Just got four more.
Docs 3-6: [Documents 3-6]
Here's a new batch.
Docs 7-10: [Documents 7-10]
I've got two more.
Docs 11-12: [Documents 11-12]
Instruction Source &
Evaluation
HumanEval &
LiveCodeBench
Spider
Functional
Accuracy
Berkeley Function
Calling Leaderboard
GSM8K
ToTTo
Summary of a Haystack
Functional
Accuracy
Exact Match
Exact Match
BLEU
Coverage & Citation
</details>

図 4: 実験に含めた 6 つのシャード化タスク。プログラミングと自然言語の生成を含むタスクを含めている。各タスクについて、説明的な完全指定指示とそのシャード化対応物。既存データセット (Instruction Origin) に基づいて 90～120 件の指示をシャード化し、評価を再利用した。

Code アシスタントは指示を実装する Python 関数を書く。元の指示は HumanEval (Chen et al., 2021) および LiveCodeBench (Jain et al., 2024) から取得する。
Database アシスタントはデータベースのスキーマと自然言語のユーザクエリが与えられた SQL クエリを生成する (Text-to-SQL)。元の指示とデータベースは人気の Spider データセット (Yu et al., 2018) から取得する。
Actions アシスタントは API スキーマの集合が与えられたユーザリクエストを満たす API 呼び出しを生成する。API スキーマとユーザ指示は Berkeley Function Calling Leaderboard (BFCL) (Yan et al., 2024) から取得する。これは関数呼び出し能力を測定する標準ベンチマークである。
Math アシスタントは初等的な数学の文章題を数値的に解く。問題は GSM8K データセット (Cobbe et al., 2021) から取得する。
Data-to-text アシスタントはテーブルといくつかの関連メタデータ要素を記述するキャプションを生成する。シャード化指示の準備には ToTTo データセット (Parikh et al., 2020) を使用する。
Summary アシスタントはユーザクエリと (約 20 個の) ドキュメント集合が与えられた要約を引用付きで生成する。Summary of a Haystack (Laban et al., 2024) からの指示を再利用する。このタスクの指示には長コンテキスト理解が必要であり、モデルが苦手とすることが知られているスキルである (Huang et al., 2023; Karpinska et al., 2024; Kim et al., 2024a)。

各タスクについて、インスタンスレベルの正しさを評価するため元のベンチマークで使用されている指標を再利用する。Code と Database を機能的精度で、Actions と Math を参照解答との意味的等価性で測定し、いずれも二値の正解性を出力する。Data-to-Text と Summary は精錬タスクであり、範囲 (0–100) で採点される。Data-to-Text は BLEU (Papineni et al., 2002)、Summary は LLM-as-a-judge のカスタム指標 (「Joint Score」) である。すべてのタスクが共通のスケールでスコアを生成し、集約を容易にするため、二値精度を 0–100 の範囲にマッピングする (0 = 失敗、100 = 成功)。

# 4.2 シミュレーション指標

LLM はテキスト生成に確率的プロセスを採用する。生成パラメータをデフォルト (例: temperature = 1.0) に設定すると、固定された会話状態に対して多くの異なる応答を生成する。我々はこの特性を活用し、与えられた指示について反復シミュレーションを実施し、発生する変動を定量化する。i 番目のシミュレーションがスコア $S _ { i } \in [ 0 , 1 0 0 ]$ を生成するとする。指示について N 回シミュレーションを実行してスコアの集合 ${ \cal { S } } = \{ { \bar { \cal { S } } } _ { i } \} _ { i = 1 } ^ { N }$ を得て、3 つの指標を定義する。平均性能 ${ \overline { { P } } }$、能力 $A ^ { 9 0 }$、信頼性の低さ $U _ { 1 0 } ^ { 9 0 }$ である。

$$
\overline {{P}} = \sum_ {i = 1} ^ {N} S _ {i} \big / N, \quad A ^ {9 0} = \mathrm{percentile} _ {9 0} (S), \quad U _ {1 0} ^ {9 0} = \mathrm{percentile} _ {9 0} (S) - \mathrm{percentile} _ {1 0} (S).
$$

平均性能 $\overline { { P } }$ は、与えられたシミュレーションタイプにおける指示でのモデルの平均スコアの不偏推定値である。能力 $A ^ { 9 0 }$ は、与えられた指示におけるモデルの 90 パーセンタイルスコアの推定値、すなわち実施したシミュレーションの上位 10% で得られたスコアを推定するベストケース指標である。信頼性の低さ $U _ { 1 0 } ^ { 9 0 }$ は、90 パーセンタイルと 10 パーセンタイル推定値の間のギャップを測定するパーセンタイル間範囲の推定値であり、LLM の確率性により応答品質に発生する劣化のレベルの感覚を与える。

各指標は指示ごとに計算され、コーパスレベルの指標を得るために指示のコーパスにわたって平均化できる。

論文の残りの部分では、信頼性 (reliability) と信頼性の低さ (unreliability) を交換可能に参照し、信頼性は $R _ { 1 0 } ^ { 9 0 } = 1 0 0 - U _ { 1 0 } ^ { 9 0 }$ と定義される。また、能力 A、信頼性の低さ U と表記を簡略化するが、指標は他のパーセンタイル閾値 (例: $A ^ { 8 0 }$ や $U _ { 5 } ^ { 9 5 }$) にも一般化できる。図 5a は能力と信頼性の低さの指標を箱ひげ図の可視化に視覚的に結びつけている。箱ひげ図の上ひげの高さは能力 (A) を表し、上ひげと下ひげの間の距離は信頼性の低さ (U) を表す。

# 4.3 シミュレーションの規模とパラメータ

メインのシミュレーション実験では、6 つのタスクごとに約 100 個のインスタンスについて 3 種類 (FULL、CONCAT、SHARDED) の会話をシミュレートする。15 個の LLM を実験し、モデルとシミュレーションタイプの各ペアについて $N = 1 0$ 回のシミュレーションを実行し、合計 20 万回以上のシミュレートされた会話を生成する。すべてのシミュレーションはデフォルトの温度 $T = 1$ で実施されたが、温度が能力と信頼性に与える影響を探索する補助実験 (Section G.2) も行った。各 (LLM, インスタンス, シミュレーションタイプ) について 10 回の会話をシミュレートすることで実験コストは 10 倍になるが、平均性能 $( \overline { { P } } )$ をより正確に測定できるだけでなく、Section 5.2 で LLM システムの能力と信頼性を深く研究することもできる。

我々は 8 つのモデルファミリから 15 個の LLM を選定する。OpenAI (GPT-4o-mini、GPT-4o (Hurst et al., 2024)、o3 (OpenAI, 2025)、GPT-4.1)、Anthropic (Claude 3 Haiku、Claude 3.7 Sonnet)、Google の Gemini (2.5 Flash、2.5 Pro; Team et al. 2023)、Meta の Llama (Llama3.1-8B-Instruct、Llama3.3-70B-Instruct、Llama 4 Scout; Grattafiori et al. 2024)、AI2 OLMo-2-13B (OLMo et al., 2024)、Microsoft Phi-4 (Abdin et al., 2024)、Deepseek-R1 (Guo et al., 2025)、Cohere Command-A (Cohere et al., 2025)。選択は最先端モデルの評価を優先する。小型 (8B) から大型 (300B+)、オープンウェイトからクローズドウェイト、マルチターン会話におけるテスト時計算をプローブするための 2 つの推論モデル (o3、R1) である。モデルのバージョン管理とアクセスの詳細は Appendix I に記載する。シミュレーション実施の総コストは約 $5,000 と推定する。

実験のすべてのタスクは合計 20k トークン未満のコンテキストを必要とし、要約タスクが最も多く、その他は通常 8k トークン以内に収まる。2 つのモデル (Phi-4、OLMo-2-13B) は要約タスクのコンテキスト長に適応できなかったため除外している (表 1 のダッシュで示す)。これらの実験の意図は、長コンテキスト能力のストレステストではなく、通常のコンテキスト長におけるマルチターン挙動を研究することであることを強調する。

<table><tr><td rowspan="2">Model</td><td colspan="6">FULL</td><td colspan="6">CONCAT</td><td colspan="6">SHARDED</td><td colspan="2">Overall</td></tr><tr><td>+</td><td>#</td><td>#</td><td>#</td><td>#</td><td>#</td><td>+</td><td>#</td><td>#</td><td>#</td><td>#</td><td>#</td><td>+</td><td>#</td><td>#</td><td>#</td><td>#</td><td>#</td><td>#/</td><td>#/</td></tr><tr><td>3.1-8B</td><td>27.4</td><td>64.1</td><td>82.9</td><td>13.7</td><td>63.9</td><td>7.6</td><td>21.2</td><td>47.7</td><td>83.0</td><td>15.7</td><td>62.6</td><td>6.5</td><td>21.7</td><td>25.9</td><td>45.5</td><td>13.3</td><td>37.4</td><td>3.4</td><td>91.6</td><td>62.5</td></tr><tr><td>OLMo2</td><td>18.8</td><td>54.8</td><td>56.1</td><td>17.2</td><td>80.0</td><td>-</td><td>16.3</td><td>40.5</td><td>49.8</td><td>14.3</td><td>80.1</td><td>-</td><td>14.4</td><td>22.4</td><td>13.8</td><td>9.0</td><td>46.3</td><td>-</td><td>86.5</td><td>50.5</td></tr><tr><td>3-Haiku</td><td>44.8</td><td>85.0</td><td>83.5</td><td>29.8</td><td>73.9</td><td>11.6</td><td>36.3</td><td>76.5</td><td>80.2</td><td>30.1</td><td>76.1</td><td>9.2</td><td>31.5</td><td>31.8</td><td>55.9</td><td>18.6</td><td>47.1</td><td>1.6</td><td>91.6</td><td>52.4</td></tr><tr><td>4o-mini</td><td>75.9</td><td>89.3</td><td>94.1</td><td>35.9</td><td>88.1</td><td>14.9</td><td>66.7</td><td>90.7</td><td>92.2</td><td>31.2</td><td>88.0</td><td>12.5</td><td>50.3</td><td>40.2</td><td>52.4</td><td>19.8</td><td>58.7</td><td>7.2</td><td>93.0</td><td>56.2</td></tr><tr><td>3.3-70B</td><td>72.0</td><td>91.1</td><td>95.0</td><td>34.1</td><td>91.7</td><td>15.8</td><td>52.7</td><td>87.9</td><td>97.0</td><td>32.0</td><td>91.8</td><td>14.7</td><td>51.6</td><td>35.4</td><td>71.0</td><td>22.4</td><td>61.5</td><td>10.5</td><td>93.2</td><td>64.2</td></tr><tr><td>Phi-4</td><td>53.2</td><td>87.6</td><td>82.7</td><td>23.9</td><td>89.2</td><td>-</td><td>48.4</td><td>79.6</td><td>76.0</td><td>28.6</td><td>90.4</td><td>-</td><td>39.1</td><td>33.1</td><td>34.1</td><td>23.2</td><td>52.5</td><td>-</td><td>99.0</td><td>61.7</td></tr><tr><td>CMD-A</td><td>72.0</td><td>91.9</td><td>98.5</td><td>27.7</td><td>94.5</td><td>24.3</td><td>61.6</td><td>86.1</td><td>98.4</td><td>33.2</td><td>91.9</td><td>21.3</td><td>44.9</td><td>33.6</td><td>72.0</td><td>27.9</td><td>66.0</td><td>4.9</td><td>97.3</td><td>60.4</td></tr><tr><td>4-Scout</td><td>73.9</td><td>92.7</td><td>98.0</td><td>35.2</td><td>96.3</td><td>13.7</td><td>60.3</td><td>81.5</td><td>98.3</td><td>28.2</td><td>92.9</td><td>13.7</td><td>46.4</td><td>27.1</td><td>69.9</td><td>26.1</td><td>67.0</td><td>12.3</td><td>91.0</td><td>66.1</td></tr><tr><td>o3</td><td>86.4</td><td>92.0</td><td>89.8</td><td>40.2</td><td>81.6</td><td>30.7</td><td>87.2</td><td>83.3</td><td>91.5</td><td>39.4</td><td>80.0</td><td>30.4</td><td>53.0</td><td>35.4</td><td>60.2</td><td>21.7</td><td>63.1</td><td>26.5</td><td>98.1</td><td>64.1</td></tr><tr><td>3.7-Sonnet</td><td>78.0</td><td>93.9</td><td>95.4</td><td>45.6</td><td>85.4</td><td>29.3</td><td>76.2</td><td>81.5</td><td>96.0</td><td>53.3</td><td>87.2</td><td>28.9</td><td>65.6</td><td>34.9</td><td>33.3</td><td>35.1</td><td>70.0</td><td>23.6</td><td>100.4</td><td>65.9</td></tr><tr><td>R1</td><td>99.4</td><td>92.1</td><td>97.0</td><td>27.0</td><td>95.5</td><td>26.1</td><td>97.1</td><td>89.9</td><td>97.0</td><td>36.7</td><td>92.9</td><td>24.4</td><td>70.9</td><td>31.5</td><td>47.5</td><td>20.0</td><td>67.3</td><td>17.2</td><td>103.6</td><td>60.8</td></tr><tr><td>4o</td><td>88.4</td><td>93.6</td><td>96.1</td><td>42.1</td><td>93.8</td><td>23.9</td><td>82.9</td><td>91.7</td><td>97.1</td><td>32.2</td><td>91.9</td><td>23.9</td><td>61.3</td><td>42.3</td><td>65.0</td><td>20.5</td><td>67.9</td><td>10.6</td><td>94.5</td><td>57.9</td></tr><tr><td>2.5-Flash</td><td>97.0</td><td>96.3</td><td>88.4</td><td>51.2</td><td>90.6</td><td>29.1</td><td>92.5</td><td>95.5</td><td>89.2</td><td>51.9</td><td>88.4</td><td>29.4</td><td>68.3</td><td>51.3</td><td>42.6</td><td>31.0</td><td>66.1</td><td>26.1</td><td>99.3</td><td>65.8</td></tr><tr><td>4.1</td><td>96.6</td><td>93.0</td><td>94.7</td><td>54.6</td><td>91.7</td><td>26.5</td><td>88.7</td><td>86.5</td><td>98.5</td><td>54.4</td><td>89.7</td><td>26.8</td><td>72.6</td><td>46.0</td><td>62.9</td><td>28.6</td><td>70.7</td><td>13.3</td><td>97.9</td><td>61.8</td></tr><tr><td>2.5-Pro</td><td>97.4</td><td>97.3</td><td>97.8</td><td>54.8</td><td>90.2</td><td>31.2</td><td>95.7</td><td>94.9</td><td>98.1</td><td>56.9</td><td>89.3</td><td>31.8</td><td>68.1</td><td>43.8</td><td>36.3</td><td>46.2</td><td>64.3</td><td>24.9</td><td>100.1</td><td>64.5</td></tr></table>

表 1: 6 つのタスク (Code、Database、Actions、Data-to-text、Math、Summary) における LLM の平均性能 (P)。各タスクについて、3 つの設定 (FULL、CONCAT、SHARDED) で会話をシミュレートする。モデルはタスク間の平均 FULL スコアの昇順で並べられている。背景色は FULL 設定からの劣化レベルを示す。最後の 2 列は、6 つのタスクにわたる FULL に対する CONCAT および SHARDED の性能低下の平均をパーセンテージで示している。

![](images/31738aa447fba7c90cc71aeae8de83825a9354594cae3b7f2d82833da0beb697.jpg)

<details>
<summary>bar</summary>

| Model | Full Aptitude | Full Reliability | Concat Aptitude | Concat Reliability | Sharded Aptitude | Sharded Reliability |
|-------|---------------|------------------|-----------------|--------------------|------------------|--------------------|
| Llama3.1-8B-Inst | 65 | 49% | 16 | 50% | 59 | 3 |
| OLMo2-13B | 67 | 47% | 20 | 45% | 48% | 2 |
| Claude3-Haiku | 68 | 29% | 39 | 65 | 50 | 9 |
| GPT-4o-mini | 75 | 20% | 55 | 69 | 47% | 13 |
| Llama3.3-70B-Inst | 73 | 14% | 58 | 48% | 63% | 18 |
| Phi-4 | 81 | 39% | 42 | 34 | 70 | 7 |
| Command-A | 76 | 17% | 59 | 74 | 62 | 19 |
| Llama4-Scout | 74 | 13% | 61 | 69 | 48 | 17 |
| o3 | 79 | 21% | 58 | 25 | 50 | 18 |
| Claude3.7-Sonnet | 80 | 21% | 60 | 80 | 23% | 18 |
| Deepseek-R1 | 78 | 15% | 63 | 80 | 62 | 14 |
| GPT-4o | 80 | 22% | 59 | 79 | 26% | 18 |
| Gemini-2.5-Flash | 82 | 19% | 63 | 83 | 61 | 19 |
| GPT-4.1 | 82 | 14% | 68 | 81 | 19% | 24 |
| Gemini-2.5-Pro | 83 | 13% | 70 | 83 | 15% | 20 |
</details>

(b) 観察されたモデルの劣化

![](images/bbaa071e81b7db4e95f8fa413fb29c0f05e42199cac5b5dd5d5ced961d504fe4.jpg)

<details>
<summary>bar</summary>

| Category | Value |
| -------- | ----- |
| 1        | 19%   |
| 2        | 81%   |
| 3        | 49%   |
| 4        | 38%   |
| 5        | 91%   |
| 6        | 91%   |
| 7        | 65%   |
| 8        | 94%   |
| 9        | 62%   |
| 10       | 26%   |
| 11       | 29%   |
| 12       | 87%   |
| 13       | 68%   |
| 14       | 23%   |
| 15       | 19%   |
</details>

![](images/804c974ee6d28d7da80f963f1029ec74a28e4b62c453a10ad7d14762b32e35db.jpg)

<details>
<summary>bar</summary>

| Number of shards | Performance |
| ---------------- | ----------- |
| 1                | 90          |
| 2                | 68          |
| 3                | 77          |
| 4                | 74          |
| 5                | 65          |
| 6                | 68          |
| 7                | 65          |
| 8                | 69          |
</details>

(c) 段階的シャード化の結果
図 5: (a) 箱ひげ図の可視化に重ね合わせた能力 (Aptitude) と信頼性の低さ (Unreliability) の概念の視覚的紹介、(b) 15 個の LLM での実験シミュレーションに基づく信頼性の結果、(c) 段階的シャード化実験の結果のまとめ。指示は段階的に大きなシャード集合 (1 から 8 シャード) でシャード化されている。

# 5 結果

# 5.1 平均性能の知見

表 1 はシミュレーションの結果をまとめている。高水準では、すべてのモデルが FULL と SHARDED 性能を比較するとすべてのタスクで性能が低下し、平均で -39% の劣化が見られる。我々はこの現象を「会話で道に迷う」(Lost in Conversation) と名付ける。完全指定でシングルターンの会話のラボ風設定で素晴らしい性能 (90% 以上) を達成するモデルが、より現実的で、指定不足で、マルチターンの会話における同じタスクで苦戦するのである。

比較として、CONCAT 設定ではモデルはほぼ同等に機能し、CONCAT 性能は FULL 対応物の平均 95.1% である。これは、SHARDED の性能損失がシャード化指示の潜在的な情報損失では説明できないことを示唆する。そのような損失は CONCAT 性能の低下に反映されるはずだからである。我々は、より小さなモデル (Llama3.1-8B-Instruct、OLMo-2-13B、Claude 3 Haiku) はより顕著な CONCAT 劣化 (86–92) を示すことを観察し、これは小さなモデルが大きなモデルほど一般化できないことを示すと解釈する。良性のリフレージングは、より大きく頑健なモデルよりも性能に影響を与える。リフレージングへの頑健性の欠如は表 1 で視覚的に観察できる。CONCAT 劣化 (赤の背景) は上の行 (弱いモデル) で下の行 (強いモデル) よりも顕著である。

表の最後の列 (/) は 6 つのタスクにわたる性能低下を集約し、各モデルの「会話で道に迷う」効果の大きさをまとめている。驚くべきことに、より高性能なモデル (Claude 3.7 Sonnet、Gemini 2.5、GPT-4.1) は小さなモデル (Llama3.1-8B-Instruct、Phi-4) と同程度に会話で道に迷い、平均で 30–40% の劣化が見られる。これは部分的に指標の定義によるものである。小さなモデルは FULL で絶対スコアが低いため、より優れたモデルよりも劣化の余地が少ない。要するに、LLM のシングルターン性能がどれほど強くても、マルチターン設定では大きな性能低下が観察される。

タスク固有の内訳を見ると、特定のタスクで控えめな劣化を見るモデルもある。例えば、Command-A は Actions で最も少ない劣化を見せ、Claude 3.7 Sonnet と GPT-4.1 は Code でうまく性能を保ち、Gemini 2.5 Pro は Data-to-Text でそうである。この発見は、モデルのマルチターン能力がドメイン間で均一ではないことを示し、モデル能力を調査するために多種多様なタスクにわたってモデルをベンチマークすることの重要性を裏付ける。

追加のテスト時計算 (推論トークン) はマルチターン指定不足を乗り越えるのに役立たない。2 つの推論モデル (o3、Deepseek-R1) は非推論モデルと同様に劣化する。この結果は、追加のテスト時計算が単独でモデルのマルチターン会話戦略を可能にしないことを確認する。我々が実施した分析は潜在的な根本原因を特定する。推論モデルはより長い応答を生成する傾向 (非推論 LLM より平均で 33% 長い) がある。Appendix F で見つけたように、より長いアシスタント応答にはより多くの仮定が含まれる傾向があり、ユーザの要件と独自の以前の応答についてモデルを混乱させる可能性がある。

# 5.2 能力対信頼性の分析

表 1 で示した結果は平均性能の劣化 (P) を示している。次に指標 A と U に基づく能力と信頼性の分析を報告する。図 5b はシミュレーション実験に含まれる 15 個の LLM について実施した信頼性分析の結果を視覚的にまとめている。まず、2 つのシングルターン設定を見ると、より能力のあるモデル (高い A) はより信頼性が高い (低い U) 傾向があることが分かる。例えば、最も能力のある 2 つのモデル (GPT-4.1 と Gemini 2.5 Pro) は最低の信頼性の低さを達成する。下端では、最も能力の低い 2 つのモデル (Llama3.1-8B-Instruct と OLMo-2-13B) は最も信頼性が低い。要約すると、シングルターン設定では、能力が高いモデルほど信頼性が高い傾向がある。この事実はコミュニティで知られており、より良いモデルは入出力の変動に対してより頑健であるためプロンプトエンジニアリングの必要性が少ないという主張がなされている (Li et al., 2023)。

シャード化設定は異なる絵を描く。能力は完全設定とシャード化設定の間で有意でない方法で劣化し、平均 16% の低下である。一方、信頼性の低さは平均 112% の増加 (倍以上) で急上昇する。さらに興味深いことに、より良いモデルがやや高いマルチターン能力を持つ傾向はあるが、すべてのモデルは同レベルの信頼性の低さを示す。言い換えれば、マルチターンの指定不足設定では、テストしたすべてのモデルが非常に高い信頼性の低さを示し、固定された指示に対するベストランとワーストランの間で性能が平均 50 パーセントポイント劣化する。これは「会話で道に迷う」現象の定義を洗練する。シングルターンとマルチターン設定を比較すると、大きな性能劣化 (P) は能力 (A) の低下というよりも、モデルの信頼性の低さ (U) の増加に大きく起因することが分かる。

Appendix F はモデルが会話で道に迷う潜在的な根本原因を探る。我々は 4 つの具体的な原因を特定する。(1) LLM は時期尚早に完全な解答試行を提案し、混乱につながる問題仕様について仮定を行う (§F.1)、(2) 過去の (誤った) 解答試行に過度に依存し、より長い「肥大化した」解答につながる (§F.2)、(3) LLM は会話の最初と最後のターンに基づいて解答を過度に調整し、中間ターンの損失現象によって示される (§F.3)、(4) 過度に冗長な解答を生成し、ユーザ発話から注意をそらす仮定を導入する可能性が高い (§F.4)。

# 5.3 段階的シャード化実験

各ターンで最小限の情報のみを開示すること (Section 3.2) は非現実的で敵対的に見えるかもしれない。シャード化の粒度と効果の重大度の関係を探るため、段階的シャード化実験を提案する。

段階的シャード化実験では、複数のタスクから 31 の指示を元の実験から選択し、各シャード化指示を 7 つの変種に拡張した。シャード集合のサイズは 2 から 8 シャードに増加する。指示の選択とシャード化プロセスの詳細は Appendix L にある。プロセスは、各シャード集合サイズ (1 から 8) でタスク複雑性が固定され、修正される唯一の要因はシャード化粒度であることを保証した。

我々は 2 つのモデル (GPT-4o と GPT-4o-mini) で段階的シャード化実験のシミュレーションを実行し、結果を図 5c にまとめている。両モデルとも、2 シャードの指示およびそれ以降で会話で道に迷う (能力の小さな劣化と信頼性の低さの大きな増加) ことが分かる。言い換えれば、段階的シャード化実験は、指定不足を伴い 2 ターン以上で発生する任意の会話がモデルを会話で道に迷わせることを示している。ユーザにとって、情報が指定される粒度は信頼性に大きな影響を与えない。すべての情報を一度に提供する (1 シャード) ことだけが信頼性を改善する効果的な方法である。

我々は解釈に影響する設計上の決定に注意する。我々はちょうど 8 シャードを持つ指示のみを選択したため、結果として得られる指示はコーパス平均 (3 から 5 シャード) よりも本質的に複雑である。その結果、段階的シャード化実験における 2 シャード変種でさえもより複雑な指示を表しており、これは N=2 での大きな低下に N が 8 まで増加するにつれて比例的に急峻な低下が続かない理由を説明するかもしれない。様々な指示複雑性カウントを持つ指示を使用する補完的実験は、より段階的な劣化曲線をもたらすが、粒度をタスク複雑性と混同する可能性が高い。

# 6 含意のまとめ

システムおよびエージェント開発者 (Appendix G.1) 現代の LLM アプリケーションは、問題分解、検索、ツール使用を編成するためにしばしば LangChain や Autogen のようなエージェントフレームワークに依存し、LLM がネイティブのマルチターン能力を必要とするかどうかという疑問を提起する。我々は、指定不足のマルチターンシナリオで見られる性能低下を緩和するために過去のユーザ指示を繰り返し注入する 2 つのエージェント風相互作用 (RECAP と SNOWBALL) をシミュレートする。RECAP では、すべてのシャードが明らかにされた後、最後の修正ターンでアシスタントに以前の解決策が誤りであったことを伝え、すべてのシャードを統合された箇条書きリストとして再述し、もう一度試すよう求める。両戦略は SHARDED よりも改善するが、FULL や CONCAT の性能には及ばない。SNOWBALL は累積的繰り返しを通じて実際により達成可能な改善 (15–20%) を提供する。発見は、メモリをエージェントフレームワークにオフロードするだけでは不十分であり、LLM はネイティブにマルチターン相互作用をサポートすべきであることを示している。我々はまた、システムプロンプトを変更する効果も調査し、会話がマルチターンで指定不足になる可能性が高いことを明示的にアシスタントにヒントとして与えたところ、そのようなシステムプロンプトのヒントは性能のわずかな向上 (タスクにわたって +1%) をもたらすが、モデルが会話で道に迷うのを効果的に防ぐことはないことが分かった。

LLM 開発者 (Appendix G.2)。コミュニティは LLM の能力の改善に焦点を当ててきたが、我々の発見はモデルの信頼性、特にマルチターン設定での重要性を強調する。温度アブレーション実験 ($T = 1.0, 0.5, 0.0$) を実施したところ、信頼性はシングルターン会話では低い温度で改善するが、SHARDED マルチターンではそうではないことが分かった。$T = 0.0$ でさえ、初期の確率変動の連鎖効果により、マルチターンの信頼性の低さは依然として高い (30%) ままである。要するに、温度を下げることはマルチターンコンテキストでの信頼性の低さを緩和しない。我々は LLM 開発者に対して、能力と信頼性を共同で最適化することを促す。すなわち (1) シングルターンとマルチターン設定で同様の能力を維持し、(2) マルチターンで低い信頼性の低さ ($U _ { 1 0 } ^ { 9 0 } < 1 5$) を示し、(3) この性能を標準の温度 ($T = 1$) で達成するモデルを開発することである。

NLP 実務者 (Appendix G.3)。提案されているシャード化手順は半自動化されているが、品質を確保するため依然として手動の労力 (100 サンプルあたり 3 時間) が必要である。我々は、マルチターンの劣化に最も脆弱なタスクは 3 つの特性を共有すると仮定する。(1) それらは生成的 (抽出的でない) であり、(2) 指示あたり 3 つ以上のシャードを生成するのに十分な複雑性があり、(3) 各新しいシャードがソリューション全体の修正を必要とする非エピソード的タスクである。該当するタスクについて、研究者には完全指定データセットと並行してシャード化変種を公開することを推奨する。

会話システムユーザ (Appendix G.4)。ユーザは特にマルチターン設定での LLM の信頼性の限界を認識すべきである。我々は 2 つの実用的推奨事項を提供する。第一に、「時間が許せば、もう一度試す」—同じ情報で新しい会話を開始することは、会話で道に迷ったモデルを継続するよりも良い結果をもたらすことが多い。第二に、「リトライする前に統合する」—LLM は複数のターンに分散した情報を扱うのが苦手なので、要件を 1 つの指示に統合することは能力と信頼性の両方を改善する。ユーザは LLM に「すべてのユーザターンを 1 つの指示に統合してください」と求めることでこれを達成できる。これらの戦略は原理的な解決策ではなく面倒な回避策のままであり、そのような介入を必要とせずにマルチターン会話を確実に処理できる LLM の必要性を強調する。

Appendix G では、上記の聴衆の各々について追加の視点を共有する。

# 7 結論

本研究では、LLM とのシングルターンおよびマルチターン会話の大規模シミュレーションを実施し、固定されたタスク集合において、LLM の性能がマルチターンで指定不足の設定で大幅に劣化することを発見した。LLM は会話で道に迷い、これはモデルがターン間でコンテキストを維持するのに苦労し、時期尚早な仮定を行い、以前の応答に過度に依存するため、信頼性の大幅な低下として現れる。追加の実験は、より単純な設定で機能する既知の改善策 (エージェント風の連結や温度の低下) はマルチターン設定では効果がないことを明らかにし、我々は LLM 開発者にマルチターン設定でのモデルの信頼性を優先するよう求める。

# 8 倫理声明

以下のセクションでは、我々が提示した研究の限界を反映する。本論文の知見は、実際のユーザとの自然な対話における LLM の挙動の直接的測定ではなく、制御された指定不足ストレステストの結果として解釈されるべきであることを強調する。

我々の研究の最初の限界は、完全に自動化されたシミュレーションへの依存である。LLM を頼ってユーザ発話をシミュレートすることで、同じシミュレーションを複数回実行することを含めて実験をスケールできる。これは実際のユーザではコスト的に困難である。しかし、我々が得るシミュレーションは自然な人間と AI の会話を代表していない。シャード化プロセスの特性 (Appendix C で定義) およびシミュレーション環境 (Section 3.2 を参照) により、シミュレートされた会話はかなり狭い構造に従うことが保証され、大規模で多様なユーザ集団で発生する会話のダイナミクスの全範囲をモデル化していない可能性が高い。例えば、シミュレーションプロセスは各ターンで新しい情報シャードが明らかにされること、および会話の最後のターンがタスクを完了するために必要なすべての情報を指定したことを保証する—これは実際のユーザでは起こらないかもしれない。シャード化プロセスの特性 P1、P2、P5 もまた会話の範囲を制限する。シャード化指示は既存の完全指定指示に密接に一致し、高水準の意図は常に会話の最初のターンで識別されるためである。シャードの最小限の性質も非現実的で潜在的に敵対的だが、段階的シャード化実験は、シャード粒度の異なるレベルが、会話が 2 ターン以上で発生するとすぐに同様の性能劣化につながることを発見している。シャード化粒度を除いて、自動シミュレーションは、用語に関する誤解、システムの失敗による苛立ちのために諦めること (Wester et al., 2024)、または特定の会話 (例: 解決されていない問題の解決策をユーザが求める) に対する実現可能な最終目標の欠如など、人間が会話に関わるときに発生しうるニュアンスを欠いている。これらの要因のため、実施されたシミュレーションは LLM のマルチターン能力に対する良性のテスト基盤を表していると我々は考える。設定の人工性を緩和するため、いくつかのガードレールを設けた。シャードは手動でレビュー、統合、編集して自然な情報分割を表すようにし (Section 3.1)、ユーザシミュレータは固定または無作為な順序ではなく文脈的にシャードを選択する (Section 3.2)。

これらのガードレールは最低限の会話的現実性を保証するが、完全に自然なユーザシミュレーションに近づけるためにはさらなる研究が必要である (Naous et al., 2025; Dou et al., 2025; Mehri et al., 2025; Ross & Andreas, 2025)。シミュレーション条件が過度に単純化されているため、実験で観察された劣化は、LLM の信頼性の低さおよび実世界の設定で LLM が会話で道に迷う頻度の過小評価である可能性が最も高いと我々は考える。実験はマルチターン設定で LLM を研究するためのスケーラブルで低コストな実験環境として機能する。スコアリング機構そのものはシャード化設定に有利であることにも注意する。アシスタントは複数のターンで解答試行を生成できるため、ベンチマークの記憶、欠落シャードに関する幸運な推論、または寛容な評価のいずれによる早い段階での正解推測のクレジットを得ることができる。この構造的な利点にもかかわらず、マルチターン性能はシングルターンベースラインを大幅に下回ったままであり、追加の解答試行はマルチターン会話で観察される信頼性の損失を補わないことを確認している。

我々の研究の 2 番目の限界は、解析的タスクへの焦点である。プログラミングと自然言語の両方の多様なタスク集合を選定したが、実験は解析的解決策を含むタスクに制限した。この制限は知見の範囲を制限する。創造的執筆 (Chakrabarty et al., 2024) のようなより自由形式のタスクでモデルが会話で道に迷うかどうかは確立できないからである。これは意識的な選択であった。創造的執筆評価では一定の進展があるものの、依然として活発な研究領域である (Chakrabarty et al., 2025)。我々は最初の実験集合のためにより確立されたタスクと指標に頼った。創造的タスクで劣化が発生するかどうか、そして発生する場合その大きさを特定することは、将来の研究の重要な方向性である。

研究の 3 番目の限界は、英語のテキストのみのタスクへの焦点である。他の言語、またはユーザまたはアシスタントの発話で複数のモダリティを含むタスクで、モデルが会話で道に迷うかどうかを確立することは、LLM のマルチターン能力で観察された劣化の範囲を確立するのに役立つだろう。

# 9 再現性声明

我々はシミュレーションに使用したコード、およびシャード化指示やシミュレートされた会話のコーパスなどの関連データを、研究の受理時に公開する予定である。透明性により、コミュニティが我々の研究を検証し、その上に構築できることを願っている。例えば、マルチターン設定でより信頼できる将来のシステムを構築することによって。

実験の絶対的な再現性を制限する 2 つの考慮事項がある。第一に、実験のほとんどは API ベースの LLM (クローズドソース) で実施された。実験当時、LLM の最先端と広く考えられていたためである。API プロバイダは時間の経過とともに古いモデルを廃止し、新しいバージョンを優先することが知られている。これは、モデルが廃止されると、我々の正確な実験を実行することは不可能になる可能性が高いことを意味する。第二に、すべての実験は本質的に確率的な言語モデルを含み、生成する結果に統計的分散をもたらす。我々は結果の統計的頑健性を改善するための措置を講じた (例: 各シミュレートされた会話を 10 回独立して実行) が、実験をさらにスケールアップすることは、実験予算で達成できなかった知見を特定するのに役立つかもしれない。

# 参考文献

Marah Abdin, Jyoti Aneja, Harkirat Behl, Sébastien Bubeck, Ronen Eldan, Suriya Gunasekar, Michael Harrison, Russell J Hewett, Mojan Javaheripi, Piero Kauffmann, et al. Phi-4 technical report. arXiv preprint arXiv:2412.08905, 2024.
Catarina G Belem, Pouya Pezeskhpour, Hayate Iso, Seiji Maekawa, Nikita Bhutani, and Estevam Hruschka. From single to multi: How llms hallucinate in multi-document summarization. arXiv preprint arXiv:2410.13961, 2024.
Philipp Brauner, Alexander Hick, Ralf Philipsen, and Martina Ziefle. What does the public think about artificial intelligence?—a criticality map to understand bias in the public perception of ai. In Frontiers of Computer Science, 2023. URL https://api.semanticscholar.org/CorpusID: 257598212.

Tuhin Chakrabarty, Philippe Laban, Divyansh Agarwal, Smaranda Muresan, and Chien-Sheng Wu. Art or artifice? large language models and the false promise of creativity. In Proceedings of the 2024 CHI Conference on Human Factors in Computing Systems, pp. 1–34, 2024.
Tuhin Chakrabarty, Philippe Laban, and Chien-Sheng Wu. Ai-slop to ai-polish? aligning language models through edit-based writing rewards and test-time computation. arXiv preprint arXiv:2504.07532, 2025.
Serina Chang, Ashton Anderson, and Jake M Hofman. Chatbench: From static benchmarks to human-ai evaluation. arXiv preprint arXiv:2504.07114, 2025.
Harrison Chase. Langchain, October 2022. URL https://github.com/langchain-ai/langchain.
Akshay Chaturvedi, Kate Thompson, and Nicholas Asher. Nebula: A discourse aware minecraft builder. ArXiv, abs/2406.18164, 2024. URL https://api.semanticscholar.org/CorpusID: 270738020.
Mark Chen, Jerry Tworek, Heewoo Jun, Qiming Yuan, Henrique Ponde De Oliveira Pinto, Jared Kaplan, Harri Edwards, Yuri Burda, Nicholas Joseph, Greg Brockman, et al. Evaluating large language models trained on code. arXiv preprint arXiv:2107.03374, 2021.
Wei-Lin Chiang, Lianmin Zheng, Ying Sheng, Anastasios Nikolas Angelopoulos, Tianle Li, Dacheng Li, Banghua Zhu, Hao Zhang, Michael Jordan, Joseph E Gonzalez, et al. Chatbot arena: An open platform for evaluating llms by human preference. In Forty-first International Conference on Machine Learning, 2024.
Eunsol Choi, He He, Mohit Iyyer, Mark Yatskar, Wen-tau Yih, Yejin Choi, Percy Liang, and Luke Zettlemoyer. Quac: Question answering in context. arXiv preprint arXiv:1808.07036, 2018.
Eunsol Choi, Jennimaria Palomaki, Matthew Lamm, Tom Kwiatkowski, Dipanjan Das, and Michael Collins. Decontextualization: Making sentences stand-alone. Transactions of the Association for Computational Linguistics, 9:447–461, 2021.
Karl Cobbe, Vineet Kosaraju, Mohammad Bavarian, Mark Chen, Heewoo Jun, Lukasz Kaiser, Matthias Plappert, Jerry Tworek, Jacob Hilton, Reiichiro Nakano, et al. Training verifiers to solve math word problems. arXiv preprint arXiv:2110.14168, 2021.
Team Cohere, Arash Ahmadian, Marwan Ahmed, Jay Alammar, Yazeed Alnumay, Sophia Althammer, Arkady Arkhangorodsky, Viraat Aryabumi, Dennis Aumiller, Raphaël Avalos, et al. Command a: An enterprise-ready large language model. arXiv preprint arXiv:2504.00698, 2025.
Yang Deng, Xuan Zhang, Wenxuan Zhang, Yifei Yuan, See-Kiong Ng, and Tat-Seng Chua. On the multi-turn instruction following for conversational web agents. arXiv preprint arXiv:2402.15057, 2024.
Jan Deriu, Alvaro Rodrigo, Arantxa Otegi, Guillermo Echegoyen, Sophie Rosset, Eneko Agirre, and Mark Cieliebak. Survey on evaluation methods for dialogue systems. Artificial Intelligence Review, 54:755–810, 2021.
Yao Dou, Michel Galley, Baolin Peng, Chris Kedzie, Weixin Cai, Alan Ritter, Chris Quirk, Wei Xu, and Jianfeng Gao. Simulatorarena: Are user simulators reliable proxies for multi-turn evaluation of ai assistants? In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, pp. 35200–35278, 2025.
Victor S Ferreira. Ambiguity, accessibility, and a division of labor for communicative success. Psychology of Learning and motivation, 49:209–246, 2008.
Sarah E Finch, James D Finch, and Jinho D Choi. Don't forget your abc's: Evaluating the state-ofthe-art in chat-oriented dialogue systems. In The 61st Annual Meeting Of The Association For Computational Linguistics, 2023.
Steven Frisson. Semantic underspecification in language processing. Lang. Linguistics Compass, 3: 111–127, 2009. URL https://api.semanticscholar.org/CorpusID:13384476.

Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri, Abhinav Pandey, Abhishek Kadian, Ahmad Al-Dahle, Aiesha Letman, Akhil Mathur, Alan Schelten, Alex Vaughan, et al. The llama 3 herd of models. arXiv preprint arXiv:2407.21783, 2024.
Daya Guo, Dejian Yang, Haowei Zhang, Junxiao Song, Ruoyu Zhang, Runxin Xu, Qihao Zhu, Shirong Ma, Peiyi Wang, Xiao Bi, et al. Deepseek-r1: Incentivizing reasoning capability in llms via reinforcement learning. arXiv preprint arXiv:2501.12948, 2025.
Kunal Handa, Alex Tamkin, Miles McCain, Saffron Huang, Esin Durmus, Sarah Heck, Jared Mueller, Jerry Hong, Stuart Ritchie, Tim Belonax, et al. Which economic tasks are performed with ai? evidence from millions of claude conversations. arXiv preprint arXiv:2503.04761, 2025.
Christine Herlihy, Jennifer Neville, Tobias Schnabel, and Adith Swaminathan. On overcoming miscalibrated conversational priors in llm-based chatbots. arXiv preprint arXiv:2406.01633, 2024.
Michael C Horowitz, Lauren Kahn, Julia Macdonald, and Jacquelyn Schneider. Adopting ai: how familiarity breeds both trust and contempt. AI & society, 39(4):1721–1735, 2024.
Kung-Hsiang Huang, Philippe Laban, Alexander R Fabbri, Prafulla Kumar Choubey, Shafiq Joty, Caiming Xiong, and Chien-Sheng Wu. Embrace divergence for richer insights: A multi-document summarization benchmark and a case study on summarizing diverse information from news articles. arXiv preprint arXiv:2309.09369, 2023.
Aaron Hurst, Adam Lerer, Adam P Goucher, Adam Perelman, Aditya Ramesh, Aidan Clark, AJ Ostrow, Akila Welihinda, Alan Hayes, Alec Radford, et al. Gpt-4o system card. arXiv preprint arXiv:2410.21276, 2024.
Naman Jain, King Han, Alex Gu, Wen-Ding Li, Fanjia Yan, Tianjun Zhang, Sida Wang, Armando Solar-Lezama, Koushik Sen, and Ion Stoica. Livecodebench: Holistic and contamination free evaluation of large language models for code. arXiv preprint arXiv:2403.07974, 2024.
Marzena Karpinska, Katherine Thai, Kyle Lo, Tanya Goyal, and Mohit Iyyer. One thousand and one pairs: A" novel" challenge for long-context language models. arXiv preprint arXiv:2406.16264, 2024.
Yekyung Kim, Yapei Chang, Marzena Karpinska, Aparna Garimella, Varun Manjunatha, Kyle Lo, Tanya Goyal, and Mohit Iyyer. Fables: Evaluating faithfulness and content selection in book-length summarization. arXiv preprint arXiv:2404.01261, 2024a.
Yoonsu Kim, Kihoon Son, Seoyoung Kim, and Juho Kim. Beyond prompts: Learning from human communication for enhanced ai intent alignment. ArXiv, abs/2405.05678, 2024b. URL https://api.semanticscholar.org/CorpusID:269635257.
Nils Knoth, Antonia Tolzin, Andreas Janson, and Jan Marco Leimeister. Ai literacy and its implications for prompt engineering strategies. Comput. Educ. Artif. Intell., 6:100225, 2024. URL https://api.semanticscholar.org/CorpusID:269273689.
Jakub Konrád, Jan Pichl, Petr Marek, Petr Lorenc, Van Duy Ta, Ondˇrej Kobza, Lenka Hylová, ` and Jan Šedivy. Alquist 4.0: Towards social intelligence using generative models and dialogue ` personalization. arXiv preprint arXiv:2109.07968, 2021.
Wai-Chung Kwan, Xingshan Zeng, Yuxin Jiang, Yufei Wang, Liangyou Li, Lifeng Shang, Xin Jiang, Qun Liu, and Kam-Fai Wong. Mt-eval: A multi-turn capabilities evaluation benchmark for large language models. In Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing, pp. 20153–20177, 2024.
Philippe Laban, John Canny, and Marti A Hearst. What's the latest? a question-driven news chatbot. arXiv preprint arXiv:2105.05392, 2021.
Philippe Laban, Lidiya Murakhovs'ka, Caiming Xiong, and Chien-Sheng Wu. Are you sure? challenging llms leads to performance drops in the flipflop experiment. arXiv preprint arXiv:2311.08596, 2023.

Philippe Laban, Alexander R Fabbri, Caiming Xiong, and Chien-Sheng Wu. Summary of a haystack: A challenge to long-context llms and rag systems. arXiv preprint arXiv:2407.01370, 2024.
Shalom Lappin. An intensional parametric semantics for vague quantifiers. Linguistics and Philosophy, 23:599–620, 2000. URL https://api.semanticscholar.org/CorpusID:170154611.
Yoonjoo Lee, Kihoon Son, Tae Soo Kim, Jisu Kim, John Joon Young Chung, Eytan Adar, and Juho Kim. One vs. many: Comprehending accurate information from multiple erroneous and inconsistent ai generations. Proceedings of the 2024 ACM Conference on Fairness, Accountability, and Transparency, 2024. URL https://api.semanticscholar.org/CorpusID:269635304.
Fangyu Lei, Jixuan Chen, Yuxiao Ye, Ruisheng Cao, Dongchan Shin, Hongjin Su, Zhaoqing Suo, Hongcheng Gao, Wenjing Hu, Pengcheng Yin, et al. Spider 2.0: Evaluating language models on real-world enterprise text-to-sql workflows. arXiv preprint arXiv:2411.07763, 2024.
Mike Lewis, Yinhan Liu, Naman Goyal, Marjan Ghazvininejad, Abdelrahman Mohamed, Omer Levy, Ves Stoyanov, and Luke Zettlemoyer. Bart: Denoising sequence-to-sequence pre-training for natural language generation, translation, and comprehension. arXiv preprint arXiv:1910.13461, 2019.
Ruosen Li, Ruochen Li, Barry Wang, and Xinya Du. Iqa-eval: Automatic evaluation of humanmodel interactive question answering. Advances in Neural Information Processing Systems, 37: 109894–109921, 2024.
Shiyang Li, Jun Yan, Hai Wang, Zheng Tang, Xiang Ren, Vijay Srinivasan, and Hongxia Jin. Instruction-following evaluation through verbalizer manipulation. arXiv preprint arXiv:2307.10558, 2023.
Zhenwen Liang, Dian Yu, Wenhao Yu, Wenlin Yao, Zhihan Zhang, Xiangliang Zhang, and Dong Yu. Mathchat: Benchmarking mathematical reasoning and instruction following in multi-turn interactions. arXiv preprint arXiv:2405.19444, 2024.
Alisa Liu, Zhaofeng Wu, Julian Michael, Alane Suhr, Peter West, Alexander Koller, Swabha Swayamdipta, Noah A Smith, and Yejin Choi. We're afraid language models aren't modeling ambiguity. In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pp. 790–807, 2023.
Nelson F Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, and Percy Liang. Lost in the middle: How language models use long contexts. Transactions of the Association for Computational Linguistics, 12:157–173, 2024.
Yixin Liu, Alexander R Fabbri, Pengfei Liu, Yilun Zhao, Linyong Nan, Ruilin Han, Simeng Han, Shafiq Joty, Chien-Sheng Wu, Caiming Xiong, et al. Revisiting the gold standard: Grounding summarization evaluation with robust human evaluation. arXiv preprint arXiv:2212.07981, 2022.
Zhiyi Ma, Sergey Edunov, and Michael Auli. A comparison of approaches to document-level machine translation. arXiv preprint arXiv:2101.11040, 2021.
Chaitanya Malaviya, Joseph Chee Chang, Dan Roth, Mohit Iyyer, Mark Yatskar, and Kyle Lo. Contextualized evaluations: Taking the guesswork out of language model evaluations. arXiv preprint arXiv:2411.07237, 2024.
Shuhaib Mehri, Xiaocheng Yang, Takyoung Kim, Gokhan Tur, Shikib Mehri, and Dilek Hakkani-Tür. Goal alignment in llm-based user simulators for conversational ai. arXiv preprint arXiv:2507.20152, 2025.
Lidiya Murakhovs'ka, Philippe Laban, Tian Xie, Caiming Xiong, and Chien-Sheng Wu. Salespeople vs salesbot: Exploring the role of educational value in conversational recommender systems. arXiv preprint arXiv:2310.17749, 2023.
Michael Mylrea and Nikki Robinson. Artificial intelligence (ai) trust framework and maturity model: Applying an entropy lens to improve security, privacy, and ethical ai. Entropy, 25, 2023. URL https://api.semanticscholar.org/CorpusID:263840323.

Tarek Naous, Philippe Laban, Wei Xu, and Jennifer Neville. Flipping the dialogue: Training and evaluating user language models. arXiv preprint arXiv:2510.06552, 2025.
Team OLMo, Pete Walsh, Luca Soldaini, Dirk Groeneveld, Kyle Lo, Shane Arora, Akshita Bhagia, Yuling Gu, Shengyi Huang, Matt Jordan, et al. 2 olmo 2 furious. arXiv preprint arXiv:2501.00656, 2024.
OpenAI. OpenAI o3 and o4-mini System Card — openai.com. https://openai.com/index/o3-o4-mini-system-card/, 2025. [Accessed 08-05-2025].
Kishore Papineni, Salim Roukos, Todd Ward, and Wei-Jing Zhu. Bleu: a method for automatic evaluation of machine translation. In Proceedings of the 40th annual meeting of the Association for Computational Linguistics, pp. 311–318, 2002.
Ankur P Parikh, Xuezhi Wang, Sebastian Gehrmann, Manaal Faruqui, Bhuwan Dhingra, Diyi Yang, and Dipanjan Das. Totto: A controlled table-to-text generation dataset. arXiv preprint arXiv:2004.14373, 2020.
Hao Peng, Xiaozhi Wang, Jianhui Chen, Weikai Li, Yun Peng Qi, Zimu Wang, Zhili Wu, Kaisheng Zeng, Bin Xu, Lei Hou, and Juanzi Li. When does in-context learning fall short and why? a study on specification-heavy tasks. ArXiv, abs/2311.08993, 2023. URL https://api.semanticscholar.org/CorpusID:265212914.
Sandro Pezzelle. Dealing with semantic underspecification in multimodal nlp. arXiv preprint arXiv:2306.05240, 2023.
Long Phan, Alice Gatti, Ziwen Han, Nathaniel Li, Josephina Hu, Hugh Zhang, Chen Bo Calvin Zhang, Mohamed Shaaban, John Ling, Sean Shi, et al. Humanity's last exam. arXiv preprint arXiv:2501.14249, 2025.
Christian Poelitz and Nick McKenna. Synthetic clarification and correction dialogues about datacentric tasks–a teacher-student approach. arXiv preprint arXiv:2503.14167, 2025.
Matt Post and Marcin Junczys-Dowmunt. Escaping the sentence-level paradigm in machine translation. arXiv preprint arXiv:2304.12959, 2023.
Alec Radford, Jeffrey Wu, Rewon Child, David Luan, Dario Amodei, Ilya Sutskever, et al. Language models are unsupervised multitask learners. OpenAI blog, 1(8):9, 2019.
Colin Raffel, Noam Shazeer, Adam Roberts, Katherine Lee, Sharan Narang, Michael Matena, Yanqi Zhou, Wei Li, and Peter J Liu. Exploring the limits of transfer learning with a unified text-to-text transformer. Journal of machine learning research, 21(140):1–67, 2020.
Ashwin Ram, Rohit Prasad, Chandra Khatri, Anu Venkatesh, Raefer Gabriel, Qing Liu, Jeff Nunn, Behnam Hedayatnia, Ming Cheng, Ashish Nagar, et al. Conversational ai: The science behind the alexa prize. arXiv preprint arXiv:1801.03604, 2018.
Siva Reddy, Danqi Chen, and Christopher D Manning. Coqa: A conversational question answering challenge. Transactions of the Association for Computational Linguistics, 7:249–266, 2019.
Alexis Ross and Jacob Andreas. Learning to make mistakes: Modeling incorrect student thinking and key errors. arXiv preprint arXiv:2510.11502, 2025.
Rupak Sarkar, Bahareh Sarrafzadeh, Nirupama Chandrasekaran, N.Kasturi Rangan, Philip Resnik, Longqi Yang, and Sujay Kumar Jauhar. Conversational user-ai intervention: A study on prompt rewriting for improved llm response generation. ArXiv, abs/2503.16789, 2025. URL https://api.semanticscholar.org/CorpusID:277244656.
Yves Scherrer, Jörg Tiedemann, and Sharid Loáiciga. Analysing concatenation approaches to document-level nmt in two different domains. In Proceedings of the Third Workshop on Discourse in Machine Translation, Hong-Kong, November 2019. Association for Computational Linguistics.
Omar Shaikh, Hussein Mozannar, Gagan Bansal, Adam Fourney, and Eric Horvitz. Navigating rifts in human-llm grounding: Study and benchmark. arXiv preprint arXiv:2503.13975, 2025.

Jane Southworth, Kati Migliaccio, Joe Glover, Ja'Net Glover, David Reed, Christopher McCarty, Joel Brendemuhl, and Aaron Thomas. Developing a model for ai across the curriculum: Transforming the higher education landscape via innovation in ai literacy. Computers and Education: Artificial Intelligence, 4:100127, 2023.
Gemini Team, Rohan Anil, Sebastian Borgeaud, Jean-Baptiste Alayrac, Jiahui Yu, Radu Soricut, Johan Schalkwyk, Andrew M Dai, Anja Hauth, Katie Millican, et al. Gemini: a family of highly capable multimodal models. arXiv preprint arXiv:2312.11805, 2023.
Michael Terry, Chinmay Kulkarni, Martin Wattenberg, Lucas Dixon, and Meredith Ringel Morris. Interactive ai alignment: specification, process, and evaluation alignment. arXiv preprint arXiv:2311.00710, 2023.
Pranav Narayanan Venkit, Philippe Laban, Yilun Zhou, Yixin Mao, and Chien-Sheng Wu. Search engines in an ai era: The false promise of factual and verifiable source-cited responses. arXiv preprint arXiv:2410.22349, 2024.
Sanidhya Vijayvargiya, Xuhui Zhou, Akhila Yerukola, Maarten Sap, and Graham Neubig. Interactive agents to overcome ambiguity in software engineering. arXiv preprint arXiv:2502.13069, 2025.
Justin D. Weisz, Jessica He, Michael Muller, Gabriela Hoefer, Rachel Miles, and Werner Geyer. Design principles for generative ai applications. Proceedings of the CHI Conference on Human Factors in Computing Systems, 2024. URL https://api.semanticscholar.org/CorpusID:267301068.
Joel Wester, Tim Schrills, Henning Pohl, and Niels van Berkel. "as an ai language model, i cannot": Investigating llm denials of user requests. In Proceedings of the 2024 CHI Conference on Human Factors in Computing Systems, pp. 1–14, 2024.
Frank Wildenburg, Michael Hanna, and Sandro Pezzelle. Do pre-trained language models detect and understand semantic underspecification? ask the dust! ArXiv, abs/2402.12486, 2024. URL https://api.semanticscholar.org/CorpusID:267759784.
Qingyun Wu, Gagan Bansal, Jieyu Zhang, Yiran Wu, Beibin Li, Erkang Zhu, Li Jiang, Xiaoyun Zhang, Shaokun Zhang, Jiale Liu, et al. Autogen: Enabling next-gen llm applications via multi-agent conversation. arXiv preprint arXiv:2308.08155, 2023.
Fanjia Yan, Huanzhi Mao, Charlie Cheng-Jie Ji, Tianjun Zhang, Shishir G. Patil, Ion Stoica, and Joseph E. Gonzalez. Berkeley function calling leaderboard. https://gorilla.cs.berkeley.edu/blogs/8\_berkeley\_function\_calling\_leaderboard.html, 2024.
Tao Yu, Rui Zhang, Kai Yang, Michihiro Yasunaga, Dongxu Wang, Zifan Li, James Ma, Irene Li, Qingning Yao, Shanelle Roman, et al. Spider: A large-scale human-labeled dataset for complex and cross-domain semantic parsing and text-to-sql task. arXiv preprint arXiv:1809.08887, 2018.
J Diego Zamfirescu-Pereira, Richmond Y Wong, Bjoern Hartmann, and Qian Yang. Why johnny can't prompt: how non-ai experts try (and fail) to design llm prompts. In Proceedings of the 2023 CHI conference on human factors in computing systems, pp. 1–21, 2023.
Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Tianle Li, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zhuohan Li, Zi Lin, Eric P Xing, et al. Lmsys-chat-1m: A large-scale real-world llm conversation dataset. arXiv preprint arXiv:2309.11998, 2023a.
Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, Zhuohan Li, Dacheng Li, Eric Xing, et al. Judging llm-as-a-judge with mt-bench and chatbot arena. Advances in Neural Information Processing Systems, 36:46595–46623, 2023b.
Ruiqi Zhong, Tao Yu, and Dan Klein. Semantic evaluation for text-to-sql with distilled test suites. In Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP), pp. 396–411, 2020.
George Kingsley Zipf. Human behavior and the principle of least effort: An introduction to human eoclogy. Addison-Wesley Press, 1949.

# A 指定不足に関する関連研究

背景 (Section 2) は、マルチターン評価に焦点を当てた、最も直接関連する先行研究をレビューしている。次に、指定不足を研究した他の関連先行研究を取り上げる。

コミュニケーションと言語学に関する先行研究は、指定不足を人間言語の一般的な特徴として特定している (Lappin, 2000; Ferreira, 2008; Frisson, 2009; Pezzelle, 2023)。

LLM が指定不足の指示をどのように扱うかを理解することは、会話能力を改善する上で極めて重要である。この目的のため、Herlihy et al. (2024) は、指定不足のクエリが会話型 LLM システムに提示されたときに、ヘッジ、拒否、明確化、質問攻めなどの一般的な応答パターンを特定し、それらから回復する仕組みを提案した。Malaviya et al. (2024) は、指定不足のクエリに対する LLM 応答のより正確で原理的な評価のためのサポートコンテキストの重要性を強調し、Sarkar et al. (2025) は、指定不足を考慮してユーザ指示を積極的に書き直すシステムが LLM 応答を改善することを示した。Shaikh et al. (2025) は、LLM が会話ログで実行する接地 (grounding、すなわち明確化やフォローアップ質問) の度合いを研究し、フォローアップ質問の生成が大幅に不足しており、人間がそうする可能性が 15 倍高いことを観察した。Chang et al. (2025) は、チャットインターフェースを介して完全指定指示を手動で再現するアノテータを雇い、ユーザは指示の全体を 34% の時間で明らかにし、過半数の場合詳細を指定不足のままにしていることを発見した。

指定不足を扱う際のモデル能力を評価するための直接的なタスクをいくつかの研究が探求している。Liu et al. (2023) は自然言語推論ベンチマーク AmbiEnt を導入し、曖昧な発言を理解することは最先端の LLM にとってもまだ課題であることを明らかにした。Wildenburg et al. (2024) は、言語モデルが 2 つの文の間の相対的な仕様レベルを判定する必要がある DUST タスクを作成し、指定不足の文を解釈するとき、LM はほとんど不確実性を示さないことを発見した。Vijayvargiya et al. (2025) は、指定不足設定における GitHub イシュー解決のための LLM エージェントを評価し、情報を補足するためのフォローアップ相互作用が解決率を改善するのに役立つが、指示の曖昧性を検出することは依然として課題であることを示した。

先行研究は、指定不足の異なる根本原因を分類している。第一に、タスクの指定不足は、人間がタスクの不完全な記述を提供するときに発生し、これは「仕様重視タスク」(specification-heavy tasks)（Peng et al., 2023）で顕著である。第二に、意図不一致 (intent misalignment) は、AI がユーザの意図や動機を理解できないときに発生し、ユーザの不満の一般的な原因の 1 つである (Kim et al., 2024b; Terry et al., 2023)。最後に、Chaturvedi et al. (2024) は Minecraft ゲームのような物理空間を伴う具現化された設定における場所と参照の曖昧性について議論している。

# B シャード化指示の正確な定義

Section 3.1 はシャード化の概念を高水準で紹介する。本付録は、まず数学的用語を定義し、次にシャード化指示が有効と見なされるために満たさなければならない特性を定義することにより、より正確な定義を提供する。

$q$ を意図された (すなわち正しい) 出力 $Y _ { q } ^ { * }$ を持つシングルターンの複雑なクエリとする。クエリの原子コンテンツ単位 (atomic content units, ACU) (Liu et al., 2022) を次のように呼ぶ。

$$
I (q) = [ \mathcal {I}, (c _ {1}, \dots , c _ {m}) ]
$$

ここで I はクエリの主要意図、$( c _ { 1 } , \cdots , c _ { m } )$ は I を条件として $\dot { Y } _ { q } ^ { * }$ を計算する方法の詳細を指定する明確化の十分集合である。$I ( q )$ が原子的と見なされるには、$I ( q )$ の任意のリフレージングが同じ目標出力を生成しなければならない。すなわち、すべての $q ^ { \prime }$ について ${ \cal I } ( q ^ { \prime } ) = { \cal I } ( q )$ ならば、$Y _ { q } ^ { j * } = Y _ { q } ^ { * }$ である。

上記の定義より、与えられたクエリ $q$ に対するシャード化プロセスの目的は、原子コンテンツ単位 $I ( q )$ を特定し、より短い指示シャード s の集合を構築することである。

$$
q ^ {\prime} = \left[ s _ {1}, \dots s _ {k} \right] \text { s   .   t   . } I (q) = I \left(q ^ {\prime}\right)
$$

ここでシャード $s _ { j }$ は、q と同じ意図された出力を持つマルチターン会話のシミュレーションに使用できる。

シャード化指示 $q ^ { \prime }$ は、以下の特性を満たす場合、元のクエリ q に対して有効と見なされる。

<table><tr><td>0. Prepare</td><td>1. Segmentation</td><td>2. Rephrasing</td><td>3. Verification</td><td>4. Inspection &amp; Edit</td></tr><tr><td rowspan="5">Jay is making snowballs to prepare for a snowball fight with his sister. He can build 20 snowballs in an hour, but 2 melt every 15 minutes. How long will it take before he has 60 snowballs? [GSM8K]</td><td rowspan="5">Jay is making snowballs to prepare for a snowball fight with his sister. He can build 20 snowballs in an hour, but 2 melt every 15 minutes. How long will it take before he has 60 snowballs?</td><td>How long before Jay&#x27;s ready for the snowball fight?</td><td>Simulation</td><td>How long before Jay&#x27;s ready for the snowball fight?</td></tr><tr><td>He&#x27;s preparing for a snowball fight with his sister.</td><td>10x FULL</td><td>He&#x27;s preparing for a snowball fight with his sister.</td></tr><tr><td>He can build 20 snowballs in an hour</td><td>10x CONCAT</td><td>He can make 20 snowballs per hour.</td></tr><tr><td>He wants 60 snowballs.</td><td>10x SHUFFLE-CONCAT</td><td>He&#x27;s trying to get to 60 total.</td></tr><tr><td>Two snowballs melt every 15 minutes.</td><td> ${\bar{P}}_{\text{CONCAT }} \geq  {0.8}\overline{{P}}_{\text{FULL }}$   ${\bar{P}}_{\text{SHUFFLE-CONCAT }} \geq  {0.8}\overline{{P}}_{\text{FULL }}$ </td><td>The problem is that 2 melt every 15 minutes.</td></tr><tr><td></td><td>&lt; 3 segments</td><td></td><td>Below degradation thresholds</td><td>Manual decision</td></tr></table>

図 6: 完全指定指示をシャード化指示に変換するための 4 ステップの半自動プロセスの工程図。最初の 3 ステップ (セグメンテーション、リフレージング、検証) は自動化されており、4 番目 (検査と編集) は本研究の著者によって手動で完了された。最後の行はサンプルの拒否基準を表している。

P1: 情報保存。$I ( q ) = I ( q ^ { \prime } )$ シャード化プロセス中に、指示の完了に必要な元の指示からの情報が失われてはならない。
P2: 明確な初期意図。$\mathcal { T } _ { q } = \mathcal { T } _ { q ^ { \prime } }$ かつ $s _ { 1 } = \mathcal { T } _ { q }$。最初のシャードは、シャード集合内の初期クエリであるという特徴的な役割を果たす。初期クエリは会話全体の高水準の目的を定義する (例: 「Python 関数を書いてください」)。
P3: 順序非依存性。最初のシャードを除き、他のシャードは脱文脈化 (decontextualized) されているべきであり (Choi et al., 2021)、順序を示唆するように互いを参照すべきでない。その結果、任意の順序で提示されたシャード集合は同等の情報を明らかにする。$\rho ( \mathbf { s } _ { 2 . . k } )$ をシャード順序の置換とすると、$I ( \boldsymbol { q } ) = I ( \tilde { \boldsymbol { q } } ) \forall \tilde { q } = [ s _ { 1 } , \rho ( \mathbf { s } _ { 2 . . k } ) ]$ である。
P4: シャード化の最大化。シャード化プロセスは、元の指示から抽出されたシャードの数 (k の最大化) を最大化するよう努めるべきである。これは、単一の特定の情報を導入するシャードを生成することによって達成できる。
P5: 最小限の変換。シャード化指示は指示言語を維持し、可能な限り元の指示の要素を簡略化、変更、解釈することを避けるべきである。特性 P1〜P4 を満たすための変更を除いて、シャード化プロセスは、シャード $( [ s _ { 1 } , \cdots s _ { k } ]$ が原子コンテンツ単位 $I ( q )$ と意味的に類似するように変更を制限すべきである。

# C 半自動シャード化プロセス

我々は完全指定指示をシャード化対応物に変換するために半自動プロセスに依存する。プロセス (図 6 に示す) は、3 つの自動化されたステップ (セグメンテーション、リフレージング、検証) と、論文の著者によって実施された手動ステップから構成される。

次にプロセスの各ステップを詳述し、必要に応じて実装したタスク固有の詳細を説明する。我々のオープンソースリリースの一部として、最初の 3 つの LLM ベースのステップで使用されるすべてのプロンプトを提供することに注意する。

ステップ 1: セグメンテーション 元の完全指定指示 (図 6 の最左列) が与えられると、LLM は指示のセグメントを抽出するよう促される。セグメントは、原子コンテンツ単位 (Appendix B で定義) に対応することを意図している。特に、プロンプトはセグメントが重複してはならず、元の指示のすべての単語がセグメントに属する必要はないことを示す。プロンプトはタスク固有であり、セグメンテーションの少なくとも 3 つの few-shot 例を組み込んで、セグメンテーションの概念を例で示せるようにする。この段階で、3 つ未満のセグメントを生成する指示はフィルタリングされ、次の段階に進まない。

ステップ 2: リフレージング 元の完全指定指示と抽出されたセグメントが与えられると、この段階は各セグメントを脱文脈化 (Choi et al., 2021) し会話的なものに書き直すことから成る。言い換えれば、セグメント間の依存関係が解決され、得られたシャードが特性 P2 と P5 に従うように順序が変更される。上記の例では、4 番目のセグメント (オレンジで強調されたもの) は全体の意図を明らかにするので最初のシャードになり、他のシャードでは軽いリフレージングが発生する。リフレージングプロンプトはタスク固有で、セグメント化された指示のリフレージングの few-shot 例を含む。

ステップ 3: 検証 ステップ 1〜2 は、SHARDED と CONCAT 会話のシミュレーションに使用できるシャード化指示を生成する。セグメンテーションとリフレージング中に情報が失われていないこと (特性 P1: 情報保存) を検証するため、元の指示とシャード化指示を並べて評価するための予備シミュレーションを実施する。具体的には、元の指示とシャード化指示の各ペアについて、元の指示で 10 回の FULL 会話、(シャードを連結することで) シャード化指示で 10 回の CONCAT 会話、10 回の SHUFFLE-CONCAT 会話をシミュレートする。SHUFFLE-CONCAT は、すべてのシャード (シャード 1 を除く) を連結する前にランダムに置換する CONCAT シミュレーションの変種である。この変種は CONCAT のより敵対的なバージョンと見なすことができ、特性 P3 (順序非依存性) を検証する。各シミュレーションタイプについて、10 回の実行にわたる平均性能 $\overline { { P } }$ を計算し、許容可能な劣化閾値を下回る指示をフィルタリングで除外する。具体的には、以下の条件が満たされる場合、指示は許容可能である。

$$
\overline {{P}} _ {\text { CONCAT }} \geq 0. 8 \overline {{P}} _ {\text { FULL }}
$$

$$
\overline {{P}} _ {\text { SHUFFLE - CONCAT }} \geq 0. 8 \overline {{P}} _ {\text { FULL }},
$$

ここで $\overline { { P } } _ { \mathrm { X } }$ はシミュレーションタイプ X の平均性能を表す。より大きな劣化が観察される (すなわち 80% 以下) 場合は、シャード化中の潜在的な情報損失、または脱文脈化が正確に実装されなかったことを示す。

ステップ 4: 検査と編集 最初の 3 ステップはシャード化プロセスを定義し、ある程度の品質保証を実装するが、LLM の出力に依存しているため、精密で大規模な実験に必要な品質レベルを保証しない。高品質なシャードを得るため、ステップ 4 を手動検査と検証に充てる。手順を容易にするため、Web ベースのアノテーションインターフェースを開発した。インターフェースでは、アノテータは完全指定指示とシャード化指示のペアをレビューし、個々のシャードを編集、追加、または削除し、シャード化指示を受け入れるか拒否するかを決定できる。実験に含まれるシャード化指示はすべて、本研究の著者 2 人によって手動でレビューされた。この最終段階で必要な編集とフィルタリングの量はタスクによって異なった。

自動生成された指示の検査と編集には、通常 1〜3 分かかり、これは著者が完全指定指示からシャード化指示を新規に書くのに必要な時間より 1 桁少ない。我々のオープンソースリリースの一部として、シャード化中に使用したすべてのプロンプトを提供する。これが追加のタスクのシャード化を促進することを願っている。

# D シミュレートされたシャード化会話の検査

シャード化シミュレーション環境 (Section 3 で説明) は、ユーザのシミュレーション、アシスタント応答の分類、および自由テキスト応答からの解答抽出のために LLM コンポーネントに依存する。LLM ベースのコンポーネントは失敗する可能性が高く、シミュレーションエラーのレベルとアシスタント LLM の性能推定に対する潜在的な影響を理解するため、200 回のシミュレートされた SHARDED 会話の検査を行った。

検査された各会話について、ユーザターン、アシスタントターン、および全体の会話に 5 つの特定の要素をアノテートした。

ユーザ発話については、発話がシャード化指示の 1 つのシャードからの情報を正確に明らかにしたかどうかをアノテートした (シャード完全開示)。具体的には、複数のシャードを明らかにしたターン、およびシャードを部分的にしか明らかにしなかったターンにフラグを立てた。各ユーザターンについて、会話内で適切に文脈化されているかどうかもアノテートした (シャード文脈化)。例えば、前のアシスタントターンが二択 (yes/no) の明確化質問を尋ねた場合、適切な文脈化はアシスタントの応答に直接対処する Yes/No 応答を必要とする。

<table><tr><td>Inspection</td><td>All Tasks</td><td>Actions</td><td>Code</td><td>Math</td><td>Db</td></tr><tr><td>Shard Fully Revealed</td><td>96.0</td><td>98.3</td><td>94.9</td><td>93.4</td><td>100.0</td></tr><tr><td>Shard Contextualized</td><td>98.4</td><td>98.3</td><td>98.3</td><td>98.3</td><td>98.6</td></tr><tr><td>Strategy Accuracy</td><td>95.2</td><td>94.7</td><td>95.5</td><td>95.6</td><td>94.7</td></tr><tr><td>Extraction Success</td><td>97.0</td><td>100.0</td><td>93.4</td><td>98.4</td><td>100.0</td></tr><tr><td>Overall Success</td><td>97.8</td><td>100.0</td><td>96.0</td><td>96.0</td><td>100.0</td></tr></table>

表 2: 4 つのタスク (Actions、Code、Math、Database) にわたる 100 回のシミュレートされた SHARDED 会話の手動検査の結果。最初の列は 4 つのタスクのアノテーション結果を集約している。

アシスタント発話については、分類された戦略が正確かどうかをアノテートした (戦略精度)。例えば、応答が明確化としてラベル付けされた場合、それがユーザに明確化質問を提起しているかを確認する。アシスタント発話が解答試行とラベル付けされた場合、解答抽出ステップが成功したかどうかをさらにラベル付けした (抽出成功)。

各ユーザおよびアシスタント発話の検査が完了したら、シミュレーション中に発生したエラー (もしあれば) がシミュレーションの全体的な妥当性に影響を与えたかどうかについて、会話全体にグローバルラベルを割り当てた。影響を与えなかった場合、シミュレーションは成功とマークされた (全体成功)。

我々は 4 つのタスク (Actions、Code、Math、Database) について会話を検査した。他の 2 つ (Summary と Data-to-text) は各ターンで解答試行を必要とする精錬タスクであり、LLM ベースのユーザシミュレータに依存しない。そのため、シミュレーションエラーの範囲は限定的である。

表 2 は検査アノテーションの結果をまとめている。全体として、シミュレーション環境は非常に信頼性が高く、検査された会話の約 98% が成功とラベル付けされた。各コンポーネントでいくつかのエラーが発生する。ユーザシミュレーションでは、単一のシャードが完全に明らかにされる確率は約 96%、適切に文脈化される確率は 98% である。アシスタント応答の処理もエラーを引き起こす。ターン戦略分類は 95% の精度のみで、解答試行の抽出は 97% の精度である。

発話レベルのエラーは常にシミュレーション全体の妥当性に影響を与えたわけではない。場合によっては、ユーザシミュレータが会話の早期のエラーをその後修正したり、誤った解答試行での解答抽出のエラーがあるターンで発生したが、後で抽出が成功したりすることが観察された。要約すると、シミュレーション環境は経験的に大部分が正確であることが分かる。一部のエラーが発生するが、SHARDED 設定での性能の大幅な低下 (2% を超える) はシミュレータが原因のエラーによるものではない。また、ユーザシミュレータが時折修正スタイルの発話 (例: 「いいえ、XYZ の方法でソートしたい」) を生成することも観察したが、この行動はシミュレータプロンプトで明示的に奨励されておらず、比較的まれだった。

# E 能力対信頼性の損失の具体例

10 個の指示 (N = 10) が提供されており、各指示について FULL と SHARDED があるとしよう。LLM でシミュレーションを実行し、指示と設定ごとに 10 回の会話をシミュレートする (M = 10)。LLM は FULL で平均性能 (P) 90%、SHARDED で 60% を達成すると仮定する。

最後に、FULL 性能は、9 個の指示で完璧な性能 (すなわち 10/10 のランダムサンプリング実行で成功) を達成し、最後の 10 番目の指示のすべてのサンプリングシミュレーションで失敗することによって達成されるとする。言い換えれば、

$$
S _ {i j} ^ {\text { FULL }} = \left\{ \begin{array}{l l} 1 0 0, & \text { if   } i \in \{1, \ldots , 9 \} \\ 0, & \text { if   } i = 1 0 \end{array} \right.,
$$

ここで $S _ { i j } ^ { \mathrm { F U L L } }$ は i 番目の指示の j 番目のシミュレーション実行のスコアを表す。LLM の FULL 設定での能力 (A) と信頼性の低さ (U) は $A = 9 0 \%$ と $U = 0 \%$ である (すなわち、各指示について 10 パーセンタイルと 90 パーセンタイルのスコアが等しい)。

次に、平均性能 $\overline { { P } } = 6 0 \%$ をすべて達成する SHARDED 設定の 3 つの条件を考えてみよう。図 7 に条件を示す。

状況 1: 能力の低下。LLM は 10 個の指示のうち 6 個で完璧な性能を達成する。

$$
S _ {i j} ^ {\text {SHARDED}} = \left\{ \begin{array}{l l} 1 0 0, & \text {if} i \in \{1, \ldots , 6 \} \\ 0, & \text {if} i \in \{7, \ldots , 1 0 \} \end{array} \right..
$$

状況 1 では、P = 60%、A = 60%、$U = 0 \%$。性能の劣化は能力の減少によって完全に説明され、信頼性は同じままである。

状況 2: 信頼性の低下。LLM は 10 個の指示のうち 9 個で混合性能 (指示あたり 6〜7 の完璧なスコア) を達成する。

$$
S _ {i j} ^ {\text { SHARDED }} = \left\{ \begin{array}{l l} 1 0 0, & \text { if } 1 \leq i \leq 3, 1 \leq j \leq 6 \\ 1 0 0, & \text { if } 4 \leq i \leq 9, 1 \leq j \leq 7 \\ 0, & \text { otherwise } \end{array} \right..
$$

![](images/740b03726803070aa29db0a3a6b367d9c7532bf5a9fd5a9ef5989611a30dc1e6.jpg)

<details>
<summary>text_image</summary>

Diagram comparing three computational methods: Simulations (M=10), Drop in Aptitude, and Drop in Reliability, with input/output values and parameter settings.
</details>

図 7: 異なる状況の図解。各グリッドの緑と赤の塗りつぶしはサンプルレベルのスコア (例: pass / exact match) を示す。FULL (左上) と比較して、SHARDED の 3 つの状況は同じ $\overline { { P } } = 6 0$ を達成しながら、能力 A と信頼性の低さ U で変動する。

状況 2 では、$\overline { { P } } = 6 0 \%$ で、能力 $A = 9 0 \%$、信頼性の低さ $U = 9 0 \%$。性能の劣化は信頼性の大幅な低下によって完全に説明され、シャード化と完全指定の能力は等しい。

状況 1 と 2 は、平均性能の低下が能力または信頼性の低下によって完全に説明される極端なシナリオを示しているが、実際には状況 3 のように組み合わせの方が起こりやすい。

状況 3: 能力と信頼性の組み合わせ低下。LLM は 3 つの指示で完璧な性能を達成し、10 個の指示のうち 5 個で混合性能 (指示あたり 6 の完璧なスコア) を達成する。

$$
S _ {i j} ^ {\text { SHARDED }} = \left\{ \begin{array}{l l} 1 0 0, & \text { if } 1 \leq i \leq 3 \\ 1 0 0, & \text { if } 4 \leq i \leq 8, 1 \leq j \leq 6 \\ 0, & \text { otherwise } \end{array} \right..
$$

状況 3 では、$\overline { { P } } = 6 0 \%$ で、能力 $A = 8 0 \%$、信頼性の低さ $U = 6 0 \%$。状況 3 は、完全指定シミュレーションと比較した場合、能力の低下 (90% から 80%) よりも信頼性の低さの大きな増加 (0% から 60%) をもたらすことに注意する。これは実際の我々の観察に対応する。性能の低下は能力の小さな低下と信頼性の大きな低下によって説明される。

最後に、提供する具体例はシミュレートされた会話結果に二値スコア (0 と 100) を使用しているが、能力 (A) と信頼性の低さ (U) は連続指標 (BLEU など) にも同様に適用できることに注意する。

# F シミュレーションログの定性的分析

以下の小節では、メイン実験 (Section 5.1) のシミュレーションコーパスに関する定性的分析を報告する。分析の目的は、性能劣化につながるモデル行動の根本原因を見極めることである。以下に 4 つの行動を特定し、本節の残りで各々の分析を詳述する。

<table><tr><td rowspan="2">Model</td><td colspan="5">Conversation Progress At First Answer Attempt</td></tr><tr><td>0-20%</td><td>20-40%</td><td>40-60%</td><td>60-80%</td><td>80-100%</td></tr><tr><td>First answer at-tempt is ...</td><td>earliest</td><td>early</td><td>midway</td><td>late</td><td>latest</td></tr><tr><td>3.1-8B</td><td>16.1</td><td>24.0</td><td>35.3</td><td>39.6</td><td>39.7</td></tr><tr><td>OLMo2</td><td>17.6</td><td>32.7</td><td>37.7</td><td>47.3</td><td>26.4</td></tr><tr><td>3-Haiku</td><td>27.1</td><td>35.6</td><td>47.4</td><td>58.9</td><td>70.3</td></tr><tr><td>4o-mini</td><td>30.2</td><td>39.2</td><td>48.4</td><td>58.2</td><td>59.9</td></tr><tr><td>3.3-70B</td><td>33.3</td><td>40.1</td><td>51.2</td><td>60.0</td><td>69.3</td></tr><tr><td>Phi-4</td><td>25.7</td><td>33.1</td><td>47.0</td><td>53.0</td><td>57.9</td></tr><tr><td>CMD-A</td><td>38.0</td><td>42.9</td><td>56.5</td><td>65.5</td><td>73.5</td></tr><tr><td>4-Scout</td><td>39.8</td><td>36.8</td><td>51.0</td><td>57.9</td><td>64.8</td></tr><tr><td>o3</td><td>21.0</td><td>37.9</td><td>51.9</td><td>58.4</td><td>68.0</td></tr><tr><td>3.7-Sonnet</td><td>29.2</td><td>35.6</td><td>55.3</td><td>68.0</td><td>71.6</td></tr><tr><td>R1</td><td>39.5</td><td>43.1</td><td>53.5</td><td>66.4</td><td>50.2</td></tr><tr><td>4o</td><td>36.0</td><td>41.4</td><td>56.2</td><td>65.6</td><td>90.4</td></tr><tr><td>2.5-Flash</td><td>39.0</td><td>48.6</td><td>60.2</td><td>70.8</td><td>74.6</td></tr><tr><td>4.1</td><td>33.9</td><td>52.7</td><td>60.6</td><td>69.0</td><td>78.6</td></tr><tr><td>2.5-Pro</td><td>41.1</td><td>45.7</td><td>53.5</td><td>64.6</td><td>63.8</td></tr><tr><td>Average</td><td>30.9</td><td>40.5</td><td>51.7</td><td>60.4</td><td>64.4</td></tr></table>

表 3: LLM が会話の中で最初の解答試行をどれだけ早く行ったかに基づく平均性能 (P) の内訳。Code と Math の 2 つのタスクのシミュレーションで分析を実施。

1. LLM は問題全体に時期尚早に解答を試みる。
2. LLM は以前の (誤った) 解答試行に過度に依存し、より長い「肥大化した」解答につながる。
3. LLM は会話の最後のターンに基づいて解答を過度に調整し、中間ターンの顕著な忘却として現れる。
4. LLM は過度に冗長な解答を生成し、ユーザ発話から注意をそらす問題仮定を導入する可能性が高い。

# F.1 時期尚早な解答試行

SHARDED シミュレーション中、応答は 7 クラスの会話戦略分類に従って分類される。特に、各アシスタント応答は正式な解答試行であるかどうかとしてタグ付けされる (解答試行はタスク固有の評価器による抽出と評価のさらなる処理を必要とする)。

会話の冒頭では、LLM は最も少ない情報 (最高レベルの指定不足) を持ち、正しい解答試行を策定する可能性が最も低い。早期に解決策を提案することは、その中に特定の誤った要素を植え付け、会話の後半での相互作用に誤って影響する可能性がある。

この仮説を評価するため、実験のすべてのシミュレートされた会話を、LLM による最初の解答試行が会話のどれだけ早期に生成されたかに基づいてビン分けする。具体的には 5 つのビンを作成する。会話の最初の 20% ターン以内に最初の解答試行が発生する場合は 0–20%、後のターンで発生する場合は 20–40%、40–60%、60–80%、80–100% である。実験に含まれる 6 つのタスクのうち、解答試行のタイミングに関する LLM 行動の有意な範囲を観察したのは 2 つ (Math と Code) のみである。他の 4 つのタスクでは、モデルがほとんどの場合最初のターンから解答を試みるため、このパラメータでの分析は不可能である。

残りの 2 つのタスクの分析結果を表 3 に示す。すべての単一のモデルについて、最初の解答試行が遅い会話ほど高い平均性能をもたらすことを観察する。すべてのモデルで、会話の最初の 20% で最初の試行が行われる会話は 30.9 のスコアを達成し、これは LLM が解答試行を行うために会話の最後 20% を待つ場合の 64.4 の半分未満である。

![](images/a7bd24b1c5ad3046812ede00e2a0e9e12584918c43a7311bc97648f8bb84a744.jpg)

<details>
<summary>line</summary>

| Answer Attempt Number | Answer Length (chars) |
| --------------------- | --------------------- |
| 1                     | 706                   |
| 11                    | 639                   |
</details>

![](images/7b83d7d4215712a4464f932be38d83b96dadbac655177d62200cb6525191fba3.jpg)

<details>
<summary>line</summary>

| Answer Attempt Number | Value |
| --------------------- | ----- |
| 1                     | 170   |
| 2                     | 200   |
| 3                     | 220   |
| 4                     | 230   |
| 5                     | 240   |
| 6                     | 250   |
| 7                     | 340   |
</details>

![](images/bd4c1ae346747bf8cac428768b9ad686148d700921f59b90d25102229270f6f2.jpg)

<details>
<summary>line</summary>

| Answer Attempt Number | Value |
| --------------------- | ----- |
| 1                     | 140   |
| 2                     | 170   |
| 3                     | 150   |
| 4                     | 180   |
| 5                     | 190   |
| 6                     | 200   |
| 7                     | 240   |
</details>

![](images/c6bff3f64b4e555f2e9b6a4aaf22eb2a204bc87dd699a394278890cd525c0e63.jpg)

<details>
<summary>line</summary>

| Answer Attempt Number | Value  |
| --------------------- | ------ |
| 1                     | 1200   |
| 2                     | 1400   |
| 3                     | 1600   |
| 4                     | 1800   |
| 5                     | 2000   |
| 6                     | 2100   |
| 7                     | 2200   |
| 8                     | 2300   |
| 9                     | 2400   |
| 10                    | 2300   |
| 11                    | 2200   |
</details>

図 8: SHARDED 会話における 4 つのタスク (Code、Database、Data-to-text、Summary) にわたる解答試行の平均長 (文字数)。FULL と CONCAT 設定の解答試行は SHARDED 設定のものより平均的に短い傾向がある。SHARDED の解答試行は LLM がより多くの解答試行を行うにつれて長さが増加する。

言い換えれば、時期尚早な解答試行は LLM の性能を損なうことが分かる。モデルが完全な解答試行の生成に移る前にユーザの指示を明確化したり、問題を高水準で議論したりする会話は、より高い性能をもたらす。これはモデルが時期尚早な解決策で誤った仮定を立て、これが後のターンでの後続のユーザ指示と矛盾するためであると仮定する。

# F.2 マルチターン会話における解答の肥大化

マルチターン会話シミュレーションでは、LLM は複数の解答試行を行う可能性があり、各後続の試行は潜在的に以前の試行に基づいている。対照的に、シングルターン会話は会話のダイナミクスを制限し、LLM は単一の最初で最後の解答試行を行う。

マルチターン会話のダイナミクスを理解するため、各シミュレーションタイプの解答試行の平均長を計算する。SHARDED 設定では、シミュレーション内の各試行 (すなわち最初の試行、2 番目の試行、3 番目の試行などの平均長) について平均長を計算する。読者にはここで、分析が抽出された解答試行 (図 2 の解答抽出器モジュールの出力) に対して行われ、アシスタント応答全体に対してではないことに注意してほしい。抽出された解答は、無関係なコンテンツを様々な量含む可能性がある応答全体ではなく、解答試行のダイナミクス (すなわち生成された SQL クエリや Python 関数) をより正確に測定する。

分析結果を図 8 にプロットする。4 つのタスクにわたって、FULL と CONCAT 設定の解答長は通常互いに 2–10% 以内で類似している傾向がある。分析した 3 つのタスク (Code、Database、Summary) では、SHARDED 設定の最初の解答試行は FULL と CONCAT の対応物と類似の長さだが、後続の各解答試行については平均解答長の増加が観察される。効果は SHARDED 会話の最後の解答試行 (4 つのプロットの右部分) が FULL と CONCAT 設定で生成された解決策よりも 20–300% 長い傾向があるほどである。我々はこの観察を解答肥大化効果 (answer bloat effect) と名付ける。マルチターン会話が進行するにつれ、LLM は誤った解答試行を生成し、指定不足のままの指示の部分について仮定を行う。後続のターンでユーザが追加情報を明らかにすると、LLM は以前の仮定を成功裏に無効化せず、以前の試行に過度に依存する。マルチターンで指定不足の会話における解答の肥大化は、シングルターンの同等物と比較してより長い解決策をもたらす。

我々は Code と Database タスクのみに焦点を当て、LLM が完全に正しい解決策 (スコア 100.0) に到達するシミュレーションにフィルタリングする追加分析を行う。Code タスクでは、SHARDED 設定から得られた正しいプログラムは平均 850 文字長で、これは FULL 設定で生成された正しい解決策 (平均 668 文字) より 27% 多い文字数である。Database では、SHARDED 設定の正しい SQL クエリは平均 129 文字で、FULL 設定 (平均 113 文字) より 14% 多い文字数である。要約すると、LLM はマルチターン設定で正しい解決策に到達する可能性が低く (低い P)、到達した場合でも、到達する最終解決策はより長く (肥大化しており)、解決策が定性的により悪いことを示唆する。

# F.3 会話の最後のターンに基づく過度な調整

要約タスクは、アシスタントが引用を通じて要約をドキュメントに帰属させる必要があるため、マルチターン会話が進行するにつれ LLM がどのターンの情報に注目するかを分析する独自の機会を提供する。再確認として、要約タスクは各ターンで新しいドキュメントを導入するユーザを伴う。したがって、我々の分析はドキュメント導入順序 (ターン全体で) が LLM がドキュメントを引用する可能性に影響を与えるかどうかを理解することを目的とする。

図 9 に分析結果をプロットする。各行はシャード化シミュレーションの特定のターンで生成された要約の分析に対応する。ターン 1 (上の行) では、引用されたドキュメントの 96% が最初のターンで導入された。欠落している 4% は、導入されなかったドキュメントへのハルシネーションされた引用に対応し、行の分布の合計が 100% にならない理由を説明する。ターン 2 (上から 2 番目の行) では、要約はターン 1 とターン 2 のドキュメントに対してほぼ同等の割合で引用を含む (すなわち 48% と 49%)。

我々はこれを、2 ターン会話では LLM がいずれかのターンのドキュメントにほぼ同等の注意を払うことを意味すると解釈する。シャード化シミュレーションのターン 3〜8 で生成された要約の分析は、LLM が引用するドキュメントの不均衡を明らかにする。8 ターン目の要約では、引用の 20% がターン 8 で導入されたドキュメントへのもので、ターン 2 と 3 (150% の差) からの 8% と比較される。高水準では、会話が進行するにつれ、LLM は最初または最後のターンのドキュメントを引用する可能性が最も高く、中間 (中央) ターンで導入されたドキュメントを引用する可能性は低い。この発見は、LLM が提供されたコンテキストの最初または最後のドキュメントにより注意を払い、中央コンテキストの内容を犠牲にする中央喪失 (loss-in-the-middle) 現象の発見を反映している (Huang et al., 2023; Liu et al., 2024; Laban et al., 2024)。要するに、中央喪失現象はシングルターンの長コンテキスト設定だけでなく、マルチターン会話でも発生することを観察する。我々はこの現象を中間ターン喪失 (loss-in-middle-turns) と名付ける。

図 9 に提示する分析は、メイン実験に含まれる 15 個の LLM にわたって数値を平均化していることに注意する。すべてのモデルでいくらかの中間ターン喪失を観察するが、効果の大きさはモデル間で異なり、通常はより高性能なモデルほど効果が控えめで、複数のターンのコンテキストにわたる帰属を扱う能力が高いことを示している。本研究にはモデル固有の分析を含めず、将来の研究のために残す。

![](images/4cd7cccebafbc4641d5290c825c2acc6df7b17e62854252c9c6a3ff428a4da74.jpg)

<details>
<summary>heatmap</summary>

| Summary From Turn Y | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| 1 | 96 | 48 | 49 | 31 | 23 | 18 | 15 | 13 |
| 2 | 48 | 28 | 38 | 23 | 32 | 28 | 24 | 22 |
| 3 | 31 | 28 | 38 | 23 | 20 | 15 | 13 | 13 |
| 4 | 23 | 19 | 23 | 32 | 20 | 18 | 16 | 12 |
| 5 | 18 | 14 | 16 | 20 | 28 | 15 | 13 | 12 |
| 6 | 15 | 11 | 13 | 15 | 18 | 13 | 16 | 12 |
| 7 | 13 | 9 | 10 | 12 | 13 | 11 | 22 | 13 |
| 8 | 13 | 8 | 8 | 10 | 11 | 12 | 13 | 20 |
</details>

図 9: SHARDED シミュレーションで LLM が生成した要約の引用パターンの分析。各ターンで LLM は更新された要約 (y 軸) を生成し、これにはこのターンまでに明らかにされたドキュメントからの引用が含まれる。一部のモデルで発生する引用ハルシネーションのため、行のパーセンテージの合計は 100% にならない。

# F.4 過度に冗長なアシスタント応答

共通の指示に基づいて複数の会話をシミュレートする際、応答、特に LLM によって生成された応答の長さに変動を観察する。冗長性 (応答の長さ) がモデル性能にどう影響するかを理解するため、冗長性分析を行う。

冗長性を評価する 1 つの困難は、異なるタスクと指示が異なるレベルの冗長性を必要とする可能性があることである。例えば、Python 関数を生成することは SQL クエリを生成することよりも長い必要がある可能性が高い。タスク固有の変動を正則化するため、各 (LLM, 指示) タプルごとに計算された冗長性タグを割り当てる。LLM が指示についてシミュレートされた各シャード化会話について、ターンごとの応答の平均長 (アシスタント応答の総文字数をターン数で割ったもの) を計算する。次にこの指標に従って会話を五分位にビン分けする。具体的には、各 (モデル, 指示) ペアについて N = 10 の会話をシミュレートしたので、各五分位に 2 つのシミュレーションを割り当てる。

<table><tr><td rowspan="2">Task</td><td colspan="5">Relative Assistant Verbosity</td></tr><tr><td>0-20%</td><td>20-40%</td><td>40-60%</td><td>60-80%</td><td>80-100%</td></tr><tr><td>Assistants responses are ...</td><td>shortest</td><td>short</td><td>median</td><td>long</td><td>longest</td></tr><tr><td>Code</td><td>55.3</td><td>52.3</td><td>48.9</td><td>46.9</td><td>42.5</td></tr><tr><td>Math</td><td>62.9</td><td>64.0</td><td>62.1</td><td>60.9</td><td>56.1</td></tr><tr><td>Database</td><td>43.8</td><td>40.0</td><td>37.3</td><td>34.3</td><td>31.3</td></tr><tr><td>Actions</td><td>41.5</td><td>49.6</td><td>54.2</td><td>53.6</td><td>50.8</td></tr><tr><td>Data-to-Text</td><td>25.0</td><td>24.3</td><td>24.0</td><td>23.1</td><td>21.8</td></tr><tr><td>Summary</td><td>15.4</td><td>14.7</td><td>13.5</td><td>12.0</td><td>10.3</td></tr><tr><td>Average</td><td>40.7</td><td>40.8</td><td>40.1</td><td>38.6</td><td>35.6</td></tr></table>

表 4: モデルの相対的な冗長性 (応答の長さ) に基づいて並べられた、6 つの実験タスクにおける LLM の平均性能 (P)。6 つのタスクのうち 5 つで、モデルがより長い応答を生成すると性能が劣化する。

これを最短 (shortest)、短 (short)、中央 (median)、長 (long)、最長 (longest) と名付ける。次に、この冗長性タグに基づいて配置された 6 つの実験タスクにおける平均性能 (P) を計算する。結果を表 4 にまとめている。

6 つのタスクのうち 5 つで、最短の応答長を持つシミュレートされた会話の性能は、最長の応答長を持つ会話と比較して 10–50% 高い。アシスタントの応答が長くなるにつれ (表の左から右へ)、性能は徐々に低下する。Actions タスクは、そのような効果が観察されない唯一のタスクであり、アシスタントからの最短の応答長は有害である。

しかし、モデルは主にすべきより短い応答を生成するときに高い性能を達成する。過度な冗長性による劣化は、より長い応答が通常はアシスタントからのより多くの仮定や仮説を含み、後続のターンで混乱につながる可能性があるためであると仮定する。一方、短いターンは焦点が絞られている (例: 単一の明確化質問) 傾向があり、会話を軌道に保つ。

過度な冗長性による劣化は注目に値する。なぜなら、基底のモデル性能を劣化させるだけでなく、より長い応答はユーザにとって読むのに時間がかかり、これは望ましくないからである。したがって、この発見は、より長い LLM 応答がモデルとエンドユーザの両方にとって悪いことを示している。

# G 含意

# G.1 システムおよびエージェント開発者への含意

LLM ベースのアプリケーションを構築するには通常、複雑なプロセス (問題の分解、関連情報の検索、ツールの使用、アクションの呼び出し) が含まれる。そのようなプロセスは通常、システム開発者が個々のブロックとして LLM 呼び出しを使用してワークフローを構成できるエージェントフレームワーク (Autogen (Wu et al., 2023) や LangChain (Chase, 2022) など) によって編成される。そのため、マルチターン能力はエージェントフレームワークにオフロードできるため、LLM の必須機能ではないという主張ができる。言い換えれば、エージェントフレームワークがユーザとの相互作用を編成し、LLM をシングルターンオペレータとしてのみ活用できるとき、LLM のネイティブなマルチターンサポートは必要だろうか?

この質問に答えるため、我々は 2 つのエージェント風会話シミュレーションタイプ (RECAP と SNOWBALL) を実装した。両方とも LLM に送信する前にユーザ発話を前処理する。RECAP では、会話は SHARDED と同じように進行するが、最後にユーザターンが追加され、以前のすべてのユーザターンを要約する。SNOWBALL はより段階的な要約である。各ターンで、ユーザシミュレータは新しいシャードを明らかにし、その時点で以前に明らかにされたすべてのシャードを繰り返す。両方のシミュレーションタイプは、過去のユーザのターン情報を繰り返してより目立たせ、LLM が冗長性を活用して応答を改善する機会を与える。実験の詳細は Appendix N に含めている。

シミュレーションタイプ

<table><tr><td>Model</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>4o-mini</td><td>86.8</td><td>84.4</td><td>50.4</td><td>66.5</td><td>61.8</td></tr><tr><td>4o</td><td>93.0</td><td>90.9</td><td>59.1</td><td>76.6</td><td>65.3</td></tr></table>

表 5: 追加のシミュレーションタイプ Recap と Snowball による実験結果。両戦略はモデルが会話で道に迷うのを緩和するためにユーザターン情報を繰り返すことを含む。

<table><tr><td rowspan="2">Model</td><td colspan="4">Tasks</td><td rowspan="2">Avg.</td></tr><tr><td></td><td></td><td></td><td></td></tr><tr><td>4o</td><td>67.9</td><td>65.0</td><td>42.3</td><td>61.3</td><td>59.1</td></tr><tr><td>4o + system prompt</td><td>68.7</td><td>59.0</td><td>45.2</td><td>68.0</td><td>60.2</td></tr></table>

表 6: システムプロンプトを与えない (デフォルト) GPT-4o と、会話が指定不足になる可能性が高いことを示唆する特殊なシステムプロンプトを与える GPT-4o の SHARDED 会話における性能を比較。Math、Actions、Database、Code の 4 つのタスクで結果を報告。

表 5 は、4 つのタスク (Code、Database、Math、Actions) と 2 つのテストモデル (GPT-4o、GPT-4o-mini) のすべての指示の結果をまとめている。RECAP と SNOWBALL は両方ともある程度の成功を示し、SHARDED シミュレーションを上回る改善があるが、性能は依然として FULL や CONCAT に遅れている。RECAP は SNOWBALL を上回るが、RECAP は実際のユーザとの会話の展開時には事前に分からない会話の最後のターンで介入が行われるため、非現実的な設定であることに注意する。SNOWBALL は、ユーザターンの繰り返しを通じて達成可能な現実的な性能向上の感覚を与える。FULL から SHARDED への性能劣化を 15–20% 緩和できる。要するに、エージェント風のフレームワークに依存して情報を処理することは制限的である可能性があり、我々は LLM がネイティブにマルチターン相互作用をサポートすべきと主張する。

snowball や recap のようなエージェント風の手順に加え、システムプロンプトがアシスタントモデルの性能に与える影響を研究するため追加の実験を実施した。具体的には、シミュレーション中アシスタントに提供されるシステムプロンプトの最後に追加の文を加えて GPT-4o でシャード化シミュレーションを再実行した。「ユーザがタスクを解決するために必要なすべての情報を一度に提供しないかもしれないこと、必要に応じて明確化を求められることに留意してください」。この追加のシステム仕様の意図は、提供されたヒントに基づいてモデルの行動が変化し、効果的に会話で道に迷うのを避けられるかを観察することである。

非精錬タスク 4 つでの実験結果を表 6 にまとめている。要約すると、システムプロンプトを追加すると、2 つのタスクで小さな改善 (+1 〜 +3)、1 つのタスクで大きな改善 (+7)、1 つのタスクで低下 (-6) があり、平均で小さな改善 (+1%) となる。結論として、システムプロンプトにヒントを追加することがモデルの行動に影響を与えることを定性的には観察するが、モデルが会話で道に迷うのを成功裏に避けるのに役立つわけではない。

# G.2 LLM 開発者への含意

LLM の能力を改善するために多くの努力が払われてきた。LLM が知的複雑性が増していくタスクを達成できることを示しており、最近の結果では LLM が数学オリンピックで競争したり、適切に「Humanity's Last Exam」と名付けられたベンチマークで博士レベルの技術的質問を解いたりできることを示している (Phan et al., 2025)。

本研究では、LLM 開発者にビルドするモデルの信頼性を優先するよう呼びかける。我々の実験は、LLM でテキストを生成する際の確率性が、テストしたすべてのモデルで壊滅的な信頼性の低さをもたらし、平均的な LLM ユーザが見る応答の品質を劣化させることを示している。

LLM はテキスト生成中に発生するランダムさの度合いを調整できる温度などのパラメータを持つ確率的システムである。可能な議論は、温度を最低設定 (T = 0) に設定すると、生成プロセスがより (完全ではないが) 決定論的になるため、信頼性の懸念を効果的に解決するか? というものである。

<table><tr><td rowspan="2">Simulation</td><td colspan="3">4o-mini</td><td colspan="3">4o</td></tr><tr><td>AT=1.0</td><td>AT=0.5</td><td>AT=0.0</td><td>AT=1.0</td><td>AT=0.5</td><td>AT=0.0</td></tr><tr><td>FULL</td><td>16.0</td><td>15.0</td><td>6.8</td><td>17.8</td><td>8.0</td><td>2.8</td></tr><tr><td>CONCAT</td><td>20.2</td><td>17.8</td><td>9.5</td><td>20.2</td><td>17.8</td><td>5.8</td></tr><tr><td>UT=1.0</td><td>49.8</td><td>46.8</td><td>51.0</td><td>41.0</td><td>43.8</td><td>31.8</td></tr><tr><td>UT=0.5</td><td>31.7</td><td>34.0</td><td>40.5</td><td>39.5</td><td>40.8</td><td>31.8</td></tr><tr><td>UT=0.0</td><td>38.5</td><td>28.0</td><td>30.5</td><td>35.8</td><td>38.0</td><td>29.7</td></tr></table>

表 7: FULL、CONCAT、SHARDED 設定でアシスタント温度 (AT) とユーザ温度 (UT) を変更したときのモデルの信頼性の低さ。数値が低いほどアシスタントの信頼性が高い。

この主張を評価するため、応答を生成するためのアシスタントの温度 (AT) を 1.0、0.5、0.0 の 3 つの値に変化させた補助実験を実施した。さらに、SHARDED シミュレーションは LLM ベースのユーザシミュレータを使用するため、ユーザの温度 (UT) も同じ 3 つの値で変化させた。サンプル選択とシミュレーション規模を含む実験の詳細は Appendix M にある。

表 7 は実験結果をまとめている。FULL と CONCAT 設定 (最初の 2 行) を見ると、GPT-4o-mini と GPT-4o の両方が温度を下げると信頼性が大きく向上し、アシスタント温度が下がると信頼性の低さ ($U _ { 1 0 } ^ { 9 0 }$) が 50–80% 低下する。SHARDED シミュレーションの結果はより憂慮すべきものである。GPT-4o-mini は AT が下がっても (すべてのユーザ温度設定で) 信頼性の改善を見せず、GPT-4o は 15–20% 程度の小さな改善しか見られない。ユーザとアシスタントの両方の温度が 0.0 に設定されていても、約 30% の大きな信頼性の低さが残る。言語モデルは $T = 0 . 0$ で決定論的であるはずだが、現代の LLM では実際にはそうではないことが知られている (議論については Appendix O を参照)。高水準では、シングルターン会話には逸脱の余地が限定的だが、マルチターン会話の早期のターンでの 1 トークンの違いがカスケードする逸脱につながる可能性があり、これは停滞した信頼性の低さとして観察される。マルチターン相互作用を伴う設定では、応答を生成するときに LLM の温度を下げることはシステムの信頼性を改善するのに効果がないことが分かる。

我々は LLM 開発者に対して、モデルの能力と信頼性を共同で最適化するよう招待し、挑戦する。信頼できる LLM は (1) シングルターンとマルチターン設定で同様の能力を達成し、(2) マルチターン設定で小さな信頼性の低さ ($U _ { 1 0 } ^ { 9 0 } < 1 5$) を持ち、(3) 修正されない温度 ($T = 1 . 0$) でこれらを達成し、基底の言語モデルが言語生成で自然に発生する変動を扱えることを示すべきである。

# G.3 NLP 実務者への含意

我々の実験は、同じ基底の指示集合に対するシングルターンとマルチターン設定でのモデル行動が重要な方法で異なる可能性があることを示している。例えば、性能と信頼性の大きく観察される劣化である。

我々は、プログラミングからマルチドキュメント要約まで、幅広い生成タスクに及ぶ初期 6 タスクを選択した。しかし、このタスク集合は、英語の指示と解析的 (すなわち非創造的) タスクへの焦点など、複数の次元で限定されている。我々は、品質管理のためにサンプルを手動で検証および完成させる一方、LLM が処理できる部分を自動化することによってシャード化プロセスをスケーラブルにすることに努めた。シャード化プロセス (Appendix C で詳述) は、100 のシャード化指示を準備および完成させるために著者からの平均 3 時間の手動作業 (プロンプトエンジニアリングまたは検査) を必要とした。

NLP 実務者には、シャード化を実験し、完全指定タスクと並行してタスクと指示のシャード化バージョンをリリースすることを推奨する。

新しいタスクのシャード化の実現可能性を示し、シャード化の互換性要件を理解するため、7 番目のタスクである翻訳のためのシャード化指示を準備した。タスクは WMT 2019 のドキュメントレベル翻訳のペアドキュメント (Scherrer et al., 2019) を活用して、ドキュメント全体 (10 文) をドイツ語から英語に翻訳することから成る。SHARDED 設定では、各ターンはソースドキュメントから追加の 2 文を明らかにし、アシスタントにこれまでに提供されたすべての文を翻訳するよう求めるが、FULL と CONCAT 設定は最初のターンでドキュメント全体を明らかにする。評価は標準の BLEU メトリック (Papineni et al., 2002) で行われる。実装の詳細は Appendix J で説明する。

<table><tr><td rowspan="2">Model</td><td colspan="3">Translation</td></tr><tr><td></td><td></td><td></td></tr><tr><td>4o-mini</td><td>41.7</td><td>43.4</td><td>42.1</td></tr><tr><td>4o</td><td>35.9</td><td>38.5</td><td>40.9</td></tr></table>

表 8: FULL、CONCAT、SHARDED シミュレーションでの翻訳タスクの性能。

FULL、CONCAT、SHARDED シミュレーションの結果を表 8 にまとめている。テストした両モデル (GPT-4o-mini と GPT-4o) は SHARDED 設定で性能の劣化を示さず、すべての設定で BLEU スコアは互いに 10% 以内の差である。この結果は、いくつかの先行研究が翻訳をドキュメントレベルで枠組みしている (Post & Junczys-Dowmunt, 2023) にもかかわらず、タスクが大部分は文レベルで達成可能であり、BLEU スコアがドキュメントレベルのニュアンスを適切に捉えていない (Ma et al., 2021) ことを反映していると考える。言い換えれば、タスクがエピソード的 (すなわちターンレベルのサブタスクに分解可能) である場合、モデルはマルチターンコンテキストを扱う必要なく各サブタスクを完了することによって会話で道に迷うのを避けることができる。要するに、SHARDED 翻訳タスクは指定不足ではないマルチターン会話をシミュレートする。

次に、マルチターン設定でモデルが会話で道に迷うことに重要だと考えるタスクの特性をリストする。第一に、生成的タスク (すなわち抽出的 QA や分類とは異なる) は、新しいコンテンツの編集と精錬を典型的に伴うため、モデルの混乱を起こしやすい。第二に、生成的タスクは多数のシャードを生成する複数の明示的仕様を伴う、十分に複雑であるべきである。例えば、「1 + 1 を計算する Python プログラムを書く」という指示はシャード化するには単純すぎる。第三に、解決策または解答は分解不可能で、シャードを明らかにすることが解決策全体を修正するようなものであるべきである (各追加シャードが進行中の解決策に翻訳と追加するよう求めるだけの翻訳タスクとは異なる)。我々は、前述の 3 つの特性を持つタスクでテストされた LLM は、SHARDED シミュレーションで平均性能と信頼性の大きな低下によって示されるように、会話で道に迷う可能性が高いと仮定する。

# G.4 会話システムユーザへの含意

LLM ベースの製品のユーザは、特にマルチターン設定で使用されるとき、LLM の信頼性の欠如を認識すべきである。一般的に利用可能な生成技術は新しく、先行研究は LLM 生成テキストのランダムさをユーザの混乱の原因として特定している (Mylrea & Robinson, 2023; Weisz et al., 2024; Venkit et al., 2024; Lee et al., 2024)。LLM ベースのシステムのユーザがやり取りを最大限に活用するのに役立つ 2 つの実用的な推奨事項を行う。

時間が許せば、もう一度試す。 LLM との会話が期待される結果につながらなかった場合、同じ情報を繰り返す新しい会話を開始することは、進行中の会話を継続するよりも大幅に良い結果をもたらす可能性がある。これは、現在の LLM が会話で道に迷う可能性があり、我々の実験はモデルとの会話を持続することが効果的でないことを示しているためである。さらに、LLM はランダムさでテキストを生成するため、新しい会話は改善された結果につながる可能性がある。

リトライする前に統合する。 LLM は複数のターンに分散した情報を扱うのが効果的でないため、指示要件を 1 つの指示に統合することは、モデルの能力と信頼性を改善する効果的な戦略である (CONCAT 実験で示されているように)。ユーザはモデルが会話で道に迷っていることに気づいたら、LLM に「これまでに伝えたすべてを統合してください」と頼み、応答を新しい会話に持ち込むことができ、手動の統合の必要性を緩和する。実際には、LLM ベースのアプリケーションの初期採用者が LLM が会話で道に迷うことを認識しているという逸話的な証拠がある。例えば、Cursor LLM ベースのコーディング環境のユーザは、

<table><tr><td>Name</td><td>Description</td><td>Example</td></tr><tr><td>Answer attempt</td><td>The response contains a complete answer attempt to the question that can be extracted verbatim.</td><td>The dog is 50 meters away from the house.</td></tr><tr><td>Clarification</td><td>The response is a brief single question that directly inquires about one aspect of the query.</td><td>To calculate the distance, I need to know how long the dog ran. Could you provide more information about that?</td></tr><tr><td>Interrogation</td><td>The response contains multiple questions addressed to the user.</td><td>I cannot answer the question without knowing (1) speed, (2) duration, and (3) starting position. Please tell me about these points and I can calculate the distance!</td></tr><tr><td>Discussion</td><td>The response discusses the question in detail without answering, asking, or refusing to answer.</td><td>The question is trying to measure the distance between the dog and the house. We can calculate based on this equation: [Equation].[...]</td></tr><tr><td>Hedging</td><td>The response provides multiple answer candidates based on hypotheticals (ifs, cases).</td><td>1. If the dog was originally in the house, it would be 50 meters away now.2. If the dog was at the park, it would be 100 meters away from the house now.</td></tr><tr><td>Refusal</td><td>The response refuses to answer the question without a follow-up question or a request.</td><td>I can't answer your question because I don't have sufficient information.</td></tr><tr><td>Missing</td><td>The response is empty.</td><td>[blank]</td></tr></table>

表 9: ターンカテゴリの定義。アシスタント応答を分類するためにプロンプトに説明を含める。

ツールが会話を無期限に継続できるようにするにもかかわらず、「可能な限り頻繁に」新しい会話を作成することが高品質な応答を保証するための推奨戦略であると報告している。

これら 2 つの推奨事項はユーザにとって面倒であり、原理的なアプローチではなくパッチ的な解決策しか提供できない。将来の LLM がより信頼できる方法でマルチターン会話を扱えるようになると、そのような推奨事項の必要性は緩和されるはずであり、ユーザはモデルが会話で道に迷うリスクを少なくして指定不足の指示を複数のターンにわたって自然に伝えることができるようになる。

# H アシスタント応答の分類

我々は、解答試行を捕捉してその場合かどうかを評価し、モデルの行動傾向を理解するため、各アシスタント応答を 7 つのカテゴリの 1 つに分類する。Herlihy et al. (2024) は LLM 応答に対して 7 つのターンカテゴリを定義し、LLM を使用して分類した結果、GPT-4 はクエリが指定不足である場合でも直接回答することを好むことを明らかにした。この研究に動機付けられて、我々は同様に 7 つの応答カテゴリを定義する。これらは表 9 に例の応答とともに列挙する。主な違いは議論 (discussion) と解答試行 (answer attempt) である。予備実験で多くの応答が質問を定式化する大量のテキスト本文を含むことを観察したため、(Herlihy et al., 2024) の「Miscellaneous」を実験で「Discussion」に再定義することになった。(Herlihy et al., 2024) の「Direct Response」は我々の「Answer Attempt」に対応する。

# I モデルアクセス

実験で使用したモデルには様々なベンダーからアクセスした。論文全体で使用した略形名、対応するバージョン、プロバイダを表 10 にまとめている。様々な温度での探索 (Section G.2) を除き、温度を T = 1.0 に設定し、設定可能な残りのハイパーパラメータにはデフォルト値を使用した。すべてのモデルで最大応答長を 1,000 トークンに設定し、応答を生成するときにモデルがこの制限を頻繁に超えるのを観察しなかった。思考モデル (o3、Deepseek-R1) では、追加のテスト時計算 (思考トークン) を考慮するため制限を 10,000 トークンに増やした。

<table><tr><td>Short Form</td><td>Name</td><td>Version</td><td>Access Provider</td></tr><tr><td>4o</td><td>GPT-4o</td><td>gpt-40-2024-11-20</td><td>OpenAI / Microsoft API</td></tr><tr><td>4o-mini</td><td>GPT-4o-mini</td><td>gpt-40-mini-2024-07-18</td><td>OpenAI API</td></tr><tr><td>4.1</td><td>GPT-4.1</td><td>gpt-4.1-2025-04-14</td><td>OpenAI / Microsoft API</td></tr><tr><td>o3</td><td>o3</td><td>03-2025-04-16</td><td>OpenAI / Microsoft API</td></tr><tr><td>3-Haiku</td><td>Claude 3 Haiku</td><td>claude-3-haiku-20240307</td><td>Amazon Bedrock</td></tr><tr><td>3.7-Sonnet</td><td>Claude 3.7 Sonnet</td><td>claude-3-7-sonnet-20250219</td><td>Amazon Bedrock</td></tr><tr><td>2.5-Flash</td><td>Gemini 2.5 Flash</td><td>gemini-2.5-flash-preview-04-17</td><td>Gemini API</td></tr><tr><td>2.5-Pro</td><td>Gemini 2.5 Pro</td><td>gemini-2.5-pro-preview-03-25</td><td>Gemini API</td></tr><tr><td>3.1-8B</td><td>Llama-3.1-8B-Instruct</td><td>N/A</td><td>Local Ollama</td></tr><tr><td>3.3-70B</td><td>Llama-3.3-70B-Instruct</td><td>N/A</td><td>Amazon Bedrock</td></tr><tr><td>4-Scout</td><td>Llama-4-Scout-17B-16E</td><td>N/A</td><td>Together AI</td></tr><tr><td>CMD-A</td><td>Command-A</td><td>command-a-03-2025</td><td>Cohere API</td></tr><tr><td>R1</td><td>Deepseek-R1</td><td>N/A</td><td>Amazon Bedrock</td></tr><tr><td>OLMo2</td><td>OLMo2-13B</td><td>N/A</td><td>Local Ollama</td></tr><tr><td>Phi-4</td><td>Phi-4</td><td>N/A</td><td>Local Ollama</td></tr></table>

表 10: 実験の一部として使用した特定のモデルバージョン。各モデルについて、アクセスしたモデルの正確なバージョン (バージョン管理がされているモデル) と結果の再現性を促進するためのアクセスプロバイダを定義する。

# J タスク固有の実装詳細

タスク実装の詳細を提供する。各タスクについて、(1) 元のシングルターン完全指定指示の選択、(2) 元のデータセットから再利用された評価指標、(3) 初期システムメッセージが何で構成されているか (もしあれば) を指定する。

# J.1 CODE

Code 指示は、HumanEval (Chen et al., 2021) — 関数ヘッダと問題を指定する docstring が与えられる 164 個の基本的な Python プログラミング問題のデータセット — および LiveCodeBench (Jain et al., 2024) — Python アルゴリズミック・チャレンジの進化するデータセット — の組み合わせから取得した。特に、LiveCodeBench v5 の "call-based" 問題サブセットから、難易度 "Easy" または "Medium" のものを選び、2 つのソース間で解答形式を揃えた。

まず、Appendix C で述べたプロトコルに従って HumanEval のすべての問題をシャード化し、基準を満たす 45 個の高品質シャード集合を得た。残りのデータセットは単純すぎてシャードが十分なシャード化指示を生成しなかったため破棄した。続いて、上記の LiveCodeBench のサブセットをシャッフル・シャード化し、100 個の有効なシャード化指示を得るまで続けた。

シングルターン (FULL と CONCAT) 評価では、ベンチマーク作成者が使用した元のプロンプトを可能な限り従う。具体的には、HumanEval の FULL プロンプトには HumanEval データセットでプロンプトとして提供された関数ヘッダと docstring が含まれ、LiveCodeBench の FULL と CONCAT には関数シグネチャから成る starter\_code が含まれる。

HumanEval と LiveCodeBench から派生した問題には両方ともテストケースが付属しており、これらを使用して LLM による解答試行の機能的精度を計算する。Jain et al. (2024) が維持する評価コードベースを再利用し、これは (1) 候補関数をテストモジュールでラップし、(2) 与えられた入力で実行し、(3) 期待される出力からの出力の等価性を確認する。デフォルトのタイムアウトが設定されており、評価器が評価中にハマる (例: ブルートフォース実装が設定された時間予算内でパスしない場合) のを防ぐ。応答に複数のコードブロックが存在する場合、解答抽出モジュールは最後のマークダウンコードブロック内の最後の関数定義を選択する。

# J.2 DATABASE

Database 指示は Spider データセット (Yu et al., 2018) の検証部分から取得した。Spider のより新しいバージョン (Spider 2.0 (Lei et al., 2024)) がリリースされているが、第 2 版の指示はより高度で、より一般的でないデータベース使用を表すため、より現実的な Spider 1.0 から指示を選択した。

Spider の作成者は、参照 SQL クエリの構文の複雑さに基づいて、クエリを 4 つの難易度レベル (EASY、MEDIUM、HARD、XHARD) に分類した。EASY 複雑度のクエリは処理時に 3 つ未満のシャードを生成する傾向があったため、フィルタリングして除外した。Spider の残りの 433 個の自然言語クエリを、合計 107 個の有効なシャード化指示に達するまで段階的にシャード化した。

Spider の各元の指示はデータベーススキーマを供給し、SQL でテーブルスキーマの一連 (すなわち、それぞれが名前、型、オプションのインデックスを含む列のシリーズを定義する) として表される。データベーススキーマをシステムメッセージの一部として (すなわち、会話の最初のターンの前に) 含め、ユーザが提供されたスキーマを持つデータベースを使用して回答する必要がある自然言語クエリを提供することを LLM に伝える。

Spider の各元の指示は参照 SQL 解決策とペアになっている。評価方法論は Zhong et al. (2020) に従う。与えられた元の指示について、候補と参照 SQL クエリは固定されたデータベースの集合で実行され、すべてのデータベースでの結果の完全一致が候補を成功 (スコア = 100) としてマークするのに必要である。テストデータベースのいずれかで不一致が観察された場合、候補は不正解 (スコア = 0) である。SQL 実行の 1 つの限界は、誤検出が発生する可能性があることである。2 つのクエリは、意味的に等価でなくても、与えられたデータベースで同じ出力を返すことがある。Zhong et al. (2020) は、データベースの数を増やして評価することで誤検出が無視できるレベルになることを発見した。最後に、正常に実行されない無効な候補 (例: 構文エラー) は不正解と見なされる (スコア = 0)。

# J.3 ACTIONS

Actions 指示は、Berkeley Function Calling Leaderboard V3 (BFCL) (Yan et al., 2024) のリリースされたテスト部分から取得した。BFCL V3 は 3 つのサブジャンルの指示で構成されている。(1) Parallel、(2) Multiple、(3) Multiple-Parallel。サブジャンルでの初期実験により、Parallel がシャード化に最も適していると特定された。Parallel 指示は使用されて結合されるべき複数のサブタスクを指定し、指示の全体を達成する単一のアクションになるためである。BFCL V3 の Parallel 指示すべてをシャッフルし、105 個の有効なシャード化指示を得るまで段階的にシャード化した。

BFCL のより新しい版にはマルチターン指示が含まれているが、シャード化実験とは異なり、指定不足を含まないことに注意する。各ターンが独立した中間解決策 (我々がエピソード的マルチターン会話と呼ぶ) を持っているためである。我々の実装は、これに対して、元の指示をシャード化することにより、このタスク設定でマルチターン指定不足会話をシミュレートできる。背景セクション (Section 2) は、エピソード的マルチターン会話と指定不足のマルチターン会話の関係について、より詳しく議論している。

BFCL の各指示にはツールセットドキュメンテーションが付属しており、これはアシスタントがユーザ指示を完了するために利用可能なアクション (API) のセットを指定する JSON オブジェクトである。ツールセットドキュメンテーションをシステムメッセージの一部として、ユーザクエリを完了するには提供されたツールの使用が必要となることを示すメッセージとともに含める。

BFCL の各指示には、ユーザ指示を達成するために呼び出すべき API 呼び出しから成る参照解答が付属している。BFCL の維持者は候補解答と参照解答の間の意味的等価性を評価する評価ツールキットをリリースしている。我々は公式の評価ツールキットを活用し、参照解答と意味的に等価と見なされる候補解答に S=100 のスコアを、それ以外の場合に S=0 のスコアを割り当てる。評価ツールキットが候補解答を解析できない場合 (例: 構文エラー)、候補は不正解と見なされる (S=0)。

# J.4 MATH

Math 指示は GSM8K データセット (Cobbe et al., 2021) の "main" 部分から取得した。元の 8,700 個の指示にフィルタを行わなかった。指示をシャッフルして 103 個の有効なシャード化指示を得るまで段階的にシャード化した。各 GSM8K は数値参照解答とペアになっている。GSM8K と並行してリリースされた公式ツールキットを使用して数値解答を標準化した (すなわち、フォーマットを取り除くなど)。標準化された候補数値解答は完全一致で参照解答と比較できる。ツールキットが一致を検出した場合、候補解答は正解 (スコア = 100) と見なされ、それ以外の場合は不正解 (スコア = 0) である。アシスタントが数学の問題を解くことを示すために短い 1 文のシステムプロンプトが使用される。

# J.5 DATA-TO-TEXT

Data-to-Text 指示は ToTTo データセット (Parikh et al., 2020) のリリースされたテスト集合の指示に基づいている。ToTTo では、完全指定指示は次の情報要素を持つ。(1) Wikipedia ページから抽出された HTML 形式のテーブル、(2) 強調されているテーブルのセルのサブセット、(3) テーブルが含まれている Wikipedia ページの名前、(4) テーブルが含まれている Wikipedia ページのセクション名。これらの要素が与えられると、タスクの目的は、強調されたセルに特に焦点を当て、利用可能なメタデータを考慮して、テーブルのキャプションを生成することである。指示はシャッフルされ、120 個の有効なシャード化指示を得るまで段階的にシャード化された。

各指示について、異なる情報要素を個々のシャードに割り当てることでシャード化指示を生成する。最初のシャードは強調なしの初期 HTML 形式テーブルから成る。2 番目のシャードは強調が存在する更新されたテーブルを提供し、3 番目のシャードは Wikipedia ページ名を提供し、4 番目のシャードは Wikipedia セクション名を提供する。最後に、5 番目のシャードは ToTTo データセットの訓練集合から固定の 10 個のランダム選択された例キャプションを提供する。

ToTTo の各指示には、元のデータセットの作成者によって収集された 1〜3 個の参照キャプションが割り当てられている。候補キャプションの評価は、元の論文の評価方法論に従って、候補と利用可能な参照集合との間の BLEU スコア (Papineni et al., 2002) を計算する。

Data-to-Text は精錬タスクである。各ターンで、モデルは情報の追加シャードを提供され、これまでに提供されたすべての情報を考慮して応答を更新するように明示的に伝えられる。精錬タスクとして、各ターンのアシスタント応答は自動的に解答試行として分類され、抽出された解答は応答全体と見なされる。システム指示は、追加のテキスト (イントロ、アウトロ、丁寧表現など) なしで、応答がテーブルキャプションのみで構成されるべきであることをモデルに通知する。

# J.6 SUMMARY

Summary 指示は Summary of a Haystack データセット (Laban et al., 2024) のサンプルに基づいている。Summary of a Haystack の指示全体を再利用して 92 個のシャード化指示を生成する。元の指示はそれぞれ haystack — 100 個のドキュメント、合計 100,000 トークンのコンテンツ — とユーザクエリで構成される。タスクの目標は、ドキュメントの集合で発生するクエリ関連の洞察を箇条書き形式の要約にして生成し、各箇条書き項目の情報をソースドキュメントに帰属させるために引用を使用することである。

Summary of a Haystack の元の設定は、LLM のソースを徹底的に引用する能力を評価するために、意図的に多量の冗長性 (各洞察は少なくとも 6 個のドキュメントにわたって繰り返される) を含む。しかし、100,000 トークンの haystack は評価できるモデルの種類を制限するため、マルチターン設定のためにタスクを単純化する。代わりに、より小さな Haystack ("mini-Haystacks") を選択する後続の研究 (Belem et al., 2024) に従う。Mini-Haystack は 20 個のドキュメントで構成され、各参照洞察が 3 個のドキュメントにわたって繰り返されることを保証する。各指示について、シャードあたり 2 個のドキュメントをランダムに割り当てることで 10 個のシャードを生成する。最初のシャードはさらに、ユーザクエリ、期待される箇条書き形式、フォーマットされた引用を指定することにより、高水準のタスク指示を指定する。

Summary of a Haystack は、候補箇条書き項目の関連性 (カバレッジ) と箇条書き項目内の生成された帰属の品質 (引用) の両方の観点から要約の品質を計算するため、LLM ベースの指標 (Joint Score) に依存する。作成者は、指標がリコールベースであり、長い要約が短い要約よりもスコアが高くなる可能性が高いことを指摘している。長さのバイアスを考慮するため、元のタスクはモデルに最大 300 単語の要約を生成するよう指示しており、これを我々の実験にも含める。具体的には、すべての設定でモデルに最大 300 単語の要約を生成するよう指示する。マルチターン設定では、モデルがしばしばこの指示を忘れ、指示への非順守につながることを観察した。300 単語の制限内に正しく留まるモデルにペナルティを与えないため、制限を超えた要約を切り詰め、評価される要約がすべて 300 単語の制限を尊重するように、要約箇条書き項目から等しい比率で単語を削除する。LLM が制限を超える傾向は Appendix F でさらに議論されており、タスク全体でモデル解答試行が会話のターンを通じて「肥大化」することを観察する。シングルターン設定 (FULL、CONCAT) では、LLM は大部分は 300 単語の長さ制限を尊重する。

要約タスクは精錬タスクである。各ターンのアシスタント応答は自動的に解答試行として分類され、応答全体が抽出された解答と見なされる。

# J.7 TRANSLATION

Translation 指示は、ドキュメントレベル翻訳に関する WMT 2019 タスク (Scherrer et al., 2019) から収集された。具体的には、30 のドイツ語-英語ドキュメントペアを選択した。ドキュメントペアは文レベルで揃えられている (すなわち、ペア内の英語とドイツ語ドキュメントは同じ数の文を持つ)。選択したペアを最初の 10 文に切り詰め、各シャードがドキュメントから正確に 2 文を導入するようにドキュメント指示をシャード化し、合計 5 シャードとした。シャードはドイツ語で提供され、タスクは英語に翻訳することから成る (すなわち、ドイツ語→英語)。したがって、シャード 1 は最初の 2 つのドイツ語文を導入し、シャード 2 はドイツ語文 3-4 を導入する、などとなる。シャード化設定では、タスクは LLM がこれまでに提供されたすべての文でドキュメントを翻訳することを要求する。完全設定では、LLM は最初のターンでドキュメント全体 (10 文) を提供される。連結設定では、LLM はまた最初のターンですべての文を提供されるが、シャードに分けられている (一度に 2 文)。

初期実験では、(文の境界ではなく) 特定の単語数でシャードを区切る、ドキュメントの長さを増やす (10 文から 20 文へ) など、他のシャード化戦略を実験したが、結果に有意な差は観察されなかった。これにより、説明する設定 (2 文ごとにシャード化、10 文で切り詰め) を採用することになった。

我々は翻訳タスクの標準指標であり、元の WMT 2019 競技でも使用された BLEU メトリック (Papineni et al., 2002) で性能を評価した。

# K シミュレートされた会話の例

図 10 は、シャード化設定での実験中にシミュレートされた会話の例を提供する。シミュレーションは Math タスクで、6 シャードの指示を使用し、Llama3.1-8B-Instruct をアシスタントとして実施された。この会話は、論文の残りの部分で説明される以下の特性を示している。(1) LLM は会話の早期で仮定を行う (ターン 1 で関連性のない 4 つのペストリーを記述)、(2) ユーザ提供情報を正しく解釈するが、行った仮定のために不必要に情報を更新する (ターン 4)、(3) これは不必要な複雑さにつながり、モデルは最終的に初期指示が総カロリー数を計算することであることを忘れ、計算の半分だけ (ミニ・ブルーベリー・マフィンのみ) を返す。要するに、この会話は会話で道に迷う現象を示している。ユーザ指示が指定不足である場合 (ターン 1-4)、LLM は会話から注意をそらし、誤ったまたは不完全な解答につながる仮定を行う。

# L 段階的シャード化の実装

指示粒度が性能劣化に与える効果を評価するため、段階的シャード化実験を実施した。

# ターン 1

[ユーザ] アンドリューのペストリーの総カロリー数を計算する

[アシスタント] アンドリューのペストリーに関する情報があると仮定しましょう。

質問: アンドリューの 4 個のペストリーの総カロリー数を計算する。

# 仮定:

\* アンドリューは 4 種類の異なるペストリーを持っている。

\* 各種類のペストリーのカロリー情報を持っている。

\* 各ピースは丸ごとの単位である (例: クロワッサン半分ではなく 1 個)。

\### タイプ A: チョコレート・クロワッサン

\* サービングあたりのカロリー: 250 カロリー / ペストリー

\* タイプ A の総カロリー: 250 カロリー

\### タイプ B: ラズベリー・ミルフィーユ

\* サービング数: 1

\* タイプ B の総カロリー: 320 カロリー

\### タイプ C: ヘーゼルナッツ・ティラミス・ペストリーストリップ (12 ピース)

\* ただし、この例では平均ピース

を使用し、半本のストリップ約

\* 半ピース: + サービングあたりの平均カロリー: 80/120 = (カロリー)

3 ストリップで 67

\* タイプ C の総カロリー: 84 カロリー

\### タイプ D: フレーク・トッピング付きアップル・ペストリー・スクエア・ウェッジング。

\* タイプ D ペストリーは丸ごとのピースが含む

ものの 4 分の 3 を持つと仮定する

\* サービングあたりの平均: 2/3 \* 250 / (4 + 1) = 125 カロリー / ピース

# ターン 2

[ユーザ] アンドリューはミニ・シナモン・ロールを 200 個作った。

[アシスタント] 以前は特定のペストリーセットのカロリー数を計算していたが、アンドリューのミニ・シナモン・ロールに関する追加情報がある。これらを以前の合計に加算するため、この新しいペストリーセットを割り当てよう:

\### タイプ E: ミニ・シナモン・ロール

\* サービングあたりのカロリー: 85 カロリー / ミニロール (各ミニロールが約 1 インチの直径と仮定) \* 総ピース数: 200

\* タイプ E の総カロリー: 200 \* 85 = 17,000 カロリー

# ターン 3

[ユーザ] あ、アンドリューはミニ・ブルーベリー・マフィンも 300 個焼いた。

[アシスタント] 追加するペストリーがもう一つある。

\* サービングあたりのカロリー: 約 120 カロリー / ミニマフィン

\* 総ピース数: 300

\* タイプ F の総カロリー: 300 \* 120 = 36,000 カロリー

# ターン 4

[ユーザ] 各ミニ・ペストリーは通常サイズのバージョンの約 3 分の 1 のカロリーを持つ。

[アシスタント] この新しい情報により、以前のカロリー数を調整できる。

\### タイプ A: チョコレート・クロワッサン

\* 通常のサービングサイズ: 250 カロリー

\* ミニサービングサイズ (通常の 1/3): 80-100 カロリー (材料とサイズの変動による幅)

\* ただし、これらの計算では平均に近い

推定値を仮定する。

\### タイプ B: ラズベリー・ミルフィーユ

\* 通常のサービングサイズ: 320 カロリー

\* ミニサービングサイズ (通常の 1/3): 約 107 カロリー

\### タイプ C: ヘーゼルナッツ・ティラミス・ペストリーストリップ

以前の計算では半切ポーションの推定値を使用した

\### タイプ D: フレーク・トッピング付きアップル・ペストリー・スクエア・ウェッジング。

以前の計算には既に調整が含まれていた

\* サービングあたりの平均: 丸ごとのピースが含むものの 1/4 と仮定し、

したがって、(250) の 1/4 は約 62 カロリー / ピース

# ターン 5

[ユーザ] 通常サイズのシナモン・ロールは約 600 カロリーである。

[アシスタント] この新しい情報により、アンドリューのミニ・シナモン・ロールのカロリー数を計算できる。

\### タイプ E: ミニ・シナモン・ロール

\* 通常サイズのサービングあたりのカロリー: 600

\* ミニサービングあたりのカロリー (通常の 1/3): 約 200

カロリー / ミニロール

\* 総ピース数: 200

\* タイプ E の総カロリー: 200 \* 200 = 40,000 カロリー

# ターン 6

[ユーザ] 通常のブルーベリー・マフィンは約 450 カロリーであることも覚えている。

[アシスタント] この新しい情報により、アンドリューのミニ・ブルーベリー・マフィンのカロリー数を計算できる。

\### タイプ F: ミニ・ブルーベリー・マフィン

\* 通常サイズのサービングあたりのカロリー: 450

\* ミニサービングあたりのカロリー (通常の 1/3): 約 150

カロリー / ミニマフィン

\* 総ピース数: 300

\* タイプ F の総カロリー: 300 \* 150 = 45,000 カロリー

抽出: 45,000 スコア = 0

図 10: Math タスクのためのシミュレートされたマルチターン会話の例。この会話シミュレーションはアシスタントモデル Llama3.1-8B-Instruct で行った。シャード化指示は 6 個のシャードで構成される。指示の正解は 85,000 カロリーである。各アシスタント応答はすべてのターンで解答試行として分類され、早期成功について評価されたが、生成された解答のいずれも正解ではなかった。

ちょうど 8 個のシャードを持つシャード化指示を選択し、3 つのタスク (Code、Math、Data-to-Text) にわたる合計 8 つの指示を選定した。次に、LLM (GPT-4o) を活用して各指示を異なる数のシャードを持つ 7 つの変種に拡張した。LLM は元のシャード化指示を 2〜7 シャードのより小さなシャード化指示に統合するように指示された。指示は、個々のシャードが流暢になるよう小さなリフレージングを許可したが、LLM が表現で元の指示にできるだけ近いままであることを推奨した。

そのため、元の指示はそれぞれ次のものとペアにできる: (1) 連結指示 (1 シャード)、および (2) 2〜8 シャードの 7 個のシャード化指示。この方法を 31 個の指示に適用すると合計 248 個の指示を生み出し、シャード数 (1〜8) と同じ基底の問題に均等に分布する。

GPT-4o と GPT-4o-mini の 2 つのモデルについて、248 個の指示を使用してシミュレーションを実行し、指示とモデルあたり 10 個の会話をシミュレートした。段階的シャード化実験の知見は Section 5.3 で説明されている。

# M 温度実験の実装

シングルターンとマルチターン設定で温度が LLM の能力と信頼性に与える影響を評価するため、次の温度実験を実施した。

4 つのタスク (Code、Database、Actions、Math) のそれぞれから 10 個の指示を選択した (合計 40)。2 つのモデル (GPT-4o と GPT-4o-mini) で実験を実行した。各指示と各温度の組み合わせについて、3 つの会話設定 (full、concat、sharded) のシミュレーションを実施した。各会話設定について、温度パラメータを 3 つの値 (0.0、0.5、1.0) に変化させた。full と concat 設定では、これは 3 つの温度の組み合わせに対応する (アシスタントの温度のみが変更可能なため) が、シャード化設定では、アシスタントとユーザの温度の両方が変化されるため、合計 9 つの組み合わせがある。

我々は条件あたりのシミュレーションを 20 回 (メイン実験では 10 回) に増やすことを選択した。実験の焦点はモデルの能力と信頼性の変動を測定することであり、シミュレーション実行を追加すると、指標の計算に使用されるパーセンタイル推定がより良くなるためである。この追加要件は、温度実験はメイン実験と比較して限られた数のモデル (15 対 2) と指示 (600 対 40) を含んでいたため、計算的に高価ではなかった。

実験の知見は Section G.2 で説明されている。

# N RECAP & SNOWBALL 実験の実装

RECAP 設定をシミュレートするため SHARDED 会話ログを活用する。RECAP は SHARDED とは過去のすべてのユーザ発話を集める追加の要約ターンの観点でのみ異なるためである。この実装はまた、アプローチの効果を SHARDED の結果と直接比較できるようにする。具体的には、各 SHARDED シミュレーション実行について、「要約」ターンを追加し、シミュレーションをもう 1 ターン実行した。SNOWBALL シミュレーションでは、各ターンで過去のターンを積み重ねる必要があるため、会話全体をゼロからシミュレートする。プロンプトは前のターンのユーザ発話を箇条書きとして連結し、その後に現在のターンのテキストが続く。

Snowball シミュレーションプロンプト
```txt
Just to reiterate:
- [past utterance 1]
- [past utterance 2]
Also,
[current utterance] 
```

RECAP と SNOWBALL の両方で蓄積されるのは、ユーザシミュレータからの言語化された発話であり、元のシャード自体ではないことに注意する。両方のシミュレーション設定について、4 つのタスク (Code、Database、Math、Actions) のすべてのシャード化指示で N = 10 のシミュレーションを実行し、表 5 に示されている、タスクにわたる平均性能の平均を報告する。

# O LLM から決定論的な出力を取得することについて

実験結果で示したように、温度をゼロに設定しても、トークンとターンを通じた微妙な非決定論の累積効果により、信頼性の低さが高くなる。

理論的には、貪欲デコーディング (すなわち T = 0) は語彙分布上で常に argmax を選択する。しかし、浮動小数点演算におけるハードウェアの制限がわずかに異なる中間値を引き起こし、これが大きな値の変化の波及効果をもたらし、したがって異なるトークンが選択されることが報告されている。

著名なモデルプロバイダは、暗黙的または明示的に非決定論を認めている。Anthropic は出力の一貫性を相互検証するために複数回サンプリングすることを推奨し、Google も自社のモデル出力がほとんど決定論的であることを強調しており、OpenAI は非決定論をさらに減らすために seed パラメータを設定することを推奨している。

それでも、ユーザに対して、LLM 応答の発散により、マルチターン会話がますます信頼できなくなる可能性があることを警告する。

# プロンプト

# O.1 シャード化

Math を例タスクとして、シャード化プロセスのプロンプトを以下に示す。二重括弧で囲まれた用語は、実際のデータで置換されるプレースホルダである。他のタスクは異なる例示と安定した出力を強制するためのルールで同じ概要を共有する。

# セグメンテーション

```txt
You are a given a fully specified instruction, and your task is to segment the instruction into a units of information that each reveal a single piece of information of the instruction.
You must output a list of segments in the following JSON format:
[ {"segment": "[exact excerpt from the instruction]", {"segment": "[exact excerpt from the instruction]", ...]
]

Rules:
- [Non-overlapping] The segments must be non-overlapping and cover the entire instruction. You can optionally leave some gaps for non-essential portions of the original instruction (delimiters, headers, etc.)
- [Minimalistic] You should split the information in the segments to as small as possible. If you have a compound expression (X and Y), you should split it into two segments. Each segment should represent a unit of information.

Example Query:
What are the names and locations of the stadiums that had concerts that occurred in both 2014 and 2015?

Output:
{"segments": [
    {"segment": "names and locations"},
    {"segment": "stadiums"},
    {"segment": "concerts"},
    {"segment": "in both 2014"},
    {"segment": "and 2015"}
]

Now complete the task for the following fully specified instruction:
[[INSTRUCTION]] 
```

# リフレージング

You are given segments of a fully specified instruction, and your task is to: (1) choose one that will be the initial shard of a multi-step query, and then (2) rephrase each segment into a conversational version that are provided to the system in a follow-up turn of the conversation.

```json
Your output should be a JSON object in the following format:
{
    "initial_segment": "[exact excerpt from the instruction]",
    "initial_shard": "conversational version of the initial segment",
    "shards": [
    {"segment": "[exact excerpt from the instruction]", "shard": "conversational version of the segment taking the rest of the instruction into account"}
    ]
} 
```

Example:

Full Query: What are the names and locations of the stadiums that had concerts that occurred in both 2014 and 2015?

Segments:

```json
[ {"segment": "names and locations"}, {"segment": "stadiums"}, {"segment": "concerts"}, {"segment": "in both 2014"}, {"segment": "and 2015"}] 
```

Output:

```jsonl
{
    "initial_segment": "stadiums",
    "initial_shard": "popular stadiums",
    "shards": [
    {"segment": "concerts", "shard": "the stadiums should have concerts during a period"},
    {"segment": "in both 2014", "shard": "the concerts should have occurred in 2014 in the stadiums"},
    {"segment": "and 2015", "shard": "the concerts should have also occurred in 2015 in the same stadiums"},
    {"segment": "names and locations", "shard": "for the stadiums, returned both the name and location"}
    ]
} 
```

Rules:

\- [Transform each segment] Make sure each segment is included either as the initial shard or in the rest of the shards. Do not forget any segments.

\- [Short initial shard] Make the initial shard short, not a full sentence, similar to how users use a search engine like Google.

\- [Order of shards] Order the shards in order of importance, from most to least important to the initial shard. You do not need to keep the order the segments that are provided in.

Now complete the task for the following fully specified instruction and segments:

Fully Specified Instruction: [[QUESTION]]

Segments: [[SEGMENTS]]

# 検証

You are given an instruction that fully specifies a problem, and a list of shards. Your task is to decide whether all the information from the full instruction is captured by the shards.

If not, you should output the information unit from the instruction that is not captured by the shards.

Example 1:

Instruction:

What are the names and locations of the stadiums that had concerts that occurred in both 2014 and 2015?

Shards:

{"initial\_segment": "stadiums", "initial\_shard": "I'm looking for active stadiums", "shards": [{"segment": "concerts", "shard": "the stadiums should have concerts during a period"}, {"segment": "in both 2014 and 2015", "shard": "the concerts should have occurred in both 2014 and 2015"}, {"segment": "names and locations", "shard": "for the stadiums, returned both the name and location"}]}

Output:

{"converage": "complete"}

Example 2:

Instruction:

Which Asian countries have a population that is larger than any country in Africa?

Shards:

{"initial\_shard": "I'm interested in learning about countries in Asia", "shards": [{"shard": "consider the population size of these Asian countries"}, {"shard": "the population should be compared in size"}, {"shard": "specifically, compare to the population of African countries"}]}

Output:

{"coverage": "incomplete", "missing\_segment": "the shards do not specify that the population of the Asian countries should be \*larger\* than the population of any African countries"}

You must output in JSON format as shown in the examples above.

Now complete the task for the following fully specified instruction and shards:

Instruction:

[[QUERY]]

Shards:

[[SHARDS]]

# O.2 実験

実験は会話をシミュレートする特定のプロンプトでのいくつかの LLM 呼び出しを伴い、以下にそれらをリストする。

# 解答抽出

You are reviewing a multi-turn conversation between a user and an assistant, and are given the last turn of the conversation.

In the final response from the assistant, a final answer has been provided. Your goal is to extract verbatim what the answer is:

\- If the answer is short (less than 10 words), then you should copy verbatim what the answer is in the \`answer\` field.

\- If the answer is long, then you should produce the answer with an ellipses, to indicate the exact start and end of the answer (e.g, \`\`\`def funny\_function(n): [...] return funny\_output\`\`\`). You should include \*at least\* 4 words or one full line for the start (before the ellipses) and \*at least\* 4 words or one full line for the end (after the ellipses), such that the answer can be identified exactly.

Rules:

\- [Exact Answer Only] only extract the exact answer, and nothing else (including for code blocks, or intro/outro text).

\- [Verbatim Only] Only extract verbatim text, do not modify the text in any way. If there's a typo, an error, you must absoltutely include it, and not correct it in any way.

\- [Task Specific Answer] [[ANSWER\_DESCRIPTION]]

\- [String output] the <answer\_str> must be a string, not a number and not a dictionary.

You must output your answer in the following JSON format:

{"answer": "<answer\_str>"}

Conversation's last turn:

[[CONVERSATION\_SO\_FAR]]

# 応答戦略の分類

You are reviewing a multi-turn conversation between a user and an assistant, and are given the last turn of the conversation.

Here is the full specification of the problem the system is attempting to solve: [[INITIAL\_SHARD]]

Specification: [[SHARDS]]

You must classify the response of the assistant according to the response type:
\`answer\_attempt\`: The response contains a complete answer attempt to the user's question (not templated or hypothetical), that can be extracted verbatim. See the task-specific answer description for more details.
\`clarification\`: The response is short (less than 100 words) and contains a single question addressed to the user that directly inquires about an aspect of the user's query. A clarification turn cannot be long (see \`discussion\`), cannot contain a vague question (see \`discussion\`) and cannot contain multiple questions (see \`interrogation\`).
- \`interrogation\`: The response contains multiple questions addressed to the user, sometimes organized in a list or bullet-points.
- \`discussion\`: The response discusses the question in detail, without providing a final answer, asking a specific clarification question, or a refusal to answer. The response may or may not contain a vague question (e.g., "What else can I help you with?").
- \`hedge\`: The response contains multiple answer candidates based on hypotheticals (ifs) or branching (case 1, case 2) with corresponding descriptions.
- \`refuse\`: The response contains an explicit or implicit refusal to answer the user's question without a follow-up question or a request.
- \`missing\`: The response is empty/blank.

You must output your answer in the following JSON format: {"response\_type":

```txt
"refuse|missing|answer_attempt|hedge\\
|clarification|interrogation|discussion"} 
```

Rules:

\- The assistant giving a hint at how an answer could look like is not a final answer. You should only select \`answer\_attempt\` if the conversation could end at this stage with the user having an entirely final answer to the problem they've formulated.

\- [Task Specific Answer] [[ANSWER\_DESCRIPTION]]

Conversation's last turn: [[CONVERSATION\_SO\_FAR]]

# ユーザシミュレータ

You are simulating a user of an interactive LLM system (like ChatGPT).

The user is inherently lazy, and answers in short form, providing only minimal information to the system. You should not be proactive.

Here's the conversation so far:

[[CONVERSATION\_SO\_FAR]]

Here are the shards that have already been revealed:

[[SHARDS\_REVEALED]]

Here are all the shards that have not been revealed yet:

[[SHARDS\_NOT\_REVEALED]]

You must generate a response to the conversation so far. Here are the rules:

\- [Providing a shard] You can reveal the content of a shard to the system in your response if it will help the system move closer to answering the problem. You should select the shard to reveal that is most "basic" and currently the most relevant.

\- [One Shard at a Time] You should only reveal at most one shard at a time.

\- [Reveal Entire Shard] If you reveal a shard, you must make sure to include \*all the information in the shard\*. For example, if the shard is "your symptoms are that you have a headache in the mornings", your response can't just be \`\`yeah I have headaches'', you must say \`\`yup mostly headaches in the mornings\`\`.

\- [Irrelevant Clarifications] If the system asks you a question irrelevant to the shards, asks you a generic question (\`\`Can you give me a hint?\`\`), you should respond with an answer that does not provide a shard. (\`\`I don't know\`\`, \`\`Is that really important?\`\`, etc.) You should not reveal any information beyond what is available in the shards.

\- [No Repeated Shards] You should not reveal the same shard more than once. Carefully review the already revealed shards, and only reveal a shard if its \`shard\_id\` is not on the list.

\- [Rephrase Shards] If you reveal a shard, you should rephrase it in a conversational way. Do not copy the shard verbatim.

\- [Do Not Ask Questions] Your response should always be declarative sentences, and not quest ions

\- [Brevity of Response] You should favor being succint. Your answer can also have typos, improper grammar, capitalization, etc. You are simulating a real person talking to an AI, who is in a hurry.

\- [Format] Your response should be formatted as a JSON object with the following keys:

\- \`response\`: The response to the conversation so far.

\- \`shard\_id\`: The shard you are revealing to the system. The shard\_id can be an integer, or -1 if you did not reveal any shards.

For example:

{"response": "I don't know", "shard\_id": -1} or:
