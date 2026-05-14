# ベイズ求積としての等角予測 (Conformal Prediction as Bayesian Quadrature)

Jake C. Snell 1 Thomas L. Griffiths 1 2

# 概要

機械学習に基づく予測システムが高リスクな状況で利用されることが増えるにつれ、デプロイ後にそのような予測モデルがどのような性能を示すかを理解することが重要になっている。等角予測 (conformal prediction) のような分布フリーな不確実性定量化手法は、モデルの詳細が隠されたブラックボックスモデルであっても、被るであろう損失について保証を与える。しかし、これらの手法は頻度論的確率に基づいているため、適用範囲が不当に制限されている。本論文では、等角予測の中心的な側面をベイズの観点から再検討し、頻度論的保証の欠点を明らかにする。我々は、ベイズ求積に基づく実用的な代替手法を提案する。これは、解釈可能な保証を提供し、テスト時に観測される可能性が高い損失の範囲についてより豊かな表現を与えるものである。

# 1. はじめに

深層学習に基づく機械学習システムは、医療診断や金融アプリケーションなど、高リスクな状況でますます使用されている。こうした状況は、これらのシステムの性能に対して独自の制約を課す。すなわち、集計レベルで良好な結果を生み出すだけでなく、公正に行動し、害が生じる確率が低いことを保証する必要がある。しかし、深層学習に基づく予測モデルは解釈が難しく、商用モデルは訓練に用いた手法についてほとんど情報を提供しない傾向が強まっている。これにより新たな課題が生じている。すなわち、モデルがどのように訓練されたか、あるいはどのような状況で使用されるかについて多くの仮定を置かずに、モデルがデプロイに適しているかを柔軟かつ確実に定量化するにはどうすればよいか、という問題である。

不確実性の定量化に関する最近の研究では、等角予測 (Vovk et al., 2005) に基づく手法が用いられており、

1Department of Computer Science, Princeton University 2Department of Psychology, Princeton University. Correspondence to: Jake C. Snell <jsnell@princeton.edu>.

Proceedings of the 42 nd International Conference on Machine Learning, Vancouver, Canada. PMLR 267, 2025. Copyright 2025 by the author(s).

これらは分布フリーの方法でモデル性能の保証を提供することを目的としている。しかし、これらの手法は頻度論的統計学のアイデアに基づいており、特定のモデルに関して利用可能な事前知識を組み込むのが困難である。例えば、特定の状況では遭遇する可能性が高いデータの分布についていくつかの情報にアクセスでき、その情報を活用することでモデルの性能に対するより厳密な保証を構築することができる。さらに、これらの手法は、実際の観測集合に焦点を当てるのではなく、観測されない多数のデータセットにわたって平均化された期待損失を制御することに重点を置いている。

本論文では、モデル性能を保証するための手法をベイズ的観点から見ることでどのように理解・拡張できるかを示す。我々は、特定の観測に関連付けられた分位点値の不確実性を明示的にモデル化するフレームワークを開発し、観測データによって適切に制約された、モデルがデプロイされる可能性のある分布を特徴付けるためのノンパラメトリックなツールを提供する。このフレームワークにより、統計的予測解析 (Aitchison & Dunsmore, 1975) や確率的数値計算 (Cockayne et al., 2019; Hennig et al., 2022) の分野の手法を活用し、解釈可能で利用可能な情報を適応的に活用する保証を構築できる。

我々は、2 つの一般的な不確実性定量化手法、すなわち分割等角予測 (Vovk et al., 2005; Papadopoulos et al., 2002) と等角リスク制御 (Angelopoulos et al., 2024) が、いずれも我々のフレームワークの特殊ケースとして再現できることを示す。我々のアプローチは、これらの手法の性能をより完全に特徴付ける。なぜなら、単一の点推定値ではなく、起こりうる結果の完全な分布を決定できるからである。我々のアプローチはベイズ確率に基づいているため、単調性や分布に関する仮定など、これらのモデルの性能評価に関連する知識が存在する場合は容易に組み込むことができ、存在しない場合は既存の手法をデフォルトとして使用できる。我々の結果は、ベイズ確率は事前分布を指定する必要があるためにしばしば敬遠されるが、実際には分布フリーの不確実性定量化に非常に適していることを示している。

# 2. 背景

等角予測手法は、ブラックボックス予測モデルの上にラッパーを適用し、それらを統計的解析の対象とすることを可能にする。将来の性能に関する意味のある予測を生成するためには、デプロイ条件を代表する小さな校正データセット (calibration dataset) にアクセスできることが仮定される。このデータセット上での性能が、将来の性能に関する予測を生成する基礎となる。我々はまず、既存の分布フリー不確実性定量化手法とベイズ求積手法をレビューする。

# 2.1. 分布フリー不確実性定量化手法

不確実性定量化手法は、$X _ { 1 } , \ldots , X _ { n }$ および $Y _ { 1 } , \dots , Y _ { n }$ からなる校正集合に基づいて、入力 X を出力 Y に写すブラックボックス予測モデルの将来の性能に対して保証を与える。異なるアプローチは異なる方法でこれを行う。これらの手法に関する詳細は、Shafer & Vovk (2008) または Angelopoulos & Bates (2023) を参照されたい。

**分割等角予測 (Split Conformal Prediction)** 分割等角予測 (Vovk et al., 2005; Papadopoulos et al., 2002) の目的は、高い確率で真の出力を含む予測集合または予測区間を生成することである。これはしばしばカバレッジ水準 $1 - \alpha$ で表される。これは、予測器の出力と真の値の不一致を測定するスコア関数 $s ( x , y )$ に依存する。

等角保証は次式で与えられる。

$$
\operatorname * {P r} \left(Y _ {n + 1} \notin \mathcal {C} (X _ {n + 1})\right) \leq \alpha , \tag {1}
$$

ここで

$$
\mathcal {C} (X _ {n + 1}) = \{y: s (X _ {n + 1}, y) \leq \hat {q} \} \tag {2}
$$

であり、qˆ は $\begin{array} { r l } { s _ { 1 } } & { { } = } \end{array}$ n $s ( X _ { 1 } , \stackrel { \cdot } { Y _ { 1 } } ) , \ldots , s _ { n } \ = \ s \stackrel { \prime \prime } { ( X _ { n } , Y _ { n } ) }$ の ⌈(n+1)(1−α)⌉ 分位点である。ここで、$ { \mathcal { C } } ( X _ { n + 1 } )$ は真の出力を含むことを目指す予測集合または予測区間である。

**等角リスク制御 (Conformal Risk Control)** 等角リスク制御 (Angelopoulos et al., 2024) では、目的は等角予測を、単一のパラメータ λ の単調関数である一般的な損失関数に一般化することである。等角リスク制御 (CRC) は、カバレッジ保証 (1) を 0-1 損失の期待値とみなすことで進める。損失の最大値は B であり、設計上、等角保証を満たす設定 $\lambda _ { \operatorname* { m a x } }$ が存在するという意味で、問題は「達成可能 (achievable)」であると仮定される。さらに、各損失関数 $L _ { i } ( \lambda )$ は λ の単調非増加関数であると仮定される。等角リスク制御によって与えられる保証は次の形をとる。

$$
E \left(\ell (\mathcal {C} _ {\hat {\lambda}} (X _ {n + 1}), Y _ {n + 1})\right) \leq \alpha , \tag {3}
$$

ここで

$$
\hat {\lambda} = \inf \left\{\lambda : \frac {n}{n + 1} \hat {R} _ {n} (\lambda) + \frac {B}{n + 1} \leq \alpha \right\} \tag {4}
$$

であり、$\begin{array} { r } { \hat { R } _ { n } ( \lambda ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } L _ { i } ( \lambda ) } \end{array}$ は経験リスクである。

# 2.2. ベイズ求積

ベイズ求積 (Diaconis, 1988; O'Hagan, 1991) は、被積分関数の不確実性を考慮できる積分計算のための一般的な手法である。これは、次の 4 ステップで積分 $\textstyle \int _ { a } ^ { b } f ( x )$ dx の値を推定する。(1) 関数に事前分布 $p ( f )$ を置く、(2) f を $x _ { 1 } , x _ { 2 } , \ldots , x _ { n }$ で評価する、(3) ベイズの規則により f の観測値を所与とした事後分布を計算する、(4) $\textstyle \int _ { a } ^ { b } f ( x )$ dx を推定する。$f ( x _ { i } ) = y _ { i }$ (i = 1, 2, . . . , n) と仮定する。f の事後分布は次式で与えられる。

$$
p (f \mid x _ {1: n}, y _ {1: n}) \propto p (f) \prod_ {i = 1} ^ {n} \delta (y _ {i} - f (x _ {i})), \tag {5}
$$

ここで $\delta ( \cdot )$ はディラックのデルタ関数である。事後平均は積分の推定値を与える。

$$
\int_ {a} ^ {b} f (x) d x \approx \int_ {a} ^ {b} f _ {n} (x) d x, \text { where } \tag {6}
$$

$$
f _ {n} (t) = E (f (t) \mid x _ {1: n}, y _ {1: n}). \tag {7}
$$

台形則のような多くの古典的な求積手続きが、関数にガウス過程の事前分布を置くことによって再現できることが示されている (Karvonen & Sarkk¨a, 2017)。

# 2.3. まとめと展望

ベイズ求積は、主に数値的な手法がベイズ推論にどのように接続されうるかを示す例であり、そうすることで、事前分布を介して組み込むことができる、基底となる関数に関する追加情報を許容する可能性がある。次節では、同様のアプローチが等角予測にどのように適用できるかを見て、既存の分布フリー不確実性定量化手法を再現するベイズ的フレームワークを特定する。これを行う上での課題は、ベイズモデルから得られる種類の保証を求めると同時に、基底となる分布に関する仮定を可能な限り一般的にしたいということである。我々は、確率的数値計算に着想を得たアプローチを通じてこの問題を解決し、校正集合に基づいて基底となる分布のノンパラメトリックな特徴付けを構築する。

# 3. 決定理論的定式化

本節では、分割等角予測と等角リスク制御が、一般的な決定問題のインスタンスとしてどのように定式化できるかを示す。

$z = ( z _ { 1 } , \ldots , z _ { n } )$ を校正データの集合とし、各観測 $z _ { i } = ( x _ { i } , y _ { i } )$ は入力と真のラベルから構成される。θ を、データに対する共有密度 $f ( z _ { i } \mid \theta )$ を定義する自然の真の状態を表すものとする。1 新しいテスト点 $z _ { \mathrm { n e w } }$ も同じ分布を持つと仮定する。λ を、校正データに基づいて選択する必要がある制御パラメータ (例えば閾値) とする。我々は、自然の真の状態が θ であるときに λ を選択することによって生じる損失を定量化する損失関数 $L ( \theta , \lambda )$ の存在を仮定する。

決定理論的な目的は、リスクを制御する決定規則 $\lambda ( z )$ を選択することである。

$$
R (\theta , \lambda) = \int L (\theta , \lambda (z)) f (z \mid \theta) d z. \tag {8}
$$

任意の自然の状態 θ に対して頑健になるように λ を選ぶことが望ましい場合が多い。最大リスクは次のように定義される。

$$
\bar {R} (\lambda) = \sup _ {\theta} R (\theta , \lambda). \tag {9}
$$

分布フリー不確実性定量化の応用では、(例えば出力空間全体を覆う予測集合を作ることで) 任意に低いリスクを達成することはしばしば自明である。したがって、我々はリスクが定数 α によって上から有界となる決定規則を見つけたい。

$$
\bar {R} (\lambda) \leq \alpha , \tag {10}
$$

そして、(予測集合のサイズの期待値などの) 別の基準を用いてこれらの中から選択する。我々は、(10) を満たす規則を α-許容可能 (α-acceptable) な決定規則と呼ぶ。

# 3.1. 分割等角予測の再現

ここでは、分割等角予測がこの決定理論的問題の特殊ケースであることを示す。$L _ { \mathrm { s c p } } ( \theta , \lambda )$ をミスカバレッジ損失 (miscoverage loss) とする。

$$
\begin{array}{l} L _ {\mathrm{scp}} (\theta , \lambda) = \operatorname * {P r} \{s (z _ {\mathrm{new}}) > \lambda \} \tag {11} \\ = 1 - \operatorname * {P r} \{s (z _ {\text { new }}) \leq \lambda \} \\ = 1 - \int \mathbb {1} \left\{s \left(z _ {\text { new }}\right) \leq \lambda \right\} f \left(z _ {\text { new }} \mid \theta\right) d z _ {\text { new }}, \\ \end{array}
$$

ここで s は任意の非適合性関数 (nonconformity function) である。

**命題 3.1** $s _ { i } \triangleq s ( z _ { i } )$ ($i = 1 , . . . , n$) と定義し、$s _ { ( 1 ) } \leq s _ { ( 2 ) } \leq . . . \leq s _ { ( n ) }$ を対応する順序統計量

とする。$\lambda _ { \mathrm { s c p } }$ を次の決定規則とする。

$$
\lambda_ {\mathrm{scp}} = \left\{ \begin{array}{l l} s _ {(\lceil (n + 1) (1 - \alpha) \rceil)}, & \text { if } \lceil (n + 1) (1 - \alpha) \rceil \leq n \\ \infty , & \text { otherwise. } \end{array} \right. \tag {12}
$$

このとき、$\lambda _ { \mathrm { s c p } }$ は (11) で定義されるミスカバレッジ損失 $L _ { \mathrm { s c p } }$ に対する α-許容可能な決定規則である。

**証明** すべての理論結果の証明は付録 B に記載する。 □

したがって、予測集合は (2) のように構築できる。

$$
\mathcal {C} _ {\mathrm{scp}} (x _ {\mathrm{new}}) = \{y \in \mathcal {Y}: s (x _ {\mathrm{new}}, y) \leq \lambda_ {\mathrm{scp}} \}, \tag {13}
$$

そして命題 3.1 より、$\mathcal { C } _ { \mathrm { s c p } }$ は (1) の等角保証を満たす。

# 3.2. 等角リスク制御の再現

等角リスク制御は、単一のパラメータ λ の単調非増加関数である損失を考慮することにより、分割等角予測を一般化する。

$$
L _ {\mathrm{crc}} (\theta , \lambda) = \int \ell (z _ {\mathrm{new}}, \lambda) f (z _ {\mathrm{new}} \mid \theta) d z _ {\mathrm{new}}, \tag {14}
$$

ここで $\ell ( z _ { \mathrm { n e w } } , \lambda )$ は λ について単調非増加な個別の損失関数である。

**命題 3.2** $\lambda _ { \mathrm { c r c } }$ を次の決定規則とする。

$$
\lambda_ {\mathrm{crc}} = \inf \left\{\lambda : \frac {1}{n + 1} \left(\sum_ {i = 1} ^ {n} \ell (z _ {i}, \lambda) + B\right) \leq \alpha \right\}. \tag {15}
$$

このとき、$\lambda _ { \mathrm { c r c } }$ は (14) で定義される $L _ { \mathrm { c r c } }$ に対する α-許容可能な決定規則である。

特に、$\ell ( z , \lambda )$ が $\ell ( \mathcal { C } _ { \lambda } ( x _ { n + 1 } ) , y _ { n + 1 } )$ の形で表現できる場合、これは (3) の等角リスク制御保証を再現することに注意せよ。

# 4. 我々のアプローチ

我々は、分割等角予測と等角リスク制御を、より一般的なベイズ手続きの特殊ケースとして再解釈することによって、我々のアプローチを導入する。そのために、我々はベイズ求積 (Diaconis, 1988; O'Hagan, 1991) と分布フリー許容領域 (distribution-free tolerance regions) (Guttman, 1970) の両方からアイデアを借用する。ベイズ求積 (2.2 節) は、関数に事前分布を置き、ベイズ推論を用いて積分の値に対する分布を計算することによって、数値積分問題を解く。分布フリー許容領域は、元の基底分布によらず成立する分位点間隔 (quantile spacings) に対する分布を提供する。これらのアイデアを組み合わせることで、校正集合で実際に観測された損失に合わせた期待損失の境界を生成し、等角予測を拡張することができる。

本節の残りは次のように構成される。4.1 節では、リスク制御とベイズリスクの関係について議論する。4.2 節では、ベイズ求積を用いて事後リスクの境界を求める一般的なアプローチを記述する。4.3 節では、関数上の事前分布への依存を取り除くことで、求積を「分布フリー」 ($\mathrm { f r e e } ^ { , \ast }$) にする。4.4 節では、連続する分位点間の間隔を特徴付ける結果を適用して、関数の評価位置の不確実性を扱う。4.5 節では、これらの結果を用いて期待損失の上界を生成する方法を示す。最後に、4.6 節では、以前の等角予測手法が、事後損失の期待値のみを考慮する我々の手続きの特殊ケースとしてどのように見られるかを示す。

# 4.1. ベイズリスク

リスク $R ( \theta , \lambda )$ は、自然の真の状態 θ をすでに知っているが、観測される特定のデータを知らない者にとっての期待損失を測定する。しかし、実際の応用では状況は逆である。我々は観測されたデータを知っているが、自然の状態については不確実性がある。したがって、我々は θ の可能な範囲に対して高い損失から保護する決定規則を求めたい。この考えは積分リスク (integrated risk) として表現される。

$$
r (\pi , \lambda) = \int R (\theta , \lambda) \pi (\theta) d \theta , \tag {16}
$$

ここで事前分布 $\pi ( \theta ) \geq 0$ は、異なる可能な自然の状態の相対的重要度を測定する。積分リスクの最小化子は、いわゆるベイズ決定規則 (Bayes decision rule) として知られている。

$$
\lambda^ {\pi} \triangleq \underset {\lambda} {\operatorname{argmin}} r (\lambda \mid z), \tag {17}
$$

ここで $r ( \lambda \mid z )$ は事後リスクである。

$$
r (\lambda \mid z) = E (L _ {\lambda} \mid z) = \int L (\theta , \lambda (z)) \pi (\theta \mid z) d \theta , \tag {18}
$$

そして $\pi ( \theta \mid z ) \propto \pi ( \theta ) f ( z \mid \theta )$ である。興味深いことに、決定規則の最悪ケース積分リスクは、その最大リスク (9) と等しい。

$$
\bar {r} (\lambda) \triangleq \sup _ {\pi} r (\pi , \lambda) = \sup _ {\theta} R (\theta , \lambda) = \bar {R} (\lambda). \tag {19}
$$

したがって、最悪ケース積分リスク $\bar { r } ( \lambda )$ を有界に抑えることに集中することができる。これは最大リスク $\bar { R } ( \lambda )$ も有界にするからである。

# 4.2. ベイズ求積としての再定式化

次に、事後リスク (18) を最小化する λ を求めることに注意を向ける。個別損失の期待値として表現できるリスクを考える。

$$
L (\theta , \lambda) = \int \ell (z _ {\text { new }}, \lambda) f (z _ {\text { new }} \mid \theta) d z _ {\text { new }}. \tag {20}
$$

確率変数の期待値は、その分位点関数 (quantile function) を定義域上で定積分したものに等しいことがよく知られている (Shorack, 2000, p. 116)。特定の θ に対して λ によって誘導される個別損失の分布関数を考える。

$$
F (\ell) \triangleq \operatorname * {P r} \{\ell (z _ {\text { new }}, \lambda) \leq \ell \mid \theta \} \tag {21}
$$

対応する分位点関数は次の通りである。

$$
K (t) \equiv F ^ {- 1} (t) = \inf \{\ell : F (\ell) \geq t \}, \tag {22}
$$

そして K を所与とした期待損失は単純に $\textstyle \int _ { 0 } ^ { 1 } K ( t ) d t$ である。

θ に対して事後推論を実行する代わりに、我々はベイズ求積に着想を得て K に対する事前分布を置くアプローチを提案する。図 1 にこの設定でのベイズ求積の概略と、提案アプローチがどのように異なるかを示す。観測された個別損失 $\ell _ { i } \triangleq \ell ( \bar { z } _ { i } , \lambda )$ ($i =$ $1 , \ldots , n$) を所与とした事後リスクは次のようになる。

$$
E (L \mid \ell_ {1: n}) = \int J [ K ] p (K \mid \ell_ {1: n}) d K, \tag {23}
$$

ここで $\begin{array} { r } { J [ K ] \triangleq \int _ { 0 } ^ { 1 } K ( t ) d t } \end{array}$ であり、表記の便宜上 λ への依存性は省略している。分位点関数に対する事後分布は次のように表現できる。

$$
p (K \mid \ell_ {1: n}) = \int p (K \mid t _ {1: n}, \ell_ {1: n}) p (t _ {1: n} \mid \ell_ {1: n}) d t _ {1: n} \tag {24}
$$

$$
p (K \mid t _ {1: n}, \ell_ {1: n}) \propto \pi (K) \prod_ {i = 1} ^ {n} \delta (\ell_ {i} - K (t _ {i})). \tag {25}
$$

これは 2.2 節のベイズ求積問題に似ているが、評価サイト $t _ { 1 } , \ldots , t _ { n }$ が未知である点が異なる。幸い、$t _ { 1 } , \ldots , t _ { n }$ の分布は損失の真の分布から独立であることを、これから示す。

# 4.3. 事前分布の除去

事後リスクの事前分布 $\pi ( K )$ への依存性に対処するため、我々は事後期待損失の上界を導出する。この上界は、観測された損失の重み付き和の形をとり、重みは連続する分位点間の間隔によって決定される。

**定理 4.1** $t _ { ( 0 ) } = 0 , t _ { ( n + 1 ) } = 1 ,$ かつ $\ell _ { ( n + 1 ) } = B$ とする。このとき

$$
\sup _ {\pi} E (L \mid t _ {1: n}, \ell_ {1: n}) \leq \sum_ {i = 1} ^ {n + 1} u _ {i} \ell_ {(i)}, \tag {26}
$$

ここで $u _ { i } = t _ { ( i ) } - t _ { ( i - 1 ) }$ である。

![](images/cb9fe1f33096924351f6a697a9ddf2658eb8051daa97aaa007eaca3c43c691a7.jpg)

<details>
<summary>line</summary>

| Quantile Level t | Loss (Line 1) | Loss (Line 2) | Loss (Line 3) | Loss (Line 4) | Loss (Line 5) | Loss (Line 6) | Loss (Line 7) | Loss (Line 8) | Loss (Line 9) | Loss (Line 10) |
| ---------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | -------------- |
| 0                | 0             | 0             | 0             | 0             | 0             | 0             | 0             | 0             | 0             | 0              |
| t₁               | ~0.1          | ~0.1          | ~0.1          | ~0.1          | ~0.1          | ~0.1          | ~0.1          | ~0.1          | ~0.1          | ~0.1           |
| t₂               | ~0.3          | ~0.3          | ~0.3          | ~0.3          | ~0.3          | ~0.3          | ~0.3          | ~0.3          | ~0.3          | ~0.3           |
| t₃               | ~0.8          | ~0.8          | ~0.8          | ~0.8          | ~0.8          | ~0.8          | ~0.8          | ~0.8          | ~0.8          | ~0.8           |
</details>

![](images/743b893a3c16100d5f4023c987acb59fe0885704b5863212ecd957fad16ce9de.jpg)

<details>
<summary>bar</summary>

| Quantile Level t | Loss |
| ---------------- | ---- |
| 0                | 0    |
| 1                | 1    |
</details>

![](images/1121a73045a46487c211038b0d54860b14ead53da88c22f8f59174c5da61402c.jpg)

<details>
<summary>line</summary>

| Loss | Density |
|------|---------|
| 0.0  | 0.0     |
| 0.2  | 0.8     |
| 0.4  | 0.95    |
| 0.6  | 0.8     |
| 0.8  | 0.2     |
| 1.0  | 0.0     |
</details>

図 1. 我々のアプローチの概要。**左**: 標準的なベイズ求積では、損失分布の分位点関数に事前分布を置く。事後分布は、損失値と分位点水準の集合を観測した後にベイズの規則を介して形成される。しかし、実際には分位点水準は直接観測されない。**中央**: 我々のアプローチは、分位点間隔の性質と右側矩形積分則を組み合わせて、期待損失の事後分布の上界を構築する。ランダムにサンプリングされた間隔と対応する分位点関数が青色で示され、各分位点水準に対する 95% 信用区間が黒色で示されている。**右**: 期待損失を上から有界化する確率変数 $L ^ { + }$ の事後分布は、未知の分位点水準を積分することによって構築される。

定理 4.1 は、観測値と整合する「最悪ケース」分位点関数の定積分に基づいている。この戦略により、事前分布を指定したり、関数 K にわたる積分を評価したりする必要がなくなる。次に、分位点 $t _ { 1 : n }$ にわたる不確実性の処理に注意を向ける。

# 4.4. ランダム分位点間隔

我々は、連続する順序付けられた分位点間の間隔の分布を特徴付ける、分布フリー許容領域に関する結果に訴える。この分布の知識により、求積問題における入力ノイズを扱うことができる。

**補題 4.2 (分位点間隔の分布 (Aitchison & Dunsmore, 1975, p. 140))** $\ell _ { 1 } , \ldots , \ell _ { n }$ が連続2 分布関数 $F$ から i.i.d. に抽出されるとする。$t _ { i } = F ( \ell _ { i } )$、$u _ { i } = t _ { ( i ) } - t _ { ( i - 1 ) }$ とし、慣例として $t _ { ( 0 ) } ~ = ~ 0$、$t _ { ( n + 1 ) } ~ = ~ 1$ とする。このとき $( u _ { 1 } , u _ { 2 } , \ldots , u _ { n + 1 } ) \cong$ $\operatorname { D i r } ( 1 , \ldots , 1 )$ である。

我々は今、期待損失 $E ( L \mid \ell _ { 1 : n } )$ を有界化するアルゴリズムを提示する準備ができた。

# 4.5. 最大事後リスクの上界

補題 4.2 と定理 4.1 を組み合わせると、最大事後リスクを有界にできる。

**定理 4.3** $\ell _ { ( i ) }$ を $\ell _ { 1 } , \dots , \ell _ { n }$ の順序統計量 ($i = 1 , \dots , n$) と定義し、$\ell _ { ( n + 1 ) } \triangleq B$ とする。$L ^ { + }$ を次のように定義された確率変数とする。

$$
U _ {1}, \dots , U _ {n + 1} \sim \mathrm{Dir} (1, \dots , 1), L ^ {+} = \sum_ {i = 1} ^ {n + 1} U _ {i} \ell_ {(i)}. \tag {27}
$$

このとき、任意の $b \in ( - \infty , B ] _ { \mathrm { \Omega } }$ に対して、

$$
\inf _ {\pi} \operatorname * {P r} (L \leq b \mid \ell_ {1: n}) \geq \operatorname * {P r} (L ^ {+} \leq b). \tag {28}
$$

定理 4.3 は、$L ^ { + }$ が事後リスクを確率的優越3 することを述べており、これにより以下のように上側信頼限界を直接構成することができる。

**系 4.4** 任意の所望の信頼水準 $\beta \in ( 0 , 1 )$ に対して、

$$
b _ {\beta} ^ {*} = \inf _ {b} \{b: \operatorname * {P r} (L ^ {+} \leq b \mid \ell_ {1: n}) \geq \beta \}. \tag {29}
$$

と定義する。このとき、$b \geq b _ { \beta } ^ { * }$ なる任意の $b$ に対して $\operatorname* { i n f } _ { \pi } \operatorname* { P r } ( L \leq b \mid \ell _ { 1 : n } ) \geq \beta$ である。

臨界値 $b _ { \beta } ^ { * }$ は、ディリクレ確率変数の線形結合を有界化する手法 (Ng et al., 2011, p. 63) を適用することで計算できる。あるいは、$L ^ { + }$ の素朴なモンテカルロシミュレーションでしばしば十分であり、これは我々の実験で採用するアプローチである。図示を図 2 に示す。

# 4.6. 等角法の再現

この観点は、以前の分布フリー不確実性手法を新しい光のもとに置く。期待値を取ると

![](images/dfeece89e4a7cc46b2640656d08c27ebf82f333ca58d9a09ecf69ad44567ee98.jpg)

<details>
<summary>bar_line</summary>

| Quantile Level t | Loss (Bar) | Loss (Line) |
| ---------------- | ---------- | ----------- |
| ℓ(1)             | ℓ(1)       | ℓ(1)        |
| ℓ(2)             | ℓ(2)       | ℓ(2)        |
| ℓ(3)             | ℓ(3)       | ℓ(3)        |
| ℓ(4)             | ℓ(4)       | ℓ(4)        |
| ℓ(5)             | ℓ(5)       | ℓ(5)        |
</details>

![](images/b1cefe1ce2a353af1477a9e26db74e48010f14db04c26eb19167e54fabb518ee.jpg)

<details>
<summary>line</summary>

| Quantile Level t | Loss  |
| ---------------- | ----- |
| t(1)             | ℓ(1)  |
| t(2)             | ℓ(2)  |
| t(3)             | ℓ(3)  |
| t(4)             | ℓ(4)  |
| t(5)             | ℓ(5)  |
| 1                | B     |
</details>

図 2. 等角予測に対する我々のベイズ的アプローチは、以前の手法よりも分位点水準の変動性をよりよく考慮する。**左**: 等角リスク制御 (Angelopoulos et al., 2024) は、観測されない分位点値 $t _ { 1 } , \ldots , t _ { n }$ にわたる期待値のみを考慮する。これは真の期待損失を過小評価する可能性がある (ここに示すように、推定された期待損失 0.45 に対し真の期待損失は 0.50)。**右**: 我々のアプローチは、分位点間隔がディリクレ分布から抽出されるという事実を利用する。分位点全体の分布を考慮することにより、期待損失のより完全な見方を得る。ここに示すのはこの分布から抽出された一つのサンプルで、期待損失を 0.58 と推定している。

$L ^ { + }$ について計算すると、

$$
E (L ^ {+}) = \sum_ {i = 1} ^ {n + 1} E (U _ {i}) \ell_ {(i)} = \frac {1}{n + 1} \left(\sum_ {i = 1} ^ {n} \ell_ {i} + B\right). \tag {30}
$$

すると、等角リスク制御の決定規則 (15) は単に $E ( L ^ { + } ) \leq \alpha$ となる λ の下限である。

分割等角予測の場合、個別損失は $\ell _ { i } = 1 - \mathbb { 1 } \{ s _ { i } \leq \lambda \}$ として定義される。したがって、$\lambda = s _ { ( k ) }$ と仮定する。すると $L ^ { + }$ の期待値は次のようになる。

$$
\begin{array}{l} E (L ^ {+}) = \frac {1}{n + 1} \left(n + 1 - \sum_ {i = 1} ^ {n} \mathbb {1} \{s _ {i} \leq s _ {(k)} \}\right) (31) \\ = 1 - \frac {k}{n + 1} (32) \\ \end{array}
$$

したがって、$E ( L ^ { + } ) \ \leq \ \alpha$ は $k \geq ( n +$ $1 ) ( 1 - \alpha )$ の場合に常に満たされ、特に $k ^ { * } = \lceil ( n + 1 ) ( 1 - \alpha ) \rceil$ で成立する。これは、$\lceil ( n + 1 ) ( 1 - \alpha ) \rceil \leq n$ のときに (12) を再現する。

これらの結果を組み合わせることで、我々は標準的な等角予測手法を再現したが、期待値だけではなく $L ^ { + }$ の分布を考慮できるという追加の柔軟性も得た。我々の実験は、このアプローチの価値を探究する。

# 5. 実験

我々の実験の主な目的は、期待損失に対する事後分布を生成する有用性を実証することである。我々は、合成データと MS-COCO (Lin et al., 2014) から収集された校正データの両方で実験を行う。各データ設定について、$M = 1 0 \small { , } 0 0 0$ のデータ分割をランダムに生成する。各手法は、未知の θ について $R ( \theta , \lambda ) \leq \alpha$ となるようにリスクを制御することを目標として、λ を選択するために用いられる。我々はアルゴリズムを、α より大きいリスクを被る相対頻度と、選択された λ の予測集合サイズの両方の基準で比較する。理想的なアルゴリズムは、目標リスクを超える相対頻度が目標失敗率 $1 - \beta = 0 . 0 5$ 以下に抑えながら、予測集合サイズを最小化するように λ を選ぶ。

4.6 節で示したように、我々の手法は $L ^ { + }$ の期待値を取ることによって等角リスク制御を再現する。したがって、(等角リスク制御のような周辺保証ではなく) 条件付き保証を目標とする効果を実証するために、我々はベイズ求積に基づく手法を用い、片側最大事後密度 (HPD) 区間に基づいて決定規則を計算する。

$$
\lambda_ {\mathrm{hpd}} ^ {\beta} \triangleq \inf _ {\lambda} \{\lambda : \operatorname * {P r} (L ^ {+} \leq \alpha \mid \ell_ {1: n}) \geq \beta \}, \tag {33}
$$

これは、1000 サンプルでディリクレ確率変量のモンテカルロシミュレーションを介して (29) に従って対応する臨界値 $b _ { \beta } ^ { * }$ を求めることで計算する。我々は追加のベースラインとして、Hoeffding 上側信頼限界を持つリスク制御予測集合 (Risk-controlling Prediction Sets, RCPS) (Bates et al., 2021) を含める。我々の実験コードは Github で公開されている。4

# 5.1. 合成二項データ

過剰に大きいリスクの頻度を直接計算できるように、まず既知の損失分布から直接サンプルを抽出する。ここで損失分布は、最大損失 $B = 1$ となるように正規化され、失敗確率を $1 - \lambda$ に設定したスケールド二項分布を選んだ。これは

表 1. 結果の決定規則 λ が目標リスク閾値 α を超えた試行 (10,000 中) の相対頻度。

<table><tr><td>決定規則</td><td>相対頻度</td><td>95% CI</td></tr><tr><td>CRC</td><td>21.20%</td><td>[20.40%, 22.01%]</td></tr><tr><td>RCPS</td><td>0.00%</td><td>[0.00%, 0.04%]</td></tr><tr><td>本手法 ( $\beta = 0.95$ )</td><td>0.03%</td><td>[0.01%, 0.09%]</td></tr></table>

注: 誤差バーは二項比率に対する 95% Clopper-Pearson 信頼区間として計算した。

次のように計算してシミュレートした。

$$
\ell (z _ {i}, \lambda) = \frac {1}{K} \sum_ {k = 1} ^ {K} \mathbb {1} \{V _ {i k} > \lambda \}, \tag {34}
$$

ここで $V _ { i k } \mathrm { ~ \sim ~ } \mathrm { U n i f o r m } ( 0 , 1 )$ ($\begin{array} { r c l } { i } & { = } & { 1 , \dots , n } \end{array}$ かつ $k = 1 , \ldots , K$)。したがって、この損失は λ について単調非増加であり、$\lambda _ { \operatorname* { m a x } } = 1$ でゼロ損失を達成する。我々は $n = 1 0 , K = 4$ かつ $\alpha = 0 . 4$ を設定する。

損失 (34) の期待値は $1 - \lambda$ なので、$\lambda < 0 . 6$ となる試行はいずれも α 閾値を超えるリスクを構成する。このリスク閾値を超える試行の相対頻度を表 5.1 に集計する。10,000 試行すべてにわたる各手法の選択した λ のヒストグラムを図 3 に示す。等角リスク制御の場合、全試行の平均リスクは $0 . 3 3 6 3 \pm 0 . 0 0 0 7$ であり、我々の手法 $\lambda _ { \mathrm { h p d } } ^ { 0 . 9 5 }$ の平均リスクは $0 . 1 7 5 8 \pm 0 . 0 0 0 6$ であった。$L ^ { + }$ の分布を可視化するために、$\lambda \in \{ 0 . 7 , 0 . 8 , 0 . 9 \}$ の 3 つの設定について、100,000 のディリクレサンプルで推定した (27) に従う $L ^ { + }$ のヒストグラムをプロットする。結果は図 4 に示す。

# 5.2. 合成不均一分散データ

この実験でも 10,000 のランダム試行を使用する。各試行で $n = 2 0 0$ の校正サンプルを使用する。不均一分散性 (heteroskedasticity) を達成するために、$X \sim U [ 0 , 4 ]$ かつ $Y \mid X \sim { \mathcal { N } } ( 0 , X ^ { 2 } )$ とする。予測区間は $[ - \hat { \lambda } , \hat { \lambda } ]$ として形成され、ここで λˆ は各手法によって選択される。損失はミスカバレッジ損失で、目標損失は $\alpha = 0 . 1$ (すなわち 90% カバレッジ) に設定される。最大許容リスク失敗率は 5% (すなわち $\beta = 0 . 9 5 )$ に設定される。結果を表 5.2 に示す。

# 5.3. MS-COCO 上の偽陰性率

我々はまた、MS-COCO データセット (Lin et al., 2014) でのマルチラベル分類における偽陰性率の制御に関する手法を比較する。実験設定は Angelopoulos & Bates (2023, 5.1 節) で使用されたものと同じである。各ランダム分割は 1000 個の校正例と 3952 個のテスト例を含む。この実験の結果を表 5.3 にまとめる。

# 6. 考察

表 5.1 の我々の結果は、等角リスク制御の周辺保証は成立するものの、かなりの数の個別の試行 (21.20%) で目標閾値を超えるリスクが生じる可能性があることを示している。対照的に、より保守的な HPD 基準を使用すると、目標リスクを超える試行はごくわずか (0.03%) であった。表 5.2 では、RCPS と我々の手法の両方が目標 5% 以下の失敗率を達成しているが、我々の手法は著しく小さい予測区間を達成している。

これらの結果は、観測されないが起こり得る多数のデータセットにわたって平均化される周辺保証と、実際に観測された校正データを条件として自然の状態に関する知識に焦点を当てる条件付き保証との質的な違いを指し示している。条件付き保証に関する以前の研究 (Barber et al., 2021; Gibbs et al., 2024) は入力条件付き保証 (input-conditional guarantees) に焦点を当てており、その保証は入力ドメインのすべての値に対して条件付けされている。この種の保証は、より強い分布の仮定なしには一般に不可能であることが示されている。我々の保証はおそらく「データ条件付き保証 (data-conditional guarantee)」という用語でよりよく特徴付けられ、ここでは観測された損失値の集合に対して条件付けする。我々の実験はこれの実用的な利点を実証しており、最大許容失敗率の制約を破ることなく、より小さい予測集合と区間を生成する決定を達成する。我々の保証は、入力条件付き保証を生成するために必要となる強い分布の仮定に依存しない。

これらの結果は MS-COCO に関する表 5.3 で再び確認され、等角リスク制御の周辺保証は、リスク閾値を超える試行の割合をさらに大きくすることを示している。一方、RCPS はリスクを制御できるが、その代償として予測集合が大きくなる。我々のアプローチはこれら 2 つの懸念をうまくバランスさせ、最大許容失敗率を超えることなく、ベースラインよりも短い予測区間を生成する。また、図 4 における期待損失の上界 $L ^ { + }$ の分布が、起こりうる損失の範囲とその λ への依存性についてより完全な視点を提供することは明らかであり、これは以前の手法では提供されない視点である。

本研究での我々の目的は、ベイズ的観点が、本論文で示したように事後平均に対応する周辺保証に焦点を当てた以前の研究と比較してより豊かな解釈を解放することを示すことである。我々の研究と以前のアプローチの間に明示的な対応関係を引くために、4.3 節で事前分布への依存を取り除いた。直感的には、確率の規則に従って動作する任意の合理的な意思決定者は、(十分に表現力のある) 事前分布によらず、我々が導出する上界分布に同意するであろう、ということである。当然のことながら、特定の事前分布の選択にコミットすると、事後リスクに対するより厳密な分布が得られる。今後の研究では、分位点関数に対する特定の事前分布の選択を探究することによって、これらの分野をさらに橋渡しすることを目指す。

![](images/6afa791ce5a33ecf78a6a2dc82668a937961e776a253171972795cf9d99f685c.jpg)

<details>
<summary>histogram</summary>

| λ_crc Range | Number of Trials |
|------------|------------------|
| 0.4 - 0.5  | 0                |
| 0.5 - 0.6  | 100              |
| 0.6 - 0.7  | 300              |
| 0.7 - 0.8  | 500              |
| 0.8 - 0.9  | 100              |
| 0.9 - 1.0  | 0                |
</details>

![](images/5d37e8c4127df043d683882618527726e3810d322c828e89090695a8b2fcbc7e.jpg)

<details>
<summary>histogram</summary>

| λ_hpd^0.95 Bin | Number of Trials |
| -------------- | ---------------- |
| 0.0 - 0.1      | 0                |
| 0.1 - 0.2      | 0                |
| 0.2 - 0.3      | 0                |
| 0.3 - 0.4      | 0                |
| 0.4 - 0.5      | 0                |
| 0.5 - 0.6      | 0                |
| 0.6 - 0.7      | 0                |
| 0.7 - 0.8      | 100              |
| 0.8 - 0.9      | 600              |
| 0.9 - 1.0      | 0                |
</details>

図 3. 複数の試行にわたって各手続きが被るリスクの比較。**左**: $M = 1 0 { , } 0 0 0$ のランダムにサンプリングされた校正集合にわたって等角リスク制御によって選ばれた決定規則 $\lambda _ { \mathrm { c r c } }$ のヒストグラム。試行ごとのリスクが α を超える領域を赤色で強調表示している。**右**: 我々の 95% ベイズ事後区間に従って選ばれた $\lambda _ { \mathrm { h p d } } ^ { 0 . 9 5 }$ のヒストグラム。

表 2. 合成不均一分散実験において、結果の決定規則 λ が目標リスク閾値 α を超えた試行 (10,000 中) の相対頻度。

<table><tr><td>決定規則</td><td>相対頻度</td><td>95% CI</td><td>平均予測区間長</td></tr><tr><td>分割等角予測 / CRC</td><td>46.19%</td><td>[45.21%, 47.17%]</td><td>7.99</td></tr><tr><td>RCPS</td><td>0.0%</td><td>[0.0%, 0.04%]</td><td>14.29</td></tr><tr><td>本手法 ( $\beta = 0.95$ )</td><td>3.42%</td><td>[3.07%, 3.80%]</td><td>9.50</td></tr></table>

注: 誤差バーは二項比率に対する 95% Clopper-Pearson 信頼区間として計算した。

表 3. MS-COCO における結果。結果の決定規則 λ が目標リスク閾値 α を超えた試行の相対頻度と、平均予測集合サイズを比較する。

<table><tr><td>手法</td><td>相対頻度</td><td>予測集合サイズ</td></tr><tr><td>CRC</td><td>45.05%</td><td>2.92</td></tr><tr><td>RCPS</td><td>0.0%</td><td>3.57</td></tr><tr><td>本手法 ( $\beta = 0.95$ )</td><td>5.43%</td><td>3.04</td></tr></table>

我々の手法の限界は主に、それが置く 2 つの主要な仮定にある。第一に、デプロイ時のデータが校正データと独立同分布であることを仮定する。第二に、損失に対する上界 B を仮定する。これらの仮定のいずれかが成り立たない場合、我々の手法によって生成される保証はもはや有効ではない。さらに、我々の手法によって生成される境界は、(校正データと整合する限り) 損失分布の事前分布のいかなる選択に対しても成立するという意味で保守的である。したがって、上記の 2 つの仮定が成立する場合、実際の損失値は我々の手法が示すよりも著しく小さくなる可能性がある。

全体として、我々のアプローチは、事前分布を指定する必要なく、ベイズ確率を用いて等角予測手法をどのように再現し拡張できるかを実証する。このベイズ的定式化は、ノンパラメトリックな性質により非常に柔軟であり、なおかつ、遭遇する可能性が高い損失分布に関する特定の情報を組み込むのに適している。実用的な応用では、すべての可能な事前分布に対してリスクを最大化することは過度に保守的になり得るため、今後の研究では特定の事前分布のリスク推定に対する効果を探究するかもしれない。

# 7. 関連研究

**統計的予測解析 (Statistical Prediction Analysis)** 統計的予測解析 (Aitchison & Dunsmore, 1975) は、過去の予測タスクを所与として、将来の予測タスクの起こりうる結果について推論するための統計的推論の利用を扱う。統計的予測解析の中で、分布フリー予測の領域は、関係する分布のパラメータや形状が同定できないことを仮定する。このアイデアは、分布フリー許容領域を形成する手法を構築した Wilks (1941) にまで遡ることができる。Tukey (1947; 1948) は分布フリー許容領域を一般化し、統計的に等価なブロック (statistically equivalent blocks) という概念を導入した。これは損失の連続する順序統計量間の区間に類似している。関連する理論の多くは Guttman (1970) によって要約されており、分位点間隔のディリクレ分布は Aitchison & Dunsmore (1975) で論じられている。我々はこれらの研究を基盤とし、それらをベイズ求積に接続し、より現代的な分布フリー不確実性定量化の文脈に適用する。

![](images/667dde793e4d793b383090c00ada151c55cc831272338cd15f79b68d59d0cc62.jpg)

<details>
<summary>area</summary>

| L⁺    | λ = 0.7 | λ = 0.8 | λ = 0.9 |
|-------|---------|---------|---------|
| 0.0   | 0.0     | 0.0     | 0.0     |
| 0.1   | 0.0     | 0.0     | 1.0     |
| 0.2   | 0.0     | 0.0     | 3.0     |
| 0.3   | 0.0     | 1.0     | 4.0     |
| 0.4   | 1.0     | 2.0     | 5.0     |
| 0.5   | 2.0     | 3.0     | 4.0     |
| 0.6   | 3.0     | 4.0     | 2.0     |
| 0.7   | 4.0     | 5.0     | 1.0     |
| 0.8   | 5.0     | 4.0     | 0.5     |
| 0.9   | 4.0     | 3.0     | 0.2     |
| 1.0   | 3.0     | 2.0     | 0.0     |
</details>

図 4. 100,000 のディリクレサンプルを用いて推定された $\lambda \in \{ 0 . 7 , 0 . 8 , 0 . 9 \}$ における $L ^ { + }$ の確率密度。

**ベイズ求積 (Bayesian Quadrature)** 任意の計算の結果を表現するためのベイズ確率の利用は、確率的数値計算 (probabilistic numerics) (Cockayne et al., 2019; Hennig et al., 2022) と呼ばれる。我々のアプローチは積分に根本的に基づいているため、主としてベイズ求積というより狭いアプローチとの関係に焦点を当てる。これは積分の値を推定するためにベイズの規則を採用する。このアプローチの明快な概観は Diaconis (1988) によってベイズ数値解析 (Bayesian numerical analysis) という用語のもとで論じられており、彼はそれを 19 世紀後半 (Poincare, 1896) にまで遡らせている。ベイズ求積を実行する際のガウス過程の利用は O'Hagan (1991) で詳細に論じられている。我々のアプローチも同様に定式化されているが、2 つの主要な点で異なる。すなわち、(a) 明示的な事前分布の代わりに保守的な境界を使用すること、(b) ランダムな分位点間隔によって誘導される入力ノイズがあることである。

**分布フリー不確実性定量化 (Distribution-Free Uncertainty Quantification)** 分布フリー不確実性定量化手法に関する関連背景は 2.1 節で論じている。等角予測と関連手法に関する最近の包括的な入門書は (Angelopoulos & Bates, 2023) にある。我々のように分位点関数を活用する最近の研究 (Snell et al., 2023; Farzaneh et al., 2024) もあるが、それらは頻度論的確率に基づいたままである。別のクラスの関連研究は、事前情報を組み込む能力 (Hoff, 2023)、予測分布を生成する能力 (Vovk et al., 2017)、または時間変動するデータ分布に適応する能力 (Prinster et al., 2024) など、ベイズ手法が自然に享受する性質を等角予測に付与しようとする。Stanton et al. (2023) は等角予測をベイズ最適化に適用する方法を示しており、これは関数に対する事後分布を維持することが重要なもう一つの設定である。別途、予測の不確実性に対するベイズアプローチが普及しているが (Hobbhahn et al., 2022)、それらは基底となる予測モデルの形式について広範な仮定を置く。我々の知る限り、ブラックボックス予測モデルの性能を分布フリーの方法で解析するために統計的予測解析とベイズ求積を適用したのは我々が初めてである。

# 8. 結論

深層ニューラルネットワークなどに基づくブラックボックス予測モデルを安全にデプロイするには、それらの性能を保証する手法を開発する必要がある。この問題を解決するための既存の手法は頻度論的統計学に基づいており、したがってモデルがデプロイされる可能性のある状況に関する知識を組み込むように拡張するのが困難である。本研究では、分布フリー不確実性定量化に対するベイズ的代替案を提供し、2 つの一般的な既存手法がこのアプローチの特殊ケースであることを示した。我々の結果は、ベイズ確率を用いて不確実性定量化手法を拡張できることを示しており、これにより根本的な仮定をより明示的にし、追加の知識の組み込みを可能にし、既存の手法によって生成される過度に楽観的な保証を回避する性能保証を構築するためのより直感的な基礎を提供する。

# 影響に関する声明

本論文は、校正データの集合から観測された損失に基づいて、期待損失の事後分布を計算するための実用的なアルゴリズムを紹介する。このアルゴリズムの意図された用途は、安全クリティカルなアプリケーションにおいて、ブラックボックス予測システム (例えば深層ニューラルネットワーク) のデプロイメント決定に事後分布を役立てることである。我々の手法は 6 節で論じた特定の仮定を利用しており、これらが破られた場合、保証はもはや成立しないかもしれない。特に、校正とデプロイの間の分布シフトを検出するための適切なモニタリングを確保することが重要である。

# 謝辞

著者らは、有益なコメントを下さった匿名の査読者の皆様、および事後分位点分布に関する有益な議論をして下さった Hamed Hassani 氏に感謝する。また、いくつかの関連研究に注意を向けて下さった Drew Prinster 氏にも感謝する。本研究は海軍研究局 (Office of Naval Research) の助成金 N00014-23-1-2510 によって支援された。

# 参考文献

Aitchison, J. and Dunsmore, I. R. Statistical Prediction Analysis. New York: Cambridge University Press, 1975.   
Angelopoulos, A. N. and Bates, S. Conformal prediction: A gentle introduction. Foundations and Trends in Machine Learning, 16(4):494–591, 2023.   
Angelopoulos, A. N., Bates, S., Fisch, A., Lei, L., and Schuster, T. Conformal risk control. In The Twelfth International Conference on Learning Representations, 2024.   
Barber, R. F., Candes, E. J., Ramdas, A., and Tibshirani,\` R. J. The limits of distribution-free conditional predictive inference. Information and Inference: A Journal of the IMA, 10(2):455–482, June 2021.   
Bates, S., Angelopoulos, A., Lei, L., Malik, J., and Jordan, M. Distribution-free, risk-controlling prediction sets. Journal of the ACM, 68(6), 2021.   
Cockayne, J., Oates, C. J., Sullivan, T. J., and Girolami, M. Bayesian probabilistic numerical methods. SIAM Review, 61(3):756–789, 2019.   
Diaconis, P. Bayesian numerical analysis. In Berger, J. and Gupta, S. (eds.), Statistical Decision Theory and Related Topics IV, volume 1, pp. 163–175. Springer-Verlag, 1988.   
Farzaneh, A., Park, S., and Simeone, O. Quantile learnthen-test: Quantile-based risk control for hyperparameter optimization. IEEE Signal Processing Letters, 2024.   
Gibbs, I., Cherian, J. J., and Candes, E. J. Conformal Pre- \` diction With Conditional Guarantees, September 2024.   
Guttman, I. Statistical Tolerance Regions: Classical and Bayesian. Griffin's Statistical Monographs and Courses, No. 26. Griffin, 1970.   
Hennig, P., Osborne, M. A., and Kersting, H. P. Probabilistic Numerics: Computation as Machine Learning. Cambridge University Press, 2022.   
Hill, B. M. Posterior distribution of percentiles: Bayes' theorem for sampling from a population. Journal of the American Statistical Association, 63(322):677–691, June 1968.   
Hill, B. M. de Finetti's theorem, induction, and $A _ { n }$ or Bayesian nonparametric predictive inference (with discussion). Bayesian statistics, 3:211–241, 1988.

Hobbhahn, M., Kristiadi, A., and Hennig, P. Fast predictive uncertainty for classification with Bayesian deep networks. In Proceedings of the Thirty-Eighth Conference on Uncertainty in Artificial Intelligence, 2022.

Hoff, P. Bayes-optimal prediction with frequentist coverage control. Bernoulli, 29(2), May 2023.

Karvonen, T. and Sarkk¨a, S. Classical quadrature rules via Gaussian processes. In 2017 IEEE 27th International Workshop on Machine Learning for Signal Processing (MLSP), 2017.

Kot, M. A First Course in the Calculus of Variations. American Mathematical Society, 2014.

Lei, J., G'Sell, M., Rinaldo, A., Tibshirani, R. J., and Wasserman, L. Distribution-free predictive inference for regression. Journal of the American Statistical Association, 113(523):1094–1111, July 2018.

Lin, T.-Y., Maire, M., Belongie, S., Hays, J., Perona, P., Ramanan, D., Dollar, P., and Zitnick, C. L. Microsoft COCO: Common objects in context. In 13th European Conference on Computer Vision, pp. 740–755. Springer, 2014.

Ng, K. W., Tian, G.-L., and Tang, M.-L. Dirichlet and Related Distributions: Theory, Methods and Applications. Wiley, 2011.

O'Hagan, A. Bayes–Hermite quadrature. Journal of Statistical Planning and Inference, 29(3):245–260, November 1991.

Papadopoulos, H., Proedrou, K., Vovk, V., and Gammerman, A. Inductive confidence machines for regression. In Elomaa, T., Mannila, H., and Toivonen, H. (eds.), ECML 2002, volume 2430, pp. 345–356. Springer Berlin Heidelberg, 2002.

Poincare, H. Calcul des Probabilites. Georges Carre, 1896.

Prinster, D., Stanton, S., Liu, A., and Saria, S. Conformal validity guarantees exist for any data distribution (and how to find them). In Proceedings of the 41st International Conference on Machine Learning, 2024.

Shafer, G. and Vovk, V. A tutorial on conformal prediction. Journal of Machine Learning Research, 9(12):371–421, 2008.

Shao, J. Mathematical Statistics. Springer, 2003.

Shorack, G. Probability for Statisticians. Springer-Verlag, 2000.

Shorack, G. R. and Wellner, J. A. Empirical Processes with Applications to Statistics. Society for Industrial and Applied Mathematics, 2009.

Snell, J. C., Zollo, T. P., Deng, Z., Pitassi, T., and Zemel, R. Quantile risk control: A flexible framework for bounding the probability of high-loss predictions. In The Eleventh International Conference on Learning Representations, 2023.   
Stanton, S., Maddox, W., and Wilson, A. G. Bayesian Optimization with Conformal Prediction Sets. In Proceedings of The 26th International Conference on Artificial Intelligence and Statistics, pp. 959–986, April 2023.   
Tukey, J. W. Nonparametric estimation II. Statistically equivalent blocks and tolerance regions–the continuous case. The Annals of Mathematical Statistics, pp. 529–539, 1947.   
Tukey, J. W. Nonparametric estimation, III. Statistically equivalent blocks and multivariate tolerance regions–the discontinuous case. The Annals of Mathematical Statistics, pp. 30–39, 1948.   
Vovk, V., Gammerman, A., and Shafer, G. Algorithmic Learning in a Random World. Springer Science & Business Media, 2005.   
Vovk, V., Shen, J., Manokhin, V., and Xie, M. Nonparametric predictive distributions based on conformal prediction. In Proceedings of the Sixth Workshop on Conformal and Probabilistic Prediction and Applications, pp. 82–102. PMLR, May 2017.   
Wilks, S. S. Determination of sample sizes for setting tolerance limits. The Annals of Mathematical Statistics, 12(1):91–96, 1941.

# A. 理論的予備知識

# A.1. 問題設定の復習

まず、我々の問題設定の関連する側面を復習する。

**損失関数** 我々は損失に上界を仮定する。$\ell _ { i } \in ( - \infty , B ]$ ($i = 1 , \ldots , n$)。$\ell _ { \mathrm { n e w } }$ にも同じ上界を仮定する。

**分位点関数のベイズ求積** 分位点関数に対するベイズの規則を再掲する。

$$
p (K \mid t _ {1: n}, \ell_ {1: n}) \propto \pi (K) \prod_ {i = 1} ^ {n} \delta (\ell_ {i} - K (t _ {i})), \tag {35}
$$

ここで δ はディラックのデルタ関数である。事前分布 $\pi ( K )$ は、$K ( t _ { i } ) = \ell _ { i }$ ($i = 1 , \ldots , n$) かつ $K \in \mathcal { K } _ { n }$ となる分位点関数の集合 $\kappa _ { n }$ に対して非ゼロの測度を持つために十分に表現力があると仮定される。これは (35) の事後分布が退化するのを防ぐために必要である。

# A.2. 背景

まず、分布関数と分位点関数の基本的な性質を再掲する。

**命題 A.1 (分布関数の性質 (Shao, 2003, p. 4))** $F ( x ) = \operatorname* { P r } ( X \leq x )$ を分布関数とする。このとき、$\begin{array} { r } { F ( - \infty ) = \operatorname* { l i m } _ { x  - \infty } F ( x ) = 0 , F ( \infty ) = \operatorname* { l i m } _ { x  \infty } F ( x ) = 1 } \end{array}$、F は非減少 (すなわち $x \leq y$ ならば $F ( x ) \leq F ( y )$)、かつ F は右連続 (すなわち $\operatorname* { l i m } _ { y  x , y > x } F ( y ) = F ( x )$) である。

F を分布関数とし、$K ( t ) \equiv F ^ { - 1 } ( t ) = \operatorname* { i n f } \left\{ x : F ( x ) \geq t \right\}$ を対応する分位点関数とする。

**命題 A.2 (分位点関数は非減少)** $t \leq u$ ならば $K ( t ) \leq K ( u )$ である。

**証明** $u \geq t$ なので、$\{ x : F ( x ) \geq u \} \subseteq \{ x : F ( x ) \geq t \}$ となる。両辺で下限を取ると次式を得る。

$$
\inf \{x: F (x) \geq u \} \geq \inf \{x: F (x) \geq t \} \Rightarrow K (u) \geq K (t). \tag {36}
$$

我々はまた、便宜のためここに記す確率積分変換 (probability integral transformation) を利用する。

**命題 A.3 (確率積分変換 (Shorack & Wellner, 2009, p. 5))** X が分布関数 F を持つならば、

$$
\operatorname * {P r} (F (X) \leq t) \leq t \quad \text {   for   all   } 0 \leq t \leq 1, \tag {37}
$$

であり、t が F の値域の閉包に属さない場合に限り等号が成立しない。したがって F が連続であれば、$T = F ( X )$ は Uniform(0, 1) である。

# B. 本論文の結果の証明

# B.1. 命題 3.1 の証明

$L _ { \mathrm { s c p } } ( \theta , \lambda )$ がミスカバレッジ損失であることを再掲する。

$$
L _ {\mathrm{scp}} (\theta , \lambda) = \operatorname * {P r} \{s (z _ {\mathrm{new}}) > \lambda \} \tag {38}
$$

$$
= 1 - \operatorname * {P r} \{s (z _ {\text { new }}) \leq \lambda \}
$$

$$
= 1 - \int \mathbb {1} \left\{s \left(z _ {\text { new }}\right) \leq \lambda \right\} f \left(z _ {\text { new }} \mid \theta\right) d z _ {\text { new }},
$$

ここで s は任意の非適合性関数である。

**命題 3.1** $s _ { i } \triangleq s ( z _ { i } )$ ($i = 1 , . . . , n$) と定義し、$s _ { ( 1 ) } \leq s _ { ( 2 ) } \leq . . . \leq s _ { ( n ) }$ を対応する順序統計量とする。$\lambda _ { \mathrm { s c p } }$ を次の決定規則とする。

$$
\lambda_ {\mathrm{scp}} = \left\{ \begin{array}{l l} s _ {(\lceil (n + 1) (1 - \alpha) \rceil)}, & \text { if } \lceil (n + 1) (1 - \alpha) \rceil \leq n \\ \infty , & \text { otherwise. } \end{array} \right. \tag {12}
$$

このとき、$\lambda _ { \mathrm { s c p } }$ は (11) で定義されるミスカバレッジ損失 $L _ { \mathrm { s c p } }$ に対する α-許容可能な決定規則である。

**証明** Lei et al. (2018, 2 節) より、

$$
\operatorname * {P r} (s _ {\text { new }} \leq \hat {q} _ {1 - \alpha}) \geq 1 - \alpha , \tag {39}
$$

ここで

$$
\hat {q} _ {1 - \alpha} = \left\{ \begin{array}{l l} s _ {(\lceil (n + 1) (1 - \alpha) \rceil} & \text { if } \lceil (n + 1) (1 - \alpha) \rceil \leq n \\ \infty , & \text { otherwise. } \end{array} \right. \tag {40}
$$

しかし $L _ { \mathrm { s c p } } ( \theta , \lambda ) = 1 - \operatorname* { P r } ( s _ { \mathrm { n e w } } \leq \lambda \mid \theta )$ であるから、$\lambda = \widehat { q } _ { 1 - \alpha }$ について $R ( \theta , \lambda _ { \mathrm { s c p } } ) \leq \alpha$ となる。この主張は θ に依存しないため、$\bar { R } ( \lambda _ { \mathrm { s c p } } ) \leq \alpha$ である。

# B.2. 命題 3.2 の証明

$L _ { \mathrm { c r c } }$ が次のように定義されることを再掲する。

$$
L _ {\mathrm{crc}} (\theta , \lambda) = \int \ell (z _ {\mathrm{new}}, \lambda) f (z _ {\mathrm{new}} \mid \theta) d z _ {\mathrm{new}}, \tag {41}
$$

ここで $\ell ( z _ { \mathrm { n e w } } , \lambda )$ は λ について単調非増加な個別の損失関数である。

**命題 3.2** $\lambda _ { \mathrm { c r c } }$ を次の決定規則とする。

$$
\lambda_ {\mathrm{crc}} = \inf \left\{\lambda : \frac {1}{n + 1} \left(\sum_ {i = 1} ^ {n} \ell (z _ {i}, \lambda) + B\right) \leq \alpha \right\}. \tag {15}
$$

このとき、$\lambda _ { \mathrm { c r c } }$ は (14) で定義される $L _ { \mathrm { c r c } }$ に対する α-許容可能な決定規則である。

**証明** $L _ { 1 } , \ldots , L _ { n } , L _ { n + 1 }$ を、非増加なランダム関数 $L _ { i } : \Lambda \to ( - \infty , B ]$ の交換可能 (exchangeable) なコレクションとする。Angelopoulos et al. (2024, 定理 1) より、

$$
\mathbb {E} [ L _ {n + 1} (\hat {\lambda}) ] \leq \alpha , \tag {42}
$$

ここで

$$
\hat {\lambda} = \inf \left\{\lambda : \frac {n}{n + 1} \hat {R} _ {n} (\lambda) + \frac {B}{n + 1} \leq \alpha \right\} \tag {43}
$$

であり、$\hat { R } _ { n } ( \lambda ) = ( L _ { 1 } ( \lambda ) + . . . + L _ { n } ( \lambda ) ) / n$ である。

これらの結果を本論文 3 節の表記法を用いて解釈すると、次のように同一視する。

• $L _ { i } ( \lambda ) = \ell ( z _ { i } , \lambda )$ ($i = 1, . . . , n$) かつ $L _ { n + 1 } ( \lambda ) = \ell ( z _ { \mathrm { n e w } } , \lambda )$、
• $\lambda _ { \mathrm { c r c } }$ は (43) の $\hat { \lambda }$ と同一、かつ
• (42) は任意の θ について $R ( \theta , \lambda _ { \mathrm { c r c } } ) \leq \alpha$ であることを述べている。

したがって、$\bar { R } ( \lambda _ { \mathrm { c r c } } ) = \operatorname* { s u p } _ { \theta } R ( \theta , \lambda _ { \mathrm { c r c } } ) \leq \alpha$ である。

# B.3. 定理 4.1 の証明

定理 4.1 を証明するためには、2 つの補助命題 (命題 B.1 と命題 B.2) を利用する必要がある。これらをまず述べて証明し、その後で定理 4.1 を証明する。

**命題 B.1** 次の変分最大化問題を考える。

$$
I [ f ] = \int_ {a} ^ {b} f (x) d x \tag {44}
$$

これは $f ( a ) = f _ { a } , f ( b ) = f _ { b } ,$ かつ任意の $x \in [ a , b ]$ について $f _ { a } \le f ( x ) \le f _ { b }$ なる制約のもとで考える (ただし $f _ { a } \leq f _ { b }$)。このとき $I [ f ]$ は次の関数で最大化される。

$$
f ^ {*} (x) = \left\{ \begin{array}{l l} f _ {a} & \text { if   } x = a, \\ f _ {b} & \text { otherwise }, \end{array} \right. \tag {45}
$$

そして $I [ f ^ { * } ] = ( b - a ) f _ { b }$ である。

**証明** 我々はオイラー法 (Euler's method) (Kot, 2014, 2.2 節) を適用する。これは変分問題を m 次元問題として近似し、$m  \infty$ の極限を取る。区間 $[ a , b ]$ を等しい幅 $\Delta x = { \frac { b - a } { m + 1 } }$ の $m { + 1 }$ 個の小区間に分割する。すると目的汎関数は次のように近似できる。

$$
I (f _ {1}, \dots , f _ {m}) \equiv \sum_ {j = 0} ^ {m} f _ {j} \Delta x, \tag {46}
$$

ここで境界条件により $f _ { 0 } = f _ { a }$ かつ $f _ { m + 1 } = f _ { b }$ である。$f _ { a } \leq f ( x ) \leq f _ { b }$ の制約を扱うために、まず $f ( x ) \leq f _ { b }$ を課し、解が $f ( x ) \geq f _ { a }$ も満たすかをチェックする。そのため、$f _ { j } = f _ { b } - \xi _ { j } ^ { 2 }$ と置換する。

$$
I (\xi_ {1}, \dots , \xi_ {m}) = \sum_ {j = 0} ^ {m} (f _ {b} - \xi_ {j} ^ {2}) \Delta x. \tag {47}
$$

そして $\xi _ { k }$ について偏微分を取る。

$$
\frac {\partial I}{\partial \xi_ {k}} = - 2 \xi_ {k} \Delta x \Rightarrow \frac {1}{\Delta x} \frac {\partial I}{\partial \xi_ {k}} = - 2 \xi_ {k}. \tag {48}
$$

$m  \infty$ かつ $\Delta x  0$ の極限を取ると、変分微分は次のようになる。

$$
\frac {\delta I}{\delta \xi} = - 2 \xi . \tag {49}
$$

$\frac { \delta I } { \delta \xi } = 0$ と置くと $\xi ( x ) = 0$ が得られ、$x = a$ を除いて $f ( x ) = f _ { b }$ を再現する。なお $x = a$ では境界条件によって $f ( a ) = f _ { a }$ である。これは (45) の $f ^ { * } ( x )$ を再現し、これは確かに $f ( x ) \geq f _ { a }$ を満たす。$f ^ { * }$ について、汎関数の値は明らかに $I [ f ^ { * } ] = ( b - a ) f _ { b }$ である。 □

**命題 B.2** $\kappa _ { n }$ を、$K ( t _ { i } ) = \ell _ { i }$ ($i = 1 , \ldots , n$) となる分位点関数の集合とする。このとき

$$
\sup _ {K \in \mathcal {K} _ {n}} J [ K ] = \sum_ {i = 1} ^ {n + 1} (t _ {(i)} - t _ {(i - 1)}) \ell_ {(i)}, \tag {50}
$$

ここで $\begin{array} { r } { t _ { ( 0 ) } = 0 , t _ { ( n + 1 ) } = 1 , \ell _ { ( n + 1 ) } = B , a n d J [ K ] \triangleq \int _ { 0 } ^ { 1 } K ( t ) d t . } \end{array}$

**証明** 命題 A.2 より分位点関数は順序を保つので、$K ( t _ { ( i ) } ) = \ell _ { ( i ) }$ である。$J [ K ]$ を端点 $( 0 , t _ { ( 1 ) } ) , ( t _ { ( 1 ) } , t _ { ( 2 ) } ) , \ldots , ( t _ { ( n ) } , 1 )$ を持つ区間に分割する。

$$
\sup _ {K \in \mathcal {K} _ {n}} J [ K ] = \sup _ {K \in \mathcal {K} _ {n}} \int_ {0} ^ {1} K (t) d t \tag {51}
$$

$$
= \sup _ {K \in \mathcal {K} _ {n}} \sum_ {i = 1} ^ {n + 1} \int_ {t _ {(i - 1)}} ^ {t _ {(i)}} K (t) d t \tag {52}
$$

$$
\leq \sum_ {i = 1} ^ {n + 1} \sup _ {K \in \mathcal {K} _ {n}} \int_ {t _ {(i - 1)}} ^ {t _ {(i)}} K (t) d t \tag {53}
$$

命題 A.2 より、任意の $t \in [ t _ { ( i - 1 ) } , t _ { ( i ) } ]$ について $K ( t _ { ( i - 1 ) } ) \le K ( t ) \le K ( t _ { ( i ) } )$ である。各項を、$J _ { i } [ K _ { i } ] \triangleq \int _ { t _ { ( i - 1 ) } } ^ { t _ { ( i ) } } K _ { i } ( t )$ dt で境界条件 $K _ { i } ( t _ { ( i - 1 ) } ) = \ell _ { ( i - 1 ) }$ かつ $K _ { i } ( t _ { ( i ) } ) = \ell _ { ( i ) }$ を持つ変分部分問題と見なす。したがって命題 B.1 に訴えて、

$$
K _ {i} ^ {*} (t) = \left\{ \begin{array}{l l} \ell_ {(i - 1)} & \text { if } t = t _ {(i - 1)}, \\ \ell_ {(i)} & \text { otherwise }, \end{array} \right. \tag {54}
$$

であり、$J [ K _ { i } ^ { * } ] = ( t _ { ( i ) } - t _ { ( i - 1 ) } ) \ell _ { ( i ) }$ と結論する。したがって

$$
\sup _ {K \in \mathcal {K} _ {n}} J [ K ] \leq \sum_ {i = 1} ^ {n + 1} (t _ {(i)} - t _ {(i - 1)}) \ell_ {(i)}. \tag {55}
$$

各小区間の $K _ { i } ^ { * }$ を合成することによって、次に対して上界が厳密 (タイト) であることが容易に分かる。

$$
K _ {t _ {1: n}, \ell_ {1: n}} ^ {*} (t) = \left\{ \begin{array}{l l} \ell_ {(1)} & \text { if } t \leq t _ {(1)} \\ \ell_ {(2)} & \text { if } t _ {(1)} <   t \leq t _ {(2)} \\ \dots \\ \ell_ {(n)} & \text { if } t _ {(n - 1)} <   t \leq t _ {(n)} \\ B & \text { if } t > t _ {(n)}. \end{array} \right. \tag {56}
$$

したがって $K _ { t _ { 1 : n } , \ell _ { 1 : n } } ^ { * }$ は観測値と整合する「最悪ケース」分位点関数であり、$J [ K _ { t _ { 1 : n } , \ell _ { 1 : n } } ^ { * } ] =$ $\begin{array} { r l } { \sum _ { i = 1 } ^ { n + 1 } ( t _ { ( i ) } - t _ { ( i - 1 ) } ) \ell _ { ( i ) } } & { { } } \end{array}$ である。 □

これで定理 4.1 を証明する準備ができた。

**定理 4.1** $t _ { ( 0 ) } = 0 , t _ { ( n + 1 ) } = 1$ かつ $\ell _ { ( n + 1 ) } = B$ とする。このとき

$$
\sup _ {\pi} E (L \mid t _ {1: n}, \ell_ {1: n}) \leq \sum_ {i = 1} ^ {n + 1} u _ {i} \ell_ {(i)}, \tag {26}
$$

ここで $u _ { i } = t _ { ( i ) } - t _ { ( i - 1 ) }$ である。

**証明** $\textstyle J [ K ] = \int _ { 0 } ^ { 1 } K ( t ) d t$ とする。条件付き期待損失は次のように表せる。

$$
E (L \mid t _ {1: n}, \ell_ {1: n}) = \int J [ K ] p (K \mid t _ {1: n}, \ell_ {1: n}) d K \tag {57}
$$

$$
\leq \sup _ {K \in \mathcal {K} _ {n}} J [ K ], \tag {58}
$$

ここで $\kappa _ { n }$ は $K ( t _ { i } ) = \ell _ { i }$ ($i = 1 , \ldots , n$) なる分位点関数の集合である。命題 B.2 より、

$$
E (L \mid t _ {1: n}, \ell_ {1: n}) \leq \sum_ {i = 1} ^ {n + 1} (t _ {(i)} - t _ {(i - 1)}) \ell_ {(i)} = \sum_ {i = 1} ^ {n + 1} u _ {i} \ell_ {(i)} \tag {59}
$$

![](images/8ae9b75df7c0097cc87d717eb20441ce90cfd846c386396bdb7ecd51254c8554.jpg)

# B.4. 補題 4.2 の証明

**補題 4.2 (分位点間隔の分布 (Aitchison & Dunsmore, 1975, p. 140))** $\ell _ { 1 } , \ldots , \ell _ { n }$ が連続5 分布関数 F から i.i.d. に抽出されるとする。$t _ { i } = F ( \ell _ { i } )$、$u _ { i } = t _ { ( i ) } - t _ { ( i - 1 ) }$ とし、慣例として $t _ { ( 0 ) } = 0$ かつ $t _ { ( n + 1 ) } = 1$ とする。このとき $( u _ { 1 } , u _ { 2 } , \ldots , u _ { n + 1 } ) \cong \operatorname { D i r } ( 1 , \ldots , 1 )$ である。

**証明** 確率積分変換 (命題 A.3) より、$T _ { i }$ は Uniform $( 0 , 1 )$ である ($i = 1 , \ldots , n$)。$( t _ { 1 } , \ldots , t _ { n } ) \to ( t _ { ( 1 ) } , \ldots , t _ { ( n ) } )$ への変換は、n! 通りの順列が同じ順序統計量ベクトルに写るソート操作なので、$t _ { ( 1 ) } , \ldots , t _ { ( n ) }$ の確率密度は次のようになる。

$$
f _ {t _ {(1: n)}} (t _ {(1)}, \dots , t _ {(n)}) = n!, \quad 0 \leq t _ {(1)} \leq t _ {(2)} \leq \dots \leq t _ {(n)} \leq 1. \tag {60}
$$

$\begin{array} { r } { u _ { 1 : n } = G \big ( t _ { ( 1 : n ) } \big ) } \end{array}$ で G が微分可能かつ可逆ならば、変数変換により $u _ { 1 : n }$ の密度は次のように表せる。

$$
f _ {u _ {1: n}} (u _ {1: n}) = f _ {t _ {(1: n)}} (G ^ {- 1} (u _ {1: n})) \left| \det \left(\frac {\partial}{\partial u _ {1 : n}} G ^ {- 1} (u _ {1: n})\right) \right|. \tag {61}
$$

逆変換 $t _ { ( 1 : n ) } = G ^ { - 1 } ( u _ { 1 : n } )$ は次のように表せることを観察する。

$$
\left[ \begin{array}{c} t _ {(1)} \\ t _ {(2)} \\ t _ {(3)} \\ \vdots \\ t _ {(n - 1)} \\ t _ {(n)} \end{array} \right] = \left[ \begin{array}{c c c c c c} 1 & 0 & 0 & \dots & 0 & 0 \\ 1 & 1 & 0 & \dots & 0 & 0 \\ 1 & 1 & 1 & \dots & 0 & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\ 1 & 1 & 1 & \dots & 1 & 0 \\ 1 & 1 & 1 & \dots & 1 & 1 \end{array} \right] \left[ \begin{array}{c} u _ {1} \\ u _ {2} \\ u _ {3} \\ \vdots \\ u _ {n - 1} \\ u _ {n} \end{array} \right]. \tag {62}
$$

したがって逆変換 $t _ { ( 1 : n ) } = G ^ { - 1 } ( u _ { 1 : n } )$ の絶対値ヤコビアンは 1 である。よって $u _ { 1 : n }$ の密度は次のようになる。

$$
f _ {u _ {1: n}} (u _ {1: n}) = f _ {t _ {(1: n)}} (G ^ {- 1} (u _ {1: n})) = n!, \quad \text { where } u _ {i} \geq 0 \text { for } i = 1, \dots , n \text { and } \sum_ {i = 1} ^ {n} u _ {i} \leq 1. \tag {63}
$$

パラメータ $\alpha _ { 1 } , \ldots , \alpha _ { n + 1 }$ のディリクレ密度は次の通りであることを再掲する。

$$
\operatorname{Dir} (u _ {1: n + 1} \mid \alpha_ {1: n + 1}) = \frac {\Gamma (\sum_ {i = 1} ^ {n + 1} \alpha_ {i})}{\Gamma (\alpha_ {1}) \dots \Gamma (\alpha_ {n + 1})} \prod_ {i = 1} ^ {n + 1} u _ {i} ^ {\alpha_ {i} - 1}, \quad \text { where } u _ {i} \geq 0 \text { and } \sum_ {i = 1} ^ {n + 1} u _ {i} = 1. \tag {64}
$$

特に $\alpha _ { 1 } = \alpha _ { 2 } = . . . = \alpha _ { n + 1 } = 1$ ならば、

$$
\operatorname{Dir} (u _ {1: n + 1} \mid 1, \dots , 1) = \Gamma (n + 1) = n!, \tag {65}
$$

であり、これは $u _ { n + 1 } = 1 - u _ { 1 } - . . . - u _ { n }$ とした (63) と一致する。したがって、$( u _ { 1 } , u _ { 2 } , \ldots , u _ { n + 1 } ) \cong \operatorname { D i r } ( 1 , \ldots , 1 )$ である。

# B.5. 定理 4.3 の証明

**定理 4.3** $\ell _ { ( i ) }$ を $\ell _ { 1 } , \ldots , \ell _ { n }$ の順序統計量 ($i = 1 , \ldots , n$) と定義し、$\ell _ { ( n + 1 ) } \triangleq B$ とする。$L ^ { + }$ を次のように定義された確率変数とする。

$$
U _ {1}, \dots , U _ {n + 1} \sim \mathrm{Dir} (1, \dots , 1), L ^ {+} = \sum_ {i = 1} ^ {n + 1} U _ {i} \ell_ {(i)}. \tag {27}
$$

このとき任意の $b \in ( - \infty , B ]$ に対して、

$$
\inf _ {\pi} \operatorname * {P r} (L \leq b \mid \ell_ {1: n}) \geq \operatorname * {P r} (L ^ {+} \leq b). \tag {28}
$$

**証明**

$$
\inf _ {\pi} \operatorname * {P r} (L \leq b \mid \ell_ {1: n}) = \inf _ {\pi} \int \mathbb {1} \{J [ K ] \leq b \} p (K \mid \ell_ {1: n}) d K \tag {66}
$$

$$
= \inf _ {\pi} \int \mathbb {1} \{J [ K ] \leq b \} \left(\int p (K \mid t _ {1: n}, \ell_ {1: n}) p \left(t _ {1: n} \mid \ell_ {1: n}\right) d t _ {1: n}\right) d K \tag {67}
$$

$$
= \inf _ {\pi} \int \left(\int \mathbb {1} \{J [ K ] \leq b \} p (K \mid t _ {1: n}, \ell_ {1: n}) d K\right) p \left(t _ {1: n} \mid \ell_ {1: n}\right) d t _ {1: n} \tag {68}
$$

$$
\geq \int \left(\inf _ {\pi} \int \mathbb {1} \{J [ K ] \leq b \} p (K \mid t _ {1: n}, \ell_ {1: n}) d K\right) p \left(t _ {1: n} \mid \ell_ {1: n}\right) d t _ {1: n} \tag {69}
$$

$$
\geq \int \left(\inf _ {K \in \mathcal {K} _ {n}} \mathbb {1} \{J [ K ] \leq b \}\right) p \left(t _ {1: n} \mid \ell_ {1: n}\right) d t _ {1: n} \tag {70}
$$

$$
\geq \int \mathbb {1} \left\{J \left[ K _ {t _ {1: n}, \ell_ {1: n}} ^ {*} \right] \leq b \right\} p \left(t _ {1: n} \mid \ell_ {1: n}\right) d t _ {1: n} \tag {71}
$$

$$
= \int \mathbb {1} \left\{\sum_ {i = 1} ^ {n + 1} (t _ {(i)} - t _ {(i - 1)}) \ell_ {(i)} \leq b \right\} p (t _ {1: n} \mid \ell_ {1: n}) d t _ {1: n} \tag {72}
$$

$$
= \int \mathbb {1} \left\{\sum_ {i = 1} ^ {n + 1} u _ {i} \ell_ {(i)} \leq b \right\} p (u _ {1: n + 1} \mid \ell_ {1: n}) d u _ {1: n + 1} \tag {73}
$$

$$
= \operatorname * {P r} (L ^ {+} \leq b) \tag {74}
$$

ここで分位点分布 $p ( t _ { 1 : n } ~ | ~ \ell _ { 1 : n } )$ は、損失の順序を考慮するが値そのものは考慮しないことに注意せよ。これは、等角予測の頻度論的取り扱いにおいて暗黙的に置かれている、新しい観測が損失値と端点によって形成される各区間に等しく落ちる可能性があるという仮定と整合する。この分布を特徴付ける結果は、Tukey (1947) に遡ることができ、Guttman (1970) や Aitchison & Dunsmore (1975) を経由しており、文献では $A _ { n }$ としても知られている (Hill, 1968; 1988)。これらの結果により、CDF の形式について最小限の仮定を置くことが可能になる。

# B.6. 系 4.4 の証明

**系 4.4** 任意の所望の信頼水準 $\beta \in ( 0 , 1 )$ に対して、

$$
b _ {\beta} ^ {*} = \inf _ {b} \{b: \operatorname * {P r} (L ^ {+} \leq b \mid \ell_ {1: n}) \geq \beta \}. \tag {29}
$$

と定義する。このとき、$b \geq b _ { \beta } ^ { * }$ なる任意の $b$ に対して $\operatorname* { i n f } _ { \pi } \operatorname* { P r } ( L \leq b \mid \ell _ { 1 : n } ) \geq \beta$ である。
