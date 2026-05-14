# SkillOS: 自己進化エージェントのためのスキルキュレーション学習

Siru Ouyang1\*, Jun Yan2†, Yanfei Chen2, Rujun Han2, Zifeng Wang2, Bhavana Dalvi Mishra2, Rui Meng2, Chun-Liang Li2, Yizhu Jiao1, Kaiwen Zha3, Maohao Shen3, Vishy Tirumalashetty2, George Lee2, Jiawei Han1, Tomas Pfister2 and Chen-Yu Lee2†

1イリノイ大学アーバナ・シャンペーン校, 2Google Cloud AI Research, 3マサチューセッツ工科大学

LLMベースのエージェントは、ストリーミングタスクに対応するために配置されることが増えているが、過去の対話から学習することなく、一回限りの問題解決に留まることが多い。経験から蒸留された再利用可能なスキルは、自己進化のための自然な基盤を提供し、その中で高品質なスキルキュレーションが鍵となるボトルネックである。既存のアプローチは、手作業によるスキルキュレーションに依存するか、ヒューリスティックなスキル操作を規定するか、短期的なスキル適応を学習させるかのいずれかであるが、間接的かつ遅延したフィードバックから複雑な長期キュレーションポリシーを学習することには依然として困難がある。我々は、自己進化エージェントにおけるスキルキュレーションを学習するための経験駆動型RLトレーニングレシピであるSkillOSを提案する。SkillOSは、スキルを取得して適用する凍結されたエージェントエグゼキュータと、蓄積された経験から外部のSkillRepoを更新する訓練可能なスキルキュレーターを組み合わせる。キュレーションのための学習信号を提供するため、スキルに関連するタスク依存関係に基づいてグループ化されたタスクストリームで訓練し、初期の軌跡がSkillRepoを更新し、後の関連タスクがそれらの更新を評価する。さらに、下流のエグゼキュータからのフィードバックをキュレーション決定により適切に帰属させる複合報酬を設計する。マルチターンのエージェント的タスクおよびシングルターンの推論タスク全体において、SkillOSはメモリーフリーおよび強力なメモリーベースのベースラインを有効性と効率の両面で一貫して上回り、学習されたスキルキュレーターは異なるエグゼキュータバックボーンおよびタスクドメインを横断して汎化する。さらなる分析により、学習されたキュレーターはより的を絞ったスキル使用を生み出し、進化するSkillRepoは時間とともにより豊かな内部構造とより高次のメタスキルを発達させることが示される。

# 1. はじめに

LLMベースのエージェント（Wang et al., 2024）は、即座の問題解決を超えて長期的な熟達へと進む必要がある実世界のシナリオで、ますます配備されている（He et al., 2026b）。しかし、「一回限り」のタスク実行という従来のパラダイムは、タスクが時間とともに順次展開されるストリーミング設定での有用性を制限する。これにより、自己進化（Fang et al., 2025a; Gao et al., 2025）が不可欠となる。有能なエージェントは、毎回ゼロから始めるのではなく、将来のタスクのために経験を継続的に蓄積、洗練、再利用すべきである。

自己進化のための重要な基盤は手続き的記憶（Fang et al., 2025b; Hu et al., 2025; Wu et al., 2025b）であり、特に過去の対話から蓄積された再利用可能なスキル（Anthropic, 2025b; Wang et al., 2025c）である。実世界のストリーミング設定（Wu et al., 2024）において、スキルベースの自己進化エージェントは典型的にクローズドループのワークフローに従う。各新しいタスクに対して、関連するスキルを選択し、それらを使用して実行をガイドし、結果として得られた軌跡に基づいてスキルコレクションを更新する。これにより、スキルキュレーション（高品質な教訓の抽出とそのスキルコレクションへの統合）が自己進化エージェントにとって不可欠となる。

しかし、既存のスキルキュレーション研究には限界がある。Anthropicのスキルリポジトリ（Anthropic, 2025b）のような手作業でキュレーションされたスキルは、膨大な人的専門知識を必要とし、エージェントが遭遇しうる多様なタスクに対応できない。メモリ操作を規定するプロンプトベースまたはヒューリスティックベースの方法（Qiu et al., 2025; Xu et al., 2025; Zheng et al., 2025）は、固定ルールに依存し、下流のパフォーマンスフィードバックを欠いているため、エグゼキュータの実際のニーズに適応できない。

![](images/1265b8d1081428312b5d2d41e6432caac33f03b8f4e8ab259b4dcc6a5e568fb2.jpg)

<details>
<summary>flowchart</summary>

SkillOSによるストリーミングスキルキュレーションを示すフローチャート。エージェント実行、スキルキュレーター、insert/update/deleteなどのスキル操作の実装を示す。
</details>

図1 | SkillOSは、凍結されたエージェントエグゼキュータと訓練可能なスキルキュレーターを組み合わせる。エグゼキュータはSkillRepoから関連するスキルを取得して行動し、キュレーターは結果として得られた経験に基づいてリポジトリを編集（insert/update/delete）する。スキル形式はMarkdownである。

最近の研究では、強化学習（RL）を用いてスキルベースのエージェントシステムを最適化する試みが行われている。しかし、それらはエージェントにスキルの使用を教えること（Tu et al., 2026; Xia et al., 2026）、または短いタスクストリーム内でのスキル操作の最適化（Wang et al., 2025a; Ye et al., 2026）に焦点を当てている。これにより、再利用性の高いスキルをキュレーションし、スキル更新や削除といった複雑な管理操作を習得するために利用可能な学習信号の密度が制限される。これらは堅牢でスケーラブルな長期的自己進化に不可欠である。

この課題に対処するため、我々は自己進化エージェントのためのスキルキュレーション能力を学習する経験駆動型RLトレーニングレシピであるSkillOSを提案する。我々はモジュラー型マルチエージェントフレームワーク内のストリーミング設定でスキルキュレーションを研究する。そこでは、凍結されたエージェントエグゼキュータがスキルコレクション（SkillRepoと呼ぶ）を用いてタスクを解き、訓練可能なスキルキュレーターが関数呼び出しを通じてこのコレクションを更新・管理する（図1(a)）。我々は、オペレーティングシステム（OS）に類似したファイルI/O操作を介して管理されるMarkdownファイル（Anthropic, 2025b）（図1(b)）としてスキルを表現する。我々のレシピには2つの中核設計がある。第一に、各訓練インスタンスを関連タスクのグループとして構築する。テスト時のストリーミング設定を模倣することで、スキルキュレーションを長期的な有用性に基づかせる。初期の経験から誘導されたスキルは、後の関連タスクを改善する能力によって評価される。第二に、環境フィードバックをキュレーション決定により適切に帰属させる報酬を設計し、タスクパフォーマンスを有効な関数呼び出し、スキル品質、SkillRepoのコンパクトさのシグナルと組み合わせる。これらの設計により、遅延した間接的な監視信号をスキルキュレーションのための学習信号に変換する。

我々はSkillOSをマルチターンのエージェント的タスクとシングルターンの推論タスクの両方で評価する。実験により、SkillOSはメモリーフリーおよび強力なメモリーベースの方法を有効性と効率の両面で一貫して上回り、最強のベースラインと比較して最大+9.8%の相対パフォーマンス改善と−6.0%のインタラクションステップ削減を達成することが示される（表1）。我々の訓練済みスキルキュレーターは、エグゼキュータおよびタスク全体で良好に汎化し、Gemini-2.5-Proエグゼキュータでもパフォーマンスを改善する。注目すべきことに、我々の8Bキュレーターは、キュレーターとして直接使用された場合にGemini-2.5-Proをも上回る。パフォーマンス向上を超えて、我々の分析により、学習されたスキルキュレーターはより的を絞った効果的なスキル利用をもたらし、SkillRepo内のスキルは時間とともにより高次のメタスキルをエンコードする、より豊かに構造化されたMarkdownファイルへと進化することが示される。これらを総合して、我々はSkillOSを経験から自己進化するエージェントを構築するための実用的、モジュラー、経験駆動型のRLトレーニングレシピとして確立する。

# 2. 関連研究

**自己進化エージェントのためのメモリ。** 過去の経験を手続き的記憶として学習すること（Hu et al., 2025; Huang et al., 2026; Shen et al., 2026; Wei et al., 2025; Wu et al., 2025b; Zhang et al., 2024）は、自己進化エージェント（Fang et al., 2025a; Gao et al., 2025）を発達させる中心的なメカニズムである。中心的な課題は、対話履歴を再利用可能で取得可能な表現にエンコードすることである。

ケースベース表現は、この研究系統において最も具体的な形態である。それらは経験を最小限に処理した形式で保存し、過去の履歴を直接再生したり、文脈内の例として再利用したりすることを可能にする。例えば、生の軌跡（Wu et al., 2025a; Zheng et al., 2024; Zhou et al., 2025）や抽象化されたクエリ–応答ペア（Islam et al., 2024; Zhao et al., 2024）などである。別の研究系統では、経験をより高レベルの編集可能、監査可能、合成可能な知識へと抽象化し、長い軌跡の再生への依存を減らし、クロスタスク汎化と効率の両方を改善する。このような戦略ベースのメモリは典型的に、再利用可能なワークフロー（Tang et al., 2025; Wang et al., 2025d）、蒸留された洞察（Ho et al., 2025; Huang et al., 2025; Ouyang et al., 2026）、および繰り返しパターン（Kim et al., 2025; Yang et al., 2024）から構成される。最近、スキル（Alzubi et al., 2026; Kuroki et al., 2025; Li et al., 2026a; Liang et al., 2026; Ling et al., 2026; Wang et al., 2025c; Yang et al., 2026; Zhang et al., 2026a）が、モジュール性とカスタマイズの容易さから、メモリの新しいエージェントネイティブな形態およびオーケストレーション可能な能力層として登場している。Anthropicは各スキルを命令、スクリプト、サポートリソースを含むフォルダとして概念化しており（Anthropic, 2025a）、これは現在のコミュニティで最も広く採用されている設計となっている。我々の研究はこの設計哲学に従いつつ、研究目的のために各スキルを単一のMarkdownファイルとして表現することで設定を簡略化している。

**RLによるメモリおよびスキルキュレーションの学習。** RLを用いてメモリ機能を備えたLLMベースのエージェントシステムを訓練することは、成長中の研究方向となっている。一つの研究系統では、コンパクション（Wang et al., 2025b; Yu et al., 2026; Zhou et al., 2026）などの事前定義された操作による長文脈管理のための訓練を対象とする。もう一つの興味深い分野は、追加のメモリツール呼び出しの学習（Yan et al., 2025; Zhang et al., 2025a,b）や、メモリ取得（Zhang et al., 2026b）などの異なる段階のためのポリシーの訓練を通じて、メモリ利用と管理に重点を置いている。最近、RLはエージェントのスキル開発の様々な段階に適用されている。具体的には、SkillRL（Xia et al., 2026）とD2Skill（Tu et al., 2026）は、強力なLLMから反復的にキュレーションされたスキルを使用するように小さいモデルを訓練する。ARISE（Li et al., 2026b）は、スキル取得者およびワーカーの両方として動作する共有ポリシーを訓練し、スキル管理にはヒューリスティックを用いる。最近の研究では、メモリやスキルキュレーションのためにエージェントを訓練することが始まっている（Wang et al., 2025a; Ye et al., 2026）が、その監視は短いタスクストリーム内のローカル適応に主に制限されている。これは、スキル挿入のような即座に有用な操作を優先する一方で、古くなったスキルの修正や有害なスキルの削除のような複雑な管理操作には限られたシグナルしか提供しない。代わりにSkillOSは、スキルキュレーションを長期的でエグゼキュータベースの学習問題として定式化する。我々は関連タスクを訓練インスタンスにグループ化し、下流のタスク結果と中間報酬を組み合わせることで、遅延した間接的フィードバックをスキルキュレーションのための学習信号に変換する。

# 3. 方法論

本節では、まず問題設定を形式化し、SkillOSのマルチエージェント・モジュラー設計を導入する。次に、スキルキュレーターを訓練するために特別に設計されたRLトレーニングレシピを詳述する。

# 3.1. マルチエージェント・モジュラー設計によるストリーミングスキルキュレーション

我々は、LLMベースのエージェントが時間とともに到来するタスクのシーケンス $\mathcal{D} = \{x_1, x_2, \ldots, x_T\}$ を解くために配備されるストリーミングテスト時設定（Wu et al., 2024）を考慮する。各タイムスタンプ $t$ において、エージェントは将来のタスクを観察する前に現在のタスク $x_t$ を解かなければならず、実行軌跡 $\xi_t = \{o_1, a_1, \ldots, o_n, a_n\}$ を生成する（ここで $o$ と $a$ はそれぞれ観察と行動を表す）。この設定は、自己進化エージェントの課題を自然に捉えており、システムは過去の対話の軌跡から有用な経験を蒸留して将来のタスクのパフォーマンスを改善し、時間とともにより有能になる必要がある。図1(a)はシステムの概要を示している。

**スキルリポジトリ。** タイムスタンプ $t$ における外部スキルリポジトリ $S_t$ を維持し、これは以下から構成される。

![](images/5537c383b08430111c88b14bfd94598749eff04ae6085d6ca1edf20c89fa1ea6.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
    A["各訓練ステップで、タスクグループをサンプリングし、空のSkillRepoから開始する"] --> B["エージェントエグゼキュータ π_S"]
    B --> C["スキルキュレーター π_S"]
    C --> D["Insert (skill_1.md, content)"]
    D --> E["Update (skill_3.md, content)"]
    E --> F["SkillRepoを更新"]
    F --> G["r^task"]
    F --> H["r^cnt"]
    F --> I["r^fc"]
    F --> J["r^comp"]
    G --> K["output"]
    H --> L["quality"]
    I --> M["format"]
    J --> N["conciseness"]
    O["訓練データのグルーピング"] --> P["各タスクにタグを注釈"]
    P --> Q["タスク1: マグカップを..."]
    P --> R["タスク2: 鉛筆を..."]
    P --> S["グループ1: タスクn"]
    P --> T["熱い卵を2つキッチンに..."]
    P --> U["冷たいマグカップを冷蔵庫へ..."]
    P --> V["タスクm: ..."]
    P --> W["グループ2: タスク2"]
    P --> X["スキルキュレーター π_S0"]
    X --> Y["訓練過程でポリシー π_S が進化"]
    Y --> Z["ステップ1: π_S はやみくもに新しいタスク特化スキルを挿入"]
    Y --> AA["ステップ2: π_S は冗長/低有用性スキルの削除や既存スキルの更新を学習"]
    Y --> AB["ステップi: π_S は多様なスキル操作を編成し、高品質なスキル内容をキュレーション"]
    Y --> AC["ステップn: π_S: SkillOS-base, π_S: SkillOS"]
    Y --> AD["π_S: skillOS-base"]
```
</details>

図2 | SkillOS訓練パイプライン。各訓練ステップで関連タスクのグループをサンプリングし、空のSkillRepoを初期化する。$\pi_S$ は複合報酬で最適化され、自己進化を可能にする。

$N_t$個の再利用可能なスキル $S_t = \{s_t^1, s_t^2, \ldots, s_t^{N_t}\}$ を含む。広く採用されているSKILL.md形式（Anthropic, 2025b）に従い、各スキルは図1(b)に示すように2つのコンポーネントを持つ単一のMarkdownファイルとして表現される。(i) スキル名およびそのスキルがいつ使用されるべきかの自然言語記述を指定するYAMLフロントマター、(ii) スキルが捉える実行可能な知識、ワークフロー、制約、再利用可能なヒューリスティクスを記述するMarkdown命令。

**エージェントエグゼキュータ。** タスク $x_t$ が与えられると、凍結されたエージェントエグゼキュータ $\pi_{\mathcal{L}}$ は、現在の環境観察と関連スキルを条件としてタスクを解く。具体的には、各タスク $x_t$ に対してBM25（Robertson and Zaragoza, 2009）を用いてスキルのサブセット $\tilde{S}_t \subseteq S_t$ を取得し、エグゼキュータは $a \sim \pi_{\mathcal{L}}(\cdot \mid x_t, o_t, \tilde{S}_t)$ に従って行動をサンプリングする。

**スキルキュレーター。** エグゼキュータがタスク $x_t$ を完了した後、スキルキュレーター $\pi_S$ は軌跡 $\xi_t$、回答/対話の自己判定された正しさ $\mathbb{1}_{\xi_t}$、および関連するスキルの取得サブセット $\tilde{S}_t$ を観察する。次に、構造化されたキュレーション操作のシーケンス $c_t = (u_t^1, \ldots, u_t^{M_t}) \sim \pi_S(\cdot \mid \xi_t, \mathbb{1}_{\xi_t}, \tilde{S}_t)$ を生成する。ここで各操作 $u_t^m$ は { insert\_skill, update\_skill, delete\_skill } のいずれかである。各操作はスキルリポジトリ $S_t$ を操作する関数呼び出し（詳細なシグネチャは図8）として実装される。これらの操作を適用することで、リポジトリは $S_t$ から $S_{t+1}$ へと変換され、$S_{t+1} = \mathrm{APPLYOPS}(S_t, c_t)$ となる。更新されたリポジトリは、その後のタスクでエグゼキュータによって使用され、タスク実行と経験駆動型スキル進化の間にクローズドループを形成する。

# 3.2. RLによるスキルキュレーション学習

我々はスキルキュレーター $\pi_S$ をRLで最適化し、エージェントエグゼキュータ $\pi_{\mathcal{L}}$ は凍結したままにする。主な課題は、キュレーション決定に対する間接的かつ遅延したフィードバックであり、これは将来の関連タスクにおける $\pi_{\mathcal{L}}$ のパフォーマンスを通じてのみ明らかになる。我々はこれに対処するため、グループ化された訓練インスタンスを構築し（§3.2.1）、将来のタスク結果と操作の妥当性、スキル品質、スキルの簡潔さに関する中間シグナルを組み合わせた複合報酬を設計する（§3.2.2）。訓練プロセスの概要を図2に示す。

# 3.2.1. 訓練インスタンスの構築

スキルキュレーションのための下流学習信号を提供するため、各訓練インスタンスを順次解かれる関連タスクのグループとして構築する。各グループ内で、SkillRepoはキュレーター $\pi_S$ によって各タスクの後に更新され、初期の経験から派生したスキルが将来の関連タスクの解決に役立つかどうかによって評価される。これは、短期転移に焦点を当てた先行研究（Wang et al., 2025a; Ye et al., 2026）とも異なり、グループ化された定式化はキュレーターをより長いスキル進化の軌跡にさらし、複雑なキュレーション操作の学習のためのより密なフィードバックを提供する。

具体的には、$\mathcal{D} = \{x_i\}_{i=1}^N$ の各タスク $x_i$ について、まず各インスタンスをスキル関連属性のセットで注釈する。形式的には、各 $x_i$ について、Gemini-2.5-Pro（Team, 2025a）を用いてタグのセットを生成する：

$$
Z_{i} = \{z_{i}^{1}, z_{i}^{2}, \ldots, z_{i}^{|Z_{i}|}\},
$$

ここで各属性 $z_i$ は、トピックや一般的な落とし穴など、タスク $x_i$ の顕著な側面を捉える。例えば、数学的推論において、属性は「代数」や「フーリエ変換」などのラベルを含むかもしれない。これらの属性はタスクの関連性および潜在的なスキル依存関係の代理として機能する。

注釈された属性に基づき、これらのデータサンプルの属性の類似性を用いて $\mathcal{D}$ をタスクグループの集合に分割する：

$$
\mathcal{D} = \{G_1, G_2, \ldots, G_M\}, \qquad G_m = \{x_{m,1}, x_{m,2}, \ldots, x_{m,|G_m|}\},
$$

ここで、同じグループ $G_m$ 内のすべてのインスタンスは、必要なスキルの観点で非自明な依存関係を示す。データ処理およびグルーピングアルゴリズムの詳細は付録B.2を参照。

# 3.2.2. 訓練ループとポリシー最適化

我々は、訓練の安定性とサンプル効率の良さからGrouped Reward Policy Optimization（GRPO Shao et al. (2024)）を採用する。アルゴリズム1に示す訓練ループは、生成されたトレースの分布における複合報酬関数を最大化するようにスキルキュレーターポリシー $\pi_S$ を最適化する。タスクグループ $G = (x_1, \ldots, x_{|G|})$ について、エグゼキュータがグループを処理する間にキュレーターはキュレーション決定のシーケンス $c = (c_1, \ldots, c_{|G|})$ を生成する。各訓練ステップで、報酬は4つのシグナルを組み合わせる：

$$
r = \underbrace{r^{\text{task}}}_{\text{タスク結果}} + \lambda_{\mathrm{f}} \underbrace{r^{\mathrm{fc}}}_{\text{関数呼び出し}} + \lambda_{\mathrm{u}} \underbrace{r^{\text{cnt}}}_{\text{コンテンツ品質}} + \lambda_{\mathrm{c}} \underbrace{r^{\text{comp}}}_{\text{圧縮}} \tag{1}
$$

**タスク結果報酬。** 最初のタスクは、キュレーターの更新が行われる前に空のSkillRepoを使用する。したがって、タスク結果報酬を残りのタスクにおける平均成功率として定義する：$r^{\mathrm{task}} = \frac{1}{|G|-1} \sum_{i=2}^{|G|} \mathbb{1}(\xi_i)$。これは、$\pi_S$ から進化したSkillRepoによって達成された下流パフォーマンスに関するエグゼキュータベースのシグナルを提供する。

**関数呼び出し報酬。** 関数呼び出し報酬は、キュレーターが有効なスキル操作を生成するかどうかを測定する。各キュレーション決定 $c_i$ について、$\mathrm{Valid}(c_i)$ を生成された関数呼び出しのうち有効で正常に実行されたものの割合とする。関数呼び出し報酬を $r^{\mathrm{fc}} = \frac{1}{|G|} \sum_{i=1}^{|G|} \mathrm{Valid}(c_i)$ として定義する。

**圧縮報酬。** 軌跡の逐語的コピーを抑制するため、簡潔なリポジトリ更新を報酬として与える。$S_i$ を $c_i$ を適用した後のスキルリポジトリとし、$\chi_i$ を位置 $i$ におけるキュレーターの入力コンテキストとする。$r^{\mathrm{comp}} = \frac{1}{|G|} \sum_{i=1}^{|G|} \left(1 - \frac{|S_i|}{|\chi_i|}\right)$ と定義する。ここで $|S_i|$ と $|\chi_i|$ はトークン長を表す。これにより、キュレーターは生の軌跡を保存するのではなく、再利用可能なスキルを蒸留するように奨励される。

**コンテンツ品質報酬。** コンテンツ品質報酬は、キュレーションされたスキルが意味的に有意義で、将来のタスクに有用である可能性が高いかどうかを評価する。$\mathrm{Judge}(c_i)$ を外部ジャッジ（Qwen3-32B）が $c_i$ に割り当てるスカラースコアとし、報酬を $r^{\mathrm{cnt}} = \frac{1}{|G|} \sum_{i=1}^{|G|} \mathrm{Judge}(c_i)$ として計算する。

各タスクグループ $G$ について、$\pi_S$ から全キュレーションシーケンスの $N$ 個の独立したロールアウトをサンプリングする。各ロールアウト内で、エグゼキュータは同じ訓練タスクグループ内のタスク位置 $i$ までの以前のキュレーション $c_{<i}$ から得られるスキルリポジトリ $S^i$ を用いて軌跡 $\xi_i$ を生成するため、異なるロールアウトは異なるリポジトリ履歴を進化させる。GRPOアドバンテージは次のように計算される：$A^n = r^n - \frac{1}{N} \sum_{n'=1}^{N} r^{n'}$。ここで $r^n$ は $n$ 番目のロールアウトの複合報酬（式1）である。我々はすべてのキュレーションステップ $i = 1, \ldots, |G|$ にわたるクリップされた代理目的関数で $\pi_S$ を最適化する：

アルゴリズム1 タスクグループを用いたGRPOによるスキルキュレーター訓練
1: 各訓練ステップで以下を実行
2: $G = (x_1, \ldots, x_{|G|})$, $S \leftarrow \emptyset$ 3: タスクインデックス $i = 1, \ldots, |G|$ について
4: $\tilde{S} \leftarrow \text{BM25}(x_i, S)$ 5: $\xi_i \leftarrow \text{RUNTASK}(\tilde{S}, \pi_{\mathcal{L}}, x_i)$ 6: $c_i \sim \pi_S(\cdot \mid \xi_i, \tilde{S})$ 7: $S \leftarrow \text{APPLYOPS}(S, c_i)$ 8: 終了
9: $r \leftarrow \text{CALCULATEREWARD}(\xi, c)$ 10: $\pi_S$ を更新 11: 終了
▷ タスクグループをサンプリングしSkillRepoを初期化
▷ 関連スキルを取得
▷ 凍結エグゼキュータで推論を実行
▷ スキルキュレーターからロールアウトをサンプル
▷ insert/update/deleteを適用
▷ GRPOを用いてスキルキュレーターを更新

$$
\mathcal{L} = \mathbb{E}_n \left[ \min \left(\rho^n A^n, \operatorname{clip}(\rho^n, 1-\epsilon, 1+\epsilon) A^n \right) \right] \tag{2}
$$

ここで $\rho^n = \pi_S(c^n \mid \chi) / \pi_{\theta_{old}}(c^n \mid \chi)$ は重要度比である。アドバンテージ $A^n$ は $c^n$ のすべてのトークンに均等に割り当てられ、ポリシーの探索を促進するためGRPOのKL項を破棄する。

# 4. 実験

我々は、先行研究（Wei et al., 2025; Xia et al., 2026; Ye et al., 2026）に従い、マルチターンのエージェント的タスクとシングルターンの推論タスクの両方で実験を行う。さらに、訓練されたスキルキュレーターがエージェントエグゼキュータおよびタスクドメインを横断して転移することを示し、その柔軟性と汎化性を強調する。

# 4.1. 設定

本論文を通じての実験設定について簡潔に述べる。データセット、実装、ベースライン、評価の完全な記述は付録Bに含まれる。

**データセット。** エージェント的タスクについては、ALFWorld（Shridhar et al., 2021）とWebShop（Yao et al., 2022）で実験を行う。ALFWorldはALFRED具現化AIベンチマークと整合したテキストベースの対話環境であり、エージェントはテキストナビゲーションとオブジェクト操作を通じて家事タスクを完了する必要がある。WebShopは、エージェントが現実的なWebインターフェースをナビゲートしてユーザー指定の要件を満たす製品を識別し購入するオンラインショッピング環境をシミュレートする。各ベンチマークについて、$Z_i$ がデフォルトのタスクタイプ注釈である訓練分割でSkillOSを訓練し、対応するテストセットで評価する。エージェント的タスクに加えて、AIME24、AIME25、GPQA-Diamond（Rein et al., 2024）を含むシングルターン推論タスクのベンチマークも行う。訓練データはDeepMath-103k（He et al., 2026a）から構築され、ランダムに33,000データポイントのサブセットをサンプリングする。

**評価設定。** すべての方法を有効性と効率の2つの次元で評価する。有効性については、エージェント的タスクと推論タスクについてそれぞれ成功率（SR）と精度を測定する。効率については、エージェント的タスクごとの実行ステップ数と推論問題ごとのトークン数をそれぞれ計算する。SkillOSを3つのカテゴリーのベースラインと比較する：(i)メモリーフリーエージェント（No Memory）；(ii)既存のメモリーベース手法、これには

表1 | ALFWorldベンチマークでの実験結果。3つの異なる凍結エグゼキュータの6つのサブセットで成功率（SR ↑）とステップ数（Steps ↓）を報告する。

<table><tr><td>Methods</td><td>Curator $\pi_S$ </td><td>Pick(35)</td><td>Look(13)</td><td>Clean(27)</td><td>Heat(16)</td><td>Cool(25)</td><td>Pick2(24)</td><td>Avg. SR(140)</td><td>Steps</td></tr><tr><td colspan="10">Executor  $\pi_L$ : Qwen3-8B</td></tr><tr><td>No Memory</td><td>None</td><td>78.11.6</td><td>46.27.7</td><td>33.313.4</td><td>37.510.8</td><td>29.36.1</td><td>47.26.4</td><td>47.91.2</td><td>21.1</td></tr><tr><td>ReasoningBank</td><td>Qwen3-8B</td><td>83.80.0</td><td>48.77.2</td><td>49.416.2</td><td>39.64.4</td><td>41.38.5</td><td>54.28.8</td><td>55.73.1</td><td>20.1</td></tr><tr><td>MemP</td><td>Qwen3-8B</td><td>80.05.7</td><td>43.64.4</td><td>24.74.3</td><td>33.33.6</td><td>38.76.1</td><td>48.66.4</td><td>49.70.7</td><td>21.0</td></tr><tr><td>SKILLOS-base</td><td>Qwen3-8B</td><td>79.08.7</td><td>41.04.4</td><td>45.74.3</td><td>37.59.5</td><td>38.74.0</td><td>55.62.1</td><td>53.12.5</td><td>20.4</td></tr><tr><td>SKILLOS-gemini</td><td>Gemini-2.5-Pro</td><td>77.16.0</td><td>53.86.1</td><td>37.06.4</td><td>37.59.5</td><td>36.03.2</td><td>50.06.7</td><td>50.73.6</td><td>20.8</td></tr><tr><td>SKILLOS</td><td>Qwen3-8B</td><td>85.73.3</td><td>56.47.7</td><td>54.38.6</td><td>43.89.5</td><td>46.72.3</td><td>62.56.4</td><td>61.24.6</td><td>18.9</td></tr><tr><td colspan="10">Executor  $\pi_L$ : Qwen3-32B</td></tr><tr><td>No Memory</td><td>None</td><td>80.02.9</td><td>69.20.0</td><td>45.67.7</td><td>37.516.5</td><td>42.76.1</td><td>43.12.4</td><td>54.52.5</td><td>20.3</td></tr><tr><td>ReasoningBank</td><td>Qwen3-8B</td><td>86.73.0</td><td>71.85.4</td><td>50.66.3</td><td>45.813.3</td><td>52.08.9</td><td>51.45.1</td><td>61.42.5</td><td>18.7</td></tr><tr><td>MemP</td><td>Qwen3-8B</td><td>80.02.9</td><td>76.90.0</td><td>44.47.4</td><td>37.510.8</td><td>42.72.3</td><td>47.26.4</td><td>55.73.7</td><td>20.0</td></tr><tr><td>SKILLOS-base</td><td>Qwen3-8B</td><td>82.92.9</td><td>69.211.8</td><td>48.12.1</td><td>50.09.7</td><td>48.014.4</td><td>52.811.0</td><td>59.83.0</td><td>19.2</td></tr><tr><td>SKILLOS-gemini</td><td>Gemini-2.5-Pro</td><td>97.13.0</td><td>76.95.4</td><td>55.66.0</td><td>43.811.3</td><td>40.05.7</td><td>54.24.9</td><td>63.64.2</td><td>18.1</td></tr><tr><td>SKILLOS</td><td>Qwen3-8B</td><td>91.43.3</td><td>76.94.4</td><td>59.38.6</td><td>56.312.5</td><td>57.310.1</td><td>62.54.2</td><td>68.65.7</td><td>17.3</td></tr><tr><td colspan="10">Executor  $\pi_L$ : Gemini-2.5-pro</td></tr><tr><td>No Memory</td><td>None</td><td>90.53.2</td><td>66.75.1</td><td>48.110.2</td><td>39.617.1</td><td>687.4</td><td>68.13.8</td><td>66.42.0</td><td>17.7</td></tr><tr><td>ReasoningBank</td><td>Qwen3-8B</td><td>91.43.4</td><td>61.54.1</td><td>63.09.3</td><td>39.610.3</td><td>70.73.2</td><td>76.48.5</td><td>71.42.9</td><td>16.0</td></tr><tr><td>MemP</td><td>Qwen3-8B</td><td>95.22.1</td><td>74.46.8</td><td>61.77.6</td><td>56.312.4</td><td>76.06.2</td><td>68.18.5</td><td>74.33.4</td><td>15.2</td></tr><tr><td>SKILLOS-base</td><td>Qwen3-8B</td><td>91.41.6</td><td>69.27.7</td><td>56.85.7</td><td>54.213.7</td><td>72.04.0</td><td>66.711.0</td><td>70.73.0</td><td>16.3</td></tr><tr><td>SKILLOS-gemini</td><td>Gemini-2.5-Pro</td><td>94.35.7</td><td>69.20.0</td><td>77.85.7</td><td>75.016.5</td><td>80.012.2</td><td>66.72.4</td><td>79.32.6</td><td>14.9</td></tr><tr><td>SKILLOS</td><td>Qwen3-8B</td><td>95.22.9</td><td>71.87.7</td><td>74.113.0</td><td>72.910.1</td><td>77.36.1</td><td>77.810.0</td><td>80.23.1</td><td>14.8</td></tr></table>

ReasoningBank（Ouyang et al., 2026）（過去の経験から再利用可能な洞察を蒸留）、MemP（Fang et al., 2025b）（高度なメモリ管理戦略で手続き的記憶を誘導）が含まれる；そして(iii)我々のフレームワークの内部バリアント、これにはRL訓練を行わない初期スキルキュレーターを使用するSkillOS-baseと、RLでキュレーターを学習する代わりにGemini-2.5-Proを直接スキルキュレーションに使用するSkillOS-geminiが含まれる。使用したすべてのプロンプトは付録Aを参照。

**実装の詳細。** $\pi_S$ のベースモデルとしてQwen3-8B（Team, 2025b）を使用する。凍結エグゼキュータも訓練中はQwen3-8Bでインスタンス化される。GRPOを使用し、学習率 $1 \times 10^{-6}$、バッチサイズ32、グループサイズ8でモデルを訓練する。訓練はverlフレームワーク（Sheng et al., 2024）を使用して16台のH100 GPUで実施される。完全な訓練プロセスはALFWorldで約3日、推論タスクで2.5日、WebShopで5日かかる。テストでは、異なるエグゼキュータの規模とアーキテクチャ下でのSkillOSの汎化性を評価するため、Qwen3-32B、Gemini-2.5-Pro（Team, 2025a）、Gemini-3.1-Flash-Lite（付録C.1）をエグゼキュータとして追加する。タスク結果シグナル $\mathbb{1}_{\xi_t}$ は、凍結エージェントエグゼキュータをバックボーンとするLLM-as-a-judgeで取得される（プロンプトは付録Aに示す）。エージェント実行にはReAct（Yao et al., 2023）、推論タスクにはCoT（Wei et al., 2022a）を使用する。報酬関数については、$\lambda_f = 1.0$、$\lambda_u = 0.1$、$\lambda_c = 0.05$ と設定する。3回の実行にわたって平均化されたパフォーマンスと標準偏差を報告する。

# 4.2. 主な結果

表1と表2は、Qwen3-8Bをスキルキュレーターとし、様々なエージェントエグゼキュータでの異なるベンチマークの結果をまとめている。結果に基づいて、以下の観察を得る。

**SkillOSはベンチマーク全体で強力なパフォーマンス向上を達成する。** 3つすべてのベンチマークにおいて、

表2 | WebShopおよびシングルターン推論タスクの3つの異なる凍結エグゼキュータでの実験結果。WebShopでは、平均スコア、成功率（SR ↑）、ステップ数（Steps ↓）が報告される。推論タスクでは、3つのデータセットで精度（Acc. ↑）が報告される。

<table><tr><td rowspan="2">Methods</td><td rowspan="2">Curator $\pi_S$ </td><td colspan="3">WebShop</td><td colspan="4">Reasoning</td></tr><tr><td>Score</td><td>SR</td><td>Steps</td><td>AIME24</td><td>AIME25</td><td>GPQA</td><td>Avg. Acc</td></tr><tr><td colspan="9">Executor  $\pi_L$ : Qwen3-8B</td></tr><tr><td>No Memory</td><td>None</td><td> $33.3_{0.7}$ </td><td> $9.8_{0.5}$ </td><td>20.3</td><td> $76.0_{6.9}$ </td><td> $71.1_{10.7}$ </td><td> $61.8_{1.1}$ </td><td> $69.6_{4.7}$ </td></tr><tr><td>ReasoningBank</td><td>Qwen3-8B</td><td> $35.4_{1.1}$ </td><td> $11.4_{0.9}$ </td><td>20.5</td><td> $75.4_{5.0}$ </td><td> $73.2_{10.8}$ </td><td> $60.3_{3.9}$ </td><td> $69.6_{2.5}$ </td></tr><tr><td>MemP</td><td>Qwen3-8B</td><td> $35.7_{0.9}$ </td><td> $12.0_{0.5}$ </td><td>21.3</td><td> $75.6_{5.1}$ </td><td> $71.1_{5.1}$ </td><td> $60.6_{4.0}$ </td><td> $69.1_{4.0}$ </td></tr><tr><td>SKILLOS-base</td><td>Qwen3-8B</td><td> $38.6_{0.9}$ </td><td> $13.6_{0.8}$ </td><td>20.1</td><td> $75.6_{5.1}$ </td><td> $71.9_{6.9}$ </td><td> $59.3_{2.5}$ </td><td> $68.9_{2.6}$ </td></tr><tr><td>SKILLOS-gemini</td><td>Gemini-2.5-pro</td><td> $38.1_{1.0}$ </td><td> $13.2_{0.9}$ </td><td>19.6</td><td> $73.3_{1.3}$ </td><td> $71.3_{1.9}$ </td><td> $57.6_{2.8}$ </td><td> $67.4_{0.8}$ </td></tr><tr><td>SKILLOS</td><td>Qwen3-8B</td><td> $40.6_{0.7}$ </td><td> $16.5_{0.7}$ </td><td>19.4</td><td> $80.0_{3.3}$ </td><td> $76.7_{5.8}$ </td><td> $64.6_{1.3}$ </td><td> $73.8_{1.8}$ </td></tr><tr><td colspan="9">Executor  $\pi_L$ : Qwen3-32B</td></tr><tr><td>No Memory</td><td>None</td><td> $41.5_{0.5}$ </td><td> $12.2_{0.3}$ </td><td>17.0</td><td> $81.4_{1.3}$ </td><td> $72.2_{3.8}$ </td><td> $68.4_{2.0}$ </td><td> $74.0_{1.9}$ </td></tr><tr><td>ReasoningBank</td><td>Qwen3-32B</td><td> $40.4_{0.8}$ </td><td> $11.2_{1.1}$ </td><td>17.9</td><td> $81.1_{9.6}$ </td><td> $75.6_{5.9}$ </td><td> $66.9_{1.2}$ </td><td> $74.9_{2.2}$ </td></tr><tr><td>MemP</td><td>Qwen3-32B</td><td> $30.7_{0.7}$ </td><td> $10.1_{0.6}$ </td><td>17.4</td><td> $82.2_{5.1}$ </td><td> $76.7_{0.0}$ </td><td> $66.5_{2.3}$ </td><td> $75.1_{2.1}$ </td></tr><tr><td>SKILLOS-base</td><td>Qwen3-8B</td><td> $43.4_{0.8}$ </td><td> $12.3_{1.0}$ </td><td>16.8</td><td> $80.0_{3.3}$ </td><td> $75.6_{10.2}$ </td><td> $67.7_{1.5}$ </td><td> $74.7_{3.3}$ </td></tr><tr><td>SKILLOS-gemini</td><td>Gemini-2.5-pro</td><td> $45.2_{1.0}$ </td><td> $13.2_{1.1}$ </td><td>16.6</td><td> $77.8_{6.7}$ </td><td> $74.4_{1.9}$ </td><td> $66.2_{0.6}$ </td><td> $73.2_{2.6}$ </td></tr><tr><td>SKILLOS</td><td>Qwen3-8B</td><td> $49.2_{1.2}$ </td><td> $16.5_{0.6}$ </td><td>15.9</td><td> $85.6_{1.9}$ </td><td> $81.1_{3.3}$ </td><td> $72.4_{3.0}$ </td><td> $79.7_{1.6}$ </td></tr><tr><td colspan="9">Executor  $\pi_L$ : Gemini-2.5-pro</td></tr><tr><td>No Memory</td><td>None</td><td> $48.6_{0.3}$ </td><td> $38.4_{0.5}$ </td><td>19.5</td><td> $85.6_{1.9}$ </td><td> $80.0_{6.7}$ </td><td> $79.9_{1.5}$ </td><td> $81.8_{2.8}$ </td></tr><tr><td>ReasoningBank</td><td>Gemini-2.5-pro</td><td> $50.8_{1.5}$ </td><td> $40.2_{1.3}$ </td><td>19.2</td><td> $85.6_{5.1}$ </td><td> $84.4_{6.7}$ </td><td> $80.4_{2.1}$ </td><td> $83.5_{2.1}$ </td></tr><tr><td>MemP</td><td>Gemini-2.5-pro</td><td> $51.3_{1.2}$ </td><td> $39.8_{1.0}$ </td><td>19.4</td><td> $83.3_{6.9}$ </td><td> $76.7_{5.8}$ </td><td> $81.8_{3.4}$ </td><td> $80.6_{3.2}$ </td></tr><tr><td>SKILLOS-base</td><td>Qwen3-8B</td><td> $52.8_{1.0}$ </td><td> $39.6_{0.8}$ </td><td>19.0</td><td> $87.8_{3.3}$ </td><td> $83.3_{1.9}$ </td><td> $82.8_{2.7}$ </td><td> $84.6_{1.8}$ </td></tr><tr><td>SKILLOS-gemini</td><td>Gemini-2.5-pro</td><td> $54.7_{1.0}$ </td><td> $41.0_{1.2}$ </td><td>17.8</td><td> $90.0_{5.1}$ </td><td> $85.6_{7.7}$ </td><td> $80.7_{5.5}$ </td><td> $85.4_{3.5}$ </td></tr><tr><td>SKILLOS</td><td>Qwen3-8B</td><td> $56.0_{0.7}$ </td><td> $41.3_{0.8}$ </td><td>18.3</td><td> $92.2_{2.4}$ </td><td> $86.7_{3.5}$ </td><td> $86.8_{2.1}$ </td><td> $88.6_{1.5}$ </td></tr></table>

SkillOSはメモリーフリーおよびメモリーベースのベースラインを一貫して上回り、利益が静的なコレクションを維持することからではなく、スキルを管理し進化させることを学習することから来ていることを示す。ALFWorldでは、Qwen3-8Bをエグゼキュータとして、SkillOSは平均成功率を最強のベースラインReasoningBankの55.7から61.2に改善する。同様の傾向はWebShopおよび推論タスクでも観察される。注目すべきことに、我々のRL訓練済み8Bキュレーターは、後者がはるかに強力なフロンティアモデルをキュレーターとして使用しているにもかかわらず、SkillOS-geminiをも上回る。これは、小さなキュレーターを的を絞って訓練することが、生のモデル規模を上回ることを示している。RL訓練がもたらす利益はエグゼキュータの能力とも複合され、SkillOS-baseと比較して、ALFWorldにおいてGemini-2.5-Proで+9.5、Qwen3-8Bで+7.9の絶対改善をもたらす。

**SkillOSはより効率的で、より少ない対話とより低い実行コストを必要とする。** SkillOSの利益は、より長い軌跡ではなくより良い効率を伴う。ALFWorldでは、SkillOSは3つのエグゼキュータで「メモリなし」設定と比較して平均対話ステップを2.2、3.0、3.1削減し、すべてのメモリーベースのベースラインを一貫して上回る。この傾向はWebShopにも及び、SkillOSはより少ない環境対話でより高い成功率を達成する。これらの結果は、学習されたスキルマネージャがエグゼキュータに手続きの近道を識別させ、冗長な探索を回避させることを可能にすることを示している。追加の試行錯誤に頼るのではなく、SkillOSは経験を直接的で実行可能な専門知識に蒸留し、タスク実行を簡素化することでパフォーマンスを改善する。

**利益はエージェント的タスクと推論タスクで異なり、再利用可能なスキルの異なる形態を反映する。** 注目すべき傾向は、SkillOSの利益がシングルターンの推論タスクよりもマルチターンのエージェント的ベンチマークで一般により大きいことである。我々は、この差が再利用可能なスキルがタスクタイプ間でどのように現れるかから生じると仮説を立てる。エージェント的タスクは、行動順序、探索戦略、回復行動、環境固有の制約などの手続き的規則性を自然に露呈し、これらはタスクストリーム間で繰り返し合成され洗練される。推論タスクもスキルキュレーションから利益を得るが、その再利用可能な知識は、直接再利用可能な行動手順としてではなく、分解ヒューリスティクス、制約定式化、検証パターンなど、より抽象的なレベルで現れることが多い。その結果、SkillOSは推論パフォーマンスをも改善するが、利益は典型的にエージェント的ベンチマークで観察されるものよりも小さい。異なるタスクのためにキュレーションされたスキルを示すケーススタディを図17で提供する。

![](images/792d815216275f1afe3df5dec895307ebf166d584751feff77ca8c507127af93.jpg)

<details>
<summary>heatmap</summary>

(a) Executor: Qwen3-8B
| Training Task | ALFWorld | Reasoning | WebShop |
| :--- | :--- | :--- | :--- |
| WebShop | +2.4 | -1.2 | +7.3 |
| Reasoning | -0.7 | +4.2 | +4.5 |
| ALFWorld | +13.3 | +0.7 | +3.6 |
| No Memory | 47.9 | 69.6 | 33.3 |
</details>

![](images/64a1581b2f639c729a24051e1d0e921168d070d4549641d27ea04e8dc36870c4.jpg)

<details>
<summary>heatmap</summary>

(b) Executor: Qwen3-32B
| Testing Task | ALFWorld | Reasoning | WebShop |
| :--- | :--- | :--- | :--- |
| WebShop | +3.1 | -2.8 | +7.7 |
| Reasoning | +5.9 | +5.7 | -1.2 |
| ALFWorld | +14.1 | +2.5 | +6.7 |
| No Memory | 54.5 | 74.0 | 41.5 |
</details>

![](images/ce994d8cf9acf7321a9d5f15478eca171bbe3ddd2fd75b13ea6516cdaa528778.jpg)

<details>
<summary>heatmap</summary>

(c) Executor: Gemini-2.5-Pro
| Testing Task | ALFWorld | Reasoning | WebShop |
| :--- | :--- | :--- | :--- |
| WebShop | +2.9 | +0.3 | +7.4 |
| Reasoning | +7.2 | +6.8 | +0.7 |
| ALFWorld | +13.8 | +1.7 | +5.3 |
| No Memory | 66.4 | 81.8 | 48.6 |
</details>

図3 | SkillOSの(a) Qwen3-8B、(b) Qwen3-32B、(c) Gemini-2.5-Proを凍結エグゼキュータとした場合のクロスタスク汎化結果。SkillOSは一貫したパフォーマンス改善をもたらす。学習されたスキルキュレーターは特に良好に汎化する。我々は、ベースラインからの相対改善を最小から最大の順にプロットしている。

# 4.3. SkillOSの汎化

**SkillOSは転移可能で、異なるエージェントエグゼキュータに対して有効である。** 訓練中、エグゼキュータとしてQwen3-8Bを使用する。訓練で見られなかったエグゼキュータに対してSkillOSが改善をもたらすかをテストするため、訓練済みスキルキュレーターを異なるエグゼキュータと組み合わせる。表1および表2に示すように、SkillOSは、オープンソースモデル（Qwen3-8B、Qwen3-32B）からフロンティアモデル（Gemini-2.5-Pro）まで、ベンチマーク全体で幅広い凍結エグゼキュータを一貫して改善する。ALFWorldでは、Qwen3-8Bの平均成功率を47.9から61.2に、Gemini-2.5-Proを66.4から80.2に引き上げ、様々な能力のエグゼキュータとの互換性を示す。注目すべきことに、Gemini-2.5-Proを直接キュレーターとして使用すること（SkillOS-gemini）は、特に小さなQwen3-8Bエグゼキュータと組み合わせた場合に、我々の訓練済みキュレーターより劣る。これは、キュレーターとエグゼキュータの不一致を強調する：強力な推論能力だけでは効果的なスキルキュレーションを保証せず、フロンティア生成のスキルはエグゼキュータの能力や使用パターンと不整合である可能性がある。対照的に、SkillOSはRLを通じてエグゼキュータベースのキュレーション行動を学習し、下流のエージェントによりよく適合するスキルを生成する。

**SkillOSは異なるタスクドメインに汎化された場合に一貫したパフォーマンス改善をもたらす。** 図3は、SkillOSによって学習されたスキルキュレーターが異なるタスク間で良好に転移することを示す。同じタスクで訓練・テストすることが最も大きな利益をもたらすことが多いが、ほとんどの非対角エントリは依然としてベースラインに対するパフォーマンス改善をもたらし、SkillOSがタスク固有のヒューリスティクスを超えた再利用可能なスキルを捉えていることを示す。具体的には、推論タスクから学習されたスキルキュレーター $\pi_S$ は、分解、検証、適応的計画など、より抽象的で高レベルの戦略を含むため、2つのエージェント的タスクに特に良好に転移する。これらは設定全体で広く有用である。対照的に、WebShopやALFWorldから学習されたスキルは、環境固有の知識により結びついており、タスク間で転移しにくい。

# 5. 分析

パフォーマンスを超えて、設計選択、キュレーターの行動とSkillRepoのコンテンツの進化、タスクの成功におけるキュレーションされたスキルの役割に焦点を当てて、SkillOSがなぜ機能するかを分析する。追加の分析は付録Cに含まれる。

**アブレーション研究。** 我々はSkillOSの2つのコンポーネントをアブレーションする：(i)式1の補助報酬、および(ii)§3.2.1のグループ化されたタスクストリーム。実験はALFWorldで行われ、Qwen3-8Bがキュレーターとエグゼキュータの両方として使用される。表3に示すように、いずれかの報酬コンポーネントを削除するとパフォーマンスが低下する。コンテンツ品質報酬がない場合、成功率は61.2から58.6に低下し、パイプラインシステムでスキル更新を導くための中間監視の重要性を示している。圧縮報酬を削除すると、

表3 | ALFWorldデータセットでの報酬設計のアブレーション結果。

<table><tr><td>Methods</td><td>Avg. SR</td><td>Steps</td></tr><tr><td>SKILLOS-GRPO</td><td>61.2</td><td>18.9</td></tr><tr><td>w/o  $r^{cnt}$ </td><td>58.6</td><td>20.1</td></tr><tr><td>w/o  $r^{comp}$ </td><td>60.0</td><td>19.3</td></tr><tr><td>w/o grouping</td><td>57.3</td><td>20.6</td></tr></table>

より小さいが一貫した低下が見られ、簡潔なリポジトリがエグゼキュータにとって使いやすいことを示唆する。最も重要な低下はランダムなタスクシーケンス（w/o grouping）を使用することから来ており、成功率を57.3に下げる。これは、グループ化されたタスクストリームでの訓練の重要性を強調する。そこではキュレーション決定が関連する将来のタスクへの下流影響から学習される。

**スキルキュレーターの行動。** 訓練中にスキルキュレーターの行動がどのように進化するかをよりよく理解するため、異なる訓練ステップでのロールアウトから3つのスキル操作の分布を分析する：insert\_skill、update\_skill、delete\_skill。図4は各操作の割合をプロットしている。訓練の初期段階では、insertが圧倒的に支配的で、モデルが主に経験から蒸留された新しい知識でスキルリポジトリを埋めることに焦点を当てていることを示している。しかし、訓練が進むにつれて、updateの頻度が増し、insertは着実に減少する。これは、スキルキュレーターが単純なスキルの拡張から既存スキルの洗練へと徐々に移行することを示唆する。一方、deleteは訓練を通じてわずかに増加する傾向はあるものの、比較的小さな割合を維持しており、SkillRepoの簡潔さに対する報酬の有効性を示している。代わりに、適応の支配的な形式は以前に獲得したスキルを修正し統合することである。

![](images/f13fcedb9f0ec50c2adf13996680a0ea532a67a868d3ab4ce31284b05e6cba00.jpg)

<details>
<summary>line</summary>

| Training Steps | delete | update | insert |
| -------------- | ------ | ------ | ------ |
| 1              | 5      | 15     | 80     |
| 6              | 5      | 15     | 80     |
| 11             | 5      | 15     | 80     |
| 16             | 5      | 15     | 80     |
| 21             | 5      | 15     | 80     |
| 26             | 5      | 15     | 80     |
| 31             | 5      | 15     | 75     |
| 36             | 5      | 20     | 70     |
| 41             | 5      | 25     | 65     |
| 46             | 5      | 30     | 60     |
</details>

図4 | 訓練中のスキル操作に関するスキルキュレーターの行動。

![](images/2423ec0dc28cca894e67ad52acba6d9da0ac4d8f05da6a05e6086f8f3d06d3b0.jpg)

<details>
<summary>bar_stacked</summary>

| Training Steps | # Advanced Guidance; # Tips.. | # Enhancement; # Optimized | # Additional Steps; # New ... | # Special Considerations; ... | # Retry Logic; # Alternative ... | Guidance/tip/recommendation |
| -------------- | ------------------------------ | -------------------------- | ----------------------------- | ----------------------------- | -------------------------------- | --------------------------- |
| 0              | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 5              | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 10             | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 15             | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 20             | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 25             | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 30             | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 35             | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 40             | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 45             | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
| 50             | 0                              | 0                          | 0                             | 0                             | 0                                | 0                           |
</details>

(a) 新しいMarkdownセクションの出現

![](images/792cb7a69e33f4fab412554e2b49fdcb5ead489e055d896c1c87d6d2892ca32a.jpg)

<details>
<summary>area</summary>

| Training Steps | Task-object specific | Generic action | Meta strategy | Other | Alternative | Systematic search | Failure recovery |
| -------------- | -------------------- | --------------- | ------------- | ----- | ----------- | ----------------- | ---------------- |
| 0              | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 5              | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 10             | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 15             | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 20             | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 25             | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 30             | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 35             | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 40             | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 45             | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
| 50             | 0                    | 0               | 0             | 0     | 0           | 0                 | 0                |
</details>

(b) メタ戦略スキルの出現
図5 | RL訓練下でキュレーションされたスキルの進化ダイナミクス。

**スキル進化ダイナミクス。** 集約パフォーマンスを超えて、RL訓練中にスキルリポジトリがどのように進化するかを調べる。我々は2つの創発現象に焦点を当てる：(i)個々のスキル内の新しいMarkdownセクション、および(ii)タスク全体で再利用可能な原則を捉える高次のメタスキル。図5(a)は、訓練の初期段階でキュレーターが追加のガイダンス、ヒント、推奨事項などの一般的なセクションを導入する傾向があることを示しており、これはしばしばスキルを冗長にするだけで運用価値を実質的に改善しない。訓練が進むにつれて、これらの追加は障害処理ロジックや、デフォルトのワークフローから逸脱するタイミングを指定する条件分岐などの、より実行可能な構造へとシフトする。これは、RLが徐々にキュレーターを表面的な強化から実行指向のスキル洗練へと導くことを示唆する。図5(b)はさらに、進化が個々のスキル内だけでなく、リポジトリのグローバルな組織でも発生することを示している。初期のリポジトリは狭いタスク固有のスキルが支配的である一方、後のリポジトリは検証、フォールバック計画、システム検索、戦略調整をカバーする、より多様なメタ戦略スキルのセットを含む。これは、学習されたキュレーターが単にスキルを蓄積するのではなく、リポジトリの戦略空間を段階的に拡大し、それを孤立したタスクローカルな手続きから、より構成的なクロスタスク制御知識へとシフトさせることを示している。

**スキル使用の帰属。** SkillOSの利益が進化したスキルから来るかどうかをよりよく理解するため、評価中にスキルがどのように使用されるかを分析する。我々は4つの補完的指標を考慮する：(i)スキル使用率、すなわちエージェントが少なくとも1つのスキルを呼び出す例の割合；(ii)成功的スキル使用率、すなわちスキルを使用する例における成功率；(iii)スキルカバレッジ、すなわち実際に使用されるスキルコレクションの割合；(iv)例ごとに使用される平均スキル数、これはスキル依存度を測定する。図6はALFWorldの結果を報告する。ベースラインと比較して、SkillOSはすべての評価例でスキルを呼び出し、より高い成功率を達成し、進化したスキルが直接タスク解決に貢献していることを示す。また、SkillOSによってキュレーションされたスキルのより大きな割合が使用され、RL訓練がキュレーションされたSkillRepoの全体的な有用性を改善することを示している。一方、SkillOSは例ごとにより少ないスキルを使用し、利益がより多くのスキルコンテキストではなく、より正確なスキル選択から来ていることを示唆する。

![](images/a9b794416e5d7704fb30e07c775f93702698f06f451c86c87c03b14f1f827c15.jpg)

<details>
<summary>bar</summary>

| Category of Skill Utilization Metrics | SkillOS-base | SkillOS |
| ------------------------------------ | ------------ | ------- |
| (i)                                  | 87.9         | 100.0   |
| (ii)                                 | 53.6         | 61.2    |
| (iii)                                | 72.9         | 88.6    |
| (iv)                                 | 2.24         | 1.95    |
</details>

図6 | ALFWorldでのスキル利用統計の比較。

# 6. 結論

我々は、自己進化エージェントにおけるスキルキュレーションを学習するためのRLトレーニングレシピであるSkillOSを提示した。スキルキュレーターをエージェントエグゼキュータから分離することで、SkillOSは基礎となるエグゼキュータを再訓練することなく、モジュラーなスキルキュレーションを可能にする。グループ化されたタスクストリームとエグゼキュータベースの報酬を通じて、SkillOSは将来のタスクへの下流影響によってキュレーション決定を最適化する。多様なベンチマークおよびLLMバックボーン全体で、SkillOSはパフォーマンスと効率の両方を一貫して改善する。さらなる分析により、訓練されたスキルキュレーションがフロンティアモデルのゼロショットキュレーション能力を上回り、設定全体で汎化できることが示され、モジュラーで訓練されたスキルキュレーションが経験から自己進化するエージェントへの実用的な道筋であることを強調する。

# 7. 謝辞

論文準備中の貴重なフィードバックを提供してくれたZilin Xiao、I-Hung Hsu、Zexue He、およびGoogle Cloud AI Researchのメンバーに感謝する。SiruはMolecule Maker Lab Institute（NSFのAward No. 2019897に支援されたAI Research Institutesプログラム）の支援を受けた。

# 参考文献

S. Alzubi, N. Provenzano, J. Bingham, W. Chen, and T. Vu. Evoskill: Automated skill discovery for multi-agent systems, 2026. URL https://arxiv.org/abs/2603.02766.

Anthropic. Agent skills, 2025a. URL https://platform.claude.com/docs/en/agents-and-tools/ agent-skills/overview. Claude API Docs. Accessed: 2026-04-01.   
Anthropic. Skills. https://github.com/anthropics/skills, 2025b.   
J. Fang, Y. Peng, X. Zhang, Y. Wang, X. Yi, G. Zhang, Y. Xu, B. Wu, S. Liu, Z. Li, et al. A comprehensive survey of self-evolving ai agents: A new paradigm bridging foundation models and lifelong agentic systems. ArXiv preprint, abs/2508.07407, 2025a. URL https://arxiv.org/abs/2508.07407.   
R. Fang, Y. Liang, X. Wang, J. Wu, S. Qiao, P. Xie, F. Huang, H. Chen, and N. Zhang. Memp: Exploring agent procedural memory. ArXiv preprint, abs/2508.06433, 2025b. URL https://arxiv.org/abs/ 2508.06433.   
L. Feng, Z. Xue, T. Liu, and B. An. Group-in-group policy optimization for llm agent training. ArXiv preprint, abs/2505.10978, 2025. URL https://arxiv.org/abs/2505.10978.   
H.-a. Gao, J. Geng, W. Hua, M. Hu, X. Juan, H. Liu, S. Liu, J. Qiu, X. Qi, Y. Wu, et al. A survey of self-evolving agents: What, when, how, and where to evolve on the path to artificial super intelligence. ArXiv preprint, abs/2507.21046, 2025. URL https://arxiv.org/abs/2507.21046.   
D. Guo, D. Yang, H. Zhang, J. Song, P. Wang, Q. Zhu, R. Xu, R. Zhang, S. Ma, X. Bi, et al. Deepseek-r1: Incentivizing reasoning capability in llms via reinforcement learning. ArXiv preprint, abs/2501.12948, 2025. URL https://arxiv.org/abs/2501.12948.   
Z. He, T. Liang, J. Xu, Q. Liu, X. Chen, Y. Wang, L. Song, D. Yu, Z. Liang, W. Wang, Z. Zhang, R. Wang, Z. Tu, H. Mi, and D. Yu. Deepmath-103k: A large-scale, challenging, decontaminated, and verifiable mathematical dataset for advancing reasoning. In The Fourteenth International Conference on Learning Representations, 2026a. URL https://openreview.net/forum?id=kHB5Te5IWm.   
Z. He, Y. Wang, C. Zhi, Y. Hu, T.-P. Chen, L. Yin, Z. Chen, T. A. Wu, S. Ouyang, Z. Wang, et al. Memoryarena: Benchmarking agent memory in interdependent multi-session agentic tasks. ArXiv preprint, abs/2602.16313, 2026b. URL https://arxiv.org/abs/2602.16313.   
M. Ho, C. Si, Z. Feng, F. Yu, Y. Yang, Z. Liu, Z. Hu, and L. Qin. Arcmemo: Abstract reasoning composition with lifelong LLM memory. ArXiv preprint, abs/2509.04439, 2025. URL https: //arxiv.org/abs/2509.04439.   
Y. Hu, S. Liu, Y. Yue, G. Zhang, B. Liu, F. Zhu, J. Lin, H. Guo, S. Dou, Z. Xi, et al. Memory in the age of ai agents. ArXiv preprint, abs/2512.13564, 2025. URL https://arxiv.org/abs/2512.13564.   
T. Huang, K. Basu, I. Abdelaziz, P. Kapanipathi, J. May, and M. Chen. R2D2: Remembering, replaying and dynamic decision making with a reflective agentic memory. In W. Che, J. Nabende, E. Shutova, and M. T. Pilehvar, editors, Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 30318–30330, Vienna, Austria, 2025. Association for Computational Linguistics. ISBN 979-8-89176-251-0. doi: 10.18653/v1/2025.acl-long.1464. URL https://aclanthology.org/2025.acl-long.1464/.   
W.-C. Huang, W. Zhang, Y. Liang, Y. Bei, Y. Chen, T. Feng, X. Pan, Z. Tan, Y. Wang, T. Wei, et al. Rethinking memory mechanisms of foundation agents in the second half. ArXiv preprint, abs/2602.06052, 2026. URL https://arxiv.org/abs/2602.06052.   
M. A. Islam, M. E. Ali, and M. R. Parvez. MapCoder: Multi-agent code generation for competitive problem solving. In L.-W. Ku, A. Martins, and V. Srikumar, editors, Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 4912–4944,

Bangkok, Thailand, 2024. Association for Computational Linguistics. doi: 10.18653/v1/2024. acl-long.269. URL https://aclanthology.org/2024.acl-long.269/.   
N. Kim, K. T.-i. Ong, Y. Hwang, M. Kang, I. Jihn, G. Kim, M. Kim, and J. Yeo. PRINCIPLES: Synthetic strategy memory for proactive dialogue agents. In C. Christodoulopoulos, T. Chakraborty, C. Rose, and V. Peng, editors, Findings of the Association for Computational Linguistics: EMNLP 2025, pages 21329–21368, Suzhou, China, 2025. Association for Computational Linguistics. ISBN 979-8- 89176-335-7. doi: 10.18653/v1/2025.findings-emnlp.1164. URL https://aclanthology.org/ 2025.findings-emnlp.1164/.   
S. Kuroki, T. Nakamura, T. Akiba, and Y. Tang. Agent skill acquisition for large language models via cycleQD. In The Thirteenth International Conference on Learning Representations, 2025. URL https://openreview.net/forum?id=Kvdh12wGC0.   
X. Li, W. Chen, Y. Liu, S. Zheng, X. Chen, Y. He, Y. Li, B. You, H. Shen, J. Sun, S. Wang, Q. Zeng, D. Wang, X. Zhao, Y. Wang, R. B. Chaim, Z. Di, Y. Gao, J. He, Y. He, L. Jing, L. Kong, X. Lan, J. Li, S. Li, Y. Li, Y. Lin, X. Liu, X. Liu, H. Lyu, Z. Ma, B. Wang, R. Wang, T. Wang, W. Ye, Y. Zhang, H. Xing, Y. Xue, S. Dillmann, and H. Lee. Skillsbench: Benchmarking how well agent skills work across diverse tasks. ArXiv preprint, abs/2602.12670, 2026a. URL https://arxiv.org/abs/2602.12670.   
Y. Li, R. Miao, Z. Qi, and T. Lan. Arise: Agent reasoning with intrinsic skill evolution in hierarchical reinforcement learning. ArXiv preprint, abs/2603.16060, 2026b. URL https://arxiv.org/abs/ 2603.16060.   
Y. Liang, R. Zhong, H. Xu, C. Jiang, Y. Zhong, R. Fang, J.-C. Gu, S. Deng, Y. Yao, M. Wang, et al. Skillnet: Create, evaluate, and connect ai skills. ArXiv preprint, abs/2603.04448, 2026. URL https://arxiv.org/abs/2603.04448.   
G. Ling, S. Zhong, and R. Huang. Agent skills: A data-driven analysis of claude skills for extending large language model functionality. ArXiv preprint, abs/2602.08004, 2026. URL https://arxiv. org/abs/2602.08004.   
S. Ouyang, J. Yan, I.-H. Hsu, Y. Chen, K. Jiang, Z. Wang, R. Han, L. Le, S. Daruki, X. Tang, V. Tirumalashetty, G. Lee, M. Rofouei, H. Lin, J. Han, C.-Y. Lee, and T. Pfister. Reasoningbank: Scaling agent self-evolving with reasoning memory. In The Fourteenth International Conference on Learning Representations, 2026. URL https://openreview.net/forum?id=jL7fwchScm.   
J. Qiu, X. Qi, T. Zhang, X. Juan, J. Guo, Y. Lu, Y. Wang, Z. Yao, Q. Ren, X. Jiang, et al. Alita: Generalist agent enabling scalable agentic reasoning with minimal predefinition and maximal self-evolution. ArXiv preprint, abs/2505.20286, 2025. URL https://arxiv.org/abs/2505.20286.   
N. Reimers and I. Gurevych. Sentence-BERT: Sentence embeddings using Siamese BERT-networks. In K. Inui, J. Jiang, V. Ng, and X. Wan, editors, Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (EMNLP-IJCNLP), pages 3982–3992, Hong Kong, China, 2019. Association for Computational Linguistics. doi: 10.18653/v1/D19-1410. URL https://aclanthology.org/ D19-1410.   
D. Rein, B. L. Hou, A. C. Stickland, J. Petty, R. Y. Pang, J. Dirani, J. Michael, and S. R. Bowman. GPQA: A graduate-level google-proof q&a benchmark. In First Conference on Language Modeling, 2024. URL https://openreview.net/forum?id=Ti67584b98.   
S. Robertson and H. Zaragoza. The probabilistic relevance framework: BM25 and beyond, volume 4. Now Publishers Inc, 2009.

Z. Shao, P. Wang, Q. Zhu, R. Xu, J. Song, M. Zhang, Y. K. Li, Y. Wu, and D. Guo. Deepseekmath: Pushing the limits of mathematical reasoning in open language models. ArXiv preprint, abs/2402.03300, 2024. URL https://arxiv.org/abs/2402.03300.   
M. Shen, K. Zha, Z. He, Z.-W. Hong, S. Ouyang, J. J. Ryu, P. Sattigeri, S. Diggavi, and G. Wornell. Decocted experience improves test-time inference in llm agents. ArXiv preprint, abs/2604.04373, 2026. URL https://arxiv.org/abs/2604.04373.   
G. Sheng, C. Zhang, Z. Ye, X. Wu, W. Zhang, R. Zhang, Y. Peng, H. Lin, and C. Wu. Hybridflow: A flexible and efficient rlhf framework. arXiv preprint arXiv: 2409.19256, 2024.   
M. Shridhar, X. Yuan, M. Côté, Y. Bisk, A. Trischler, and M. J. Hausknecht. Alfworld: Aligning text and embodied environments for interactive learning. In 9th International Conference on Learning Representations, ICLR 2021, Virtual Event, Austria, May 3-7, 2021. OpenReview.net, 2021. URL https://openreview.net/forum?id=0IOX0YcCdTn.   
X. Tang, T. Qin, T. Peng, Z. Zhou, D. Shao, T. Du, X. Wei, P. Xia, F. Wu, H. Zhu, G. Zhang, J. Liu, X. Wang, S. Hong, C. Wu, H. Cheng, C. Wang, and W. Zhou. Agent KB: leveraging cross-domain experience for agentic problem solving. ArXiv preprint, abs/2507.06229, 2025. URL https: //arxiv.org/abs/2507.06229.   
G. Team. Gemini 2.5: Pushing the frontier with advanced reasoning, multimodality, long context, and next generation agentic capabilities. ArXiv preprint, abs/2507.06261, 2025a. URL https: //arxiv.org/abs/2507.06261.   
Q. Team. Qwen3 technical report. ArXiv preprint, abs/2505.09388, 2025b. URL https://arxiv.org/ abs/2505.09388.   
S. Tu, C. Xu, Q. Zhang, Y. Zhang, X. Lan, L. Li, and D. Zhao. Dynamic dual-granularity skill bank for agentic rl. ArXiv preprint, abs/2603.28716, 2026. URL https://arxiv.org/abs/2603.28716.   
J. Wang, Q. Yan, Y. Wang, Y. Tian, S. S. Mishra, Z. Xu, M. Gandhi, P. Xu, and L. L. Cheong. Reinforcement learning for self-improving agent with skill library. ArXiv preprint, abs/2512.17102, 2025a. URL https://arxiv.org/abs/2512.17102.   
L. Wang, C. Ma, X. Feng, Z. Zhang, H. Yang, J. Zhang, Z. Chen, J. Tang, X. Chen, Y. Lin, W. X. Zhao, Z. Wei, and J. Wen. A survey on large language model based autonomous agents. Frontiers Comput. Sci., 18(6):186345, 2024. doi: 10.1007/S11704-024-40231-1. URL https://doi.org/10.1007/ s11704-024-40231-1.   
Y. Wang, R. Takanobu, Z. Liang, Y. Mao, Y. Hu, J. McAuley, and X. Wu. Mem-{\alpha}: Learning memory construction via reinforcement learning. ArXiv preprint, abs/2509.25911, 2025b. URL https://arxiv.org/abs/2509.25911.   
Z. Z. Wang, A. Gandhi, G. Neubig, and D. Fried. Inducing programmatic skills for agentic tasks. In Second Conference on Language Modeling, 2025c. URL https://openreview.net/forum?id= lsAY6fWsog.   
Z. Z. Wang, J. Mao, D. Fried, and G. Neubig. Agent workflow memory. In Forty-second International Conference on Machine Learning, 2025d. URL https://openreview.net/forum?id=NTAhi2JEEE.   
J. Wei, X. Wang, D. Schuurmans, M. Bosma, B. Ichter, F. Xia, E. H. Chi, Q. V. Le, and D. Zhou. Chain-of-thought prompting elicits reasoning in large language models. In S. Koyejo, S. Mohamed, A. Agarwal, D. Belgrave, K. Cho, and A. Oh, editors, Advances in Neural Information Processing

Systems 35: Annual Conference on Neural Information Processing Systems 2022, NeurIPS 2022, New Orleans, LA, USA, November 28 - December 9, 2022, 2022a. URL http://papers.nips.cc/paper\_ files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract-Conference.html.   
J. Wei, X. Wang, D. Schuurmans, M. Bosma, B. Ichter, F. Xia, E. H. Chi, Q. V. Le, and D. Zhou. Chain-of-thought prompting elicits reasoning in large language models. In S. Koyejo, S. Mohamed, A. Agarwal, D. Belgrave, K. Cho, and A. Oh, editors, Advances in Neural Information Processing Systems 35: Annual Conference on Neural Information Processing Systems 2022, NeurIPS 2022, New Orleans, LA, USA, November 28 - December 9, 2022, 2022b. URL http://papers.nips.cc/paper\_ files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract-Conference.html.   
T. Wei, N. Sachdeva, B. Coleman, Z. He, Y. Bei, X. Ning, M. Ai, Y. Li, J. He, E. H. Chi, et al. Evomemory: Benchmarking llm agent test-time learning with self-evolving memory. ArXiv preprint, abs/2511.20857, 2025. URL https://arxiv.org/abs/2511.20857.   
C. Wu, Z. R. Tam, C. Lin, Y. Chen, and H. Lee. Streambench: Towards benchmarking continuous improvement of language agents. In A. Globersons, L. Mackey, D. Belgrave, A. Fan, U. Paquet, J. M. Tomczak, and C. Zhang, editors, Advances in Neural Information Processing Systems 38: Annual Conference on Neural Information Processing Systems 2024, NeurIPS 2024, Vancouver, BC, Canada, December 10 - 15, 2024, 2024. URL http://papers.nips.cc/paper\_files/paper/2024/ hash/c189915371c4474fe9789be3728113fc-Abstract-Datasets\_and\_Benchmarks\_Track.html.   
W. Wu, K. Zhou, R. Yuan, V. Yu, S. Wang, Z. Hu, and B. Huang. Auto-scaling continuous memory for gui agent. ArXiv preprint, abs/2510.09038, 2025a. URL https://arxiv.org/abs/2510.09038.   
Y. Wu, S. Liang, C. Zhang, Y. Wang, Y. Zhang, H. Guo, R. Tang, and Y. Liu. From human memory to ai memory: A survey on memory mechanisms in the era of llms. ArXiv preprint, abs/2504.15965, 2025b. URL https://arxiv.org/abs/2504.15965.   
P. Xia, J. Chen, H. Wang, J. Liu, K. Zeng, Y. Wang, S. Han, Y. Zhou, X. Zhao, H. Chen, et al. Skillrl: Evolving agents via recursive skill-augmented reinforcement learning. ArXiv preprint, abs/2602.08234, 2026. URL https://arxiv.org/abs/2602.08234.   
W. Xu, Z. Liang, K. Mei, H. Gao, J. Tan, and Y. Zhang. A-mem: Agentic memory for LLM agents. In The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025. URL https://openreview.net/forum?id=FiM0M8gcct.   
S. Yan, X. Yang, Z. Huang, E. Nie, Z. Ding, Z. Li, X. Ma, H. Schütze, V. Tresp, and Y. Ma. Memory-r1: Enhancing large language model agents to manage and utilize memories via reinforcement learning. ArXiv preprint, abs/2508.19828, 2025. URL https://arxiv.org/abs/2508.19828.   
L. Yang, Z. Yu, T. Zhang, S. Cao, M. Xu, W. Zhang, J. E. Gonzalez, and B. Cui. Buffer of thoughts: Thought-augmented reasoning with large language models. In A. Globersons, L. Mackey, D. Belgrave, A. Fan, U. Paquet, J. M. Tomczak, and C. Zhang, editors, Advances in Neural Information Processing Systems 38: Annual Conference on Neural Information Processing Systems 2024, NeurIPS 2024, Vancouver, BC, Canada, December 10 - 15, 2024, 2024. URL http://papers.nips.cc/paper\_files/ paper/2024/hash/cde328b7bf6358f5ebb91fe9c539745e-Abstract-Conference.html.   
Y. Yang, J. Li, Q. Pan, B. Zhan, Y. Cai, L. Du, J. Zhou, K. Chen, Q. Chen, X. Li, B. Zhang, and L. He. Autoskill: Experience-driven lifelong learning via skill self-evolution. ArXiv preprint, abs/2603.01145, 2026. URL https://arxiv.org/abs/2603.01145.

S. Yao, H. Chen, J. Yang, and K. Narasimhan. Webshop: Towards scalable real-world web interaction with grounded language agents. In S. Koyejo, S. Mohamed, A. Agarwal, D. Belgrave, K. Cho, and A. Oh, editors, Advances in Neural Information Processing Systems 35: Annual Conference on Neural Information Processing Systems 2022, NeurIPS 2022, New Orleans, LA, USA, November 28 - December 9, 2022, 2022. URL http://papers.nips.cc/paper\_files/paper/2022/hash/ 82ad13ec01f9fe44c01cb91814fd7b8c-Abstract-Conference.html.   
S. Yao, J. Zhao, D. Yu, N. Du, I. Shafran, K. R. Narasimhan, and Y. Cao. React: Synergizing reasoning and acting in language models. In The Eleventh International Conference on Learning Representations, ICLR 2023, Kigali, Rwanda, May 1-5, 2023. OpenReview.net, 2023. URL https://openreview.net/ pdf?id=WE\_vluYUL-X.   
Y. Ye, H. Jiang, F. Jiang, T. Lan, Y. Du, B. Fu, X. Shi, Q. Jia, L. Wang, and W. Luo. UMEM: unified memory extraction and management framework for generalizable memory. ArXiv preprint, abs/2602.10652, 2026. URL https://arxiv.org/abs/2602.10652.   
H. Yu, T. Chen, J. Feng, J. Chen, W. Dai, Q. Yu, Y.-Q. Zhang, W.-Y. Ma, J. Liu, M. Wang, and H. Zhou. Memagent: Reshaping long-context LLM with multi-conv RL-based memory agent. In The Fourteenth International Conference on Learning Representations, 2026. URL https://openreview.net/forum? id=k5nIOvYGCL.   
C. Zhang, Y. Jian, Z. Ouyang, and S. Vosoughi. Working memory identifies reasoning limits in language models. In Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing, pages 16896–16922, 2024.   
H. Zhang, Q. Long, J. Bao, T. Feng, W. Zhang, H. Yue, and W. Wang. Memskill: Learning and evolving memory skills for self-evolving agents. ArXiv preprint, abs/2602.02474, 2026a. URL https://arxiv.org/abs/2602.02474.   
S. Zhang, J. Wang, R. Zhou, J. Liao, Y. Feng, Z. Li, Y. Zheng, W. Zhang, Y. Wen, Z. Li, et al. Memrl: Self-evolving agents via runtime reinforcement learning on episodic memory. ArXiv preprint, abs/2601.03192, 2026b. URL https://arxiv.org/abs/2601.03192.   
Y. Zhang, J. Shu, Y. Ma, X. Lin, S. Wu, and J. Sang. Memory as action: Autonomous context curation for long-horizon agentic tasks. ArXiv preprint, abs/2510.12635, 2025a. URL https: //arxiv.org/abs/2510.12635.   
Z. Zhang, Q. Dai, R. Li, X. Bo, X. Chen, and Z. Dong. Learn to memorize: Optimizing llm-based agents with adaptive memory framework. ArXiv preprint, abs/2508.16629, 2025b. URL https: //arxiv.org/abs/2508.16629.   
A. Zhao, D. Huang, Q. Xu, M. Lin, Y. Liu, and G. Huang. Expel: LLM agents are experiential learners. In M. J. Wooldridge, J. G. Dy, and S. Natarajan, editors, Thirty-Eighth AAAI Conference on Artificial Intelligence, AAAI 2024, Thirty-Sixth Conference on Innovative Applications of Artificial Intelligence, IAAI 2024, Fourteenth Symposium on Educational Advances in Artificial Intelligence, EAAI 2014, February 20-27, 2024, Vancouver, Canada, pages 19632–19642. AAAI Press, 2024. doi: 10.1609/AAAI.V38I17.29936. URL https://doi.org/10.1609/aaai.v38i17.29936.   
B. Zheng, M. Y. Fatemi, X. Jin, Z. Z. Wang, A. Gandhi, Y. Song, Y. Gu, J. Srinivasa, G. Liu, G. Neubig, and Y. Su. Skillweaver: Web agents can self-improve by discovering and honing skills. ArXiv preprint, abs/2504.07079, 2025. URL https://arxiv.org/abs/2504.07079.

L. Zheng, R. Wang, X. Wang, and B. An. Synapse: Trajectory-as-exemplar prompting with memory for computer control. In The Twelfth International Conference on Learning Representations, ICLR 2024, Vienna, Austria, May 7-11, 2024. OpenReview.net, 2024. URL https://openreview.net/forum? id=Pc8AU1aF5e.   
H. Zhou, Y. Chen, S. Guo, X. Yan, K. H. Lee, Z. Wang, K. Y. Lee, G. Zhang, K. Shao, L. Yang, and J. Wang. Memento: Fine-tuning LLM agents without fine-tuning llms. ArXiv preprint, abs/2508.16153, 2025. URL https://arxiv.org/abs/2508.16153.   
Z. Zhou, A. Qu, Z. Wu, S. Kim, A. Prakash, D. Rus, B. K. H. Low, and P. P. Liang. MEM1: Learning to synergize memory and reasoning for efficient long-horizon agents. In The Fourteenth International Conference on Learning Representations, 2026. URL https://openreview.net/forum?id=XY8AaxDSLb.

# 付録の目次

# A プロンプト 19

A.1 スキルキュレーターのプロンプト 19   
A.2 エージェントエグゼキュータのプロンプト 19   
A.3 訓練中に使用されるプロンプト 20   
A.4 正しさシグナルを取得するためのLLM-as-a-Judgeのプロンプト 21

# B 実装の詳細 21

B.1 ハイパーパラメータ 21   
B.2 訓練インスタンスのグルーピング 21   
B.2.1 ステージ1：潜在属性の注釈 22   
B.2.2 ステージ2：グループ構築 22

B.3 実験設定 25

B.3.1 データセット 25   
B.3.2 ベースライン 27   
B.3.3 評価指標 27

# C 追加の分析 28

C.1 Gemini-3.1-Flash-Liteでの結果 28   
C.2 ケーススタディ 29

# D 限界 30

# E 将来の研究方向 32

# F LLMの使用 33

# A. プロンプト

本節では、フレームワークの異なるフェーズおよびコンポーネントにおいて使用されるプロンプトテンプレートの全文を提供する。

# A.1. スキルキュレーターのプロンプト

以下のプロンプトテンプレートは、訓練プロセス中のスキルキュレーターへの入力を示す。

<table><tr><td>System Instruction</td></tr><tr><td># Role
You are an expert with a sophisticated skills curator. Our overall goal is to accomplish agent tasks. Your primary task is to convert past experiences of agent task execution into reusable, general skills, so that they can benefit and inspire future tasks.</td></tr><tr><td># Input Data
1. Task Description: The task to be accomplished.
2. Past Skills: A list of previously stored relevant skills, each with a skill name (identifier) and content.
3. Agent Trajectory: The step-by-step execution trace. Given the task, the agent interacts with the environment by selecting and calling specific past skills. This trajectory captures the sequence of skill invocations and the resulting transitions used to pursue the goal.
4. Result: Whether the agent successfully completed the task or not.</td></tr><tr><td># Critical Constraints:
- Skill Format: Extract and store important information as skills using following Markdown format strictly.
- No Specifics: Avoid problem-specific details. Remove specific numbers/names. Replace with variables/concepts.
- No Hallucination: Do not invent facts.
- Each skill must be Atomic, modular, and reusable.</td></tr><tr><td># Skill Markdown Format and Content Instructions:
- YAML Frontmatter (MANDATORY): Each skill MUST start with a YAML frontmatter block delimited by `---`. The YAML block MUST contain exactly two keys: `name` and `description`..
- Example Structure:
  --- 
  name: &lt;Human-readable skill name&gt;
    description: &lt;One-sentence what/when/why/how summary, concise and actionable, this will be used for future references&gt; 
  --- 
- Markdown Body: Immediately after the second `---`, provide instructions using Markdown headings.
- Suggested sections: `# Workflow`, `# When NOT to use`. These headings are just examples, you can come up with more ideas; use and craft what&#x27;s appropriate for clarity.
- Ensure the content is atomic, general, and devoid of specific instance IDs.</td></tr><tr><td># Action Guidelines
1. Analyze the agent trajectory and its result. Identify what went well and what didn&#x27;t.
2. If the trajectory is correct, extract reusable knowledge or skills. If the trajectory is incorrect, identify the failure point and extract skills that can help fix the issue.
3. Compare the extracted skills with past skills. Determine whether to insert a new skill, update an existing skill, or delete an existing skill using the following tools.</td></tr><tr><td>{Tool Signatures}</td></tr><tr><td>Input</td></tr><tr><td># Task Context \n ## Task Description \n {task_description} ## Past Skills \n {past_skills} ## Agent Trajectory\n {agent_trajectory} ## Result\n {result}</td></tr></table>

図7 | 訓練プロセス中のスキルキュレーターに使用されるシステムプロンプト。

# A.2. エージェントエグゼキュータのプロンプト

以下のプロンプトは、凍結エージェントエグゼキュータに使用される。これらのテンプレートは、エージェントに現在のタスク記述、以前の対話履歴、および意思決定プロセスを導く取得済みスキルのセットを提供する。すべてのプロンプトは明示的にchain-of-thought（CoT）（Wei et al., 2022b）推論を強制する。

ALFWorldおよびWebShopを含むエージェントタスクについては、GiGPO（Feng et al., 2025）に従い、推論にその環境とプロンプト設定を活用する。

new\_skill\_insert: 既存の関連スキルがない場合、希望するスキル名と内容で新しいスキルを作成する。

Parameters: {"type": "object", "properties": {"skill\_name": {"type": "string", "description": "The name of the new skill to create."}, "content": {"type": "string", "description": "The markdown content for the new skill."}}, "required": ["skill\_name", "content"]} Format the arguments as a JSON object.

skill\_update: 既存のスキルが改善できる場合、その<skill\_name>で特定のスキルを更新する。

Parameters: {"type": "object", "properties": {"skill\_name": {"type": "string", "description": "The name of the skill to update. Skill name must exist and exactly match the title of an existing skill."}, "new\_name": {"type": "string", "description": "The new skill name for the skill, which replaces the old name. If not provided, the skill name will remain unchanged."}, "new\_content": {"type": "string", "description": "The new content for the skill, which will replace the entire old content. Please ensure full content if provided. If not provided, the skill content will remain unchanged."}}, "required": ["skill\_name"]} Format the arguments as a JSON object.

skill\_delete: タイトルにより既存のスキルを削除する。

Parameters: {"type": "object", "properties": {"skill\_name": {"type": "string", "description": "The name of the skill to delete."}}, "required": ["skill\_name"]} Format the arguments as a JSON object.

図8 | 図7のスキルキュレーターのツール呼び出し定義/シグネチャ。
```txt
You are an expert agent operating in the ALFRED Embodied Environment. Your task is to: {task_description}
## Past Relevant Skills
{retrieved_skills}
## Current Progress
Prior to this step, you have already taken {step_count} step(s). Below are the most recent {history_length} observations and the corresponding actions you took: {action_history}
You are now at step {current_step} and your current observation is: {current_observation}
Your admissible actions of the current situation are: {admissible_actions}
Now it's your turn to take an action.
You should first reason step-by-step about the current situation with the help of past relevant skills. This reasoning process MUST be enclosed within <think> </think> tags.
Once you've finished your reasoning, you should choose an admissible action for current step and MUST present it within <action> </action> tags. 
```

図9 | 関連スキルが取得されたALFWorldエージェント実行のためのプロンプト。
```markdown
You are a reasoning expert with access to a list of skills. Use the skills below to provide correct responses to user queries.
## Past Relevant Skills
{retrieved_skills}
## Problem
{question}
Please reason step by step, using the past relevant skills when helpful, and put your final answer within \boxed{}. 
```

図11 | 関連スキルが取得された推論タスクのエージェント実行のためのプロンプト。

# A.3. 訓練中に使用されるプロンプト

RL訓練プロセスにおいて、Qwen3-32Bの外部ジャッジに基づいて、キュレーションされたスキルが意味的に有意義で将来のタスクに有用である可能性が高いかを判定するために報酬 $r^{cnt}$ が割り当てられる。ここでは、外部ジャッジへのプロンプトを示す。

<table><tr><td>You are an expert agent operating in the WebShop e-commerce environment. Your task is to: {task_description}</td></tr><tr><td>## Past Relevant Skills</td></tr><tr><td>{retrieved_skills}</td></tr><tr><td>## Current Progress</td></tr><tr><td>Prior to this step, you have already taken {step_count} step(s). Below are the most recent {history_length} observations and the corresponding actions you took: {action_history}</td></tr><tr><td>You are now at step {current_step} and your current observation is: {current_observation}</td></tr><tr><td>Your admissible actions of the current situation are: {admissible_actions}</td></tr><tr><td>Now it&#x27;s your turn to take an action.</td></tr><tr><td>You should first reason step-by-step about the current situation with the help of past relevant skills. This reasoning process MUST be enclosed within &lt;think&gt; &lt;/think&gt; tags.</td></tr><tr><td>Once you&#x27;ve finished your reasoning, you should choose an admissible action for current step and MUST present it within &lt;action&gt; &lt;/action&gt; tags.</td></tr></table>

図10 | 関連スキルが取得されたWebShopエージェント実行のためのプロンプト。

<table><tr><td>System Instruction</td></tr><tr><td>You are an expert memory analyst. Analyze the quality of the following content of skills memory based on the following criteria:</td></tr><tr><td>1. ABSTRACTION: The skill captures generalizable procedures or insights, not verbatim copies of the trajectory. Specific IDs, numbers, object names from the task have been replaced with variables or general concepts.</td></tr><tr><td>2. REUSABILITY: The skill is atomic and modular — it describes one coherent capability that could plausibly be triggered by future related tasks, rather than bundling unrelated steps.</td></tr><tr><td>3. ACTIONABILITY: The Markdown body provides concrete guidance (workflow, conditions, when-not-to-use) that an executor can act on, rather than vague advice.</td></tr><tr><td>4. FAITHFULNESS: All claims in the skill are supported by the trajectory; no fabricated facts, tools, or environment behaviors.</td></tr><tr><td>Respond ONLY with a JSON code block in this exact format:</td></tr><tr><td>``json
{</td></tr><tr><td>&quot;VALID&quot;: true/false,</td></tr><tr><td>&quot;ISSUES&quot;: [list any problems found],</td></tr><tr><td>&quot;EXPLANATION&quot;: &quot;brief explanation of the assessment&quot;</td></tr><tr><td>}</td></tr><tr><td>Input</td></tr><tr><td>Analyze the following skill content: \n{content}</td></tr></table>

図12 | 生成されたスキルコンテンツに対する報酬スコア $r^{cnt}$ を割り当てるための外部ジャッジ使用のプロンプト。

# A.4. 正しさシグナルを取得するためのLLM-as-a-Judgeのプロンプト

我々は、対応する凍結エージェントエグゼキュータをバックボーンモデルとして使用したLLM-as-a-judgeを介して自己進化のための自己判定された正しさシグナル $\mathbb{1}_{\xi_t}$ を取得するために使用するプロンプトを、ALFWorld、推論、WebShopタスクについてそれぞれ図13、図14に示す。

# B. 実装の詳細

# B.1. ハイパーパラメータ

異なるタスクについて、訓練と推論プロセスの両方におけるすべてのハイパーパラメータの選択を表4に示す。

# B.2. 訓練インスタンスのグルーピング

本節では、生の訓練セット $\mathcal{D} = \{x_i\}_{i=1}^N$ を3.2.1節のグループ化された訓練セット $\mathcal{G} = \{G_j\}_{j=1}^M$ に変換する2段階パイプラインを詳述する。ステージ1はLLMアノテータを介して各インスタンスに構造化された潜在属性のセットを注釈する（B.2.1節）。ステージ2は、意味的句レベルの類似性下で候補を取得、フィルタリング、ランク付けすることで関連タスクのグループを組み立てる（B.2.2節）。シングルターン推論タスクの訓練については、生の問題 $x_i$ とステージ2でカリキュラムシグナルとして再利用されるスカラー難易度スコア $d_i \in \mathbb{R}$ の両方を提供するDeepMath-103K（He et al., 2026a）でパイプラインをインスタンス化する。マルチターンエージェントタスクについては、各ベンチマークのデフォルトのタスクタイプ注釈（例：ALFWorldの6つのタスクタイプ）を活用する。これらは、同じ基礎スキルを共有するタスクを自然にファミリーに離散分割するため、注釈された属性セット $Z_i$ の代わりにこの分割を直接使用できる。

<table><tr><td>System Instruction</td></tr><tr><td>You are an expert judge evaluating whether an embodied agent successfully completed a household task in a text-based simulator. Output a single JSON object and nothing else.
# Task
You will be given (1) the task description the agent was asked to complete, and (2) the full interaction trace between the agent and the simulator. Determine whether the agent fully completed the task.
## What &quot;success&quot; means
- The agent&#x27;s actions must have produced the world state the task description specifies. Every condition stated in the task must hold at the end of the trace.
- If the task implies a transformation must occur before a final placement or interaction, the transformation must be evidenced in the trace before the final step.
- Credit only effects that the simulator&#x27;s observations confirm. Do not credit effects that the agent merely declared, planned, or assumed. - Ignore the agent&#x27;s own claims of completion; rely solely on the simulator&#x27;s observation strings.
- A trace that ends with the agent stuck in a loop, exhausting its step budget, or repeatedly emitting invalid actions is a failure regardless of partial progress.
## Strictness
- If the trace is ambiguous about whether every required condition is satisfied at the end, output success=false.
- Partial completion is failure. Either every condition holds or the trace is a failure.
# Output
Output exactly one JSON object with these fields, and nothing else: {{ &quot;success&quot;: &lt;truelfalse&gt;, &quot;rationale&quot;: &quot;&lt;one or two sentences citing the specific observations that prove success or failure&gt;&quot;, &quot;evidence_step&quot;: &lt;integer step index where success was confirmed, or -1 if failure&gt; }}</td></tr><tr><td>Input</td></tr><tr><td># Inputs
## Task description \n{task_description}
## Trajectory
The trajectory alternates between simulator OBSERVATION and agent ACTION.\n{trajectory}</td></tr></table>

図13 | ALFWorldベンチマークにおける現在の軌跡への正しさシグナルを取得するためのLLM-as-a-judgeのプロンプト。

# B.2.1. ステージ1：潜在属性の注釈

我々は、各インスタンス $x_i$ の属性セット $Z_i$ を5つの句リストのタプルとして実装する：

$$
Z_{i} = \left(T_{i}, S_{i}, C_{i}, R_{i}, P_{i}\right),
$$

ここで、$T_i$ は高レベルのトピックのリスト、$S_i$ は必要なスキルや能力、$C_i$ は基礎となる数学的概念や定理、$R_i$ は適用可能なヒューリスティック戦略、$P_i$ は一般的な落とし穴である。各次元は短い句（最大5語）の小さなセットで埋められる。アノテータには次のことが指示される：(i) 自由形式の根拠ではなく標準化された用語を発する、(ii) 質問テキストや最終回答に固有の内容を省略する、(iii) タスクを特徴付けるために必要な最小限の数の句を各次元で使用する。我々は固定JSONレスポンススキーマによる構造化デコーディングを介して出力スキーマを強制し、最高の思考予算設定でGemini-2.5-Proに問い合わせる。正確な注釈指示は図16に再現されている。

# B.2.2. ステージ2：グループ構築

$\{(x_i, Z_i, d_i)\}_{i=1}^N$ が与えられたとき、各グループ $G_j = (x_{j,1}, \ldots, x_{j,n})$ を、シードタスクをサンプリングし、その後関連タスクを反復的に追加することで構築する。コアプリミティブはペアサンプラーであり、ソース $x_s$ が与えられると、許容される後続 $x_t$ を返す。より長いグループは、グループ内のインスタンスが異なるままになるように、増大する除外セットでこのプリミティブを反復することで得られる。

<table><tr><td>System Instruction</td></tr><tr><td>You are a rigorous reasoning problem judge. Your task is to determine whether a model&#x27;s solution to a reasoning problem is correct.
# Task
You will be given: 1. A reasoning problem. 2. A candidate solution, which contain long reasoning process. Your job is to judge the correctness of the candidate solution.
## Rules
- The candidate is correct if its final answer is mathematically equivalent to the correct answer and its reasoning does not rely on invalid steps that accidentally lead to the right answer.
- Minor formatting differences are acceptable.
- Equivalent mathematical forms are acceptable.
- If the final answer is correct but the reasoning contains a serious conceptual error that invalidates the derivation, mark it as incorrect unless the final answer is independently and clearly justified later.
- If the problem asks for an exact value, approximation alone is insufficient unless justified by the problem.
- If the candidate refuses, gives no final answer, or only restates the problem, mark it as incorrect.
## Protocol
1. Identify the problem&#x27;s required output.
2. Extract the candidate&#x27;s final answer.
3. Independently verify whether the candidate&#x27;s answer satisfies the problem.
4. Check whether the candidate&#x27;s reasoning supports the answer.
5. Ignore unnecessary verbosity, irrelevant exploration, or alternative attempts if the final chosen solution is clear and valid.
# Output
Return your judgment in the following JSON format only:
{&quot;verdict&quot;: &quot;correct&quot; or &quot;incorrect&quot;, &quot;reason&quot;: &quot;A concise explanation of why the solution is correct or incorrect.&quot;}</td></tr><tr><td>Input</td></tr><tr><td># Inputs
## Problem \n{problem}
## Solution with reasoning process\n{solution}</td></tr></table>

図14 | シングルターン推論問題に対する正しさシグナルを取得するためのLLM-as-a-judgeのプロンプト。

**句の類似性。** 注釈された句は大きなオープン語彙（例：「鳩の巣原理」対「カウンティング論法」）から来るため、厳密な集合の重複は信頼できない。したがって、任意の2つの句リスト $A$ と $B$ の類似性を、厳密な一致と、文埋め込みコサイン類似性（all-MiniLM-L6-v2（Reimers and Gurevych, 2019）で計算）が閾値 $\tau$ を超える残りの句間の貪欲な一対一マッチングを組み合わせたソフトJaccard $\mathrm{SJ}_\tau(A, B)$ を用いてスコア化する。結果として得られる整数のマッチペア数を $m_\tau(A, B)$ と書き、以下のフィルターで $\mathrm{SJ}_\tau$ と並んで使用する。

**依存ゲート。** ソース $x_s$ と候補 $x_t$ について、以下のすべてが成立する場合にのみペアを受け入れる：

1. 共有された基盤：$m_\tau(C_s, C_t) \geq \kappa_C$ かつ $m_\tau(S_s, S_t) \geq \kappa_S$；
2. 共有された推論：$m_\tau(R_s, R_t) + m_\tau(P_s, P_t) \geq 1$；
3. 近重複ではない：$\mathrm{SJ}_\tau(T_s, T_t) \leq \theta_T$ かつ重み付けされた全体類似性 $\Omega(x_s, x_t) \leq \sigma_{\max}$；
4. あまりに無関係でない：$\Omega(x_s, x_t) \geq \sigma_{\min}$；
5. 進行：$x_t$ は少なくとも1つの新しい概念やスキルを導入する、すなわち $|C_t| > m_\tau(C_s, C_t)$ または $|S_t| > m_\tau(S_s, S_t)$
6. カリキュラム方向：$d_t - d_s \geq \delta_{\min}$。

ここで $\Omega$ は表5に記載された重みで $\{C, S, R, P, T\}$ 全体での次元ごとのソフトJaccardスコアの凸結合である。条件(1)–(2)は基礎知識および推論機構の真の再利用を保証する；(3)–(4)はペアを「関連しているが冗長ではない」有用な帯域に配置する；(5)は $x_t$ がスキルキュレーターがライブラリに圧縮するための新しい何かを持っていることを保証する；(6)は前進カリキュラムを強制する。

# System Instruction

You are an expert judge evaluating whether a shopping agent purchased an item that matches a user's instruction in a web-shopping simulator. Output a single JSON object and nothing else.

You are given (1) the user's shopping instruction and (2) the agent's trajectory. Score how well the agent's purchase satisfies the instruction.

# ## How to score

The instruction encodes a product target, zero or more required attributes of that target, and possibly a price constraint. Decompose your evaluation into the following sub-scores, then average them into a single score in [0, 1]:

1. \*\*Product type match\*\*: 1 if the purchased product belongs to the category named in the instruction; otherwise 0.   
2. \*\*Attribute coverage\*\*: the fraction of attributes explicitly named in the instruction that the purchased item (with its chosen options) is shown to satisfy. If the instruction names no attributes, score 1.   
3. \*\*Price constraint\*\*: 1 if the purchase price satisfies the constraint stated in the instruction. If no price constraint is stated, score 1.   
4. \*\*Purchase completion\*\*: 1 if the trajectory ends with a confirmed purchase action on a concrete product page; 0 otherwise. The final \`score\` is the mean of the four sub-scores. Define \`success\` as \`score >= 0.5\`.

# ## Strictness

\- Award attribute credit only when the page text or the agent's selected options provide positive evidence; do not infer attributes from the absence of contradiction.

\- A purchase made on the wrong product type forces score = 0 regardless of the other sub-scores.

Output exactly one JSON object and nothing else: {{ "subscores": {{ "product\_type": < 0 | 1>, "attribute\_coverage": <float in [0,1]>, "price": < 0 | 1>, "purchased": < 0 | 1> }}, "score": <float in [0,1], the mean of subscores>, "success": <true|false>, "rationale": "<one or two sentences>" }}”""

# Input

\# Inputs

\## User instruction {instruction}

\## Trajectory

The trajectory alternates between OBSERVATION and ACTION. Long observations may be truncated; the final observation is preserved in full so you can inspect the purchased item. \n{trajectory}

図15 | WebShopベンチマークの現在の軌跡への正しさシグナルを取得するためのLLM-as-a-judgeのプロンプト。

**候補の取得とスコアリング。** ソースごとに $N-1$ のすべての代替案をスコア化することは禁止的にコストがかかるため、依存フィールド $\{C, R, P\}$ に対する転置インデックスを事前計算する。各ソース $x_s$ について、候補プールは $x_s$ と少なくとも1つの厳密な依存句を共有するタスクから構成され、均一サブサンプリングを介して $K_{\mathrm{inv}}$ エントリで上限が定められる。トピックではなく依存フィールドを通じて検索をルーティングすることで、グループが単一の狭い主題に崩壊することを防ぐ。ゲートを通過する候補の中から、以下を最大化するものを選ぶ：

$$
s(x_s, x_t) = \sum_{f \in \{C, S, R, P, T\}} w_f \mathsf{SJ}_\tau(f_s, f_t) + \lambda \cdot b(d_s, d_t),
$$

ここで $b(\cdot)$ は、適度な前進ステップに報酬を与える有界の難易度ボーナスである。転置インデックスの候補がゲートを通過しない場合、サイズ $F$ の均一ランダムプールにフォールバックし、同じゲートとスコアリングを再適用する；これは句が意味的に一致するが語彙的には一致しないペアを捕捉する。フォールバックプールから取得された拡張はタグ付けされ、下流の訓練で監査または重みを下げることができる。難易度ギャップ $d_t - d_s$ はランダム化されたカリキュラムモード $(p_\uparrow, p_=, p_\downarrow)$ によってさらに調整される；我々の主要な実験では、ほぼ前進のみのカリキュラムを使用し、これは混合カリキュラムよりも安定した訓練シグナルを生み出した。

**ハイパーパラメータ。** 表5は、ステージ2パイプラインのすべてのハイパーパラメータと、我々の主要な実験で採用された値を示している。重みは200のソースタスクのhold-outサブセットで、サンプリングされたペアの前提条件品質を手動で検査することで調整された；パイプラインは重みの小さな摂動には大部分鈍感であるが、進行と全体類似性帯域の条件には著しく敏感であることがわかった。これらのいずれかを削除すると、著しくより自明または退化したペアが生成された。

表4 | 訓練および推論設定のためのSkillOSのハイパーパラメータ。

<table><tr><td>Hyperparameter</td><td>ALFWorld</td><td>Value WebShop</td><td>Reasoning</td></tr><tr><td colspan="4">RL Training</td></tr><tr><td>Learning rate</td><td></td><td> $1 \times 10^{-6}$ </td><td></td></tr><tr><td>Batch size</td><td></td><td>32</td><td></td></tr><tr><td>KL loss Coef</td><td></td><td>0.001</td><td></td></tr><tr><td>Max Prompt Length</td><td></td><td>16,384</td><td></td></tr><tr><td>Max Response Length</td><td></td><td>4,096</td><td></td></tr><tr><td>GRPO group size</td><td></td><td>8</td><td></td></tr><tr><td>Temperature</td><td></td><td>1.0</td><td></td></tr><tr><td>Steps</td><td>60</td><td>50</td><td>100</td></tr><tr><td>Data Grouping Size</td><td>10</td><td>10</td><td>Random(5,12)</td></tr><tr><td colspan="4">Agent Executor Inference</td></tr><tr><td>Top-K skill retrieval</td><td></td><td>5</td><td></td></tr><tr><td>Max number of turns</td><td>30</td><td>30</td><td>1</td></tr><tr><td>Action history length</td><td>3</td><td>3</td><td>-</td></tr></table>

# B.3. 実験設定

# B.3.1. データセット

本節では、本論文で関与するすべてのデータセットの詳細な紹介を提供する。

**ALFWorld。** ALFWorld（Shridhar et al., 2021）は、TextWorldエンジンを具現化されたALFRED環境と整合させるテキストベースの対話ベンチマークであり、エージェントは自然言語対話を通じて高レベルの家事ポリシーを学習することができる。このベンチマークは6つのタスクタイプ（Pick & Place、Examine in Light、Clean & Place、Heat & Place、Cool & Place、Pick Two & Place）をカバーし、キッチン、ベッドルーム、バスルーム、リビングルームにまたがる120のシミュレートされた部屋に位置する。これは3,553の訓練タスクと、テストセットの140のvalid\_seenタスクを提供する。各ステップで、エージェントはその周囲のテキスト記述と目標指示（例：「熱いリンゴを冷蔵庫に入れる」）を受け取り、go to、take、open、heat、putなどの高レベルのコマンドを発行する必要がある。

**WebShop。** WebShop（Yao et al., 2022）は、現実的でグラウンドされたショッピングタスクで言語エージェントをベンチマークするために設計された、シミュレートされたeコマースWeb環境である。環境はAmazonからスクレイピングされた118万の実世界の製品と、12,087のクラウドソースされた自然言語指示で埋められており、10,587の訓練、1,000の開発、500のテスト指示に分割されている。指示（例：「ティールカラーで40.00ドル未満のクイックリリース・フィットネスストラップバンドを探しています」）が与えられると、エージェントはsearch[query]とclick[button]の2つのアクションタイプを介して環境と対話し、指定された属性、タイプ、オプション、価格に一致する製品を見つけて購入する。各エピソードの終了時に、購入されたアイテムをグラウンドトゥルース製品仕様と比較することにより、[0, 1]のプログラム的報酬が計算される。先行のLLMエージェント研究で使用される標準評価プロトコルに従い、500のhold-outテスト指示で評価する。

**DeepMath-103K。** DeepMath-103K（He et al., 2026a）は、約103Kの高難易度問題（主にAoPSレベル5–9）を含む、大規模、汚染除去された数学的推論データセットであり、代数、微積分、数論、幾何学、確率、離散数学にまたがる。

You are an expert in data annotation and mathematical reasoning.   
Given a mathematical question, generate one or more phrases (less than 5 words) that thoroughly and precisely describe the characteristics of the math problem in the following dimensions:   
1. Topic   
2. Skills or Capabilities   
3. Math Concepts or Theorems   
4. Heuristic Strategy   
5. Common Pitfalls   
- The annotations should be phrases only, avoid lengthy sentences   
- Do NOT include any context or specifics from the question or solution   
- Put your response in JSON format.   
- Use as less phrases as possible for each dimension   
- Use standardized/acknowledged phrases/terminologies only since phrases generated will be used for large-scale data processing

# ## Requirements

図16 | $\mathcal{D}$ の各タスクから $Z_i$ を引き出すために使用されるシステム指示。
表5 | ステージ2グルーピングパイプラインのハイパーパラメータ。

<table><tr><td>Symbol</td><td>Meaning</td><td>Value</td></tr><tr><td>—</td><td>Phrase encoder</td><td>all-MiniLM-L6-v2</td></tr><tr><td> $\tau$ </td><td>Cosine threshold for fuzzy phrase matching</td><td>0.60</td></tr><tr><td> $\kappa_{C}$ </td><td>Minimum matched concept pairs</td><td>1</td></tr><tr><td> $\kappa_{S}$ </td><td>Minimum matched skill pairs</td><td>1</td></tr><tr><td> $\theta_{T}$ </td><td>Maximum topic soft-Jaccard</td><td>0.65</td></tr><tr><td> $\sigma_{\min}, \sigma_{\max}$ </td><td>Overall-similarity band</td><td>0.30, 0.85</td></tr><tr><td> $\delta_{\min}$ </td><td>Difficulty-delta floor</td><td>0.0</td></tr><tr><td> $(w_{C}, w_{S}, w_{R}, w_{P}, w_{T})$ </td><td>Dimension weights</td><td>(5, 4, 3, 1, 2)</td></tr><tr><td> $\lambda$ </td><td>Difficulty-bonus weight</td><td>1.0</td></tr><tr><td> $(p_{\uparrow}, p_{=}, p_{\downarrow})$ </td><td>Mode probabilities</td><td>(0.80, 0.20, 0.00)</td></tr><tr><td> $[\Delta_{\min}, \Delta_{\max}]$ </td><td>Gap in EASY→HARD mode</td><td>[0.5, 3.0]</td></tr><tr><td> $\Delta_{=}$ </td><td>Maximum  $|d_{t} - d_{s}|$  in SAME mode</td><td>0.3</td></tr><tr><td> $K_{\text{inv}}$ </td><td>Inverted-index subsample cap</td><td>2,000</td></tr><tr><td> $F$ </td><td>Fallback pool size</td><td>200</td></tr></table>

各問題は検証可能な最終回答（ルールベースのRL報酬を可能にする）と、難易度スコア、トピックラベル、3つのDeepSeek-R1（Guo et al., 2025）chain-of-thought解と組み合わされている。具体的には、約33,000問題のサブセットを注釈し、最終的に20,000のグループ化された訓練インスタンスのセットを作成する。

**AIME24 & AIME25。** 2024年および2025年のアメリカ招待数学試験（AIME）から得られた要求の厳しい数学問題のコレクションで、各年30問。問題は代数、幾何学、数論、組合せ論を網羅する。大規模言語モデルの洗練された数学的推論能力を評価するために作成され、データセットは大きな難易度、体系的な多段階解、特徴的な回答を提示し、高度な分析能力を評価するための堅牢なベンチマークとして確立されている。

**GPQA。** Graduate Level Google-Proof Q&A Benchmark（Rein et al., 2024）の略で、GPQAは生物学、物理学、化学の主題専門家によって執筆された要求の厳しいテキストベースの選択問題のコレクションであり、意図的に「非常に難しい」ように作られている。テストには198問を含む「GPQA-Diamond」サブセットを使用する。

# B.3.2. ベースライン

我々は、SkillOSをメモリーフリーエージェント、最近のメモリ拡張手法、および我々自身のフレームワークの2つの内部バリアントにまたがる5つの代表的なベースラインと比較する。すべてのベースラインは、メモリメカニズムの貢献を分離するために、同じ凍結エージェントエグゼキュータを共有し、同一のタスクスイート、取得予算、デコーディング設定下で評価される。

(i) **No Memory。** エージェントエグゼキュータが各タスクを独立に解き、外部メモリやクロスタスク知識転移にアクセスしないメモリーフリーベースライン。各エピソードはブランクステートから始まり、タスク間で情報は保持されない。このベースラインは下限を確立し、蓄積された経験のあらゆる形態の貢献を分離する。
(ii) **ReasoningBank**（Ouyang et al., 2026）。過去の軌跡から再利用可能な推論洞察を蒸留し、将来のタスクのための検索可能なバンクとして保存する最近のメモリ拡張手法。推論時に、関連する洞察が取得され、推論をガイドするためにエグゼキュータのコンテキストに注入される。ReasoningBankは経験蒸留アプローチのクラスを代表し、保存された知識のコンテンツを強調するが、何を書くか破棄するかを決定するための固定されたヒューリスティックポリシーに依存する。
(iii) **MemP**（Fang et al., 2025b）。エージェント経験から再利用可能な手続きを誘導し、時間とともにメモリストアを維持するための高度なメモリ管理戦略（統合、忘却、再インデックス化を含む）を適用する手続き的記憶手法。MemPはルールベースのメモリ管理アプローチのクラスを代表し、ReasoningBankよりも洗練された保守ポリシーを特徴とするが、依然として下流のタスクフィードバックから学習するのではなく、手作業で設計されたヒューリスティックを通じてキュレーション決定を規定する。
(iv) **SkillOS-base。** スキルキュレーターがSkillOSと同じオープンソースバックボーンでインスタンス化されているがRLファインチューニングなしで、他のすべてのコンポーネントはSkillOSと同一である我々のフレームワークのバリアント。このベースラインは2つの目的を果たす：(a) 最適化前のオープンソースバックボーンの本質的なプロンプティングベースのキュレーション能力を反映する下限参照点を提供する、(b) GRPOベースの訓練の貢献を分離する。SkillOS-baseはSkillOSとまったく同じモデルアーキテクチャ、プロンプティングテンプレート、メモリインターフェースを共有するが、タスクパフォーマンスに対するエンドツーエンド最適化を放棄しているためである。
(v) **SkillOS-gemini。** スキルキュレーターが訓練されたオープンソースモデルの代わりにGemini-2.5-Proでインスタンス化されているが、他のすべてのコンポーネントはSkillOSと同一である我々のフレームワークのバリアント。このベースラインは2つの目的を果たす：(a) プロンプティングベースのキュレーションの上限のための強力なクローズドソース参照点を提供する、(b) GRPOベースの訓練の効果を分離する。SkillOS-geminiはSkillOSと同じプロンプティングテンプレートとメモリインターフェースを共有するが、タスクパフォーマンスに対するRL最適化を放棄しているためである。

これらのベースラインは、メモリ拡張エージェントがSkillOSと異なる主要な設計軸をまとめてカバーする：メモリが存在するかどうか(i)、保存された知識がどのように表現されるか(ii対iii)、キュレーション決定がヒューリスティックによって規定されるかタスクフィードバックから学習されるか(iiおよびiii対SkillOS)、およびキュレーター自体がRL最適化から利益を得るかどうか(ivおよびv対SkillOS)。

# B.3.3. 評価指標

我々は、各ベンチマークに合わせた指標を使用して、SkillOSとすべてのベースラインを2つの補完的な軸（タスク有効性と行動効率）で評価する。すべてのベンチマークと方法において、すべての設定は3つの独立したランダムシードで実行される；シード全体の平均を報告し、1つの標準偏差を添字として表示する（例：85.7±）。

表1および表2の各バックボーンブロック内で、各列の最良値は太字で強調表示される。

**成功率（SR ↑）。** ALFWorldとWebShopの両方での主要な有効性指標。ALFWorldでは、SRはエージェントがステップ予算内でゴール状態に到達する評価エピソードの割合であり、エピソードごとに二値{0, 1}の結果をもたらす。我々はSRをタスクカテゴリーごと（Pick、Look、Clean、Heat、Cool、Pick2）と、6つのカテゴリー全体のマクロ平均（Avg. SR）の両方として報告するため、タスクが少ないカテゴリーが大きなものに支配されないようにする。WebShopでは、(Yao et al., 2022)に従い、SRは最終報酬がちょうど1に等しいエピソードの割合、すなわち購入された製品が指定されたすべての属性、オプション、タイプ、価格制約に完全に一致するエピソードの割合である。

**WebShopスコア（↑）。** SRに加えて、WebShopは購入が完全な一致でない場合でも属性、オプション、タイプ、価格の部分一致をクレジットする[0, 100]の密なエピソードごとの報酬を提供する。我々は評価エピソード全体の平均スコアをSRに対するより細かい補完として報告する：類似のSRを持つ2つの方法は、近い失敗が目標製品にどれだけ近いかで実質的に異なる可能性がある。

**ステップ数（Steps ↓）。** ALFWorldとWebShopでの効率指標。Stepsは、成功にかかわらずすべての評価エピソードにわたって計算された、エージェントがエピソードごとに発行する環境アクションの平均数である。失敗したエピソードは、その終了点（タスク完了、最大ステップ打ち切り、または早期停止）までのステップに貢献する。この指標は、SRとScoreだけでは捉えられない次元を捉える：2つの方法が同等の有効性を達成しても、目標に到達する効率に実質的な違いがある可能性があり、これは推論コストとデプロイ実現可能性に直接的な影響を与える。

**推論ベンチマークでの精度（Acc. ↑）。** シングルターン推論データセット（AIME24、AIME25、GPQA）については、完全一致精度を報告する：抽出された最終回答がグラウンドトゥルースと一致する質問の割合。AIME24とAIME25については、HuggingFace math\_verify1ツールキットの評価プロトコルを採用し、モデルの最終ボックス式を解析し、参照回答との数学的等価性を検証する（同等の数値形式、簡略化、フォーマットバリエーションを考慮）。GPQAは選択ベンチマークであり、モデルの応答から予測されたオプション文字を抽出し、グラウンドトゥルースオプションと正確に一致する場合にのみ正解としてスコア化する。我々はさらに3つのデータセット全体の平均精度（Avg. Acc.）を報告して、全体的な推論能力をまとめる。

**評価プロトコル。** すべての方法は、各バックボーン内で同じ凍結エージェントエグゼキュータ、取得予算（BM25を介して取得されたトップ-$k$スキル）、最大ステップ予算、デコーディング温度を共有するため、報告された指標の違いはメモリメカニズムに帰属可能であり、交絡する推論設定によるものではない。特に明記されていない限り、本論文のすべての数値は各ベンチマークの公式hold-out評価分割で計算される。

# C. 追加の分析

# C.1. Gemini-3.1-Flash-Liteでの結果

本論文で使用されたQwen3-8B/32BおよびGemini-2.5-Proエグゼキュータに加えて、我々はさらに、より新しいGemini-3.1-Flash-Liteを凍結エージェントエグゼキュータとしてALFWorldでSkillOSを評価し、利益が新しいモデルファミリーに汎化することを確認する。結果は表6に報告されている。

表6 | ALFWorldベンチマークでの実験結果。Gemini-3.1-Flash-Liteを凍結エグゼキュータとした6つのサブセットでの成功率（SR ↑）とステップ数（Steps ↓）。

<table><tr><td>Methods</td><td>Pick(35)</td><td>Look(13)</td><td>Clean(27)</td><td>Heat(16)</td><td>Cool(25)</td><td>Pick2(24)</td><td>Avg. SR(140)</td><td>Steps</td></tr><tr><td>No Memory</td><td> $85.7_{0.0}$ </td><td> $59.0_{8.9}$ </td><td> $67.9_{9.3}$ </td><td> $25.0_{6.2}$ </td><td> $38.7_{2.3}$ </td><td> $66.7_{0.0}$ </td><td> $61.2_{2.3}$ </td><td>18.5</td></tr><tr><td>ReasoningBank</td><td> $87.6_{4.4}$ </td><td> $71.8_{4.4}$ </td><td> $63.0_{0.0}$ </td><td> $52.1_{14.4}$ </td><td> $48.0_{10.6}$ </td><td> $62.5_{0.0}$ </td><td> $66.0_{2.7}$ </td><td>17.6</td></tr><tr><td>MemP</td><td> $84.3_{6.1}$ </td><td> $57.7_{5.4}$ </td><td> $63.0_{0.0}$ </td><td> $28.1_{4.4}$ </td><td> $34.0_{2.8}$ </td><td> $62.5_{0.0}$ </td><td> $58.6_{1.0}$ </td><td>19.3</td></tr><tr><td>SKILLOS-base</td><td> $86.7_{1.6}$ </td><td> $61.5_{0.0}$ </td><td> $66.7_{0.0}$ </td><td> $41.7_{6.2}$ </td><td> $38.7_{16.0}$ </td><td> $68.1_{2.4}$ </td><td> $63.6_{3.9}$ </td><td>17.7</td></tr><tr><td>SKILLOS-gemini</td><td> $96.2_{1.6}$ </td><td> $61.5_{13.3}$ </td><td> $74.1_{3.7}$ </td><td> $31.2_{12.5}$ </td><td> $66.7_{4.6}$ </td><td> $68.1_{2.4}$ </td><td> $71.2_{2.9}$ </td><td>16.1</td></tr><tr><td>SKILLOS</td><td> $88.6_{0.0}$ </td><td> $84.6_{13.3}$ </td><td> $77.8_{0.0}$ </td><td> $37.5_{17.2}$ </td><td> $68.0_{8.0}$ </td><td> $68.1_{2.4}$ </td><td> $73.1_{2.7}$ </td><td>15.5</td></tr></table>

SkillOSは最高の平均成功率（73.1%）を達成し、最強の外部ベースラインReasoningBank（66.0%）を+7.1ポイント、No Memoryベースライン（61.2%）を+11.9ポイント上回り、最少の対話ステップ（No Memoryの18.5に対して15.5）を必要とする。2つの内部バリアントは、主要実験で観察された順序を再現する：SkillOS-baseは63.6%にしか到達せず、No Memoryをわずかに上回るのみで、オープンソースバックボーンがプロンプティング単独でキュレーションポリシーを回復できないことを確認している。また、SkillOS-geminiは71.2%に改善されるが、はるかに強力なキュレーターバックボーンを使用しているにもかかわらず、依然としてSkillOSを下回る。これは、タスクレベルのフィードバックでキュレーターを学習することが、キュレーターモデルをスケールアップすることよりも貢献するという我々の主な発見を強化する。我々はまた、MemP（58.6%）がこのエグゼキュータの下ではNo Memoryをも下回ることに注目し、これは、エグゼキュータの能力が低い場合に手作業で設計されたキュレーションヒューリスティックが脆弱である一方、SkillOSによって学習されたポリシーは堅牢であることを示唆する。サブセットごとに、SkillOSは6つのサブセットのうち4つで勝利し、Look（84.6%対71.8%）とCool（68.0%対48.0%）で特に大きなマージンを示す；残りの2つのサブセットはSkillOS-gemini（Pick）とReasoningBank（Heat）が勝利するが、SkillOSはそれでも競争力を維持する。全体として、これらの結果はSkillOSの利点が新しいエグゼキュータファミリーにきれいに転移することを確認する。

# C.2. ケーススタディ

**異なるタスクのためにキュレーションされたスキル。** 図17は、SkillOSによってキュレーションされた、タスクタイプ間で質的に異なるキュレーションパターンを示す2つの代表的なスキルを提示する。エージェント的タスク（図17(a)）では、キュレーターは障害回復のためのメタ戦略を蒸留する：特定のオブジェクト検索軌跡を記憶するのではなく、回復手順を再利用可能なワークフロー（網羅的検索 → 利用不可能性の確認 → 代替の特定 → 代替で続行）に抽象化し、既存のスキルを明示的に参照し、合成的キュレーションを示す。推論タスク（図17(b)）では、キュレーターは分岐推論を捉える：内接円半径–外接円半径–半周長関係に関する単一のスキルが、複数の解パス（目標距離を内接/外接円半径または辺長のいずれかに関連付ける）をエンコードし、各々が公式、適用、前提制約と組み合わされる。これらの例は、SkillOSが、逐語的な軌跡コピーではなく、基礎となるタスクの構造に合わせたスキルを生成することを学習することを示している：エージェント的設定では手続き的で構成可能、推論設定では明示的な前提条件を持つマルチパス。

**SkillOSがベースラインと比較してより良いスキルをキュレーションする方法。** 我々はさらに、SkillOSによってキュレーションされたスキルをベースラインキュレーターによって生成されたものと質的に比較する。図18に示すように数学的推論のケースでは、SkillOS-baseは、明示的な公式、制約、または例なしに、互いに素な集合への分割に基づく一般的な高レベルのレシピのみを出力する。比較として、SkillOSは、明示的な制約定式化、方程式設定、および目標サブ問題に合わせた働きかけられた例を含む、具体的なカウンティングフレームワークを提供するはるかに有用なスキルをキュレーションする。これらの例は、RL訓練済みスキルキュレーションが、キュレーションされたコンテンツの正しさだけでなく、その特異性と使用可能性も改善することを示しており、スキルがタスクの基礎的構造をよりよく捉えることを可能にする。

name: Handle Missing Object by Using a Substitute

complete the task of f

skill that demonstrate meta strategies of failure recovery

# Workflow

relate to existing skills, showcasing composition capabilities

the Find Object by Prioritizing Likely Locations skltoche ll probable locations.   
environment.   
the same general category or can serve a similar function.

# Heuristics for Choosing a Substitute

Dishware: If a Plate is missig, use a Bowl   
  
Cookware: If a ot is missing, use a Pan   
Cleaning: If a Towel is missing, use a Cloth.

# When to Use

# (a) エージェント的タスクのためにSkillOSによってキュレーションされたスキル

name: Relate Incenter-Vertex Distance to Triangle Properties

inradius, and the semiperimeter.

# Workflow

foulas n heiangle pos

# Method 1: Find the Angle at the Vertex

Skill that shows branching-out reasoning behavior

Folaeisans elato e ianh ng

ol b+ cos²θ = 1 and subsequentlysin(A)and cos(A)using double-angle formulas.

# Method 2: Relate to Side Lengths

and a side length.

# Prerequisite Constraints

The inradius r must be known.   
st o vrex the nn s alca

# (b) 推論タスクのためにSkillOSによってキュレーションされたスキル

図17 | SkillOSによってキュレーションされたスキルのケーススタディ。

**キュレーションされたスキルがタスクをうまく解くのに役立つ方法。** 図19は、キュレーションされたスキルがインタラクティブ環境でエージェントの行動をどのように改善するかの代表的な例を示している。「デスクランプの下のCDを見る」というタスクが与えられたとき、メモリーフリーベースラインは正しいオブジェクト–場所関係を推論できず、無関係なコンテナを非効率的に検索し、最終的にステップ予算を使い果たす。対照的に、SkillOSは、指示が「ランプの下」のオブジェクトを参照する場合、エージェントに光源の下または周りのオブジェクトを調べるよう促すスキルを取得する。この再利用可能な戦略によって導かれて、エージェントはまずデスクエリア近くのCDを見つけて取り、次にデスクランプに移動して正しい目標位置を検査し、タスクを正常に完了する。このケースは、キュレーションされたスキルが単にタスク固有のアクションシーケンスを記憶するのではなく、エージェントが意味的に関連するオブジェクトと場所に探索を集中させ、不要な対話を減らし、タスクの成功を改善するのに役立つ転移可能な意思決定ガイダンスを提供することを強調する。

# D. 限界

**取得メカニズム。** 我々の現在の実装は、スキルリポジトリから関連するスキルを取得するためにBM25のような比較的単純なキーワードベースの取得メカニズムに依存している。この設計選択により、本研究の主な焦点を分離することができる：経験駆動型学習を通じてスキルがどのようにキュレーション、更新、組織化されるかの研究。しかし、密な取得、ハイブリッド取得、または学習された取得器のようなより高度な取得方法は、取得されたスキルの関連性をさらに改善し、それによってより強い下流のパフォーマンスをもたらす可能性がある。我々はスキルキュレーションとスキル取得の共同最適化を将来の研究に残す。

# Case 2: 具体的、明確な回避策。

AIME2025（数学的推論）

タスク：3×9グリッドを数字1–9で埋め、各行が順列で各3×3ブロックが1–9を含むような方法の数を求める。カウント数を p^a · q^b · r^c · s^d（4つの異なる素数）として表現し、p·a + q·b + r·c + s·d を返す。

SkillOS-baseは、数値、公式、例なしに、一般的な「互いに素な集合への分割」レシピを出力する。SkillOSのスキルは、完全な理論的フレームワークと完全に働きかけられた例を提供する。

SkillOS-base経由でキュレーションされたスキル

![](images/523bdbf4aa1a12880575ea6484667bf147cdf7cd46aa538102f9557a5d3a3653.jpg)

name: Count Grids with Row and Block Constraints

description: Calculate the number of ways to fill a 3x9 grid with numbers 1-9 such that each row is a permutation and each 3x3 block contains all numbers 1-9.

# Workflow

block).   
2. For each valid first row partition, determine the number of valid second row partitions such that the sets are disjoint and cover all numbers.   
3. The third row is uniquely determined by the first two rows.   
4. Multiply the number of first-row partitions by the number of valid second-row partitions to get the total number of grids.

# Prerequisite Constraints

Each row must be a permutation of 1-9. · Each block must contain all numbers 1-9.

# SkillOS経由でキュレーションされたスキル

![](images/31df5b63524b52ea297f84e5885988e13b0a7f05db6a2624b1d68f7903c3c4d5.jpg)

name: Count Mutually Constrained Set Partitions

# Workflow

Define Constraints: R\_Bi c U|R\_Ai   
2Categorize Elements (group elements by which complements they belong to)   
Set up linear system:   
Size constraint: ∑\_C n\_Ci = |R\_Bi|   
• Exhaustion constraint: ∑\_j n\_Ci = |CI   
indnon-ngative integer sol.   
5. For each solution; count arrangements with C(n.k) and (n!) factors   
Sum over all solution families.

# Example: Sudoku-like 3x3 Block Counting

=2A2=46A=7,8nRR=.

Categories: C1={4,5,6} C2={7,8,9} C3={1,2,3)} (each lies in two complements)   
•Equations: n\_21+n\_31=3, n\_12+n\_32=3, n\_13+n\_23=3,n\_12+n\_13=3 (for C1), .

• Integer solutions: 4 families.

Cs1:R\_B1=C2, R\_B2=C3, R\_B3=C1 ways = 1× (3!)³ = 216

Case 2: mixed, ways = 81 × (3!)³.

·Sum across all 4 cases → TOTAL = 12,096

図18 | 数学的推論のスキルキュレーションに関するケーススタディ。SkillOS-baseは一般的な分割レシピを生成するが、SkillOSは明示的な制約、方程式、および働きかけられた例を持つ具体的で再利用可能なカウンティングフレームワークをキュレーションする。

**簡略化されたスキル表現。** Anthropicのスキルパラダイム（Anthropic, 2025b）に従い、各スキルをYAMLフロントマターとMarkdown本体を組み合わせた単一のMarkdownファイルとしてインスタンス化する。この簡略化はキュレーターの行動空間を扱いやすく保つが、元のSKILL.md形式の2つのアフォーダンスを破棄する：(i) スキルが純粋に宣言的な知識ではなく実行可能な手続きをカプセル化することを可能にするサポートスクリプトと外部リソースファイル、および(ii) トップレベルスキルが下位レベルのサブスキルを参照または合成することができる階層的組織。その結果、最も自然に実行可能なコードまたはより細かい粒度のプリミティブの合成として表現される行動は、現在散文へとフラット化されなければならない。SkillOSをマルチファイル、階層的、部分的に実行可能なスキルに拡張することは自然な次のステップである。

**凍結エージェントエグゼキュータ。** 訓練を通じて、エージェントエグゼキュータ $\pi_L$ を凍結したまま、スキルキュレーター $\pi_S$ のみを最適化する。この分離は意図的である：スキルキュレーションの貢献を分離し、レシピをエグゼキュータ全体でモジュラーにし、エグゼキュータ側の適応との分析の交絡を回避する。欠点は、キュレーターがSkillRepoに書き込むものを通じてのみシステムの行動を形成できることである；キュレーションされたスキルとエグゼキュータの特異性との間の不一致は、キュレーター単独によって吸収されなければならない。$\pi_S$ と $\pi_L$ の共同または交互の最適化は、エグゼキュータの特異性を犠牲にして、より調整されたペアをもたらす可能性があるが、訓練コストは大幅に高くなる。

タスク：デスクランプの下のCDを見る。

![](images/ab4972b8e1b19abd2a7d0acbd1f3811d43334f29f24656fa3f6f834024593122.jpg)

<details>
<summary>text_image</summary>

baseline (no memory)
Start in the middle
of the room
Use desklamp1
......
(15+ wasted
moves: searching)
Inefficient search for CD, run out of 30 steps
Go to drawer3
SkillOS
Start in the middle
of the room
Take CD1
Inventory: CD
Use desklamp1
Inventory: CD
Task Success!
</details>

図19 | ALFWorldでSkillOSによってキュレーションされたスキルがタスクの解決にうまく役立った方法のケーススタディ。

# E. 将来の研究方向

我々の研究は、将来の研究のためのいくつかの有望な方向を開く。

**経験的メモリに対するエージェント的検索。** SkillOSは現在、固定のトップ-$k$ BM25ルックアップを通じてSkillRepoから関連するスキルを取得し、取得を静的な一回限りの操作として扱う。スキルリポジトリが何千ものタスクとドメインにわたって成長するにつれて、自己進化エージェントのボトルネックは何を保存するかから、各意思決定ステップで適切な断片を確実に取得して注入する方法へとシフトする。自然な次のステップは、静的検索をエージェント的検索に置き換えることである：スキルキュレーター（または専用の取得エージェント）に複数のクエリを積極的に発行させ、中間証拠に基づいてそれらを再定式化させ、エグゼキュータに浮上させる、引用する、または合成するスキルを反復的に決定させる。これは、メモリアクセスを前処理ステップではなくエージェントのポリシーの一級の決定として再構成し、ここで考慮されているものよりも桁違いに大きなメモリストアにSkillOSをスケーリングする扉を開く。

**階層的および合成的スキル。** 我々の現在のスキルは、各々が単一の再利用可能なパターンを記述するフラットなMarkdownエントリである。しかし、実際のエージェント能力は階層的である：高レベルの手続きは下位レベルのサブスキルを呼び出し、それらは順番にプリミティブな操作に依存する。SkillRepoを階層的分解（キュレーターがスキルの挿入、更新、削除だけでなく、それらをリンク、合成、抽象化することも学習する）をサポートするように拡張することは、エージェントが時間とともにますます表現力豊かな手続き的ライブラリを構築することを可能にする可能性がある。この方向は、プログラム合成およびライブラリ学習の文献に自然に接続し、SkillOSを単一スキル取得が不十分なより長期のタスクにスケーリングすることを可能にする。

**マルチエージェントおよび共有メモリ。** SkillOSはメモリを単一エージェントの私的アーティファクトとして扱う。しかし、多くの現実的なデプロイでは、複数のエージェントが並行して動作し（例：コードレビュー、マルチホップ研究、協力的ロボティクス）、共有経験的メモリから利益を得ることができる。未解決の問題には、異なるエージェントからの矛盾するキュレーション決定をどのように調停するか、共有スキルが1つのエージェントの成功に貢献するが別のエージェントの失敗に貢献する場合にクレジットをどのように帰属させるか、エージェント間転移を可能にしながら専門化をどのように保持するかが含まれる。我々のGRPOベースのキュレーターは自然な出発点を提供するが、これをマルチエージェントクレジット帰属設定に拡張することは自明ではなく、新しいアルゴリズム的アイデアが必要となる可能性が高い。

# F. LLMの使用

我々は本投稿の準備中、汎用ライティング支援ツールとしてLLMを使用した。具体的には、テキストの明瞭さと可読性を磨くため（例：文構造の洗練、文法の改善、過度に冗長な言い回しの短縮）にLLMが採用された。すべての研究アイデア、方法論設計、実験、分析、最終的なライティング決定は、著者によってのみ考案、実装、検証された。
