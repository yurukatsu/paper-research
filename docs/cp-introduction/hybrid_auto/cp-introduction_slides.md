---
marp: true
theme: default
paginate: true
size: 16:9
math: katex
header: 'A Gentle Introduction to Conformal Prediction and Distribution-Free Uncertainty Quantification'
footer: '論文紹介'
style: |
  @import url('https://fonts.googleapis.com/css2?family=Source+Serif+4:opsz,wght@8..60,400;8..60,600;8..60,700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap');

  :root {
    --bg: #F5F0E8;
    --bg-soft: #EDE6D8;
    --ink: #1F1E1C;
    --ink-soft: #5B564E;
    --rule: #D9D0BE;
    --accent: #CC785C;
    --accent-soft: #E8C5B5;
    --accent-deep: #A85A41;
    --code-bg: #2D2A26;
    --code-fg: #F5F0E8;
  }

  section {
    background: var(--bg);
    color: var(--ink);
    font-family: 'Inter', system-ui, sans-serif;
    font-size: 22px;
    padding: 156px 72px 56px;
    letter-spacing: 0.01em;
    line-height: 1.55;
    position: relative;
  }

  h1, h2, h3 {
    font-family: 'Source Serif 4', Georgia, serif;
    color: var(--ink);
    font-weight: 600;
    letter-spacing: -0.01em;
  }

  h1 {
    font-size: 44px;
    line-height: 1.15;
    margin-bottom: 0.4em;
  }

  section:not(.lead) > h2 {
    position: absolute;
    top: 90px;
    left: 72px;
    right: 72px;
    font-size: 28px;
    line-height: 1.2;
    margin: 0;
    padding-bottom: 0.3em;
    border-bottom: 1px solid var(--rule);
  }

  section:not(.lead) > h2::before {
    content: "";
    position: absolute;
    bottom: -1px;
    left: 0;
    width: 48px;
    height: 2px;
    background: var(--accent);
  }

  section:not(.lead) > div.tag {
    position: absolute;
    top: 56px;
    left: 72px;
    margin: 0;
    width: max-content;
  }

  h3 {
    font-size: 24px;
    color: var(--accent-deep);
  }

  strong { color: var(--ink); font-weight: 600; }
  em { color: var(--ink-soft); }

  a { color: var(--accent-deep); text-decoration: none; border-bottom: 1px solid var(--accent-soft); }

  ul, ol {
    padding-left: 1.2em;
  }
  ul li, ol li {
    margin: 0.25em 0;
  }
  ul li::marker {
    color: var(--accent);
  }

  table {
    font-size: 17px;
    border-collapse: collapse;
    width: 100%;
    margin: 0.4em 0;
    background: transparent;
  }
  th {
    background: var(--bg-soft);
    color: var(--ink);
    font-weight: 600;
    text-align: left;
    padding: 10px 14px;
    border-bottom: 2px solid var(--rule);
  }
  td {
    padding: 9px 14px;
    border-bottom: 1px solid var(--rule);
    color: var(--ink-soft);
  }
  tr:last-child td { border-bottom: none; }
  td strong, th strong { color: var(--ink); }

  code {
    font-family: 'JetBrains Mono', ui-monospace, monospace;
    background: var(--bg-soft);
    color: var(--accent-deep);
    padding: 1px 6px;
    border-radius: 4px;
    font-size: 0.9em;
  }
  pre {
    background: var(--code-bg);
    color: var(--code-fg);
    padding: 16px 20px;
    border-radius: 10px;
    font-size: 16px;
    line-height: 1.55;
    box-shadow: 0 2px 0 var(--rule);
  }
  pre code {
    background: transparent;
    color: inherit;
    padding: 0;
    font-size: inherit;
  }

  blockquote {
    border-left: 3px solid var(--accent);
    background: var(--bg-soft);
    margin: 0.6em 0;
    padding: 10px 18px;
    color: var(--ink);
    border-radius: 0 6px 6px 0;
  }

  section > header {
    position: absolute;
    top: 22px;
    left: 72px;
    right: 72px;
    margin: 0;
    padding: 0;
    color: var(--ink-soft);
    font-size: 13px;
    font-family: 'Source Serif 4', Georgia, serif;
    font-style: italic;
    text-align: left;
    background: transparent;
  }
  section > footer {
    position: absolute;
    bottom: 22px;
    left: 72px;
    right: 72px;
    margin: 0;
    padding: 0;
    color: var(--ink-soft);
    font-size: 12px;
    background: transparent;
  }
  section::after {
    color: var(--ink-soft);
    font-size: 12px;
    font-weight: 500;
    bottom: 22px;
    right: 72px;
  }
  section.lead > header,
  section.lead > footer,
  section.lead::after {
    display: none;
  }

  .highlight {
    background: linear-gradient(180deg, #F7E8DE 0%, #F2D9C7 100%);
    color: var(--ink);
    padding: 14px 20px;
    border-left: 3px solid var(--accent);
    border-radius: 0 8px 8px 0;
    margin: 0.5em 0;
    font-weight: 500;
  }
  .highlight strong { color: var(--accent-deep); }

  .card {
    background: #FFFFFF;
    border: 1px solid var(--rule);
    border-radius: 10px;
    padding: 16px 20px;
    box-shadow: 0 1px 0 var(--rule);
  }

  .tag {
    display: inline-block;
    background: var(--accent);
    color: #FFF;
    font-size: 12px;
    font-weight: 600;
    padding: 3px 10px;
    border-radius: 999px;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    margin-bottom: 0.3em;
  }
  .tag-soft {
    background: var(--bg-soft);
    color: var(--accent-deep);
  }

  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.2rem;
  }
  .columns-3 {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 0.8rem;
  }

  img {
    display: block;
    margin: 0 auto;
    border-radius: 8px;
  }
  .caption {
    text-align: center;
    font-size: 13px;
    color: var(--ink-soft);
    font-family: 'Source Serif 4', Georgia, serif;
    font-style: italic;
    margin-top: 4px;
  }

  section.lead {
    background: linear-gradient(135deg, #F5F0E8 0%, #EDE0CE 100%);
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 80px 96px;
  }
  section.lead h1 {
    font-size: 56px;
    line-height: 1.05;
    margin-bottom: 0.2em;
  }
  section.lead h2 {
    font-size: 26px;
    border: none;
    color: var(--ink-soft);
    font-weight: 400;
    font-style: italic;
    padding: 0;
    margin-bottom: 1em;
  }
  section.lead h2::before { display: none; }
  section.lead::after { display: none; }
---

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="tag">Paper Reading</span>

# A Gentle Introduction to Conformal Prediction
## Distribution-Free Uncertainty Quantification

<br>

**Anastasios N. Angelopoulos & Stephen Bates**
UC Berkeley / MIT — December 2022 (arXiv:2107.07511)

---

## TL;DR

<div class="highlight">

**任意の事前学習済みモデルに対し、分布仮定なしで「真値を1−αの確率で含む予測集合」を保証する汎用フレームワーク**

</div>

<div class="columns">

<div>

- **分布フリー**: モデル・データ分布に仮定不要
- **有限サンプル**: 漸近論ではなく $n$ 個の校正データで妥当
- **モデル不可知**: 任意の予測器 $\hat{f}$ にラップ可能
- **数行のコードで実装可能** な軽量手法
- 分類・回帰・時系列・外れ値検出・リスク制御に拡張可

</div>

<div>

![w:380](images/4b806cc4d695ec2dde2795980eadf09d17f0ee4cf84809063cdf1e911bc6a788.jpg)

<p class="caption">Figure 1 — ImageNet 上の予測集合の例。難易度に応じて集合サイズが適応</p>

</div>

</div>

---

## 背景: なぜ不確実性定量化が必要か

- 医療診断・自動運転など **高リスク領域** で深層学習が使われ始めた
- しかし、ニューラルネットの softmax 出力は **校正されていない**
  - 過信 (overconfident) しがち、分布シフトに脆い
- 「90%の確率で真値を含む集合」 のような **厳密な保証** が欲しい

<div class="highlight">

**従来手法の課題**
- ベイズ法 → 事前分布・モデル特定に強い仮定
- ブートストラップ → 漸近的、計算重い
- プラットスケーリング → 校正後でも被覆保証なし

</div>

→ **Conformal Prediction (CP)**: モデル・分布に依存せず厳密な被覆を提供

---

<div class="tag">Core Idea</div>

## コンフォーマル予測とは

事前学習済みモデル $\hat{f}$ と $n$ 個の校正データ $(X_i, Y_i)$ から、**予測集合関数** $\mathcal{C}(\cdot)$ を構築:

$$
1 - \alpha \;\leq\; \mathbb{P}\bigl(Y_{\text{test}} \in \mathcal{C}(X_{\text{test}})\bigr) \;\leq\; 1 - \alpha + \frac{1}{n+1}
$$

<div class="columns">

<div>

**性質**
- **分布フリー**: 任意の同時分布で成立
- **有限サンプル**: $n$ に依存しない
- **モデル不可知**: $\hat{f}$ が任意でOK
- **タイトな上界**: 過剰被覆も抑制

</div>

<div>

**何を仮定する?**
- 校正データとテスト点の **i.i.d.** (または交換可能性) のみ
- スコア関数 $s(x, y)$ の設計はユーザ
- 集合の **小ささ・適応性** は $s$ 次第

</div>

</div>

---

## 分類例: 3ステップで集合を構築

<div class="columns">

<div>

**Step 1: スコア計算**
$$
s_i = 1 - \hat{f}(X_i)_{Y_i}
$$
真クラスの softmax を 1 から引く

**Step 2: 分位点を取る**
$$
\hat{q} = \mathrm{Quantile}\Bigl(s_{1:n}; \tfrac{\lceil (n+1)(1-\alpha) \rceil}{n}\Bigr)
$$

**Step 3: 集合を構築**
$$
\mathcal{C}(X_{\text{test}}) = \{ y : \hat{f}(X_{\text{test}})_y \geq 1 - \hat{q} \}
$$

</div>

<div>

![w:440](images/34f618c663db2a0cae23e01169d34c4554fda9d7723b77dcf9d83b50a7f268af.jpg)

<p class="caption">Figure 2 — 校正ステップ。ホールドアウトでスコアを計算 → 分位点 → 集合構築</p>

</div>

</div>

---

## 一般化された手順 (Section 1.1)

CP は softmax/分類に限らない — **任意の予測問題に適用可能**

![w:780](images/e8798dcd278a91facfa1f016b40a46651c43736ff18dbb4567a435dbf356ec2c.jpg)

1. 事前学習済みモデルから **ヒューリスティックな不確実性概念** を抽出
2. スコア関数 $s(x,y) \in \mathbb{R}$ を定義 (大 = 不一致)
3. 校正データで $\hat{q} = \mathrm{Quantile}(s_{1:n}; \lceil(n+1)(1-\alpha)\rceil / n)$
4. 予測集合 $\mathcal{C}(x) = \{ y : s(x,y) \leq \hat{q} \}$

<div class="highlight">

**保証は常に成立** — ただし集合の有用性は **スコア関数の設計次第**

</div>

---

<div class="tag">Theorem 1</div>

## コンフォーマル被覆性保証

**定理 (Vovk, Gammerman & Saunders [5])**

$(X_i, Y_i)_{i=1}^n$ と $(X_{\text{test}}, Y_{\text{test}})$ が i.i.d.（あるいは交換可能）であれば、

$$
\mathbb{P}\bigl(Y_{\text{test}} \in \mathcal{C}(X_{\text{test}})\bigr) \geq 1 - \alpha
$$

**証明の核心 (付録 D)**
- スコアの交換可能性から $\mathbb{P}(s_{\text{test}} \leq s_{(k)}) = k/(n+1)$
- $\hat{q} = s_{(\lceil (n+1)(1-\alpha) \rceil)}$ を取れば
$$
\mathbb{P}(s_{\text{test}} \leq \hat{q}) = \frac{\lceil (n+1)(1-\alpha) \rceil}{n+1} \geq 1 - \alpha
$$

→ **モデルの良し悪しも分布形状も使わない、純粋な交換可能性論法**

---

<div class="tag">Score Design 1/4</div>

## 適応型予測集合 (APS, Section 2.1)

**動機**: 素朴な softmax スコアは難サンプルで過小被覆、易サンプルで過大被覆

**APS**: softmax を上位から累積、真クラスに達するまでの累積質量をスコア
$$
s(x, y) = \sum_{j=1}^{k} \hat{f}(x)_{\pi_j(x)}, \;\; y = \pi_k(x)
$$

<div class="columns">

<div>

![w:380](images/b81b42d8ab4f9c323801527af0ade2384d6040183d266db32ed318ea9265e86f.jpg)
<p class="caption">softmax出力</p>

</div>

<div>

![w:380](images/378b0cdc9507438e03bdda4ec406fbdef5bf08b3870d0dc994bb09917d209ddb.jpg)
<p class="caption">Figure 4 — 累積で集合を作る (APS)</p>

</div>

</div>

---

<div class="tag">Score Design 2/4</div>

## コンフォーマル化分位点回帰 (CQR, Section 2.2)

**回帰** の連続値予測区間を作る方法 — Romano+ 2019 [8]

<div class="columns">

<div>

**仕組み**
- 分位点回帰で $\hat{t}_{\alpha/2}$, $\hat{t}_{1-\alpha/2}$ を学習
- スコア = 真値と最寄り分位点の距離
$$
s(x,y) = \max\{\hat{t}_{\alpha/2}(x) - y,\; y - \hat{t}_{1-\alpha/2}(x)\}
$$
- 予測区間 = $[\hat{t}_{\alpha/2}(x) - \hat{q},\; \hat{t}_{1-\alpha/2}(x) + \hat{q}]$

**利点**
- 入力依存の区間幅 → **適応性**
- 漸近的に条件付き被覆も達成

</div>

<div>

![w:440](images/6bbf6cc9064ef62022c01ac1029288486853667540586d2fe98ec6ab2e88754e.jpg)

<p class="caption">Figure 6 — 分位点を $\hat{q}$ だけ広げて被覆を補正</p>

</div>

</div>

---

<div class="tag">Score Design 3/4</div>

## 不確実性スカラーのコンフォーマル化 (Section 2.3)

**設定**: モデル $\hat{f}$ + 不確実性スカラー $u(x)$ (例: $\hat{\sigma}$, ensemble分散, MC dropout)

<div class="columns">

<div>

**スコア**
$$
s(x, y) = \frac{|y - \hat{f}(x)|}{u(x)}
$$

**予測区間**
$$
\mathcal{C}(x) = [\hat{f}(x) - u(x)\hat{q},\; \hat{f}(x) + u(x)\hat{q}]
$$

→ $u(x)$ の **乗法的補正** として動作

</div>

<div>

![w:380](images/cb26e0031509acbeb54dbe09d0ef833ce2a3fcbaeb2b24f97bae800e8b1ffee8.jpg)

<p class="caption">Figure 8 — $\hat{q} \cdot u(x)$ を中心予測の周りに加減</p>

</div>

</div>

<div class="highlight">

**メリット**: GaussianNLLLoss など既製ライブラリと相性◎ / **デメリット**: $\alpha$ と区間幅の関係が間接的 → CQRに劣ることが多い

</div>

---

<div class="tag">Score Design 4/4</div>

## ベイズ予測のコンフォーマル化 (Section 2.4)

**設定**: ベイズモデル $\hat{f}(y \mid x)$ — 事後予測密度

<div class="columns">

<div>

**スコア**
$$
s(x, y) = -\hat{f}(y \mid x)
$$

**予測集合**
$$
\mathcal{C}(x) = \{y : \hat{f}(y \mid x) > -\hat{q}\}
$$
= 事後予測の **上位レベル集合**

**性質 (Hoff 2021 [11])**
- 妥当性は常に成立
- モデルが正しいとき $1-\alpha$ 被覆下で **平均サイズ最小** (ベイズ最適)

</div>

<div>

![w:360](images/4a2fc6f2ec7c4d9adf47097fb79e21c37c5bbe924b7f319fc7ee5a7224e41327.jpg)

<p class="caption">Figure 9 — 事後密度の上位レベル集合を予測集合に</p>

</div>

</div>

---

## 評価の枠組み (Section 3)

<div class="columns">

<div>

**① 適応性の評価**

- 集合サイズのヒストグラム
- 集合サイズが入力難易度に追従するか
- **条件付き被覆率** $\mathbb{P}(Y \in \mathcal{C}(X) \mid X)$ の達成度
- FSC / SSC 指標で部分集団別に評価

</div>

<div>

**② 正しさのチェック**

- 試行 $R$ 回の経験被覆率の分布
- 校正集合の有限性 → Beta 分布
$$
\mathbb{P}(Y_\text{test} \in \mathcal{C} \mid \text{calib}) \sim \mathrm{Beta}(n+1-l, l)
$$
- $\bar{C}$ の閉形式分散で診断可

</div>

</div>

<div class="highlight">

**重要**: 周辺被覆率 (1) は保証されるが、**条件付き被覆率は仮定追加なしには不可能** [14]
→ CP が「最小被覆を保証する出発点」であることを意識する

</div>

---

<div class="tag">Conditional vs Marginal</div>

## 条件付き被覆率の概念

![w:680](images/b0d12c9e893b17c614f43e3d8e39ae7526da80b7cbfffa01619a2eb46a58d980.jpg)

<p class="caption">Figure 10 — 周辺被覆では誤りが部分集団に偏ることがある。条件付き被覆は全領域で 1-α を要求</p>

- **周辺**: 「全体で平均 90% 被覆」 ✅ 達成可能
- **条件付き**: 「入力 $x$ ごとに 90% 被覆」 ❌ 連続分布では不可能 [14]
- 実用は **FSC / SSC 指標** など群別に近似評価

---

## 校正集合サイズの影響 (Section 3.2)

<div class="columns">

<div>

**理論 (Vovk 2012 [14])**
$$
\mathbb{P}(Y_\text{test} \in \mathcal{C} \mid \text{calib}) \sim \mathrm{Beta}(n+1-l, l)
$$

- 平均は常に $\geq 1-\alpha$
- 分散は $\mathcal{O}(n^{-1/2})$

**目安**
- $n = 1{,}000$: 被覆 $\in [.88, .92]$ 程度
- $\epsilon = 0.01$ なら $n \approx 2500$ 必要
- $\epsilon = 0.001$ なら $n \approx 244{,}000$

</div>

<div>

![w:440](images/1acd18b96bb0d2045b2b86616027d9deec1f6b1296158a195a24d6fe946806c3.jpg)

<p class="caption">Figure 11 — n が増えるほど被覆率分布は 1-α に集中</p>

</div>

</div>

---

<div class="tag">Extension 1</div>

## グループ / クラス条件付き CP (Section 4.1–4.2)

<div class="columns">

<div>

**Group-Balanced CP**
$$
\mathbb{P}(Y \in \mathcal{C}(X) \mid X_1 = g) \geq 1 - \alpha
$$
- 各群 $g$ ごとに別々に校正
- 公平性が必要な場面 (医療・人種別精度)

**Class-Conditional CP**
$$
\mathbb{P}(Y \in \mathcal{C}(X) \mid Y = y) \geq 1 - \alpha
$$
- 各クラスごとに分位点を計算
- 不均衡データで重要

</div>

<div>

![w:400](images/afcf1a996a2a97b6e898583f2deb1f0f76a751dbbb1382f3c3091503b3040368.jpg)
<p class="caption">群ごとに別々の $\hat{q}^{(g)}$</p>

</div>

</div>

---

<div class="tag">Extension 2</div>

## コンフォーマルリスク制御 (Section 4.3)

**動機**: 被覆失敗以外の損失 (FNR, FDR, IoU, …) も制御したい

任意の **単調損失** $\ell(\mathcal{C}_\lambda, y)$ について
$$
\mathbb{E}[\ell(\mathcal{C}_{\hat\lambda}(X_{\text{test}}), Y_{\text{test}})] \leq \alpha
$$

<div class="columns">

<div>

**選び方** (Angelopoulos+ 2022 [17])
$$
\hat\lambda = \inf\Bigl\{\lambda : \widehat{R}(\lambda) \leq \alpha - \tfrac{B-\alpha}{n}\Bigr\}
$$
- $\widehat{R}(\lambda)$: 校正集合上の経験リスク
- $B$: 損失の上界

</div>

<div>

![w:380](images/c5e88dc41d836b6fc84b1d9c03f748ffaf59c04d8ec2a57a70440c7b43b973be.jpg)
<p class="caption">経験リスクが α を切る最小の $\lambda$</p>

</div>

</div>

---

<div class="tag">Extension 3</div>

## 外れ値検出 (Section 4.4)

**設定**: クリーンデータ $X_1, ..., X_n$ のみ → テスト点が異常かを判定

$$
\mathbb{P}\bigl(\mathcal{C}(X_{\text{test}}) = \text{outlier}\bigr) \leq \alpha
$$
(クリーン分布下での **type-1 誤り**)

**アルゴリズム**
1. 異常スコア $s(x)$ (ワンクラス SVM / オートエンコーダ etc.)
2. $\hat{q}$ = 校正データの $\lceil(n+1)(1-\alpha)\rceil$ 番目
3. $s(x_\text{test}) > \hat{q}$ なら outlier

<div class="highlight">

**実応用例 (Section 5.4)**: Jigsaw 多言語データセットで毒コメント検出 — α=10% で 70% の有害コメントを補足

</div>

---

<div class="tag">Extension 4</div>

## 共変量シフト下の CP (Section 4.5)

$\mathcal{P} \to \mathcal{P}_\text{test}$ (X の分布変化, $Y \mid X$ は不変)

<div class="columns">

<div>

**重み付き分位点** [25]
$$
w(x) = \frac{\mathrm{d}\mathcal{P}_\text{test}(x)}{\mathrm{d}\mathcal{P}(x)}
$$

$$
\hat q(x) = \inf\Bigl\{s_j : \sum_i p_i^w(x)\,\mathbb{1}\{s_i \leq s_j\} \geq 1-\alpha\Bigr\}
$$

- 新分布で出やすい校正点を重く
- 既知の尤度比が必要

</div>

<div>

![w:350](images/2ddb6fa2ae154553193e16551493f34614a72aaca1a5329d73ae628ccbbe7cd6.jpg)
<p class="caption">$X$ の分布は変化、 $Y\mid X$ は不変</p>

</div>

</div>

**応用例**: MRI で年齢分布が変化、Instance segmentation で時間帯が変化、etc.

---

<div class="tag">Extension 5</div>

## 時系列分布ドリフト (Section 4.6 / 5.3)

**設定**: 隣接データに相関 → i.i.d. 違反

<div class="columns">

<div>

**重み付き分位点** [26]
- 固定窓: $w_i = \mathbb{1}\{i \geq n - K\}$
- 指数減衰: $w_i = 0.99^{n-i+1}$

**保証**
$$
\mathbb{P}(Y_\text{test} \in \mathcal{C}) \geq 1 - \alpha - 2\sum_i \tilde w_i \epsilon_i
$$
$\epsilon_i$ = TV距離

**有効サンプルサイズ**
$$
n^\text{eff} = \frac{(\sum w_i)^2}{\sum w_i^2}
$$
</div>

<div>

![w:380](images/7a865a50ec18960bbab79ca4697cb9792aeb39b6f5d8afbeacd8871025844341.jpg)
<p class="caption">Figure 15 — 気温予測, 変化点後も重み付きは被覆維持</p>

</div>

</div>

---

## ケーススタディ一覧 (Section 5)

| タスク | 損失 / 保証 | 代表結果 |
|---|---|---|
| **マルチラベル分類** (MS-COCO) | $\ell_\text{FNR}$ で FNR ≤ α | 真クラスの 90% を平均で被覆 |
| **腫瘍セグメンテーション** | $\ell_\text{FNR}$ で 腫瘍画素 FNR ≤ α | 大腸ポリープで動作確認 |
| **時系列気象予測** (Yandex) | 重み付き CP で marginal cov | 変化点でも 90% 被覆を維持 |
| **有害コメント検出** | 外れ値検出 type-1 < α | α=10% で 70% recall |
| **選択的分類** (ImageNet) | LTT で selective acc ≥ 1-α | 高信頼サブセットのみ予測 |

<div class="highlight">

**共通レシピ**: 既存モデルの出力 + キャリブレーションのみ → 分布フリーな確率保証

</div>

---

<div class="tag">Risk Control 2</div>

## Learn then Test (LTT, 付録 A)

**動機**: 単調でない / 多次元の リスクを制御したい (4.3 節を超える)

<div class="columns">

<div>

**手順**
1. 各 $\lambda \in \Lambda$ に帰無仮説
$$
\mathcal{H}_\lambda : R(\lambda) > \alpha
$$
2. 集中不等式 (Hoeffding / HB) で **p値** $p_\lambda$
3. **FWER 制御** (Bonferroni / 固定列検定 / sequential graphical test) で $\widehat\Lambda$

**保証**
$$
\mathbb{P}\Bigl(\sup_{\hat\lambda \in \widehat\Lambda} R(\hat\lambda) \leq \alpha\Bigr) \geq 1-\delta
$$

</div>

<div>

![w:380](images/c81d18225904bc50372ace69bb403b11b79c9affab548f31f4f6d3288f0f3e6d.jpg)
<p class="caption">各 $\lambda$ で帰無仮説 → p値 → 多重検定で安全な集合</p>

</div>

</div>

---

## LTT の応用: 2リスク同時制御 (付録 B.2)

**設定**: OOD 検出 + 予測集合被覆 を同時に保証

<div class="columns">

<div>

**2 次元パラメータ** $\lambda = (\lambda_1, \lambda_2)$
- $\lambda_1$: OOD 閾値
- $\lambda_2$: 予測集合の累積閾値 (APS 流)

**2 つのリスク**
$$
R_1(\lambda) = \mathbb{P}(\mathcal{T}_\lambda = \emptyset) \quad (\text{偽フラグ率})
$$
$$
R_2(\lambda) = \mathbb{P}(Y \notin \mathcal{T}_\lambda \mid \mathcal{T}_\lambda \neq \emptyset)
$$

**和集合 帰無仮説** → $p_\lambda = \max(p^{(1)}, p^{(2)})$ → Bonferroni or graphical

</div>

<div>

![w:380](images/9e037d770421f029c079215e9a3c50ac0586c47e862a4685cb540e51b224e5d0.jpg)

<p class="caption">Figure 19 — 物体検出: IoU + Recall + 被覆率を同時に保証</p>

</div>

</div>

---

## 完全コンフォーマル予測 (Section 6)

ここまでは **分割 CP** (1回モデルフィット + 校正集合) — 計算は軽いがデータ効率が悪い

**完全 CP** (Vovk-Gammerman-Saunders 1999): すべてのデータでモデルフィット

各候補 $y \in \mathcal{Y}$ について、拡張データ $(X_1, Y_1), ..., (X_{n+1}, y)$ で再学習
$$
\mathcal{C}(X_\text{test}) = \{ y : s_{n+1}^y \leq \hat{q}^y \}
$$

| 手法 | フィット回数 | 統計効率 | 計算効率 |
|---|---|---|---|
| Split CP | 1 | 低 | ◎ |
| Cross-Conformal [41] | $K$ | 中 | ○ |
| CV+ / Jackknife+ [42] | $K$ または $n$ | 中-高 | ○ |
| Full CP | $\|\mathcal{Y}\| \cdot (n+1)$ | 高 | ✗ |

**統計的解釈**: 完全 CP は **並べ替え検定** の受容領域 → 仮説検定の双対

---

## CP の歴史 (Section 7)

<div class="columns">

<div>

**起源 (1990s)**
- Kolmogorov の **Bernoulli 列**・ランダム性欠陥
- Vovk の博士論文がベース
- 1996-1999: Vovk, Gammerman, Saunders, Vapnik

**主要イベント**
- 2002: Split CP [2]
- 2003: "conformal predictor" 命名 / Venn 予測子 [77]
- 2008: Shafer & Vovk チュートリアル [38]
- 2012: COPA 会議, クロスCP [41]
- 2017: コンフォーマル予測分布 [79]

</div>

<div>

**米国での再発見**
- Lei & Wasserman + Tibshirani グループ
- 回帰・ノンパラメトリック [3, 83]

**現代の発展**
- CQR (Romano+ 2019) [8]
- APS (Romano+ 2020) [7]
- 共変量シフト (Tibshirani+ 2019) [25]
- リスク制御 / LTT [17, 18]
- 時系列・ドリフト [26, 31]
- 公平性 [102, 103, 126]

</div>

</div>

---

## 関連ライブラリと現代の応用

<div class="columns">

<div>

**ライブラリ**
- [MAPIE](https://github.com/scikit-learn-contrib/MAPIE) — scikit-learn互換
- [Awesome Conformal Prediction](https://github.com/valeman/awesome-conformal-prediction)
- crepes, nonconformist (Python)

**応用事例**
- Washington Post: 2020米大統領選の未開票数推定 [123]
- 医療画像: 病院での臨床実験 [124, 125]
- ロボット計画: 動的物体回避 [128, 129]
- 公平な犯罪リスク予測 [126, 127]

</div>

<div>

**LLM時代の関連研究**
- LLM の出力空間に CP を適用
- ハルシネーション検出 + 抽選棄権
- マルチホップ QA の信頼区間
- 生成モデルの不確実性定量化

<div class="highlight">

**結論**: CP は深層学習の信頼性確保のための **標準ツールボックス** になりつつある

</div>

</div>

</div>

---

<div class="tag">Discussion</div>

## なぜこの論文が重要か

<div class="highlight">

CP は **「ポスト・ホック」「分布フリー」「有限サンプル」** という稀有な3点セットを実現
事前学習の手間ゼロ・厳密な保証付きで深層学習に統計を接続できる

</div>

**鍵となる視点**
- **スコア関数の設計** が CP のすべて — 集合の有用性はここで決まる
- 保証は周辺被覆 — 条件付き被覆や群別公平性は **追加レシピ** が必要
- リスク制御 / LTT 拡張により **被覆以外の任意の品質指標** にも適用可能
- 完全 CP と分割 CP の連続体 (Cross / Jackknife+) で **計算-統計効率** をトレードオフ

**実装の容易さ**
- 数十行の Python コード
- 既存ライブラリ (MAPIE) で即試せる

---

## 限界と未解決問題

1. **条件付き被覆の不可能性**
   - 連続分布では達成不可能 [14, 87]
   - 近似的にしか保証できない (FSC / SSC指標)

2. **分布シフトへの強さ**
   - 共変量シフトは尤度比が必要
   - 概念ドリフト・時間変化は近似のみ
   - 未知のシフトに対する CP は活発な研究領域

3. **スコア関数の最適化**
   - スコアが悪ければ集合は無意味 (大きすぎ)
   - 学習可能なスコア [92] が新トレンド

4. **生成モデル・高次元 Y への拡張**
   - LLM のような構造化出力では工夫が必要

---

## まとめ

<div class="highlight">

**Conformal Prediction = 任意モデルを「予測集合」に変換する分布フリーな校正手続き**
i.i.d. 仮定のみで $1-\alpha$ 被覆を保証、数十行のコードで実装可能

</div>

**コアの3点**
1. **モデル不可知**: $\hat{f}$ は任意でよい。post-hoc に集合を構築
2. **データ仮定が最小**: 交換可能性のみ。分布形や校正性は不要
3. **拡張性**: 分類 / 回帰 / 外れ値 / シフト / リスク制御 / 時系列 まで覆う

**実用上の心得**
- スコア関数の設計に時間をかける (APS / CQR が出発点)
- 校正集合 $n \approx 1{,}000$ で実用十分
- 条件付き被覆を要求するならグループ別 CP / LTT を併用
- 完全 CP は本当に計算余裕がある時のみ

---

## 参考文献 (主要)

- **本論文**: Angelopoulos & Bates, *A Gentle Introduction to Conformal Prediction and Distribution-Free Uncertainty Quantification*, arXiv:2107.07511 (2022)
- Vovk, Gammerman, Shafer, *Algorithmic Learning in a Random World*, Springer (2005) [1]
- Lei, G'Sell, Rinaldo, Tibshirani, Wasserman, "Distribution-free predictive inference for regression", *JASA* (2018) [83]
- Romano, Patterson, Candès, "Conformalized quantile regression", *NeurIPS* (2019) [8]
- Romano, Sesia, Candès, "Classification with valid and adaptive coverage", arXiv:2006.02544 (2020) [7]
- Tibshirani, Barber, Candès, Ramdas, "Conformal prediction under covariate shift", *NeurIPS* (2019) [25]
- Angelopoulos+, "Conformal risk control", arXiv:2208.02814 (2022) [17]
- Angelopoulos+, "Learn then test", arXiv:2110.01052 (2021) [18]
- Barber, Candès, Ramdas, Tibshirani, "Conformal prediction beyond exchangeability", arXiv:2202.13415 (2022) [26]

---

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="tag tag-soft">Q & A</span>

# ご清聴ありがとうございました
## Discussion & Questions
