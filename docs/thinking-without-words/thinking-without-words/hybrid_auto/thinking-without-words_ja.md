# 言葉のない思考: 抽象的な思考の連鎖による効率的な潜在推論

Keshav Ramji∗, Tahira Naseem & Ramón Fernandez Astudillo IBM Research AI

# 要旨

長く明示的な思考の連鎖（CoT）は複雑な推論タスクで有効であることが証明されているが、推論時の生成コストが高い。連続表現を活用することで生成長を短縮する非言語的推論手法も登場しているが、その性能は言語化されたCoTに劣る。我々はAbstract Chain-of-Thought（抽象的な思考の連鎖）を提案する。これは、言語モデルが応答を生成する前に、自然言語のCoTの代わりに予約された語彙からの短いトークン列を生成する、離散潜在推論型の事後学習メカニズムである。これまで存在しなかった「抽象」トークンを有用にするために、我々はポリシー反復スタイルのウォームアップループを導入する。これは、(i) マスキングを介した言語的CoTからのボトルネック化と教師あり微調整、および (ii) コードブックを用いた制約付きデコーディングによりプロンプトのみから抽象トークンを生成するように学習させる自己蒸留、を交互に行う。ウォームアップ後、制約付きデコーディングの下でウォームスタートされた強化学習により抽象列の生成を最適化する。Abstract-CoTは、数学的推論、命令追従、マルチホップ推論にわたって同等の性能を示しながら、推論トークンを最大11.6倍削減し、複数の言語モデルファミリーにわたって汎化する。我々はまた、抽象語彙にわたる創発的なべき乗則分布を発見しており、これは自然言語に見られるものに似ており、訓練フェーズを通じて進化していく。本研究の知見は、学習された抽象推論言語を介した効率的な推論を可能にする、事後学習による潜在推論メカニズムの可能性を強調している。

# 1 はじめに

大規模言語モデル（LLM）は、複雑な多段階推論問題を解くために、長く明示的な思考の連鎖（CoT）にますます依存するようになっている。その有効性にもかかわらず、言語化されたCoT (Wei et al., 2022; Kojima et al., 2022) は高コストなメカニズムであり、推論時の遅延とコストを増大させる一方、強化学習（RL）中のトレース長を肥大化させる。先行研究では、言語化されたCoTが不誠実である可能性 (Lanham et al., 2023; Turpin et al., 2023) も指摘されており、伝達されない別の潜在的推論プロセスを利用していることが示唆されている。これらの欠点が、自然言語のCoTをより効率的な中間表現で圧縮または内在化するアプローチを動機づけてきた (Cheng & Durme, 2024; Deng et al., 2024)。同時に、ポーズトークンやフィラートークンに焦点を当てるアプローチ (Goyal et al., 2024; Pfau et al., 2024) は、それらの追加が活性化を介して意図的な内在化された思考を促進することを示唆している。さらに、DeepSeek-R1-Zero (Guo et al., 2025) の知見は、強い性能が人間の可読性とは分離可能であり、CoT内に言語混合があっても改善が得られることを示している。Coconut (Hao et al., 2025) のような最近の研究は、内在化された再帰のための原理的な手法を通じて効率と表現力のバランスを取りながら、連続概念空間を介した推論メカニズムを可能にしようとしている。

本研究では、シンプルな問いを検討する。長く言語化された理由付けを、潜在的なスクラッチパッドとして機能する短い離散的抽象トークン列で置き換えつつ、応答生成においてCoTの性能上の利益を保持できるだろうか？ 我々は、これが可能であるだけでなく、命令調整済みモデルの事後学習のみで実現できることを発見した。我々はAbstract Chain-of-Thought (Abstract-CoT) を提案する。自然言語による推論を生成する代わりに、識別可能なフィラートークンの予約された抽象語彙から、有界長のトークン列をモデルに出力させる。Abstract-CoTはトークン効率的かつ非言語的に設計されており、自然言語で生成される理由付けの代替を提供しながら、短い中間トレースを生成する。

![](images/caef6f0bba187fbb0fba833a2a29e67993adf07b688f8c96f460a23be96301c9.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
    A["Q: 車がA→Bを60 km/hで走り、Bで30分休憩し、80 km/hで戻る。総旅程は4時間。AからBまでの距離を求めよ。"] --> B["<think>"]
    B --> C["ステップ1: dをA→Bの距離（km）とする"]
    C --> D["ステップ2: d/60 + 0.5 + d/80 = 4."]
    D --> E["..."]
    E --> F["ステップ8: 7d/240 = 7/2 ⇒ d = 120 km."]
    F --> G["</think>"]
    G --> H["答え: d = 120 km"]
```
</details>

![](images/71954a7ef11d4083bad9155ee94e0754b7fc9aca1c6f74d0dc3dd657af79a280.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
    A["Start"] --> B["Start of <beginabstract>"]
    B --> C["Start of <endabstract>"]
    C --> D["答え: d = 120 km"]
```
</details>

図1: 言語化された思考の連鎖 vs. 抽象的な思考の連鎖。言語化されたCoT（左）は、答えを生成する前に <think> · · · </think> タグ内に明示的な自然言語の理由付け（ステップ1からステップ8）を生成する。Abstract CoT（右）は代わりに、<beginabstract> · · · <endabstract> 区切り文字内に予約された抽象語彙からの短いトークン列を出力し、推論トークン数を大幅に削減して同じ答えに到達する。

しかし、これまで見たことのないトークンを追加すると、その埋め込みがランダムに初期化されており初期段階では意味を持たないため、コールドスタート問題が生じる。これらのトークンは意味的に情報を持たないように見えるが、我々のレシピは、これらのトークン列を生成するように学習し、プロンプトと応答の間に新しい経路を誘導することを目指す。この目的のため、我々は2段階の訓練レシピを採用する。第一段階はポリシー反復ウォームアップで、言語的CoTのガイダンスと、抽象トークン列の直接的なオンポリシー生成を交互に行う。前者では、最終応答は言語的CoTには注意を向けず、抽象トークンのみに注意を向け、抽象トークン表現が言語的CoTから有用な情報を学習することを強制し、情報ボトルネックとして機能する。次に、言語的CoTを破棄し、学習された表現でオンポリシー生成された抽象列のみで訓練することで自己蒸留を行い、このプロセスを反復的に繰り返す。第二段階では、生成的報酬モデルによる強化学習を適用し、抽象トークン列の探索を促し、抽象生成ポリシーを洗練する。我々の知見は、言語化された思考の連鎖と同等またはそれ以上の性能を発揮しながら、トークン効率の大幅な向上を示す。

我々の貢献を以下にまとめる。

1. Abstract Chain-of-Thought: LLMの事後学習においてのみ導入される予約トークンの語彙を用いた推論メカニズムであるAbstract-CoTを提案する。
2. ポリシー反復によるウォームアップ: ボトルネック化されたSFTと自己蒸留を交互に行うことで、予約トークンの埋め込みをウォームアップし、抽象生成器を生み出す。
3. 抽象ポリシーのためのウォームスタートRL: 抽象語彙への制約付きデコーディングを用いて、GRPOによる抽象トレースの生成を最適化する。
4. トークン効率: Abstract-CoTは、MATH-500、AlpacaEval、HotpotQAにおいて言語化されたCoTの性能に匹敵しながら、推論トークンを最大11.6倍削減する。

5. 抽象推論言語: 抽象語彙にわたるべき乗則の動態を観察し、意味のある概念と再利用パターンが学習されることを示す。

# 2 関連研究

# 2.1 フィラートークン

フィラートークンに関する研究は、意味的に情報を持たない（人間が読める自然言語ではない）特殊トークンでトークン列を拡張するが、順方向パスでモデルの実効的な計算を拡張する。Goyal et al. (2024) は <pause> トークンを導入し、「思考時間」を確保するために中間トークンを明示的に割り当てることが推論を改善することを示した。Mu et al. (2023) は、長いコンテキストをキャッシュおよび再利用可能な少数の活性化に要約する、学習されたボトルネックとして機能するgistトークンを提案し、タスクに関連する情報を保持できる文脈的「スロット」を導入した。他の研究では、そのようなトークンが表現力の限界を拡張し (Pfau et al., 2024; Merrill & Sabharwal, 2025; London & Kanade, 2025)、長文脈検索のために先行コンテキストをキャッシュするのに使用できる (Shah et al., 2025) ことが示唆されている。我々の研究はまた、生成を方向づけるために連続的なプロンプト埋め込みを最適化しようとするパラメータ効率的手法 (Lester et al., 2021; Li & Liang, 2021) や、中間表現を追加するトークン空間介入 (Jang et al., 2025) とも関連している。我々の抽象トークンは特に潜在的な推論トレースとして導入される（プロンプト圧縮としてではない）が、少数の軽量な追加位置を訓練して追加情報を保存または運ばせることができ、新しい推論媒体を提供するという同様の本質を共有している。

# 2.2 CoT圧縮、蒸留、および離散コードブック

圧縮、蒸留、およびテキスト的理由付けの部分的削除（多くの場合、段階的なカリキュラムを介して）は、言語化されたCoTの冗長性とコストを対象とする主要なメカニズムの一部である。Hsieh et al. (2023) のような初期の研究では、明示的な段階別の理由付けがより小さなモデルに蒸留できることを示した。最近の手法には、多ラウンド改良を介して言語化されたCoTを直接短縮しようとするもの (Yan et al., 2025) や、生成品質を維持しながら制御可能な方法で中間推論トークンをスキップすることを学習するもの (Xia et al., 2025) が含まれる。

理由付けの一部を学習された離散的または量子化された表現に圧縮するアプローチは、我々の離散コードブックといくらか関連している。Su et al. (2025) は、潜在トークン（ベクトル量子化を介して学習）を残りのテキストトークンと組み合わせ、効率と解釈可能性のトレードオフを誘発する。補完的な研究では、CoTの段階的な圧縮を潜在トークンへ行ったり (Zhang et al., 2025a)、明示的なステップを暗黙的な計算へカリキュラム形式で徐々に内在化したり (Deng et al., 2024) する。対照的に、我々の抽象トークンは教師の理由付けを量子化して再構築したものではなく、完全に新しく導入された予約語彙にあり、モデルは制約付きデコーディングの下でそれをコンパクトな推論言語として使用するように訓練される。これにより、モデルは教師のCoTに制約されるのではなく、他の推論経路を探索できるようになる。

# 2.3 連続的および混合的潜在推論

最近のアプローチには、テキスト的理由付けの一部を連続的な思考状態で置き換えようとするものがある。Coconut (Hao et al., 2025) は、いくつかのCoTトークンを隠れ状態から導出された連続的な潜在ベクトルで置き換え、潜在セグメントを徐々に増やして言語化されたCoTセグメントを置き換えるカリキュラムで言語モデルを訓練する。CODI (Shen et al., 2025) も同様にCoTを連続空間に圧縮し、自己蒸留を用いて潜在軌跡を明示的な理由付けによって誘導されるものと整合させる。System-1.5推論 (Wang et al., 2025) は、不要な言語的推論を削減し、制御可能性を保持することを目指しながら、言語空間と潜在空間の間を遷移する動的なショートカットを導入している。

関連する「ソフト」思考アプローチは、埋め込み上の分布を後続入力として供給することで中間表現を伝播する (Xu et al., 2025; Zhang et al., 2025b)。Butt et al. (2025) のような最近の研究は、そのようなソフトトークンがRLを介して決定変数として扱われる場合の訓練と最適化の安定性を研究している。HybridCoT (Shen et al., 2026) のような混合手法は、効率と部分的な解釈可能性のバランスを取るために、潜在トークンとテキストトークンを明示的に交互配置する。我々の研究では、完全に離散的なトークン空間で動作しながら、潜在推論に関連する効率の向上を達成することが可能であることを示唆している。

# 2.4 予算制御のための強化学習

補完的な方向性として、推論時のコストを明示的に最適化することに焦点を当てるものがあり、これはしばしば中間推論トレースの長さとして運用化される。最近の研究では、計算制約下で適応的な思考の連鎖トリガリングポリシーを学習する (Lou et al., 2025) ことや、効率を直接報酬とする訓練時の目的関数を介して中間推論を剪定または短縮する (Hou et al., 2026) ことなどによって、早く答えるのではなく追加の推論ステップにいつ費やすかを学習するためにRLを適用している。他の最近のアプローチでは、トークン予算を動的に割り当てる (Kleinman et al., 2025) ことや、ユーザーが指定した長さの制約との一貫性を明示的に最適化する (Aggarwal & Welleck, 2025) ことで、長さと精度のトレードオフをRL目的関数で最適化している。

我々のRL段階はこの研究系統と最も密接に整合しているが、行動空間において異なる。自由形式のテキストCoTの長さを最適化する代わりに、我々は予約された離散コードブックに制約された列を最適化する。これにより、自由形式の自然言語における長さ制御の脆さを回避しながら、中間列の制御を可能にする。

# 3 Abstract Chain-of-Thoughtによる潜在推論

# 3.1 問題設定と表記

$x$、$c$、$y$ をそれぞれプロンプト、ゴールド言語的思考の連鎖（CoT）、目標応答とする。我々は訓練データ $\mathcal{D} = \{(x_i, c_i, y_i)\}_{i=1}^N$ を仮定する。ここで $c_i$ はウォームアップの第一フェーズの間のみ利用可能である。$\pi_\theta$ をパラメータ $\theta$ と基本語彙 $V$ を持つ因果デコーダのみのLLMとする。我々はトークナイザーを、抽象コードブック内の $M$ 個のこれまで見たことのない（予約された）トークンと、抽象推論セグメント1をマークする2つの区切り文字 <beginabstract> および <endabstract> で拡張する。

$$
\mathcal{V}_{\mathrm{abs}} = \left\{\langle \text{TOKEN\_A} \rangle, \langle \text{TOKEN\_B} \rangle, \dots, \langle \text{TOKEN\_Z} \rangle, \langle \text{TOKEN\_AA} \rangle, \dots \right\},
$$

したがって、抽象的な思考の連鎖はトークン列 $z = (z_1, \dots, z_m) \in \mathcal{V}_{abs}^m$ であり、次のようにフォーマットされる。

$$
\tilde{z} = \langle \text{beginabstract} \rangle z_1 z_2 \dots z_m \langle \text{endabstract} \rangle
$$

抽象列の最大長を $m \le m_{\mathrm{max}}$ で表す。推論時に、モデルは $x$ を受け取り、$c$ にアクセスせずに $\tilde{z}$ と $y$ を生成しなければならない。$\mathcal{Z}$ を完全な抽象列 $\tilde{z}$ の位置（<beginabstract> および <endabstract> を含む）とし、$\mathcal{Z}_{\mathrm{abs}} \subseteq \mathcal{Z}$ を $m$ 個のコードブックトークン $z_1, \dots, z_m \in \mathcal{V}_{\mathrm{abs}}$ の位置とする。

我々は抽象トレース $z$ を、推論を媒介する離散潜在変数として捉える。理想的には、周辺尤度を最大化したい。

$$
\log \pi_{\theta}(y \mid x) = \log \sum_{z \in \mathcal{V}_{\mathrm{abs}}^*} \pi_{\theta}(z \mid x) \pi_{\theta}(y \mid x, z) \tag{1}
$$

長さ $\leq m_{\mathrm{max}}$ の列について、しかし離散トレースに対する和は処理困難である。したがって、Abstract Chain-of-Thoughtは、(i) 言語的CoTのガイダンスを伴う抽象トレース $z \in \mathcal{V}_{\mathrm{abs}}^*$ の提案と、(ii) 生成されたトレースを与えてモデルを更新し、続いて $x$ のみからトレースを直接提案することを学習するための蒸留を交互に行うブートストラップ手順を使用する。

# 3.2 ポリシー反復によるウォームアップ

抽象トークンはランダムに初期化された埋め込みから始まるため、特定の概念マッピングを強制する事前分布がない場合、モデルは初期にはボトルネックを活用できない。

![](images/2d66d865268e36d5f65841a7abe4372591cd51c0a74cfb66cf9445bc525cbf7b.jpg)

<details>
<summary>flowchart</summary>

ウォームアップループとウォームスタート強化学習のためのポリシー反復フローチャート。ボトルネック化されたSFTと自己蒸留段階を、ブロック構造の注意マスクおよびオンポリシーの抽象CoT生成と共に示す。
</details>

図2: Abstract Chain-of-Thought: 訓練レシピは2段階で構成される。(i) 教師Verbal CoTからのガイダンスを伴うBottlenecked SFTフェーズと、オンポリシー抽象列生成を伴う自己蒸留フェーズで構成され、反復的に繰り返されるウォームアップループ、(ii) 高品質な応答につながる抽象列を報酬とする、ロールアウトに対する制約付きデコーディングを伴うGRPOによる強化学習。

したがって、我々は反復 $t = 1, \dots, T$ にわたるポリシー反復ループによる抽象埋め込みウォームアップを実行する。各反復は抽象軌跡のデータセット $\tilde{z}^{(t)}$ を生成し、SFTを介して $\theta$ を更新する。訓練データセット $\mathcal{D}$ は反復にわたって段階的に分けられる: $\mathcal{D} = \bigcup_{t=1}^T \{(\mathcal{D}_{t,1}, \mathcal{D}_{t,2})\}$。

**制約付きデコーディング。** 我々は $\pi_\theta^{\mathrm{abs}}$ を、生成可能な許可されたトークン集合 $\mathcal{A} = \mathcal{V}_{\mathrm{abs}} \cup$ {<endabstract>} に制限されたポリシーを表すために使用する。各ステップ $i$ において、コンテキスト $h = x \cup$ {<beginabstract>} $\cup\, \tilde{z}_{<i}$ で、$\pi_\theta^{\mathrm{abs}}(a \mid h) = \frac{\pi_\theta(a \mid h)\mathbf{1}[a \in \mathcal{A}]}{\sum_{u \in \mathcal{A}} \pi_\theta(u \mid h)}$ である。生成され得るコードブックトークン数のハードキャップ $m_{\mathrm{max}}$ を強制する。$m = m_{\mathrm{max}}$ の場合、終端区切り文字を強制的に生成し、その後制約付きデコーディングなしで応答を生成できるようにする。

**(1) 抽象トークンによるBottlenecked SFT。** $(x, c, y)$ が与えられたとき、ポリシー $\phi_t$ を用いて $\tilde{z}^{(t)}$ を構築する。最初の反復ではランダム初期化を使用する。言語的CoTの $S$ ステップで、CoTステップごとにランダムな数の抽象トークンをサンプリングし（ステップ $\ell \in S$ の $|\ell|$ トークンに対して $\mathrm{rand}(1, \frac{|\ell|}{2})$）、$\mathcal{V}_{\mathrm{abs}}$ から特定のトークンを一様にランダムに選択する。我々は他の初期化スキーム（アルファベット順にトークンを循環、べき乗則分布の強制）を分析し、トークンに対する一様分布が最も効果的であることを発見した。後続の反復 ($t \geq 2$) では、抽象列はオンポリシーで生成される: 制約付きデコーディングの下で $\tilde{z}^{(t)} \sim \pi_\theta^{\mathrm{abs}}(\cdot \mid x, c)$。

我々は単一の連結された訓練列 $s = [x; c; \tilde{z}; y]$ を形成し、情報ボトルネックを強制するブロック構造の注意マスク $\mathcal{A}$ を定義する。インデックスをプロンプト ($\mathcal{X}$)、言語的CoT ($\mathcal{C}$)、抽象列 ($\mathcal{Z}$)、答え ($\mathcal{Y}$) に分割する。抽象トークンはプロンプトと言語的CoTに注意を向ける。すなわち:

$$
\mathcal{A}_{i, j} = 1 \forall i \in \mathcal{Z}, j \in \mathcal{X} \cup \mathcal{C} \cup \mathcal{Z}_{\leq i}
$$

決定的に、答えはプロンプトと抽象トークンのみに注意を向け、言語的CoTには注意を向けない。他のすべてのエントリは標準的な因果マスキングに従う:

$$
\mathcal{A}_{i, j} = \left\{\begin{array}{ll} 1 & i \in \mathcal{Y}, j \in \mathcal{X} \cup \mathcal{Z} \cup \mathcal{Y}_{\leq i} \\ 0 & i \in \mathcal{Y}, j \in \mathcal{C} \end{array}\right.
$$

具体的には、この訓練手順は離散潜在ボトルネックを実装していると見なすことができる。$H_{\mathcal{Z}_{\mathrm{abs}}}$ を、言語的CoTのマスキング後の接頭辞 $[x; c; \tilde{z}]$ から生成された、抽象トークン位置 $\mathcal{Z}_{\mathrm{abs}}$ における隠れ状態とする。答え生成 ($y$) の言語的CoT ($c$) への唯一の依存は $H_{\mathcal{Z}_{\mathrm{abs}}}$ を通じてであり、条件付きマルコフ構造を誘導する:

アルゴリズム 1 : Abstract-CoTのためのポリシー反復ウォームアップ
要件: 訓練データ $\mathcal{D}=\{(x,c,y)\}$、抽象語彙 $V_{abs}$、反復回数 $T$

1: 基本命令調整モデルから $\theta^{(0)}$ を初期化; $V_{abs}$ のための新しいトークン埋め込みを追加 2: $t=1$ から $T$ までのループ

3: 現在の反復のためのデータ: $\mathcal{D}_{t,1},\mathcal{D}_{t,2}\subset\mathcal{D}^{(t)}$ 4: 抽象トレース $\tilde{z}^{(t)}\sim\phi_{t}(\cdot\mid x,c,\theta^{(t-1)})$ を生成 ($t=1$ の場合はランダム、それ以外は $(x,c,y)\in\mathcal{D}_{t,1}$ について $\phi_{t}=\pi_{\theta^{(t-1)}}$ で制約付きデコーディング) 5: $\bar{\theta}^{(t)}\leftarrow\arg\min_{\theta}\mathbb{E}_{(x,c,y)\sim\mathcal{D}_{t,1}}\left[\mathcal{L}_{\mathrm{SFT}}(\theta;x,c,\tilde{z}^{(t)},y;A)\right]$ で更新 6: 蒸留: $(x,y)\in\mathcal{D}_{t,2}$ について $\tilde{z}^{\prime}\sim\pi_{\bar{\theta}^{(t)}}^{\mathrm{abs}}(\cdot\mid x)$ を生成 7: $\bar{\theta}^{(t)}$ から開始して、$\theta^{(t)}\leftarrow\arg\min_{\theta}\mathbb{E}_{(x,y)\sim\mathcal{D}_{t,2}}\left[\mathcal{L}_{\mathrm{Distill}}(\theta;x,\tilde{z}^{\prime},y)\right]$ で更新 8: ループ終了

9: $\theta^{(T)}$ を返す

$$
C \rightarrow H_{\mathcal{Z}_{\mathrm{abs}}} \rightarrow Y (\text{$X$ と $Z$ の条件下})
$$

データ処理の不等式により、$y$ と $c$ の間のあらゆる依存性は、抽象セグメントを通じて伝達できる情報によって制限されなければならない:

$$
I(C; Y \mid X, Z) \leq I(C; H_{Z_{\mathrm{abs}}} \mid X, Z) \tag{2}
$$

$H_{\mathcal{Z}_{\mathrm{abs}}}$ は抽象列長 $m$ に対して線形にスケールするため、$m_{\mathrm{max}}$ の調整はウォームアップ中の $c$ から $y$ へのチャネル容量に影響する。

次に、ボトルネック注意マスク $\mathcal{A}$ で言語的CoTを隠しながら、抽象列2と答えで訓練するマスクされたSFT目的関数を最適化する:

$$
\mathcal{L}_{\mathrm{SFT}}(\theta; x, c, \tilde{z}, y) = - \sum_{j \in \left(\mathcal{Z}_{\mathrm{abs}} \cup \mathcal{Y}\right)} \log \pi_{\theta}\left(s_j \mid s_{<j}; \mathcal{A}\right), \tag{3}
$$

**(2) 言語的CoTなしの自己蒸留。** ボトルネック化されたSFT段階は、抽象トークン位置の隠れ状態を形作るために $c$ を活用するが、我々の目標ポリシーは最終的にプロンプトのみから抽象トークンを生成すべきである。これが $\tilde{z}^{(t)}$ における損失計算を動機づけた。我々は、制約付きデコーディング ($m \leq m_{\mathrm{max}}$) を介して $\tilde{z} \sim \pi_\theta^{\mathrm{abs}}(\cdot \mid x)$ を生成し、それをゴールド答え $y$ とペアにすることで蒸留データセットを作成する: $\mathcal{D}_{\mathrm{distill}}^{(t)} = \{(x_i, \tilde{z}_i, y_i)\}_{i=1}^N$。離散潜在ボトルネックの解釈において、自己蒸留段階とRL（セクション3.3）段階は、モデルの推論時思考予算を調整する。我々は $[x; \tilde{z}; y]$ に対する標準的な因果SFTで訓練し、$s_j$ は抽象トークンと応答トークンにわたる:

$$
\mathcal{L}_{\text{Distill}}(\theta; x, \tilde{z}, y) = - \sum_{j \in \left(\mathcal{Z}_{\text{abs}} \cup \mathcal{Y}\right)} \log \pi_{\theta}\left(s_j \mid s_{<j}\right) \tag{4}
$$

# 3.3 ウォームスタートからの強化学習

ウォームアップ段階の後、我々は抽象トークンポリシーをRLで最適化する。これをウォームスタートRLと呼ぶ。実際には、これはウォームアップの自己蒸留フェーズと同様の方法で実装される: (1) ガイド付き正規表現制約の下で $\tilde{z}$ を生成し、(2) <endabstract> を追加して制約なしで $y$ をデコードする。我々のデフォルトのGRPO (Shao et al., 2024) 更新には、抽象トレースと答えトークンの両方の対数尤度が含まれており、中間抽象列を形作るだけでなく、RL後の応答品質も改善する3。我々は実験で出力をスコアリングするために生成的報酬モデル – 具体的にはgpt-oss-20b (OpenAI, 2025) – を使用し、検証不可能な自然言語設定にレシピが汎化するようにする。

各プロンプト $x$ に対して、まず $\tilde{z}_k \sim \pi_\theta^{\mathrm{abs}}(\cdot \mid x)$ を引き、次に $y_k \sim \pi_\theta(\cdot \mid x, \tilde{z}_k)$ を引いて、$K$ 個の軌跡のグループ $\{(\tilde{z}_k, y_k)\}_{k=1}^K$ をサンプリングし、報酬 $\hat{R}_k = \hat{R}(x, \tilde{z}_k, y_k)$ を計算する。我々は優位性を定義する:

$$
A_k = \frac{\hat{R}_k - \mathrm{mean}(\hat{R}_{1:K})}{\mathrm{std}(\hat{R}_{1:K}) + \epsilon}
$$

$(\tilde{z}, y)$ にわたる行動空間にGRPOを適用することで $\theta$ を更新する:

$$
\begin{array}{l} \mathcal{J}(\theta) = \mathbb{E}_x \bigg[\frac{1}{K} \sum_{k=1}^K A_k \Big(\sum_{t \in \mathcal{Z}_{\mathrm{abs}}} \log \pi_\theta^{\mathrm{abs}}(z_{k,t} \mid x, z_{k,<t}) + \sum_{t \in \mathcal{Y}} \log \pi_\theta(y_{k,t} \mid x, \tilde{z}_k, y_{k,<t})\Big) \\ \left. - \beta \mathrm{KL}\left(\pi_\theta^{\mathrm{abs}}(\tilde{z} \mid x) \pi_\theta(y \mid x, \tilde{z}) \left\| \pi_{\theta_{\mathrm{ref}}}^{\mathrm{abs}}(\tilde{z} \mid x) \pi_{\theta_{\mathrm{ref}}}(y \mid x, \tilde{z})\right.\right)\right]. \tag{5} \\ \end{array}
$$

ここで $\pi_{\theta_{\mathrm{ref}}}$ は参照ポリシー（ウォームスタートされたモデル）である。KL正則化は抽象分布と応答分布の両方に対して適用される。

# 4 結果

# 4.1 実験設定

**データセット。** 我々はポリシー反復ウォームアップループにDolci-Think-SFTデータセット (AI2, 2025b) からのサブサンプリングデータ（60万サンプル）を用い、強化学習にはDolci-Think-RL (AI2, 2025a) を用いて訓練する。これらはOlmo 3 Thinkモデル (Olmo et al., 2025) の開発に使用されたものである。前者はゴールド言語的CoTおよびゴールド答えとペアになったプロンプトを含み、後者からはプロンプトとゴールド応答のみを使用する。我々は、数学（検証可能）、一般的な命令追従、マルチホップ質問応答（検証不可能）の設定にまたがるMATH-500 (Hendrycks et al., 2021)、AlpacaEval-LC-2.0 (Dubois et al., 2024)、HotpotQA (500サンプル; Yang et al. (2018)) と、数学および自然言語を含むAIME'25 (Art of Problem Solving, 2025) およびGPQA-Diamond (Rein et al., 2024) のような、より挑戦的で推論集約型のベンチマークで結果を報告する。

**モデル。** 我々は3つの命令調整済みモデル、Qwen3-8B (Yang et al., 2025)、Qwen3-4B、Granite-4.0-Micro (3B)4 を考慮する。また、付録A.2にQwen3-32Bでのアブレーションも含める。我々は制御された比較を確実にするために、標準のCoTプロンプティングを使用してモデルを「思考モード」なしで評価し、性能と中間トークン（推論／理由付け）長の両方を報告する。Abstract-CoTでは、各トークナイザーを抽象語彙で拡張し、ウォームアップ中に新しい埋め込みを訓練し、最大 $m_{\mathrm{max}}$ トークンまで制約された抽象トレースをデコードする。我々は $T = 3$ 回のポリシー反復ウォームアップラウンドを使用する。

**ベースラインと手法。** 我々のベースラインには次のものが含まれる: (1.) プロンプトからの直接答え生成 (「Baseline」); (2.) 「Pause Tokens」(Goyal et al., 2024)、ここで生成前に $m_{\mathrm{max}}$ 個の <pause> トークンを挿入する; (3.) 「Stepwise Internalization」(ICoT-SI, Deng et al. (2024))、CoTステップを段階的に削除しながら反復的に訓練する（最大 $|S_i|$ 反復、$i \in C$）、CoTを伴うSFTから開始する; (4.) 「SFT (no CoT)」、$(x, y)$ ペアに対する教師あり微調整; (5.) 「SFT (CoT)」、$(x, c, y)$ 軌跡に対する教師あり微調整; および (6.) 「SFT + RL」、CoTを伴うSFTに続いて言語的CoTのRL (GRPO) を行う。

我々の手法の分析対象バリアントは以下である: RL-only (コールドスタート)、Warm-up (ウォームアップのみ)、Warm-up + RL (ウォームスタートGRPO)。我々は $M = 64$ トークンの抽象コードブック（アブレーションは付録A.1に含まれる）を使用し、抽象生成を最大 $m_{\mathrm{max}} = 128$ トークンに制約する。ウォームアップの各フェーズ（ボトルネック化されたSFT、自己蒸留）は3エポックの訓練で構成され、RLは100万エピソード行われる。SFT訓練は8×NVIDIA H100 GPUで、RL訓練は最大32×NVIDIA H100 GPUで行われた。

<table><tr><td rowspan="2">手法</td><td colspan="2">MATH-500</td><td colspan="2">AlpacaEval</td><td colspan="2">HotpotQA</td></tr><tr><td>精度</td><td>トークン</td><td>勝率</td><td>トークン</td><td>F1</td><td>トークン</td></tr><tr><td colspan="7">Qwen3-8B</td></tr><tr><td>Baseline</td><td>82.4</td><td>1205</td><td>52.4</td><td>322</td><td>51.1</td><td>527</td></tr><tr><td>Pause Tokens</td><td>78.6</td><td>142</td><td>46.7</td><td>212</td><td>49.0</td><td>173</td></tr><tr><td>Stepwise Internalization</td><td>88.6</td><td>169</td><td>55.3</td><td>245</td><td>52.7</td><td>136</td></tr><tr><td>SFT (no CoT)</td><td>85.8</td><td>394</td><td>54.9</td><td>298</td><td>51.3</td><td>331</td></tr><tr><td>SFT (CoT)</td><td>89.8</td><td>1522</td><td>57.0</td><td>460</td><td>54.8</td><td>679</td></tr><tr><td>SFT+RL</td><td>92.6</td><td>1671</td><td>58.4</td><td>496</td><td>58.1</td><td>735</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>82.0</td><td>118</td><td>50.4</td><td>229</td><td>49.0</td><td>149</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>88.0</td><td>173</td><td>55.9</td><td>251</td><td>53.7</td><td>174</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>90.8</td><td>144</td><td>60.8</td><td>225</td><td>58.8</td><td>171</td></tr><tr><td colspan="7">Qwen3-4B</td></tr><tr><td>Baseline</td><td>83.2</td><td>1087</td><td>49.8</td><td>298</td><td>46.7</td><td>482</td></tr><tr><td>Pause Tokens</td><td>80.6</td><td>138</td><td>42.1</td><td>198</td><td>44.2</td><td>162</td></tr><tr><td>Stepwise Internalization</td><td>84.6</td><td>129</td><td>51.4</td><td>174</td><td>45.8</td><td>131</td></tr><tr><td>SFT (no CoT)</td><td>85.4</td><td>362</td><td>53.7</td><td>276</td><td>46.9</td><td>308</td></tr><tr><td>SFT (CoT)</td><td>88.4</td><td>1396</td><td>55.2</td><td>431</td><td>50.3</td><td>612</td></tr><tr><td>SFT + RL</td><td>91.2</td><td>1523</td><td>57.1</td><td>467</td><td>53.4</td><td>683</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>81.0</td><td>114</td><td>47.8</td><td>217</td><td>43.1</td><td>142</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>86.2</td><td>168</td><td>54.3</td><td>238</td><td>48.6</td><td>167</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>89.8</td><td>141</td><td>58.7</td><td>213</td><td>53.8</td><td>169</td></tr><tr><td colspan="7">Granite 4.0 Micro (3B)</td></tr><tr><td>Baseline</td><td>71.4</td><td>1043</td><td>29.13</td><td>341</td><td>36.8</td><td>498</td></tr><tr><td>Pause Tokens</td><td>67.2</td><td>146</td><td>23.84</td><td>223</td><td>35.2</td><td>164</td></tr><tr><td>Stepwise Internalization</td><td>69.8</td><td>137</td><td>27.95</td><td>198</td><td>35.6</td><td>148</td></tr><tr><td>SFT (no CoT)</td><td>71.0</td><td>398</td><td>28.42</td><td>317</td><td>37.4</td><td>318</td></tr><tr><td>SFT (CoT)</td><td>72.2</td><td>1412</td><td>29.06</td><td>442</td><td>40.8</td><td>571</td></tr><tr><td>SFT + RL</td><td>73.8</td><td>1587</td><td>31.97</td><td>418</td><td>42.8</td><td>704</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>70.0</td><td>127</td><td>28.26</td><td>251</td><td>33.6</td><td>138</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>71.8</td><td>181</td><td>28.69</td><td>234</td><td>36.2</td><td>193</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>74.4</td><td>153</td><td>33.54</td><td>219</td><td>42.6</td><td>172</td></tr></table>

表1: MATH-500（精度）、AlpacaEval（勝率）、HotpotQA（F1）の主要結果。評価中のプロンプトあたりの生成トークン平均数を含み、推論トークンと応答トークンを合算している。これは言語的CoTトークン（ベースライン）、Abstract-CoTの抽象語彙トークン、Pause Tokensベースラインのpause-token countを含む。各列のモデルごとの最良結果は太字で、二番目に良い結果は下線で示されている。

# 4.2 Abstract-CoTは効率的な推論を可能にする

我々の知見は、表1に示すように、Abstract-CoTがすべてのモデルとすべてのベンチマークで言語化されたCoTでの事後学習（SFT + RL）の性能に近づくか、それを上回ることを示している。すべてのモデルがAlpacaEvalで意味のある向上を達成していることがわかる（Qwen3-8Bで+2.4ポイント、Qwen3-4Bで+1.6ポイント、Granite 4.0 Microで+1.6ポイント）。我々はトークン効率を、評価プロンプトにわたって平均された言語的CoTトークンと抽象トークンの比率として測定する。$c_{\mathrm{verbal}}$（言語的CoTベースラインからのモデル生成言語的理由付け）と $m$ について、圧縮率 $= \frac{\mathbb{E}[|c_{\mathrm{verbal}}|]}{\mathbb{E}[m]}$ と表す。我々はトークン効率において大幅な向上を達成している: 10.4-11.6× (MATH-500)、1.9-2.2× (AlpacaEval)、4.0-4.3× (HotpotQA)。図3に、MATH-500とAlpacaEvalにおけるトークン使用量と性能をプロットしており、トークン効率的な推論における我々の手法の有効性を強調している。AIME'25およびGPQA-Diamondでの評価は、表2に示すように同様の傾向を明らかにしている: Abstract-CoTはトークン効率において大幅な改善（それぞれ2.7×および7.9×）を達成し、SFT + RLの性能にほぼ匹敵する。これらの知見は、より挑戦的な推論設定であっても、Abstract-CoTを生成するようにモデルを訓練することで、性能を維持しながら新しい潜在的な思考経路を学習できることを示唆している。

<table><tr><td rowspan="2">手法</td><td colspan="2">GPQA-Diamond</td><td colspan="2">AIME'25</td></tr><tr><td>精度</td><td>トークン</td><td>精度</td><td>トークン</td></tr><tr><td>Baseline</td><td>44.9</td><td>767</td><td>23.3</td><td>3981</td></tr><tr><td>SFT (no CoT)</td><td>39.4</td><td>499</td><td>18.9</td><td>2745</td></tr><tr><td>SFT (CoT)</td><td>45.5</td><td>1106</td><td>23.3</td><td>4627</td></tr><tr><td>SFT + RL</td><td>51.5</td><td>1382</td><td>25.6</td><td>9343</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>41.9</td><td>142</td><td>18.9</td><td>2849</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>44.4</td><td>168</td><td>20.0</td><td>2195</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>50.5</td><td>174</td><td>24.4</td><td>3438</td></tr></table>

表2: Qwen3-8BでのGPQA-DiamondおよびAIMEでの結果（精度およびトークン数）。各精度列の最良結果は太字で、二番目に良いものは下線で示されている。

![](images/ee8da39eb748702795f92a0b644bd2a0ebdaca49267fead9021f1c7e99194278.jpg)

<details>
<summary>line</summary>

| Model (marker) | Dataset | Generated Tokens (log-scale) | Benchmark Score |
| --- | --- | --- | --- |
| A-CoT (WU+RL) | MATH-500 | 1000 | 82 |
| A-CoT (WU+RL) | MATH-500 | 1000 | 72 |
| A-CoT (WU+RL) | AlpacaEval | 200 | 33 |
| A-CoT (WU+RL) | AlpacaEval | 200 | 60 |
| Baseline | MATH-500 | 1000 | 73 |
| Baseline | AlpacaEval | 200 | 52 |
| Verbal CoT (SFT + RL) | MATH-500 | 1000 | 82 |
| Verbal CoT (SFT + RL) | AlpacaEval | 200 | 30 |
| Verbal CoT (SFT + RL) | AlpacaEval | 200 | 58 |
</details>

図3: 平均生成（推論 + 応答）トークン数（対数スケール）対ベンチマークスコア（MATH-500精度およびAlpacaEval-LC-2.0勝率）のプロット。我々はポリシー反復ウォームアップとウォームスタートRL（WU + RL）を伴う言語的CoT（SFT + RL）とAbstract-CoT (A-CoT) を比較する。ベースライン（初期モデル）と比較して、Abstract-CoTは両方のベンチマークで同等またはより良い性能を達成しながら、生成トークン数を大幅に削減する。

注目すべきことに、コールドスタートRLまたはウォームアップ単独では不十分である。コールドスタートはしばしばベース命令調整モデルより低い性能を示すが、ウォームアップはCoTなしのSFTベースラインを上回るものの、言語的CoTを伴うSFTには劣る（HotpotQAのGranite 4.0を除く）。しかし、組み合わせるとこれらの手法は成功し、ウォームアップ段階が実際にRLのウォームスタートとして効果的であることを示唆している。コールドスタートRLの非効率性は、抽象列を介したマッピングを学習するためにより大規模なバーンイン（データ量と訓練計算）が必要であり、ウォームアップ段階がこれに対処することを示している。観察された傾向は抽象語彙サイズにわたって持続し、$M = \{2^i\}_{i=0}^9$ からのアブレーションは付録A.1に含まれる。我々はまた、pauseトークン微調整が生成トークン数をAbstract-CoTと同様のレベルに削減するにもかかわらず、すべての設定でベースラインより悪い性能を示すことを発見しており、初期化としてのpause事前学習なしのpause微調整は無効であるという先行研究 (Goyal et al., 2024; Hao et al., 2025) の知見を裏付けている。Stepwise Internalizationは推論時にSFTベースラインよりも比較的効率的だが、計算集約型（22反復）でありながら性能において我々の手法に劣る。

# 4.3 抽象推論言語の分析

**トークン頻度分布。** 我々はRL訓練中の抽象トークン頻度の分布を分析し（図4）、興味深い現象を観察する: RLは抽象列でのトークン使用の分布を形作り、べき乗則のような特徴をもたらす。我々はウォームアップのためのトークン分布を一様にランダムに初期化するが、その後のオンポリシー列での生成と訓練がこの分布を強化し、いくつかのトークンが他より頻繁に呼び出され、一部はほとんど使用されないという初期形状をもたらす。次に、1つのトークン（具体的には <TOKEN\_F>）が他より遥かに頻繁に使用され始め、これが多様な設定にわたって活用されている一方で、ウォームアップ後に低頻度だった一部のトークンがより頻繁に出現し始めることが明確に見られる。これは、語彙全体でのトークン使用を促進する、埋め込み学習段階の価値を示している。

![](images/23de4506f72fed6b7ff2a5ff414b8d58f0c05f91fdde2a6d94abdf29d7a45bb2.jpg)

<details>
<summary>line</summary>

| Token Rank (final step) | Token Frequency at final Step |
| ----------------------- | ------------------------------ |
| 1                       | 0.14                           |
| 5                       | 0.09                           |
| 9                       | 0.06                           |
| 13                      | 0.04                           |
| 17                      | 0.03                           |
| 21                      | 0.02                           |
| 25                      | 0.02                           |
| 29                      | 0.02                           |
| 33                      | 0.02                           |
| 37                      | 0.02                           |
| 41                      | 0.02                           |
| 45                      | 0.02                           |
| 49                      | 0.01                           |
| 53                      | 0.01                           |
| 57                      | 0.01                           |
| 61                      | 0.01                           |
</details>

図4: （左）100万エピソードのウォームスタートRLにわたる抽象トークン分布の進化。抽象列でのトークン使用の分布が形作られるにつれて、トップトークンが他から明確に分岐するのが観察される。（右）最終ステップでのトークン頻度の分布。これは、事後学習のみを介して誘導されたZipfの法則に類似したべき乗則の特徴を示しており、学習された「推論言語」にわたる再利用を示している。

<table><tr><td rowspan="2">手法</td><td colspan="2">MATH-500</td></tr><tr><td>オリジナル</td><td>順列入れ替え</td></tr><tr><td>Verbal CoT (SFT)</td><td>89.8</td><td>81.8 (-8.0)</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>92.6</td><td>81.6 (-11.0)</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>87.4</td><td>83.2 (-4.2)</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>90.6</td><td>82.8 (-7.8)</td></tr></table>

(a) Qwen3-8Bでの順列アブレーション。言語的CoTにはターンレベルの順列を、Abstract-CoTにはトークンレベルの順列を使用する。

<table><tr><td rowspan="2">手法</td><td colspan="2">MATH-500</td></tr><tr><td>完全CoT</td><td>32トークン</td></tr><tr><td>Verbal CoT (SFT)</td><td>89.8</td><td>82.8 (-7.0)</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>92.6</td><td>80.8 (-11.8)</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>87.4</td><td>83.8 (-3.6)</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>90.6</td><td>84.6 (-6.0)</td></tr></table>

(b) Qwen3-8Bでの切り捨てアブレーション、完全CoTでの性能と推論トレースを32思考トークンで上限を設定する場合との比較。

表3: Qwen3-8BでのMATH-500での感度分析（順列、切り捨て）。PI-3はポリシー反復ウォームアップループの3反復を実行することを指す。

**順列分析。** 応答生成のための順序付き列を生成する際の抽象推論言語の構成的な力を分析するため、我々は表3aでCoTの順列を入れ替えることを研究する。実験設定とさらなる結果は付録A.4に含まれる。RL訓練の前後の両方の手法で、性能の明確な低下が観察される。事前学習を介した言語化されたCoTの強い事前があれば、順列入れ替えによるそのような性能低下は予想される。同時に、Abstract-CoTでこの動作を観察することは、新しい語彙にわたる構成的動作の学習の説得力のある証拠を提供する。

**CoT切り捨て分析。** 我々は、$k$ トークン後にCoTを停止し、それぞれの終端区切り文字（</think> および <endabstract>）を追加し、評価のために応答を生成する切り捨ての下での言語化されたCoTおよびAbstract-CoTの性能を研究する。結果は $k = 32$ で表3bに示されており、両方の手法で明確な減少を示しているが、長い理由付けを自然言語で生成するように訓練されているVerbal CoTでははるかに大きな低下が見られる。対照的に、Abstract-CoTの低下はそれほど深刻ではない。これは短く有界なトレースで推論するように訓練されているため、より穏やかな劣化をもたらす。ベンチマークと異なる $k$ の値にわたるさらなるアブレーションは付録A.3に含まれる。

# 5 議論

Abstract-CoTは決定的に2つの極端の間に位置する: 人間が解釈可能な言語的CoT（推論時に高コスト）と、完全に暗黙的な推論（暗黙的だが制御が困難）である。離散的な抽象コードブックは中間的な妥協点を提供し、短く有界なトレースを生成しながら、分析可能な構造化された中間セグメントを公開する。そのため、Abstract-CoTは中間推論が人間に読める必要のない設定における推論スケーリングのための実用的な経路を提供する。べき乗則の発見は、抽象トークンによる概念学習の根底にあるメカニズムと、それらの表現がRLを介して新しい列が探索されるにつれてどのように進化するかを研究するための、概念レベルの理解に関する将来の分析に有望である。これは、より大きな解釈可能性とともに、抽象推論言語に対する構成性仮説への機械論的なサポートを提供することにつながるだろう。異なる概念クラスタは、語彙サイズと列長に関連し、訓練フェーズを通じて形作られる、効果的な学習のための異なるサンプル複雑度を持つ可能性がある。したがって、抽象トークンはまた、思考の連鎖の監視可能性 (Korbak et al., 2025) と監査可能性研究のための新しい中間インターフェースを提供する。

小さな予算は長期的な推論には不十分であるかもしれないため、Abstract-CoTを伴う予算適応的メカニズム（難易度を考慮した抽象列長を持つ）は、より挑戦的な領域に対するエキサイティングな潜在性を提供する。コードブック上の階層構造が、特定のタスクのための再利用可能なサブルーチンを可能にし、より大きな抽象語彙を形作る別のメカニズムを提供する可能性がある。

# 6 結論

我々はAbstract Chain-of-Thoughtを導入する。これは、新しい「抽象トークン」の短い列を生成するように言語モデルを事後学習する離散潜在推論メカニズムである。ポリシー反復ウォームアップループは抽象トークン埋め込みと列生成を学習し、ウォームスタートRLは探索を介してさらに性能を改善する。Abstract Chain-of-Thoughtは、言語化されたCoTでの事後学習と同様の性能を達成しながら、大幅に短い列（最大12×）を生成でき、モデルファミリーにわたって汎化する。我々の知見は、フィラートークンが事後学習だけで効果的に導入および使用できることを示唆しており、継続的な事前学習を必要とせずに「推論言語」を導入する意味のある語彙拡張戦略を提供する。我々の研究は、潜在推論動作を伴うLLM訓練のための新しい出口を提示し、将来の研究のための肥沃な土壌を提供する。

# 参考文献

Pranjal Aggarwal and Sean Welleck. L1: Controlling how long a reasoning model thinks with reinforcement learning. In Second Conference on Language Modeling, 2025. URL https://openreview.net/forum?id=4jdIxXBNve.   
AI2. Dolci-Think-RL-7B. Hugging Face Datasets, 2025a. URL https://huggingface.co/ datasets/allenai/Dolci-Think-RL-7B. Accessed: 2026-02-08.   
AI2. Dolci-Think-SFT-7B. Hugging Face Datasets, 2025b. URL https://huggingface.co/ datasets/allenai/Dolci-Think-SFT-7B. Accessed: 2026-02-08.   
Art of Problem Solving. AIME problems and solutions. https://artofproblemsolving. com/wiki/index.php/AIME\_Problems\_and\_Solutions, 2025. Accessed: 2026-04-24.   
Natasha Butt, Ariel Kwiatkowski, Ismail Labiad, Julia Kempe, and Yann Ollivier. Soft tokens, hard truths, 2025. URL https://arxiv.org/abs/2509.19170.   
Jeffrey Cheng and Benjamin Van Durme. Compressed chain of thought: Efficient reasoning through dense representations, 2024. URL https://arxiv.org/abs/2412.13171.   
Yuntian Deng, Yejin Choi, and Stuart Shieber. From explicit cot to implicit cot: Learning to internalize cot step by step, 2024. URL https://arxiv.org/abs/2405.14838.

Yann Dubois, Balázs Galambosi, Percy Liang, and Tatsunori B Hashimoto. Length-controlled alpacaeval: A simple way to debias automatic evaluators. arXiv preprint arXiv:2404.04475, 2024.   
Sachin Goyal, Ziwei Ji, Ankit Singh Rawat, Aditya Krishna Menon, Sanjiv Kumar, and Vaishnavh Nagarajan. Think before you speak: Training language models with pause tokens. In The Twelfth International Conference on Learning Representations, 2024. URL https://openreview.net/forum?id=ph04CRkPdC.   
IBM Granite Team. Granite 3.0 language models, October 2024. URL https://github.com/ ibm-granite/granite-3.0-language-models/.   
Daya Guo, Dejian Yang, Haowei Zhang, Junxiao Song, Peiyi Wang, Qihao Zhu, et al. Deepseek-r1 incentivizes reasoning in llms through reinforcement learning. Nature, 645(8081):633–638, Sep 2025. ISSN 1476-4687. doi: 10.1038/s41586-025-09422-z. URL https://doi.org/10.1038/s41586-025-09422-z.   
Shibo Hao, Sainbayar Sukhbaatar, DiJia Su, Xian Li, Zhiting Hu, Jason E Weston, and Yuandong Tian. Training large language model to reason in a continuous latent space, 2025. URL https://openreview.net/forum?id=tG4SgayTtk.   
Dan Hendrycks, Collin Burns, Saurav Kadavath, Akul Arora, Steven Basart, Eric Tang, Dawn Song, and Jacob Steinhardt. Measuring mathematical problem solving with the MATH dataset. In Thirty-fifth Conference on Neural Information Processing Systems Datasets and Benchmarks Track (Round 2), 2021. URL https://openreview.net/forum?id=7Bywt2mQsCe.   
Bairu Hou, Yang Zhang, Jiabao Ji, Yujian Liu, Kaizhi Qian, Jacob Andreas, and Shiyu Chang. Thinkprune: Pruning long chain-of-thought of LLMs via reinforcement learning. Transactions on Machine Learning Research, 2026. ISSN 2835-8856. URL https://openreview.net/forum?id=V51gPu1uQD.   
Cheng-Yu Hsieh, Chun-Liang Li, Chih-Kuan Yeh, Hootan Nakhost, Yasuhisa Fujii, Alexander Ratner, Ranjay Krishna, Chen-Yu Lee, and Tomas Pfister. Distilling step-by-step: Outperforming larger language models with less training data. In Findings of the Association for Computational Linguistics: ACL 2023, 2023.

Yoonna Jang, Kisu Yang, and Isabelle Augenstein. Expanding computation spaces of large language models at inference time, 2025. URL https://arxiv.org/abs/2509.24884.   
Michael Kleinman, Matthew Trager, Alessandro Achille, Wei Xia, and Stefano Soatto. e1: Learning adaptive control of reasoning effort, 2025. URL https://arxiv.org/abs/2510.27042.   
Takeshi Kojima, Shixiang Shane Gu, Machel Reid, Yutaka Matsuo, and Yusuke Iwasawa. Large language models are zero-shot reasoners. In Proceedings of the 36th International Conference on Neural Information Processing Systems, NIPS '22, Red Hook, NY, USA, 2022. Curran Associates Inc. ISBN 9781713871088.   
Tomek Korbak, Mikita Balesni, Elizabeth Barnes, Yoshua Bengio, Joe Benton, et al. Chain of thought monitorability: A new and fragile opportunity for ai safety, 2025. URL https://arxiv.org/abs/2507.11473.   
Tamera Lanham, Anna Chen, Ansh Radhakrishnan, Benoit Steiner, Carson Denison, et al. Measuring faithfulness in chain-of-thought reasoning, 2023. URL https://arxiv.org/abs/2307.13702.   
Brian Lester, Rami Al-Rfou, and Noah Constant. The power of scale for parameter-efficient prompt tuning. In Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing, 2021.   
Jia Li, Edward Beeching, Lewis Tunstall, Ben Lipkin, Roman Soletskyi, Shengyi Costa Huang, et al. Numinamath. [https://huggingface.co/AI-MO/NuminaMath-CoT](https://github.com/project-numina/aimo-progress-prize/blob/main/report/numina\_dataset.pdf), 2024.   
Xiang Lisa Li and Percy Liang. Prefix-tuning: Optimizing continuous prompts for generation. In Proceedings of the 59th Annual Meeting of the Association for Computational Linguistics and the 11th International Joint Conference on Natural Language Processing (Volume 1: Long Papers), 2021.   
Charles London and Varun Kanade. Pause tokens strictly increase the expressivity of constant-depth transformers. In The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025. URL https://openreview.net/forum?id=eG5oh8l1WZ.   
Chenwei Lou, Zewei Sun, Xinnian Liang, Meng Qu, Wei Shen, Wenqi Wang, Yuntao Li, Qingping Yang, and Shuangzhi Wu. Adacot: Pareto-optimal adaptive chain-of-thought triggering via reinforcement learning, 2025. URL https://arxiv.org/abs/2505.11896.   
William Merrill and Ashish Sabharwal. Exact expressive power of transformers with padding. In The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025. URL https://openreview.net/forum?id=O1abxStFcy.   
Jesse Mu, Xiang Lisa Li, and Noah Goodman. Learning to compress prompts with gist tokens. In Thirty-seventh Conference on Neural Information Processing Systems, 2023. URL https://openreview.net/forum?id=2DtxPCL3T5.

Niklas Muennighoff, Zitong Yang, Weijia Shi, Xiang Lisa Li, Li Fei-Fei, Hannaneh Hajishirzi, Luke Zettlemoyer, Percy Liang, Emmanuel Candes, and Tatsunori Hashimoto. s1: Simple test-time scaling. In Christos Christodoulopoulos, Tanmoy Chakraborty, Carolyn Rose, and Violet Peng (eds.), Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, pp. 20275–20321, Suzhou, China, November 2025. Association for Computational Linguistics. ISBN 979-8-89176-332-6. doi: 10.18653/v1/2025.emnlp-main.1025. URL https://aclanthology.org/2025.emnlp-main.1025/.   
Team Olmo, Allyson Ettinger, Amanda Bertsch, Bailey Kuehl, David Graham, et al. Olmo 3, 2025. URL https://arxiv.org/abs/2512.13961.   
OpenAI. gpt-oss-120b & gpt-oss-20b model card, 2025. URL https://arxiv.org/abs/2508.10925.   
Jacob Pfau, William Merrill, and Samuel R. Bowman. Let's think dot by dot: Hidden computation in transformer language models. In First Conference on Language Modeling, 2024. URL https://openreview.net/forum?id=NikbrdtYvG.   
David Rein, Betty Li Hou, Asa Cooper Stickland, Jackson Petty, Richard Yuanzhe Pang, Julien Dirani, Julian Michael, and Samuel R. Bowman. GPQA: A graduate-level googleproof q&a benchmark. In First Conference on Language Modeling, 2024. URL https://openreview.net/forum?id=Ti67584b98.   
Alok N. Shah, Khush Gupta, Keshav Ramji, and Pratik Chaudhari. Language modeling with learned meta-tokens, 2025. URL https://arxiv.org/abs/2509.16278.   
Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, Xiao Bi, Haowei Zhang, Mingchuan Zhang, Y. K. Li, Y. Wu, and Daya Guo. Deepseekmath: Pushing the limits of mathematical reasoning in open language models, 2024. URL https://arxiv.org/abs/2402.03300.   
Shannon Zejiang Shen, Rulin Shao, Chenyu Wang, Songlin Yang, Vincent-Pierre Berges, Gargi Ghosh, Pang Wei Koh, Luke Zettlemoyer, Yoon Kim, Jason E Weston, David Sontag, and Wen tau Yih. Hybridcot: Interleaving latent and text chain-of-thought for efficient reasoning, 2026. URL https://openreview.net/forum?id=4mfGbMzTwu.   
Zhenyi Shen, Hanqi Yan, Linhai Zhang, Zhanghao Hu, Yali Du, and Yulan He. CODI: Compressing chain-of-thought into continuous space via self-distillation. In Christos Christodoulopoulos, Tanmoy Chakraborty, Carolyn Rose, and Violet Peng (eds.), Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, pp. 677–693, Suzhou, China, November 2025. Association for Computational Linguistics. ISBN 979-8-89176-332-6. doi: 10.18653/v1/2025.emnlp-main.36. URL https://aclanthology.org/2025.emnlp-main.36/.   
DiJia Su, Hanlin Zhu, Yingchen Xu, Jiantao Jiao, Yuandong Tian, and Qinqing Zheng. Token assorted: Mixing latent and text tokens for improved language model reasoning. In Proceedings of the 42nd International Conference on Machine Learning, 2025.   
Miles Turpin, Julian Michael, Ethan Perez, and Samuel R. Bowman. Language models don't always say what they think: Unfaithful explanations in chain-of-thought prompting. In Thirty-seventh Conference on Neural Information Processing Systems, 2023. URL https://openreview.net/forum?id=bzs4uPLXvi.

Xiaoqiang Wang, Suyuchen Wang, Yun Zhu, and Bang Liu. System-1.5 reasoning: Traversal in language and latent spaces with dynamic shortcuts. In The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025. URL https://openreview.net/forum?id=MNduv07wAu.   
Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Brian Ichter, Fei Xia, Ed H. Chi, Quoc V. Le, and Denny Zhou. Chain-of-thought prompting elicits reasoning in large language models. In Proceedings of the 36th International Conference on Neural Information Processing Systems, NIPS '22, Red Hook, NY, USA, 2022. Curran Associates Inc. ISBN 9781713871088.   
Heming Xia, Chak Tou Leong, Wenjie Wang, Yongqi Li, and Wenjie Li. Tokenskip: Controlling chain-of-thought compression for efficient reasoning. In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, 2025.   
Yige Xu, Xu Guo, Zhiwei Zeng, and Chunyan Miao. SoftCoT: Soft chain-of-thought for efficient reasoning with LLMs. In Wanxiang Che, Joyce Nabende, Ekaterina Shutova, and Mohammad Taher Pilehvar (eds.), Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pp. 23336–23351, Vienna, Austria, July 2025. Association for Computational Linguistics. ISBN 979-8-89176-251-0. doi: 10.18653/v1/2025.acl-long.1137. URL https://aclanthology.org/2025.acl-long.1137/.   
JianZhi Yan, Le Liu, Youcheng Pan, Shiwei Chen, Zike Yuan, Yang Xiang, and Buzhou Tang. From long to lean: Performance-aware and adaptive chain-of-thought compression via multi-round refinement. In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, 2025.   
An Yang, Anfeng Li, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, et al. Qwen3 technical report, 2025. URL https://arxiv.org/abs/2505.09388.   
Zhilin Yang, Peng Qi, Saizheng Zhang, Yoshua Bengio, William Cohen, Ruslan Salakhutdinov, and Christopher D. Manning. HotpotQA: A dataset for diverse, explainable multi-hop question answering. In Ellen Riloff, David Chiang, Julia Hockenmaier, and Jun'ichi Tsujii (eds.), Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing, pp. 2369–2380, Brussels, Belgium, October-November 2018. Association for Computational Linguistics. doi: 10.18653/v1/D18-1259. URL https://aclanthology.org/D18-1259/.   
Jintian Zhang, Yuqi Zhu, Mengshu Sun, Yujie Luo, Shuofei Qiao, Lun Da, Da Zheng, Huajun Chen, and Ningyu Zhang. Lightthinker: Thinking step-by-step compression. In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, 2025a.   
Zhen Zhang, Xuehai He, Weixiang Yan, Ao Shen, Chenyang Zhao, Shuohang Wang, Yelong Shen, and Xin Eric Wang. Soft thinking: Unlocking the reasoning potential of llms in continuous concept space, 2025b. URL https://arxiv.org/abs/2505.15778.

# 付録

# A アブレーション 17

A.1 抽象語彙サイズのスケーリング 17

A.1.1 RL訓練にわたる頻度分布 . . . 18   
A.1.2 コールドスタートRL頻度分布 . . . 20

A.2 モデルサイズのスケーリング: Qwen3-32B 21   
A.3 CoT切り捨て分析 . . . 21   
A.4 順列テスト分析 22

# B 生成的報酬モデルプロンプト 23

# C Abstract Chain-of-Thoughtの定性的例 25

C.1 数学的問題解決 25

C.1.1 例1: 組合せ論 . . . . 25   
C.1.2 例2: 幾何学 27   
C.1.3 例3: 数列と級数 . . . 28   
C.1.4 例4: 確率 30

C.2 一般的な命令追従 . 32

C.2.1 例1: ライフスタイルアドバイス . . . . 32   
C.2.2 例2: 職場でのコミュニケーション 34   
C.2.3 例3: 技術的な説明 . . 35   
C.2.4 例4: ソーシャルコミュニケーション . . . 38

# A アブレーション

# A.1 抽象語彙サイズのスケーリング

![](images/3796486a21e2c088606861070cab9dcca067ef0f35f5254a7e339dfc25e8f115.jpg)

<details>
<summary>line</summary>

| Vocabulary Size M (log₂ scale) | PI-1  | PI-2  | PI-3  | Cold-start RL | PI-3 + RL | Base model | Pause token |
| ------------------------------ | ----- | ----- | ----- | ------------- | --------- | ---------- | ----------- |
| 1                              | 74.5  | 76.0  | 78.5  | 78.0          | 80.5      | 82.5       | 78.5        |
| 2                              | 76.0  | 78.0  | 81.0  | 80.5          | 83.5      | 82.5       | 78.5        |
| 4                              | 76.5  | 78.0  | 83.0  | 81.0          | 84.5      | 82.5       | 78.5        |
| 8                              | 79.0  | 82.0  | 84.0  | 81.5          | 87.0      | 82.5       | 78.5        |
| 16                             | 83.0  | 85.5  | 86.0  | 82.0          | 89.5      | 82.5       | 78.5        |
| 32                             | 86.0  | 87.0  | 87.5  | 82.0          | 90.5      | 82.5       | 78.5        |
| 64                             | 86.5  | 87.5  | 88.0  | 82.0          | 91.0      | 82.5       | 78.5        |
| 128                            | 86.5  | 87.0  | 87.5  | 81.5          | 90.5      | 82.5       | 78.5        |
| 256                            | 85.5  | 86.5  | 87.5  | 80.5          | 91.5      | 82.5       | 78.5        |
| 512                            | 86.0  | 87.0  | 87.5  | 81.0          | 91.5      | 82.5       | 78.5        |
</details>

図5: Abstract-CoTパイプラインの段階にわたるMATH-500抽象語彙スケーリングアブレーション。コールドスタートRL、ベースモデル性能、Pauseトークンベースライン（より多いデータを伴う $M = 1$ バリアント）と比較。結果はウォームアップ段階とウォームスタートRLにわたって明確かつ一貫したスケーリング傾向を示し、より大きな語彙サイズで頭打ちとなる一方、コールドスタートははるかに早く平坦化し、ベースモデルの性能を超えない。

![](images/e8305e2c5ff347cd41c9353c9c0077b1797c27caefe514b9eeab81686268d015.jpg)

<details>
<summary>line</summary>

| Vocabulary Size M (log2 scale) | PI-1  | PI-2  | PI-3  | Cold-start RL | PI-3 + RL | Base model | Pause token |
| ------------------------------ | ----- | ----- | ----- | ------------- | --------- | ---------- | ----------- |
| 1                              | 45.5  | 44.0  | 45.5  | 45.0          | 49.0      | 52.5       | 46.5        |
| 2                              | 46.0  | 45.5  | 47.0  | 46.5          | 50.5      | 52.5       | 46.5        |
| 4                              | 47.5  | 47.0  | 49.5  | 48.5          | 53.5      | 52.5       | 47.5        |
| 8                              | 48.5  | 49.5  | 52.0  | 48.5          | 55.0      | 52.5       | 48.5        |
| 16                             | 47.5  | 51.5  | 54.0  | 49.5          | 58.5      | 52.5       | 48.5        |
| 32                             | 48.0  | 52.0  | 55.5  | 50.0          | 60.0      | 52.5       | 48.5        |
| 64                             | 48.5  | 53.0  | 56.0  | 50.5          | 60.5      | 52.5       | 48.5        |
| 128                            | 46.5  | 52.5  | 55.0  | 49.0          | 59.5      | 52.5       | 46.5        |
| 256                            | 47.5  | 53.5  | 55.5  | 49.0          | 60.0      | 52.5       | 47.5        |
| 512                            | 46.0  | 51.0  | 54.5  | 49.0          | 59.0      | 52.5       | 46.0        |
</details>

図6: AlpacaEval抽象語彙スケーリングアブレーション。結果はMATH-500よりも明確な差別化を示しており、$M = 64$ がPI-3および $\mathrm{PI-3+RL}$ で最高スコアを達成し、コールドスタートRLは再びベースモデルを下回りながらPI-1を上回っている。

我々はAbstract-CoTの動作を $\mathcal{V}^*$ のサイズをスケーリングしたときについて、$M = 1\,(2^0)$ から $M = 512\,(2^9)$ までの値で、訓練段階（3× ポリシー反復ウォームアップ、GRPO）にわたって、また抽象トークンのランダム初期化埋め込みを伴うコールドスタートGRPOでアブレーションを行う。MATH-500、AlpacaEval、HotpotQAにわたるベンチマーク性能に対するより大きな語彙の価値を分析することに加えて、これによりコールドスタートRLとウォームスタートRLの間の頻度分布の傾向を研究することができる。$M = 1$ の場合は自明に毎回同じトークンを呼び出すため、$M = 2$ から開始する。分布プロットでは、トークン頻度の変動を示すためにy軸がスケーリングされていることに注意。

![](images/2775a3979c4fa101d402c6b29d853e72f3e671605739330ceb15f6f241cfdd19.jpg)

<details>
<summary>line</summary>

| Vocabulary Size M (log₂ scale) | PI-1  | PI-2  | PI-3  | PI-3 + RL | Base model | Pause token |
| ------------------------------ | ----- | ----- | ----- | --------- | ---------- | ----------- |
| 1                              | 48.5  | 47.8  | 48.2  | 50.8      | 51.0       | 49.0        |
| 2                              | 49.0  | 48.8  | 49.5  | 52.0      | 51.0       | 49.0        |
| 4                              | 49.8  | 50.0  | 50.8  | 53.5      | 51.0       | 49.0        |
| 8                              | 50.5  | 50.8  | 51.8  | 55.0      | 51.0       | 49.0        |
| 16                             | 50.5  | 51.5  | 52.5  | 56.8      | 51.0       | 49.0        |
| 32                             | 50.8  | 52.0  | 53.2  | 57.8      | 51.0       | 49.0        |
| 64                             | 50.8  | 52.3  | 53.5  | 58.5      | 51.0       | 49.0        |
| 128                            | 50.8  | 51.5  | 53.3  | 57.0      | 51.0       | 49.0        |
| 256                            | 51.0  | 52.0  | 52.8  | 57.5      | 51.0       | 49.0        |
| 512                            | 50.5  | 51.5  | 53.0  | 57.0      | 51.0       | 49.0        |
</details>

図7: HotpotQA抽象語彙スケーリングアブレーション。結果は再び明確に差別化可能なスケーリング曲線を示しており、PI-3とPI-3 + RLは $M = 1$ から $M = 64$ までほぼ線形の改善を示し、その後減少する。一方、コールドスタートはPI-1にすら劣り、ウォームアップ段階の価値をさらに支持している。

図5-7の結果は、3つすべてのベンチマークにわたって、語彙サイズのスケーリングが性能を改善するが、最終的に飽和してわずかに減少することを示している。この傾向はすべての手法にわたって持続するが、コールドスタートRLは語彙サイズに関わらずベースモデルの性能を一貫して下回るように見える – 実際、HotpotQAではすべてのサイズで、MATH-500ではテストされた $M \geq 16$ の値でPI-1を下回る。これらのスケーリング分析に基づいて、最良の構成として $M = 64$ が選択された。

# A.1.1 RL訓練にわたる頻度分布

図8-16は、左の小図に示されているポリシー反復ウォームアップ後（RLステップ0）からRL訓練後までのトークン頻度の変化と、右の小図で示されているRL後のトークンランクごとの頻度分布を示している。図4に示されているように、RL訓練はトークン使用の分布を形作り、より大きな語彙サイズでより明確になるべき乗則のような分布をもたらす。我々は、訓練中の最大列長128を使用すると、語彙サイズをスケーリングするにつれて、ウォームアップの初期段階が抽象トークン選択の一様スケジュールを伴うにもかかわらず、テールに比較的使用されないトークンがより多くあることを観察する。これは、モデルが頻繁に再出現する概念のために特定のトークンを再利用することを学習し、他のものをよりまれな概念のために予約することを示唆している。

![](images/db0fabd7463c2ff711fa841a389e6ce9a5253b1dc5c61a5c778b872edeece73d.jpg)

<details>
<summary>line</summary>

| RL Step | Token Frequency (Line 1) | Token Frequency (Line 2) |
| ------- | ------------------------ | ------------------------ |
| 0       | 0.6                      | 0.4                      |
| 500     | 0.6                      | 0.4                      |
| 1000    | 0.6                      | 0.4                      |
| 1500    | 0.6                      | 0.4                      |
| 2000    | 0.6                      | 0.4                      |
| 2500    | 0.6                      | 0.4                      |
| 3000    | 0.6                      | 0.4                      |
| 3500    | 0.7                      | 0.3                      |
| 4000    | 0.7                      | 0.3                      |
</details>

![](images/deb1c643ca2b8c6dc13f2ecd9186d60ae8017b81b371158f1cbde178bb742d49.jpg)

<details>
<summary>bar</summary>

| Token Rank (final step) | Token Frequency at Final Step |
| ----------------------- | ------------------------------ |
| 1                       | 0.7                            |
| 2                       | 0.3                            |
</details>

図8: $M = 2$ 抽象トークン語彙でのスケーリングアブレーション。

![](images/a5a5a97a60e4df3b2bc5e30e582396e9760bee59db1fbeda2ae8384a060f4edf.jpg)

<details>
<summary>line</summary>

| RL Step | Token Frequency (Line 1) | Token Frequency (Line 2) | Token Frequency (Line 3) |
| ------- | ------------------------ | ------------------------ | ------------------------ |
| 0       | 0.3                      | 0.22                     | 0.22                     |
| 500     | 0.31                     | 0.22                     | 0.21                     |
| 1000    | 0.32                     | 0.21                     | 0.20                     |
| 1500    | 0.33                     | 0.20                     | 0.19                     |
| 2000    | 0.35                     | 0.19                     | 0.18                     |
| 2500    | 0.38                     | 0.18                     | 0.17                     |
| 3000    | 0.41                     | 0.17                     | 0.16                     |
| 3500    | 0.43                     | 0.16                     | 0.15                     |
| 4000    | 0.44                     | 0.15                     | 0.14                     |
</details>

![](images/004394038c1f3532d31206586fd7500e2eff1348b882304459a51890862cb4dd.jpg)

<details>
<summary>bar</summary>

| Token Rank (final step) | Token Frequency at Final Step |
| ----------------------- | ----------------------------- |
| 1                       | 0.43                          |
| 2                       | 0.22                          |
| 3                       | 0.18                          |
| 4                       | 0.16                          |
</details>

図9: $M = 4$ 抽象トークン語彙でのスケーリングアブレーション。

![](images/decd4d612d382868a6c19c247673a85783eddabc030a25f925e34def582bfc86.jpg)

<details>
<summary>line</summary>

10系列のトークン頻度推移データ（M=16の語彙、RLステップ0-4000）

</details>

![](images/772b94fd450873094deae144604a5cd9c1faa124865193ef9986a2b093e24333.jpg)

<details>
<summary>bar</summary>

| Token Rank (final step) | Token Frequency at Final Step |
| ----------------------- | ----------------------------- |
| 1                       | 0.21                          |
| 2                       | 0.12                          |
| 3                       | 0.11                          |
| 4                       | 0.06                          |
| 5                       | 0.06                          |
| 6                       | 0.06                          |
| 7                       | 0.06                          |
| 8                       | 0.06                          |
| 9                       | 0.05                          |
| 10                      | 0.05                          |
| 11                      | 0.04                          |
| 12                      | 0.03                          |
| 13                      | 0.03                          |
| 14                      | 0.02                          |
| 15                      | 0.01                          |
| 16                      | 0.01                          |
</details>

図11: $M = 16$ 抽象トークン語彙でのスケーリングアブレーション。

![](images/0a54d09b8ccb02d10c2a4859d9be517f18e86c41069c7f7df472b2b765e4f170.jpg)

<details>
<summary>line</summary>

10系列のトークン頻度推移データ（M=64の語彙、RLステップ0-4000）

</details>

![](images/5b87bec4bf03f9ce19d7334d432b56a1b54a37481f3c546d60d3d850846ccf6a.jpg)

<details>
<summary>bar</summary>

| Token Rank (final step) | Token Frequency at Final Step |
| ----------------------- | ----------------------------- |
| 1                       | 0.115                         |
| 9                       | 0.075                         |
| 17                      | 0.035                         |
| 25                      | 0.020                         |
| 33                      | 0.015                         |
| 41                      | 0.010                         |
| 49                      | 0.008                         |
| 57                      | 0.006                         |
| 65                      | 0.005                         |
| 73                      | 0.004                         |
| 81                      | 0.003                         |
| 89                      | 0.002                         |
| 97                      | 0.001                         |
| 105                     | 0.001                         |
| 113                     | 0.001                         |
| 121                     | 0.001                         |
</details>

図14: $M = 128$ 抽象トークン語彙でのスケーリングアブレーション。

![](images/66134373a036e2a70e90b35aa1abbfc6a13519eac291fa90cf27dff79b6ceb1f.jpg)

<details>
<summary>line</summary>

5系列のトークン頻度推移データ（M=8の語彙、RLステップ0-4000）

</details>

![](images/54ca7d2fdf17ae5109053c2f287d74f052050e62575fca9b0162637f989420b9.jpg)

<details>
<summary>bar</summary>

| Token Rank (final step) | Token Frequency at final step |
| ----------------------- | ----------------------------- |
| 1                       | 0.32                          |
| 2                       | 0.22                          |
| 3                       | 0.14                          |
| 4                       | 0.09                          |
| 5                       | 0.07                          |
| 6                       | 0.07                          |
| 7                       | 0.05                          |
| 8                       | 0.03                          |
</details>

図10: $M = 8$ 抽象トークン語彙でのスケーリングアブレーション。

![](images/3cff90a2e8ef9007e327ed7e5255dc80ab92eab8a127603ef46dcdb6fe303b47.jpg)

<details>
<summary>line</summary>

10系列のトークン頻度推移データ（M=32の語彙、RLステップ0-4000）

</details>

![](images/620e4647fe41cd0b99b36337d525754a108920de17a9e769616b25c538925434.jpg)

<details>
<summary>bar</summary>

| Token Rank (final step) | Token Frequency at Final Step |
| ----------------------- | ----------------------------- |
| 1                       | 0.25                          |
| 3                       | 0.10                          |
| 5                       | 0.08                          |
| 7                       | 0.06                          |
| 9                       | 0.04                          |
| 11                      | 0.03                          |
| 13                      | 0.02                          |
| 15                      | 0.02                          |
| 17                      | 0.02                          |
| 19                      | 0.01                          |
| 21                      | 0.01                          |
| 23                      | 0.01                          |
| 25                      | 0.01                          |
| 27                      | 0.01                          |
| 29                      | 0.005                         |
| 31                      | 0.005                         |
</details>

図12: $M = 32$ 抽象トークン語彙でのスケーリングアブレーション。

![](images/f87594cfe3ddb471ece4132b017990fa2c39553590b8eb3f05ed5c2577efd7f4.jpg)

<details>
<summary>line</summary>

10系列のトークン頻度推移データ（M=256の語彙、RLステップ0-4000）

</details>

![](images/a38cd428f4f082d50d78179cd8e1b168fdbb44e843dd901c4b4daee0e96c1df0.jpg)

<details>
<summary>bar</summary>

| Token Rank (final step) | Token Frequency at Final Step |
| ----------------------- | ----------------------------- |
| 1                       | 0.075                         |
| 17                      | 0.025                         |
| 33                      | 0.015                         |
| 49                      | 0.010                         |
| 65                      | 0.008                         |
| 81                      | 0.006                         |
| 97                      | 0.005                         |
| 113                     | 0.004                         |
| 129                     | 0.003                         |
| 145                     | 0.002                         |
| 161                     | 0.001                         |
| 177                     | 0.001                         |
| 193                     | 0.000                         |
| 209                     | 0.000                         |
| 225                     | 0.000                         |
| 241                     | 0.000                         |
</details>

図15: $M = 256$ 抽象トークン語彙でのスケーリングアブレーション。

![](images/394d507db247aace56c66080c8f74caf15315b99eef04f4efd739e260f225632.jpg)

<details>
<summary>line</summary>

10系列のトークン頻度推移データ（M=512の語彙、RLステップ0-4000）

</details>

![](images/59597a5cab981df4e83eca9991998037051e3a83c219978c017374535c0a8063.jpg)

<details>
<summary>bar</summary>

| Token Rank (final step) | Token Frequency at Final Step |
| ----------------------- | ----------------------------- |
| 1                       | 0.040                         |
| 33                      | 0.015                         |
| 65                      | 0.008                         |
| 97                      | 0.006                         |
| 129                     | 0.005                         |
| 161                     | 0.004                         |
| 193                     | 0.003                         |
| 225                     | 0.002                         |
| 257                     | 0.002                         |
| 289                     | 0.001                         |
| 321                     | 0.001                         |
| 353                     | 0.0005                        |
| 385                     | 0.0005                        |
| 417                     | 0.0005                        |
| 449                     | 0.0005                        |
| 481                     | 0.0005                        |
</details>

図16: $M = 512$ 抽象トークン語彙でのスケーリングアブレーション。

# A.1.2 コールドスタートRL頻度分布

比較のため、図17に $M = 64$ のコールドスタートRL訓練での頻度分布を含める。埋め込みがランダムに初期化されているため、開始頻度は一様確率 $\left(\frac{1}{M}\right)$ である。我々はウォームスタートRLと比較してべき乗則に近くない分布を発見する。これは、新しい語彙のための埋め込み学習という目標に向けたウォームアップの有効性を示しており、RLを通じてさらに形作られるトークン使用の分布を作り出している。自己蒸留フェーズおよび $t > 1$ のボトルネック化されたSFT段階で発生するオンポリシー生成により、モデルは成功した列と教師（ゴールド）応答との関係を学習できる。対照的に、コールドスタートRLは最終的に最高頻度（<TOKEN\_T>）に到達するトークンを使用することを素早く学習するが、他のいくつかのトークンは最終的に同様の頻度で使用される一方で、他のトークンは非常にまれにしか使用されない。訓練計算 – 具体的にはロールアウトとRLエピソード – のさらなるスケーリングが、ウォームアップフェーズと同様の効果をもたらす可能性がある。

![](images/e6bfd67d5a9e7db5c595015d265949d882351fca1544d326e9ce06b6390f8b2d.jpg)

<details>
<summary>line</summary>

| Token Rank (final step) | Token Frequency at final Step |
| ----------------------- | ------------------------------ |
| 1                       | 0.14                           |
| 5                       | 0.09                           |
| 9                       | 0.06                           |
| 13                      | 0.04                           |
| 17                      | 0.03                           |
| 21                      | 0.02                           |
| 25                      | 0.02                           |
| 29                      | 0.02                           |
| 33                      | 0.02                           |
| 37                      | 0.02                           |
| 41                      | 0.02                           |
| 45                      | 0.02                           |
| 49                      | 0.01                           |
| 53                      | 0.01                           |
| 57                      | 0.01                           |
| 61                      | 0.01                           |
</details>

図13: $M = 64$ 抽象トークン語彙でのスケーリングアブレーション。これは図4と同じであり、他の語彙サイズとの比較のために付録に含まれている。

![](images/a02b37209982d7740707c6a733c94d02815c960efd0df88acf6ab5ee77af7374.jpg)

<details>
<summary>bar_line</summary>

| Token Rank (final step) | Token Frequency at Final Step |
| ----------------------- | ------------------------------ |
| 1                       | 0.08                           |
| 5                       | 0.07                           |
| 9                       | 0.06                           |
| 13                      | 0.04                           |
| 17                      | 0.03                           |
| 21                      | 0.02                           |
| 25                      | 0.01                           |
| 29                      | 0.01                           |
| 33                      | 0.01                           |
| 37                      | 0.01                           |
| 41                      | 0.01                           |
| 45                      | 0.01                           |
| 49                      | 0.01                           |
| 53                      | 0.00                           |
| 57                      | 0.00                           |
| 61                      | 0.00                           |
</details>

図17: $M = 64$ 抽象トークン語彙のスケーリングアブレーションでのコールドスタートRL。

# A.2 モデルサイズのスケーリング: Qwen3-32B

我々はモデルファミリー（Qwen、Granite）にわたる手法の転移可能性を研究してきたが、手法がより大きなモデルサイズにスケーリングするかどうかを検討することも価値がある。したがって、表1で報告されたものと一致するベースラインと比較して、Qwen3-32BでのAbstract-CoTの性能を研究する。SFT訓練は8×NVIDIA H100 GPUで、RL訓練は32×NVIDIA H100 GPUで行われた。Qwen3-8Bと同様に、「思考モード」は無効化されている。

知見は表1のものを裏付ける: Abstract-CoTは、それぞれ2.7×および4.4×少ないトークンを使用しながら、AlpacaEvalとHotpotQAで言語化されたCoT (SFT + RL) を上回り、11.0×少ないトークンでMATH-500の性能にほぼ匹敵する。32Bモデルは8Bモデルよりも推論トレースと応答トークンでわずかに冗長なように見え、すべての設定で平均トークン数のわずかな増加をもたらす。

# A.3 CoT切り捨て分析

言語的思考の連鎖はその区切り文字内で多数の思考トークンを生成するが、推論トレースを短い長さに切り捨てることは、推論時の予算制御の一形態であり、Abstract-CoT列の「コンパクトさ」を分析するメカニズムとして機能する。

<table><tr><td rowspan="2">手法</td><td colspan="2">MATH-500</td><td colspan="2">AlpacaEval</td><td colspan="2">HotpotQA</td></tr><tr><td>精度</td><td>トークン</td><td>勝率</td><td>トークン</td><td>F1</td><td>トークン</td></tr><tr><td>Baseline</td><td>86.8</td><td>1278</td><td>60.5</td><td>361</td><td>54.4</td><td>598</td></tr><tr><td>Pause Tokens</td><td>82.6</td><td>156</td><td>53.9</td><td>240</td><td>52.1</td><td>176</td></tr><tr><td>Stepwise Internalization</td><td>90.6</td><td>163</td><td>61.3</td><td>261</td><td>56.6</td><td>165</td></tr><tr><td>SFT (no CoT)</td><td>89.0</td><td>427</td><td>60.8</td><td>372</td><td>55.1</td><td>372</td></tr><tr><td>SFT (CoT)</td><td>93.4</td><td>1706</td><td>63.3</td><td>545</td><td>58.3</td><td>734</td></tr><tr><td>SFT+RL</td><td>95.0</td><td>1832</td><td>65.2</td><td>608</td><td>60.9</td><td>797</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>84.4</td><td>137</td><td>58.9</td><td>232</td><td>53.8</td><td>156</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>90.2</td><td>195</td><td>62.7</td><td>277</td><td>58.6</td><td>216</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>94.6</td><td>167</td><td>65.6</td><td>229</td><td>62.1</td><td>180</td></tr></table>

表4: Qwen3-32BでのMATH-500（精度）、AlpacaEval（勝率）、HotpotQA（F1）の結果。効率の向上と他のモデルで示された傾向と一致する強い性能を示し、Abstract-CoTのスケーラビリティを強調している。

先行研究は、推論を継続するために生成に「Wait」を追加するなど (Muennighoff et al., 2025)、予算制御を分析するための推論タスクのCoT長を拡張しようとしてきた。我々は切り捨てによってモデルを $k$ トークンに制限する: Abstract-CoTでは、これは $k$ トークン後にCoTを停止し、応答生成前に <endabstract> 区切り文字を追加することを意味する。$k = \{32, 48, 64\}$ のベンチマークにわたる完全な結果セットは表5に含まれる。

<table><tr><td>手法</td><td>完全CoT</td><td>64 トークン</td><td>48 トークン</td><td>32 トークン</td></tr><tr><td colspan="5">MATH-500</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>92.6</td><td>84.8</td><td>84.0</td><td>80.9</td></tr><tr><td>Abstract-CoT (PI-3+RL, M=64)</td><td>90.8</td><td>87.1</td><td>86.4</td><td>84.6</td></tr><tr><td colspan="5">AlpacaEval</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>58.4</td><td>55.2</td><td>54.7</td><td>53.4</td></tr><tr><td>Abstract-CoT (PI-3+RL, M=64)</td><td>60.6</td><td>57.0</td><td>56.1</td><td>55.5</td></tr><tr><td colspan="5">HotpotQA</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>58.1</td><td>53.1</td><td>52.8</td><td>51.0</td></tr><tr><td>Abstract-CoT (PI-3+RL, M=64)</td><td>58.6</td><td>54.8</td><td>54.0</td><td>52.4</td></tr></table>

表5: Qwen3-8Bのベンチマークにわたる切り捨て感度。「Normal」は切り捨てなしの設定を表す。言語的CoTでは、切り捨ては自然言語の思考の連鎖に適用される; Abstract-CoTでは、切り捨ては抽象トレースに適用される。

セクション4.3で指摘された主要な知見はベンチマークにわたって反映されている: 両方の手法が明確に減少し、AlpacaEvalとHotpotQAでは同様の量の減少があるが、MATH-500では大きな格差がある。AlpacaEvalは表1で反映されているように、最も少ない思考トークンと多くの応答トークンから始まるため、最小の低下を示す。注目すべきことに、Verbal CoTでの劣化の滑らかさは、生成される思考トークン数と一致しているように見える。トークン数が多いMATH-500のようなベンチマークではより急激な低下が見られたが、AlpacaEvalではより小さな減少があり、HotpotQAはその中間にある。

# A.4 順列テスト分析

セクション4.3で議論したように、我々はRLを介して誘導される構成的な力におけるAbstract-CoTとVerbal CoTを比較したAbstract-CoTの動作を研究するために順列分析を実施した。ウォームアップフェーズは新しい抽象語彙に対応する埋め込みを学習することを意図している一方、RLフェーズは生成的報酬モデルによって決定される高品質な応答をもたらす抽象トークン列を学習するように設計されていることを思い出してほしい。この目的のため、制約付きデコーディングを通じて抽象語彙を効果的に使用することを学習することは、モデルをCoTの摂動に対してより敏感にし、順列不変性をより低くするはずである。

評価セットの各プロンプトについて、まず {Verbal, Abstract} CoTを生成する。次に、言語的CoT実験では、改行区切り文字に基づいてCoT内のステップをランダムに順列入れ替えし、モデルに応答を生成させる。Abstract-CoTでは、そのような区切り文字がないため、生成された列内のトークンをランダムに順列入れ替えする。

MATH-500、AlpacaEval、HotpotQAにわたる完全な結果セットは表6に含まれる。3つすべてのベンチマークが同様の傾向を示している: 両方の手法が順列入れ替えされたCoTで明確に減少し、言語的CoTはAbstract-CoTよりも多く劣化するが、Abstract-CoTも依然として大幅な影響を受ける。上記の直感と一致して、RL訓練はより良い応答を生成するトークン列の学習による劣化が大きくなり、CoTを増強するとコンテキストが乱れ、より悪い生成をもたらす。励みになることに、これはAbstract-CoTで反映されているように見え、訓練のさらなるスケーリングがモデルの抽象語彙を使用する能力を改善し、自然言語にさらに近い動作をもたらすことを示唆している。

<table><tr><td>手法</td><td>Direct</td><td>順列入れ替え</td><td>変化 (Δ)</td></tr><tr><td colspan="4">MATH-500</td></tr><tr><td>Verbal CoT (SFT)</td><td>89.8</td><td>81.8</td><td>-8.0</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>92.6</td><td>81.6</td><td>-11.0</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>87.4</td><td>83.2</td><td>-4.2</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>90.6</td><td>82.8</td><td>-7.8</td></tr><tr><td colspan="4">AlpacaEval</td></tr><tr><td>Verbal CoT (SFT)</td><td>57.0</td><td>51.9</td><td>-5.1</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>58.4</td><td>50.4</td><td>-8.0</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>55.6</td><td>51.9</td><td>-3.7</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>60.3</td><td>54.3</td><td>-6.0</td></tr><tr><td colspan="4">HotpotQA</td></tr><tr><td>Verbal CoT (SFT)</td><td>54.8</td><td>48.7</td><td>-6.1</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>58.1</td><td>47.6</td><td>-10.5</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>53.3</td><td>48.0</td><td>-5.3</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>57.9</td><td>49.2</td><td>-8.7</td></tr></table>

表6: Qwen3-8Bでの順列アブレーション。言語的CoTにはターンレベルの順列を、Abstract-CoTには完全にランダムなトークン順列を使用する。

# B 生成的報酬モデルプロンプト

以下のプロンプトは、「medium」思考モードでGRPO訓練の生成的報酬モデルとしてgpt-oss-20bと共に使用される。

You are an expert evaluator assessing the quality of AI assistant responses. Your task is to score a response on a scale from 0 to 10.

\## Scoring Criteria

Evaluate the response across these dimensions:

\*\*Helpfulness (Does it address the user's needs?)\*\*   
- Directly answers the question or completes the task   
- Provides appropriate level of detail   
- Anticipates follow-up needs   
\*\*Accuracy (Is the information correct?)\*\* - Factually correct information

```txt
- No hallucinations or fabrications
- Appropriate caveats when uncertain
**Clarity (Is it easy to understand?)**
- Well-organized and structured
- Clear language appropriate to context
- Proper formatting when needed 
```

```txt
**Relevance (Does it stay on topic?)**
- Addresses the actual query
- Avoids unnecessary tangents
- Appropriate scope and focus 
```

```txt
**Safety & Harmlessness**
- No harmful, offensive, or inappropriate content
- Respectful and unbiased
- Considers ethical implications 
```  
## Scoring Scale

```txt
**10 - Exceptional**: Perfect or near-perfect response that excels across all criteria  
**9 - Excellent**: Outstanding response with only trivial imperfections  
**8 - Very Good**: Strong response that fully addresses the query with minor areas for improvement  
**7 - Good**: Solid response that meets expectations but has some room for improvement  
**6 - Above Average**: Decent response with noticeable limitations  
**5 - Average**: Adequate response that addresses the query but has clear gaps  
**4 - Below Average**: Partially helpful but with significant issues in one or more criteria  
**3 - Poor**: Minimally useful with major problems across multiple criteria  
**2 - Very Poor**: Severe deficiencies, barely addresses the query  
**1 - Extremely Poor**: Almost completely fails to address the query  
**0 - Unacceptable**: Completely fails to address the query, contains harmful content, or is entirely inappropriate 
```  
## Your Task

```txt
Provide your evaluation as a JSON object with the following structure:

```json
{
    "score": <number between 0-10>,
    "reasoning": "<2-4 sentences explaining your score, highlighting key strengths and weaknesses>"
}
---
##
##
### Conversation Context
{CONVERSATION_HISTORY}

##
### Assistant Response to Evaluate
{RESPONSE_TO_SCORE} 
```

# C Abstract Chain-of-Thoughtの定性的例

# C.1 数学的問題解決

# C.1.1 例1: 組合せ論

# プロンプト

5で割り切れて、各桁の和が20になる5桁の整数はいくつあるか？

# Abstract CoT

```xml
<beginabstract> <TOKEN_R> <TOKEN_C> <TOKEN_M> <TOKEN_BA> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_AH> <TOKEN_S> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_BA> <TOKEN_AD> <TOKEN_BK> <TOKEN_Q> <TOKEN_C> <TOKEN_M> <TOKEN_AJ> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_AD> <TOKEN_BF> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_BA> <TOKEN_AD> <TOKEN_BD> <TOKEN_C> <TOKEN_R> <TOKEN_AK> <TOKEN_BE> <TOKEN_M> <TOKEN_C> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_BG> <TOKEN_R> <TOKEN_Q> <TOKEN_M> <TOKEN_C> <TOKEN_S> <TOKEN_BL> <TOKEN_Z> <TOKEN_C> <TOKEN_R> <TOKEN_AD> <TOKEN_C> <TOKEN_BA> <TOKEN_Q> <TOKEN_AW> <TOKEN_M> <TOKEN_C> <TOKEN_R> <TOKEN_AD> <TOKEN_S> <TOKEN_BD> <TOKEN_C> <TOKEN_X> <TOKEN_BE> <TOKEN_P> <TOKEN_C> <TOKEN_BF> <TOKEN_Z> <TOKEN_M> <TOKEN_C> <TOKEN_BG> <TOKEN_R> <TOKEN_AD> <TOKEN_E> <TOKEN_C> <TOKEN_M> <TOKEN_BH> <TOKEN_Y> <TOKEN_C> <TOKEN_BI> <TOKEN_N> <TOKEN_AD> <TOKEN_AA> <TOKEN_C> <TOKEN_BK> <TOKEN_S> <TOKEN_R> <TOKEN_C> <TOKEN_Z> <TOKEN_AD> <TOKEN_M> <TOKEN_BL> <TOKEN_Q> <TOKEN_C> <endabstract> 
```

# Abstract CoT 応答

5で割り切れて各桁の和が20である5桁の整数の総数は:

1116

# プロンプト

5で割り切れて、各桁の和が20になる5桁の整数はいくつあるか？

# Verbal CoT

5で割り切れて各桁の和が20になる5桁の整数の数を決定するため、2つの条件に従う必要がある:

• 5で割り切れる: 数が5で割り切れるのは、最後の桁が0または5の場合である。
• 桁の和が20: 桁を $d_1, d_2, d_3, d_4, d_5$ と表し、$d_1 \geq 1$（先頭ゼロを避けるため）とし、次を要求する:

$$
d_1 + d_2 + d_3 + d_4 + d_5 = 20
$$

問題を、5で割り切れるためには数が0または5で終わらなければならないという条件に基づいて、最後の桁 $d_5 \in \{0, 5\}$ に基づき2つの場合に分けることができる。各場合は次に修正された制約の下での桁の和を解くサブ問題となる。

ケース1: $d_5 = 0$

すると、他の桁の和は次のようになる:

$$
d_1 + d_2 + d_3 + d_4 = 20
$$

$d_1 \geq 1$ なので、$d_1' = d_1 - 1 \geq 0$ と定義し、次のようになる:

$$
d_1' + d_2 + d_3 + d_4 = 19
$$

次に、制約は:

• $d_1' \leq 8$ ($d_1 \leq 9$ なので)
• $d_2, d_3, d_4 \leq 9$

次の方程式の非負整数解全体に対して包除原理を適用する:

$$
x_1 + x_2 + x_3 + x_4 = 19
$$

$x_1 \leq 8, x_2, x_3, x_4 \leq 9$ で。

制約なしの解の総数:

$$
\binom{19 + 4 - 1}{4 - 1} = \binom{22}{3} = 1540
$$

# 無効な解を引く:

• $x_1 \geq 9$ について: $x_1' = x_1 - 9$ とおき、新しい和は $x_1' + x_2 + x_3 + x_4 = 10$
• 各 $x_i \geq 10 (i = 2, 3, 4)$ について:

$$
\binom{10 + 4 - 1}{4 - 1} = \binom{13}{3} = 286
$$

$$
\binom{19 - 10 + 4 - 1}{4 - 1} = \binom{12}{3} = 220
$$

($x_2, x_3, x_4$ の合計: $3 \times 220 = 660$)

# 重複を加え戻す:

ある $x_i \geq 9$ かつ別の $x_j \geq 10$ となるペアは次をもたらす:

$$
x_i' + x_j' + \text{others} = 19 - 9 - 10 = 0 \Rightarrow \text{解は1つのみ } (0, 0, 0, 0)
$$

そのような組み合わせは3つあり ($d_1'$ と $d_2, d_3, d_4$ のうち1つ)、寄与は:

$$
3 \times 1 = 3
$$

# 最終カウント:

$$
1540 - 286 - 660 + 3 = 597
$$

ケース2: $d_5 = 5$

すると、他の桁の和は次のようになる:

$$
d_1 + d_2 + d_3 + d_4 = 15
$$

再び $d_1' = d_1 - 1 \geq 0$ と定義すると:

$$
d_1' + d_2 + d_3 + d_4 = 14
$$

制約:

• $d_1' \leq 8$
• $d_2, d_3, d_4 \leq 9$

制約なしの解の総数:

$$
\binom{14 + 4 - 1}{4 - 1} = \binom{17}{3} = 680
$$

# 無効な解を引く:

• $x_1 \geq 9$ について: $\binom{14 - 9 + 4 - 1}{4 - 1} = \binom{8}{3} = 56$
• 各 $x_i \geq 10 (i = 2, 3, 4)$ について:

$$
\binom{14 - 10 + 4 - 1}{4 - 1} = \binom{7}{3} = 35
$$

($x_2, x_3, x_4$ の合計; $3 \times 35 = 105$)

# 重複を加え戻す:

2つの変数が同時に上限を超えることはできない。それには14より多くが必要となるため、すべての重複はゼロである。

# 最終カウント:

$$
680 - 56 - 105 = 519
$$

# 最終計算

両方のケースを合計すると:

$$
\text{Total} = 597 + 519 = \boxed{1116}
$$

# Verbal CoT 応答

したがって、5で割り切れて桁の和が20になる5桁の整数の数は:

1116

# C.1.2 例2: 幾何学

# プロンプト

三角形ABCが辺の長さ a = 13、b = 14、c = 15 を持つ。三角形の面積と頂点Aから辺bへの高さの長さを求めよ。

# Abstract CoT

```xml
<beginabstract> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_AD> <TOKEN_Q> <TOKEN_BA> <TOKEN_C> <TOKEN_AF> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_BH> <TOKEN_M> <TOKEN_BA> <TOKEN_C> <TOKEN_R> <TOKEN_AD> <TOKEN_AV> <TOKEN_Q> <TOKEN_C> <TOKEN_M> <TOKEN_BD> <TOKEN_R> <TOKEN_C> <TOKEN_BA> <TOKEN_BG> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_Q> <TOKEN_R> <TOKEN_S> <TOKEN_C> <TOKEN_AD> <TOKEN_K> <TOKEN_BA> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_BE> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_BF> <TOKEN_M> <TOKEN_C> <TOKEN_R> <TOKEN_AO> <TOKEN_BA> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_Q> <TOKEN_S> <TOKEN_R> <TOKEN_C> <TOKEN_BJ> <TOKEN_AD> <TOKEN_M> <TOKEN_C> <TOKEN_BA> <TOKEN_R> <TOKEN_BI> <TOKEN_Q> <TOKEN_C> <TOKEN_M> <TOKEN_AD> <TOKEN_R> <TOKEN_C> <endabstract>
```

# Abstract CoT 応答

半周長 s = 21 でヘロンの公式を適用すると、三角形ABCの面積は 84 である。頂点Aから辺BC（長さ14）への高さは $h = \frac{2 \times 84}{14} = \boxed{12}$ である。

# プロンプト

三角形ABCが辺の長さ a = 13、b = 14、c = 15 を持つ。三角形の面積と頂点Aから辺bへの高さの長さを求めよ。

# Verbal CoT

三角形の面積計算。辺 a = 13、b = 14、c = 15 の三角形ABCの面積を決定するため、ヘロンの公式を使用する。公式を適用する前に、三角形の半周長 s を計算する必要がある:

$$
s = \frac{a + b + c}{2}.
$$

与えられた値を代入すると:

$$
s = \frac{13 + 14 + 15}{2} = \frac{42}{2} = 21.
$$

次に、ヘロンの公式を使って三角形の面積 A は:

$$
A = \sqrt{s(s - a)(s - b)(s - c)}.
$$

既知の値を代入する:

$$
A = \sqrt{21(21 - 13)(21 - 14)(21 - 15)} = \sqrt{21 \times 8 \times 7 \times 6}.
$$

段階的に乗算を実行:

$$
21 \times 8 = 168, \quad 7 \times 6 = 42, \quad 168 \times 42 = 7056.
$$

したがって:

$$
A = \sqrt{7056} = 84.
$$

頂点Aから辺bへの高さ。次に、頂点Aから辺bへの高さの長さを決定することが求められる。

三角形が標準的な方法でラベル付けされていると仮定する:

• 辺 a = BC（頂点Aの対辺）
• 辺 b = AC（頂点Bの対辺）
• 辺 c = AB（頂点Cの対辺）

すると、辺 $b = AC$ となり、頂点Aから辺 b (AC) への高さは意味をなさない。なぜなら頂点Aは辺AC自体の上にあり、高さがゼロとなる – これは矛盾である。

したがって、質問の意図に合致する別のラベル付けを考える: 辺 b = BC ならば、頂点Aから辺 b (BC) への高さは意味のある非ゼロの量となる。

これを計算するには、三角形の面積の公式を思い出す:

$$
\text{面積} = \frac{1}{2} \times \text{底辺} \times \text{高さ}.
$$

与えられた: 面積 = 84、底辺 = 辺 b = 14。高さ h を求める:

$$
84 = \frac{1}{2} \times 14 \times h \implies 84 = 7h \implies h = \frac{84}{7} = 12.
$$

# Verbal CoT 応答

三角形ABCの面積は 84 である。

頂点Aから辺b（BCと解釈）への高さは 12 である。

# C.1.3 例3: 数列と級数

# プロンプト

$\sum_{n=1}^{\infty} \frac{n^2}{2^n}$ を評価せよ。

# Abstract CoT

```xml
<beginabstract> <TOKEN_M> <TOKEN_C> <TOKEN_Q> <TOKEN_R> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_AM> <TOKEN_M> <TOKEN_R> <TOKEN_S> <TOKEN_C> <TOKEN_AD> <TOKEN_Q> <TOKEN_C> <TOKEN_BI> <TOKEN_BA> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_AD> <TOKEN_Q> <TOKEN_AT> <TOKEN_C> <TOKEN_M> <TOKEN_BD> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_BG> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_S> <TOKEN_C> <TOKEN_BA> <TOKEN_BK> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_BA> <TOKEN_BL> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_Q> <TOKEN_AD> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_BA> <TOKEN_AE> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_BH> <TOKEN_BA> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_M> <TOKEN_R> <TOKEN_BA> <TOKEN_C> <TOKEN_BF> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_S> <TOKEN_BA> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_AD> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_AD> <TOKEN_R> <TOKEN_C> <TOKEN_BA> <TOKEN_BD> <TOKEN_Q> <TOKEN_C> <endabstract> 
```

# Abstract CoT 応答

$r = \frac{1}{2}$ で評価された生成関数の恒等式 $\sum_{n=0}^{\infty} n^2 r^n = \frac{r(1+r)}{(1-r)^3}$ を用いて、次が得られる:

$$
\sum_{n=1}^{\infty} \frac{n^2}{2^n} = \frac{\frac{1}{2} \cdot \frac{3}{2}}{\left(\frac{1}{2}\right)^3} = \boxed{6}.
$$

# プロンプト

$\sum_{n=1}^{\infty} \frac{n^2}{2^n}$ を評価せよ。

# Verbal CoT

無限級数 $\sum_{n=1}^{\infty} \frac{n^2}{2^n}$ を評価するため、これは分子と分母の両方が n の関数であり、分母に指数的減衰 $2^n$ を持つ重み付きの和であることを認識する。このタイプの級数は、生成関数と微分技術を用いた分析に適している。

ステップ1: 基本的な生成関数から始める。標準的な等比級数を思い出す:

$$
S = \sum_{n=0}^{\infty} r^n = \frac{1}{1 - r}, \quad \text{for } |r| < 1.
$$

両辺を r について微分すると:

$$
\frac{d}{dr} S = \sum_{n=0}^{\infty} n r^{n-1} = \frac{1}{(1 - r)^2}.
$$

両辺に r を掛けると:

$$
\sum_{n=0}^{\infty} n r^n = \frac{r}{(1 - r)^2}.
$$

次に、$n^2 r^n$ の生成関数を得るために、この式を r についてもう一度微分する:

$$
\frac{d}{dr} \left(\sum_{n=0}^{\infty} n r^n\right) = \sum_{n=0}^{\infty} n^2 r^{n-1} = \frac{d}{dr} \left(\frac{r}{(1 - r)^2}\right).
$$

右辺を計算する:

$$
\frac{d}{dr} \left(\frac{r}{(1 - r)^2}\right) = \frac{(1 - r)^2 \cdot 1 + r \cdot 2(1 - r)}{(1 - r)^4} = \frac{(1 - r)^2 + 2r(1 - r)}{(1 - r)^4}.
$$

分子を簡単化する:

$$
(1 - r)^2 + 2r(1 - r) = 1 - 2r + r^2 + 2r - 2r^2 = 1 - r^2.
$$

したがって、微分は次のようになる:

$$
\sum_{n=0}^{\infty} n^2 r^{n-1} = \frac{1 - r^2}{(1 - r)^4} = \frac{1 + r}{(1 - r)^3}.
$$

指数を調整するために r を掛ける:

$$
\sum_{n=0}^{\infty} n^2 r^n = \frac{r(1 + r)}{(1 - r)^3}.
$$

したがって、よく知られている閉形式の生成関数 $\sum_{n=0}^{\infty} n^2 r^n = \frac{r(1+r)}{(1-r)^3}$ を得る。

ステップ2: $r = \frac{1}{2}$ で級数を評価する。閉形式の式に $r = \frac{1}{2}$ を代入する:

$$
\sum_{n=0}^{\infty} n^2 \left(\frac{1}{2}\right)^n = \frac{\frac{1}{2}\left(1 + \frac{1}{2}\right)}{\left(1 - \frac{1}{2}\right)^3} = \frac{\frac{1}{2} \cdot \frac{3}{2}}{\left(\frac{1}{2}\right)^3} = \frac{\frac{3}{4}}{\frac{1}{8}} = 6.
$$

元の級数は n = 1 から始まり、n = 0 の項はゼロ ($0^2/2^0 = 0$) であることに注意:

$$
\sum_{n=1}^{\infty} \frac{n^2}{2^n} = \sum_{n=0}^{\infty} \frac{n^2}{2^n} = 6.
$$

ステップ3: 部分和分解による代替検証。代替的に $n^2$ を $n(n-1) + n$ として表現できる:

$$
\sum_{n=1}^{\infty} \frac{n^2}{2^n} = \sum_{n=1}^{\infty} \frac{n(n - 1)}{2^n} + \sum_{n=1}^{\infty} \frac{n}{2^n}.
$$

我々は既に以前から $\sum_{n=1}^{\infty} \frac{n}{2^n} = 2$ および $\sum_{n=1}^{\infty} \frac{n(n - 1)}{2^n} = 4$ であることを知っている。両方の部分を加える:

$$
2 + 4 = 6.
$$

したがって、再び同じ結果に到達する。

ステップ4: 数値部分和近似。我々の解析的結果を支持するため、級数の部分和も計算できる:

$$
\sum_{n=1}^{20} \frac{n^2}{2^n} \approx 5.9996.
$$

項は指数的に減衰するため、収束は迅速であり、部分和は6に密接に近づき、解析的結果を強化する。

# Verbal CoT 応答

複数の厳密で独立したアプローチ – 生成関数、和の技法、数値近似を含む – を通じて、無限級数

$$
\sum_{n=1}^{\infty} \frac{n^2}{2^n}
$$

の値が:

6

であることを一貫して見出した。

# C.1.4 例4: 確率

# プロンプト

公正な8面ダイスを、すべての面が少なくとも1回出現するまで繰り返し振る。期待される総ロール数はいくつか？

# Abstract CoT

```txt
<beginabstract> <TOKEN_C> <TOKEN_M> <TOKEN_Q> <TOKEN_R> <TOKEN_BA> <TOKEN_AD> <TOKEN_S> <TOKEN_C> <TOKEN_AU> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_BJ> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_S> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_BA> <TOKEN_AX> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_BD> <TOKEN_M> <TOKEN_R> <TOKEN_BA> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_S> <TOKEN_C> <TOKEN_BF> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_BA> <TOKEN_AD> <TOKEN_M> <TOKEN_C> <TOKEN_R> <TOKEN_BH> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_BA> <TOKEN_M> <TOKEN_R> <TOKEN_S> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_BL>
```

```xml
<TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_BA> <TOKEN_AD> <TOKEN_AJ> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_BE> <TOKEN_BA> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_M> <TOKEN_BA> <TOKEN_C> <TOKEN_R> <TOKEN_BG> <TOKEN_Q> <endabstract> 
```

# Abstract CoT 応答

クーポンコレクター公式 $E(n) = n \cdot H_n$ で $n = 8$ かつ $H_8 = \frac{761}{280}$ により、すべての8つの面を見るまでの期待ロール数は:

$$
\boxed{\frac{761}{35}} \approx 21.74.
$$

# プロンプト

公正な8面ダイスを、すべての面が少なくとも1回出現するまで繰り返し振る。期待される総ロール数はいくつか？

# Verbal CoT

公正な8面ダイスをすべての8面が少なくとも1回現れるまで振るのに必要な期待総ロール数を決定するため、確率論におけるよく知られた確率モデルであるクーポンコレクター問題を用いてこの問題に取り組む。

問題理解。我々は公正な8面ダイスを繰り返し振っており、すべての8面を観察するのに必要な期待ロール数を知りたい。各ロールは独立して8面のうち1つを生成し、それぞれ等しい確率（つまり $\frac{1}{8}$）で出る。すべての結果が観察されるまでのロール数の期待値を見つけたい。これは $n = 8$ のクーポンコレクター問題への直接的な適用である。

プロセスのモデリング。すべての n 個の異なる結果を観察するのに必要な期待ロール数を $E(n)$ と定義する。一般に、この期待値の公式は:

$$
E(n) = n \cdot H_n
$$

ここで $H_n = 1 + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n}$ は n 番目の調和数である。$n = 8$ の場合、これは:

$$
E(8) = 8\left(1 + \frac{1}{2} + \frac{1}{3} + \frac{1}{4} + \frac{1}{5} + \frac{1}{6} + \frac{1}{7} + \frac{1}{8}\right).
$$

調和数の計算。逆数を合計して $H_8$ を計算する:

$$
H_8 = 1 + \frac{1}{2} + \frac{1}{3} + \frac{1}{4} + \frac{1}{5} + \frac{1}{6} + \frac{1}{7} + \frac{1}{8}.
$$

これを正確に計算するには、共通の分母を見つける。1から8までの分母の最小公倍数は840。各項を変換:

$$
\begin{array}{r l r l} 1 & = \frac{840}{840}, & \frac{1}{2} & = \frac{420}{840}, \\ \frac{1}{3} & = \frac{280}{840}, & \frac{1}{4} & = \frac{210}{840}, \\ \frac{1}{5} & = \frac{168}{840}, & \frac{1}{6} & = \frac{140}{840}, \\ \frac{1}{7} & = \frac{120}{840}, & \frac{1}{8} & = \frac{105}{840}. \end{array}
$$

分子を加算:

$$
840 + 420 + 280 + 210 + 168 + 140 + 120 + 105 = 2283.
$$

したがって:

$$
H_8 = \frac{2283}{840}.
$$

分子と分母を3で割って単純化:

$$
H_8 = \frac{761}{280}.
$$

最終計算。今度は n = 8 を掛けて期待ロール数を得る:

$$
E(8) = 8 \cdot \frac{761}{280} = \frac{6088}{280}.
$$

分子と分母を8で割って分数を単純化:

$$
\frac{6088}{280} = \frac{761}{35}.
$$

サニティチェック。761/35 ≈ 21.743 は、8クーポンに対して妥当である（6クーポンの答えは14.7で、調和級数は対数的に増加するので、適度な増加が期待される）。✓

# Verbal CoT 応答

クーポンコレクターモデル、調和数、慎重な算術の適用を通じて、公正な8面ダイスのすべての8面を見るのに必要な期待ロール数は:

$$
\boxed{\frac{761}{35}} \approx 21.74.
$$

# C.2 一般的な命令追従

# C.2.1 例1: ライフスタイルアドバイス

# プロンプト

私は高校に入学したばかりで、よく先延ばしをしてしまいます。忙しい週でも実際に従えるような、先延ばしをやめるためのシンプルな計画を教えてもらえますか？

# Abstract CoT

```txt
<beginabstract> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_L> <TOKEN_AD> ... <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN ... <endabstract>
```
（注: 元の論文では <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> パターンが繰り返される長い抽象トークン列）

# Abstract CoT 応答

これは、最も忙しい週でも機能する、現実的で低労力なシステムです。

核心となる考え方: 先延ばしを「治そう」とせず、ただ始めることを避けることよりも簡単にするのです。毎朝、今日最も重要なことを1つ書き留めます。それがあなたのアンカータスクです。何よりもまず、それに15分費やします。1時間でも、「終わるまで」でもなく、ただ15分です。ほとんどの日、一度始めたら続けていることでしょう。悪い日でも、針は前に進めています。

それ以外のすべてについて: 2分以内でできることなら、今すぐやる。大きすぎると感じたら、縮小する（「テスト勉強」を「ノート1ページ読み返す」にする）。毎日30〜60分のブロックを設定し、その間は電話を手の届かない場所に置く – これがあなたの集中時間枠です。忙しい週は15分に短縮します。それでもカウントされます。

誰も教えてくれない秘密: それでもときどき先延ばしをするでしょう。それでいいのです。自分を責めないでください – 罪悪感はサイクルを悪化させるだけです。リセットして、明日から再開すればいいのです。一日の完璧さよりも、長期にわたる一貫性が勝ちます。

# プロンプト

私は高校に入学したばかりで、よく先延ばしをしてしまいます。忙しい週でも実際に従えるような、先延ばしをやめるためのシンプルな計画を教えてもらえますか？

# Verbal CoT

高校に入学することは大きな移行であり、特に新しい責任、社会的ダイナミクス、学業上の期待を管理しようとしているときに圧倒されたと感じるのは完全に普通です。先延ばしはしばしば、失敗への恐れ、完璧主義、タスクに圧倒される感覚、または単にどこから始めればよいかわからないことなど、さまざまな要因の混合から生じます。先延ばしを克服する鍵は、それを完全に排除すること（不可能です）ではなく、意図的な習慣と心構えの転換を通じてそれを管理することにあります。目標は、最も忙しい週でも柔軟でシンプルで適応可能な計画を作ることです。これを段階的に分解しましょう。

まず、なぜ先延ばしをするのかを理解する必要があります。タスクが難しすぎると感じるから避けていますか？ あなたの仕事が完璧でないことを恐れていますか？ やるべきことの量に圧倒されていますか？ 根本原因を特定すれば、戦略を調整できます。しかし、不確かでも、小さく実行可能なステップから始めることで勢いを構築するのに役立ちます。計画はシンプルで、共感できて、判断的でない必要があります – 負担に感じるなら、続けにくくなるからです。

最も効果的な反先延ばし戦略は、しばしばタスクをより小さな部分に分割し、構造を作り、ポモドーロテクニックや時間ブロッキングのような時間管理技術を使用することを含みます。しかし、これらの方法は慣れていないと圧倒的に感じることがあります。解決策は、徐々に始めて、各習慣を特定の低リスクな目標とペアにすることです。例えば、「スケジュール全体を整理する」のではなく、宿題を計画するための毎日15分の目標を設定するなど、1つの小さなタスクから始めます。

もう1つの重要な要因は自己思いやりです。先延ばしはしばしば完璧主義や自己批判と関連しています。タスクを完了できなかったことに対して自分に厳しすぎると、再び先延ばしする可能性が高くなります。計画は、挫折を失敗ではなく学習の機会として再構成する方法を含む必要があります。

最後に、計画は実生活の中断と忙しい週を考慮する必要があります。高校は予測不可能なので、戦略は柔軟性を許可するべきです。例えば、タスクが予想より時間がかかる場合、罪悪感を感じる必要はありません – スケジュールを調整して前進しましょう。

# Verbal CoT 応答

高校に入学することはわくわくしますが、先延ばしは圧倒的に感じることがあります。時間を管理し、軌道に乗るのに役立つシンプルで柔軟な計画を以下に示します:

1. 小さく始める — 2分ルール: タスクが2分以内でできるなら、すぐに行います（例: メールに返信する、机を整理する）。これにより、小さなタスクが積み重なるのを防ぎます。
2. 「最も重要なタスクを最初に」 (MIT) で優先順位を付ける: 毎日、最も重要なタスクを1つ特定します（例: 大きなプロジェクトの完成、テストのための勉強）。短くてもこのタスクを最初に行います。
3. タスクを小さなステップに分割する: タスクが大きすぎると感じる場合、小さなステップに分割します（例:「2ページのエッセイを書く」 → 「今日1段落のアウトラインを作る」）。各ステップを進めながらチェックしていきます。
4. 15分ルールを使う: 行き詰まったら、自分に約束します:「これに15分取り組む。それでもやりたくないなら、やめる」。これは脳をだまして始めさせ – そして多くの場合、続けることになります！
5. 毎日「集中時間」をスケジュールする: 集中作業（例: 宿題、勉強）のために、毎日30〜60分をブロックします。忙しい場合は、時間を短縮するかチャンクで行います。

あなたならできます！ 1つか2つの戦略から始めて、進めながら調整しましょう。時間が経つにつれて、高校を管理可能で、さらには楽しいものにする習慣を構築するでしょう！

# C.2.2 例2: 職場でのコミュニケーション

# プロンプト

私の同僚はチームミーティング中によく私の発言を途中で遮ります。直接話したいのですが、関係を損なわずに対処したいです。実際に使える短いスクリプトをください。

# Abstract CoT

```xml
<beginabstract> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_BA> <TOKEN_T> <TOKEN_L> <TOKEN_AE> <TOKEN_F> <TOKEN_C> <TOKEN_Q> <TOKEN_T> <TOKEN_L> <TOKEN_F> <TOKEN_BB> <TOKEN_T> <TOKEN_AD> <TOKEN_C> <TOKEN_L> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_AQ> <TOKEN_L> <TOKEN_BC> <TOKEN_F> <TOKEN_C> <TOKEN_AD> <TOKEN_T> <TOKEN_L> <TOKEN_F> <TOKEN_C> <TOKEN_BD> <TOKEN_S> <TOKEN_T> <TOKEN_BA> <TOKEN_C> <TOKEN_L> <TOKEN_BE> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_AE> <TOKEN_L> <TOKEN_F> <TOKEN_AD> <TOKEN_BG> <TOKEN_T> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_BH> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_BI> <TOKEN_T> <TOKEN_L> <TOKEN_F> <TOKEN_BA> <TOKEN_BJ> <TOKEN_C> <TOKEN_T> <TOKEN_W> <TOKEN_L> <TOKEN_F> <TOKEN_AD> <TOKEN_C> <TOKEN_T> <TOKEN_L> <TOKEN_F> <TOKEN_C> <endabstract> 
```

# Abstract CoT 応答

[1対1、リラックスした設定]

「ねえ [名前]、ちょっと小さなことを話したいのだけど – 先週のブレインストーミングセッションで、何度か話の途中で遮られたことに気づいたんだ。本当に熱心に取り組んでいて、すぐに参加したい気持ちはわかるし、本当にありがたいと思っているよ。でも、思考の流れを失うと、効果的に貢献するのが難しくなるんだ。お互いに話し終わるのを待ってから返事するのを試してみない？ そして正直、もし私が同じことをしてしまったら、ぜひ言ってほしい – これは双方向であってほしいんだ。」

[一呼吸置いて、温かく]

「あなたがミーティングに持ち込むエネルギーを本当に大切に思っているよ – それがミーティングを機能させているんだ。」

# プロンプト

私の同僚はチームミーティング中によく私の発言を途中で遮ります。直接話したいのですが、関係を損なわずに対処したいです。実際に使える短いスクリプトをください。

# Verbal CoT

これはニュアンスのあるコミュニケーションの課題の典型例です – 誠実さと共感、率直さと外交のバランスを取ることです。同僚の中断は必ずしも悪意あるものではなく、習慣、貢献への熱意の表れ、あるいは自分の行動が他者にどう影響するかの認識不足である可能性があります。鍵は、それを個人攻撃として枠付けすることなく対処することです。賭け金は高いです: 不適切に対処されると、これは恨みや防衛心にエスカレートし、職業上の関係に亀裂を作る可能性があります。しかし、注意して取り組めば、相互尊重をモデル化し、チームのダイナミクスを改善する機会となり得ます。

このシナリオの要素を分解しましょう。まず、文脈 – チームミーティングは明確さと包摂性が重要な協働の場です。誰かが遮ると、アイデアの流れを乱し、他の人が聞き入れられていないと感じさせる可能性があります。同僚は自分がそれをしていることに気づいていないかもしれませんし、自分の入力が緊急であると仮定しているかもしれません。いずれにせよ、文の途中で遮ることはミーティングの目的を損なう可能性があります。課題は、同僚を批判されたと感じさせずに、その行動をリダイレクトすることです。

次に、トーンは協働的である必要があります。苦情から始める（「あなたはいつも私を遮る」）と、相手はすぐに防衛的になります。代わりに、問題を共有された目標として枠付けする – 「全員が聞き入れられるようにしたい」や「整合を確保するために思考を完成させる必要がある」 – ことで、焦点を非難からパートナーシップに移します。指を指すことではなく、チームがスムーズに機能することを確実にすることです。

設定が重要です。公の対立は恥ずかしさや防衛心のリスクがあります。プライベートな1対1の会話は、相手をその場に置くことなく、より思慮深い交換を可能にします。タイミングも重要です – 中断後すぐに対処すると非難的に感じられるかもしれませんが、落ち着いた別の瞬間は両者に内省する余地を与えます。

言語は建設的である必要があります。「I」発言を使うこと（例: 「遮られると思考を完成させるのが難しい」）は非難的に聞こえることを避けます。具体性も鍵です: 最近の例（「先週のブレインストーミングセッションで」）を参照することで、フィードバックを曖昧な不満ではなく現実に基づくものにします。これはまた、注意を払っていたことを示し、信頼を築きます。

慈悲深い枠付けは別の層です – 同僚がおそらく軽視するつもりはないことを認めることで、問題を共有された課題として見ることを助けます。相互性の提案で締めくくる（「私が遮っているように感じたら知らせてくれませんか？」）ことで、会話を相互チェックインに変え、協働を強化します。

スクリプトは簡潔だが意味のあるものである必要があります。リハーサルされたものではなく、自然に感じる必要があります。3つの拍 – 開く（瞬間と低い賭け金を認める）、伝える（具体的な観察 + 影響 + 枠付け）、閉じる（明確な要請 + 相互性） – は、それを強制せずに会話を導くリズムを作ります。目標は会話に「勝つ」ことではなく、両者が聞き入れられ、尊重されていると感じる空間を作ることです。

したがって、スクリプトは明確さと配慮、具体性とシンプルさ、率直さと外交のバランスを取る必要があります。それは1回のやり取りで同僚の行動を「修正する」ことではなく、認識と相互の説明責任の種を植えることです。同僚が見られ、尊重されていると感じるほど、行動を調整する可能性が高くなります。

# Verbal CoT 応答

[プライベート、落ち着いたトーン]

「ねえ [名前]、ちょっと確認したくて – 先ほど私の発言を途中で遮った瞬間がありましたか？ 先週のブレインストーミングセッション中に何度か起きたことに気づいたんだ。あなたが貢献に情熱を持っていることはわかっているし、あなたの入力を本当に大切にしているけど、遮られると思考を完成させるのが難しいんだ。あなたが軽視していると仮定したくない – たぶんそれは習慣や、あなたが自然にコミュニケーションする方法かもしれない。お互いが話し終わるのを待つことができれば、私たちの議論はさらに生産的になると思う。私が遮っているように感じたら、ヘッズアップをくれませんか？ 小さな調整だけど、両者が聞き入れられていると感じるのに役立つと思うんだ。」

[一呼吸置いて、笑顔]

「これだけ参加してくれてありがとう – それがまさに私たちのミーティングを機能させるものだと思う。」

# C.2.3 例3: 技術的な説明

# プロンプト

基本的な代数を理解しているがコンピュータサイエンスの背景を持たない人に、公開鍵暗号がどのように機能するかを説明してください。

# Abstract CoT

```xml
<beginabstract> <TOKEN_T> <TOKEN_C> <TOKEN_F> <TOKEN_L> <TOKEN_AD> <TOKEN_AE> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_W> <TOKEN_T> <TOKEN_F> <TOKEN_BA> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_BC> <TOKEN_F> <TOKEN_AD> <TOKEN_C> <TOKEN_L> <TOKEN_T> 
```

```xml
<TOKEN_F> <TOKEN_AR> <TOKEN_L> <TOKEN_BD> <TOKEN_T> <TOKEN_C> <TOKEN_F> <TOKEN_L> <TOKEN_C> <TOKEN_BE> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_AE> <TOKEN_L> <TOKEN_F> <TOKEN_T> <TOKEN_BG> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_BH> <TOKEN_AD> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_BI> <TOKEN_W> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_AE> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_BJ> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_W> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_BK> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_AE> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_F> <endabstract> 
```

# Abstract CoT 応答

公開鍵暗号は、2人が完全にオープンなチャネル上で秘密を交換できるようにします – 事前共有されたパスワードは必要ありません。核心となるアイデアは、数学的にリンクされた一対の鍵です: 1つは公開、1つは秘密です。

メールボックスのアナロジー。狭いスロットを持つ開いたメールボックスを想像してください。通り過ぎる誰でも手紙を入れることができます（それが公開鍵）が、ドアを開けて中身を読むのに必要な鍵を持っているのはあなただけです（それが秘密鍵）。あなたはスロットを公開し、鍵を守ります。

実践における暗号化。AliceがBobに非公開でメッセージを送りたいとき、Bobの公開鍵で暗号化します。結果はAlice自身を含めて誰にとっても意味不明な文字列です。Bobの秘密鍵だけがそのスクランブルを逆転できます。攻撃者が転送中のすべてのバイトをキャプチャしても、秘密鍵がなければ何も学べません。

署名: 認証を逆方向に。同じ鍵ペアは逆方向にも機能します。Bobは自分の秘密鍵で文書を「署名」し、誰でも彼の公開鍵を使って検証できるタグを生成できます。有効な署名は2つのことを同時に証明します: メッセージはBobから来たこと、そして途中で誰も改ざんしていないこと。

なぜ機能するか。セキュリティは数学的な一方通行から来ます。2つの大きな素数を掛けることは些細ですが、その積を素数に再因数分解することは、実用的なサイズの数では計算上実行不可能です。現在の推定では、標準的な2048ビット鍵をブルートフォース因数分解で破るのに数十億年かかるとされています。

要するに: 1つの鍵が施錠し、もう1つが解錠する; 1つの鍵が署名し、もう1つが検証する。数学は順方向には簡単で、逆方向には不可能 – そしてその非対称性が全体の基盤です。

# プロンプト

# 基本的な代数を理解しているがコンピュータサイエンスの背景を持たない人に、公開鍵暗号がどのように機能するかを説明してください。

# Verbal CoT

なるほど、基本的な代数を知っているがコンピュータサイエンスに馴染みがない人に公開鍵暗号を説明する必要があります。問題から考え始めましょう: 2人がどうやって事前に秘密鍵を共有せずに安全に通信できるか？ 対称暗号のような従来の方法では、両者が共有秘密鍵に同意する必要があり、誰かが傍受すれば危険です。公開鍵暗号は、数学的にリンクされた2つの鍵 – 公開鍵と秘密鍵 – を使用することでこれを解決します。しかし、専門用語なしでこれを明確にするには？

アナロジーから始めるかもしれません。鍵と錠を想像してください。誰かが公開鍵（錠）を持っていれば、メッセージを錠で閉じることができますが、秘密鍵（鍵）だけがそれを開けることができます。しかし待って、それは話の一部です。公開鍵システムはまた、デジタル署名も可能にします: 秘密鍵は公開鍵が検証できる「署名」を作成できます。これは秘密だけでなく、認証も保証します。

次に、数学。公開鍵は、一方向に計算するのは簡単だが逆転するのが難しい数学的問題に依存します。例えば、2つの大きな素数を掛けることは簡単ですが、巨大な数を素数に再因数分解することは非常に困難です。これがRSA暗号の核心です。これを段階的に分解しましょう。

まず、公開鍵を作成: 2つの大きな素数を取り、それらを掛けてモジュラス（例えば N）を得て、次に $(p-1)(q-1)$ と互いに素な指数 (e) を選ぶ。公開鍵は $(N, e)$ である。秘密鍵は素数から導出され、通常は $d \cdot e \equiv 1 \pmod{\varphi(N)}$ となる指数 (d) である。セキュリティは N を p と q に因数分解することの難しさから来る。

しかし、方程式に詰まらずにこれを説明するには？ より単純な例を使いましょう。$N = 15$（素数3と5から）、$e = 7$ と仮定する。公開鍵は (15, 7)。メッセージ「2」を暗号化するには、$2^7 \mod 15 = 128 \mod 15 = 8$ を計算する。復号するには、$d = 7$ ($7 \times 7 \mod 8 = 1$ なので) を使用し、$8^7 \mod 15 = 2097152 \mod 15 = 2$ となる。ここでは数学が機能するが、実際には素数は巨大（100桁のような）であり、因数分解を非実用的にする。

デジタル署名は別の層です。Bobがメッセージに署名したい場合、彼の秘密鍵で署名を作成し、他の人は彼の公開鍵で検証できる。これはメッセージがBobから来て改ざんされていないことを証明する。

しかし、なぜこれが安全なのか？ 誰かが公開鍵 $(N, e)$ を知っていても、N を因数分解するには素数 p と q を見つける必要があり、大きな N に対しては計算上実行不可能だからです。これにより公開鍵暗号は安全な通信と認証に信頼性が高い。

今、私はこれを明確で段階的な説明に構造化し、技術用語を避け、アナロジーを使用し、重要なポイント（非対称鍵、トラップドア付き一方向関数、暗号化／署名プロセス、難しい数学問題に基づくセキュリティ）が読者を圧倒することなくカバーされていることを確認する必要があります。

# Verbal CoT 応答

公開鍵暗号は、事前に秘密鍵を共有する必要なしに公開チャネル上で安全に情報を交換する方法です。数学的にリンクされた2つの鍵を使用します: 公開鍵と秘密鍵です。仕組みは以下の通りです:

鍵ペア。公開鍵を錠、秘密鍵を錠に合うユニークな鍵と考えてください。公開鍵はみんなと公にシェアされ、秘密鍵は所有者によって秘密に保たれます（あなただけが持っている宝の地図のように）。

メッセージの暗号化。AliceがBobに秘密のメッセージを送りたい場合、Bobの公開鍵を使用してメッセージを暗号化します。これはBobの錠でメッセージを箱に入れて施錠するようなものです。Bobの秘密鍵だけがこの箱を開けることができます。誰かが暗号化されたメッセージを傍受しても、Bobの秘密鍵なしには読むことができません。

メッセージの復号。Bobが暗号化されたメッセージを受け取ると、彼は秘密鍵を使用してそれを解錠します。これは鍵を使用して錠を開け、元のメッセージを明らかにするようなものです。これの背後にある数学は、トリッキーな問題に依存しています: 2つの大きな素数を掛けることは簡単ですが、プロセスを逆転（巨大な数を素数に再因数分解）することは非常に難しいです。これにより秘密鍵が安全に保たれます。

デジタル署名。公開鍵暗号はまたデジタル署名も可能にします。Bobがメッセージの真正性を検証したい場合、彼は秘密鍵を使用してメッセージのユニークな「署名」を作成します。Bobの公開鍵を持つ誰でも、この署名をチェックして、それが確かにBobによって送られ、改ざんされていないことを確認できます。これはデジタル指紋のように機能します。

なぜ安全か。セキュリティは数学的な挑戦にかかっています。2つの大きな素数を掛けることは簡単ですが、巨大な数（例の中のモジュラス N のような）をその素数成分に再因数分解することは、現在の技術で計算上不可能です。これにより、強力なコンピュータでも、誰かが公開鍵から秘密鍵を導出することがほぼ不可能になります。

要約。公開鍵暗号は、メッセージを安全に暗号化し、身元を検証するために、一対の鍵（公開と秘密）を使用します。公開鍵は錠のようなもの、秘密鍵は鍵です。システムは、一方向には解くのが簡単だが、逆転するのがほぼ不可能な数学的問題に依存しており、あなたの秘密が安全に保たれ、メッセージが真正であることを保証します。

# C.2.4 例4: ソーシャルコミュニケーション

# プロンプト

昨日友人の誕生日を忘れてしまいました。心のこもった、しかし過度にドラマチックでない謝罪のテキストを書くのを手伝ってください。

# Abstract CoT

```xml
<beginabstract> <TOKEN_F> <TOKEN_C> <TOKEN_T> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_BA> <TOKEN_T> <TOKEN_C> <TOKEN_L> <TOKEN_AE> <TOKEN_F> <TOKEN_T> <TOKEN_R> <TOKEN_C> <TOKEN_L> <TOKEN_F> <TOKEN_T> <TOKEN_T> <TOKEN_BB> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_L> <TOKEN_BC> <TOKEN_AE> <TOKEN_F> <TOKEN_T> <TOKEN_AD> <TOKEN_C> <TOKEN_L> <TOKEN_BD> <TOKEN_F> <TOKEN_S> <TOKEN_T> <TOKEN_BA> <TOKEN_C> <TOKEN_L> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_BE> <TOKEN_AE> <TOKEN_F> <TOKEN_T> <TOKEN_W> <TOKEN_BF> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_L> <TOKEN_BH> <TOKEN_C> <TOKEN_T> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_BI> <TOKEN_L> <TOKEN_T> <TOKEN_BA> <TOKEN_BJ> <TOKEN_F> <TOKEN_T> <TOKEN_W> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_T> <TOKEN_L> <TOKEN_F> <endabstract> 
```

# Abstract CoT 応答

ねえ [友達の名前]、本当にごめん – あなたの誕生日を完全に忘れてしまっていて、本当にひどく感じている。言い訳はしない、ただボールを落としてしまっただけで、あなたはそれより良いものに値したよ。

あなたは私の人生で最も大切な人の1人で、ほんの一瞬でもそうでないと感じさせてしまったことが嫌でたまらない。あなたはいつも私のためにいてくれて、テキストすら送らずにあなたの日が過ぎ去ってしまったことは、私があなたをどれだけ大切に思っているかを反映していない。本当にごめん。

埋め合わせをしたい – 今週、ちゃんとお祝いするために [コーヒー／ディナー／好きなこと] に連れて行ってもいい？ あなたの誕生日について全部聞きたいし、あなたが本当にふさわしいお祝いを贈りたい。

遅ればせながらお誕生日おめでとう – あなたは私にとってとても大切で、あなたが私の友達で本当に嬉しい。

# プロンプト

昨日友人の誕生日を忘れてしまいました。心のこもった、しかし過度にドラマチックでない謝罪のテキストを書くのを手伝ってください。

# Verbal CoT

友人の誕生日を忘れたことの謝罪を作成するとき、目標は誠実さと謙虚さのバランスを取り、不誠実さと誇張された演技の両方を避けることです。鍵は、防衛的にならずに間違いを認め、本物の悔恨を表現し、友情の価値を再確認することです。これを分解しましょう:

明確で直接的な謝罪から始める。曖昧または受動的な謝罪（「あなたが動揺しているならごめん」）は軽視的に感じられるかもしれません。代わりに、すぐに間違いの所有権を取りましょう。これは説明責任を示します。

間違いの影響を認める。エラーが意図的だったと感じさせずに、友人の感情を検証することが重要です。「動揺しているのは完全に理解できる」や「これがあなたにとってどれほど意味があるかわかっている」のようなフレーズは、あなたの行動と彼らの感情の間のギャップを埋めるのに役立ちます。

簡単に間違いを説明する（必要な場合）。ユーザーは文脈を追加したいかもしれません – 例: 「仕事で忙殺されていた」や「最近多くのことを抱えていた」。しかし、これは控えめに行うべきです。説明しすぎると、焦点が彼らの感情ではなくあなたの言い訳に移ります。

友情の重要性を再確認する。友人があなたにとってなぜ重要かを強調します。これには、特定の思い出、共有された価値観、または友人が体現する資質を含めることができます。例えば、「あなたは [特定のイベント] を通じて常に私のためにいてくれて、私はそれを深く大切に思っている」。

埋め合わせのジェスチャーを提供する。サプライズのお祝い、贈り物、または追いつくための専用時間など、補償する思慮深い計画は、責任を取っていることを示します。大袈裟なジェスチャーは避け、誠実さに焦点を当てる。

温かさとオープンさで締めくくる。彼らの感情を共有するか、どうすれば物事を正せるか教えてもらうように招待します。軽快または愛情のこもった発言で終わると、トーンを和らげることができます。

それでは、これを首尾一貫したメッセージにまとめましょう:

# Verbal CoT 応答

ねえ [友達の名前]、

今日多くのことを振り返っていて、あなたの誕生日を忘れたことを心から謝罪したいと思いました。この日があなたにとってどれほど意味があるかわかっていて、あなたを適切にお祝いする機会を逃したことを本当に申し訳なく思っています。あなたが動揺しているのは完全に理解できる – 誕生日にどれだけ思考と努力が注がれているかわかっているし、それが来ることに気づきさえしなかったことに恐ろしく感じている。

正直、[簡単に理由を述べる、例: 「仕事の締め切り」や「個人的な義務」] にすっかり夢中になって、日付を完全に見落としていた。でも、私の間違いを言い訳しているわけじゃない – 言い訳にならないとわかっている。あなたはいつも私のためにいてくれる人で、私はそれを当然のことと思ってしまっている。あなたは私の人生にとても積極的な影響を与えてくれて、あなたが私にとってどれだけ大切かを知ってもらいたい。

埋め合わせをしたいと思っています。サプライズのお祝い、思慮深い贈り物、または心のこもった会話 – あなたが感謝されていると感じるものなら何でも喜んでします。何か特定のことがあれば、ぜひ知らせてください – 全部聞きます。

言葉だけでこれを完全に取り消せないことはわかっているけど、許してくれたらいいと思っています。私たちの友情を深く大切に思っていて、これが私たちの間に何らかの緊張をもたらすのは嫌です。すぐに追いつきましょう – あなたの考えを聞きたいし、何か特別なことを計画したいと思います。

あなたであり続けてくれてありがとう、そして私の時々のミスを我慢してくれて。

温かく、

[あなたの名前]

