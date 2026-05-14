---
marp: true
theme: default
paginate: true
size: 16:9
math: katex
header: 'Thinking Without Words — Efficient Latent Reasoning with Abstract Chain-of-Thought'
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
    font-size: 64px;
    line-height: 1.05;
    margin-bottom: 0.2em;
  }
  section.lead h2 {
    font-size: 28px;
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

# Thinking Without Words
## Efficient Latent Reasoning with Abstract Chain-of-Thought

<br>

**Keshav Ramji, Tahira Naseem, Ramón Fernandez Astudillo**
IBM Research AI

---

## TL;DR

<div class="highlight">

**自然言語のCoTを捨て、新しい「抽象トークン」語彙で推論させたら、最大11.6倍短いトレースで同等以上の性能を達成**

</div>

<div class="columns">

<div>

- **抽象語彙** (`<TOKEN_A>`, `<TOKEN_B>`, ...) による離散潜在推論
- 2段階訓練: **反復ウォームアップ** + **ウォームスタートRL**
- MATH-500/AlpacaEval/HotpotQAで言語CoTに匹敵
- 抽象トークン使用頻度に **べき乗則** が創発

</div>

<div>

![w:380](images/71954a7ef11d4083bad9155ee94e0754b7fc9aca1c6f74d0dc3dd657af79a280.jpg)

<p class="caption">Figure 1 — <code>&lt;beginabstract&gt;</code> ... <code>&lt;endabstract&gt;</code> で囲まれた短い抽象トークン列で推論</p>

</div>

</div>

---

## 背景: 言語化CoTの「冗長性問題」

LLMの推論性能は長いCoTで向上する (Wei et al., 2022) — しかし…

- **推論時コストが高い**: 遅延・課金トークン量が爆発
- **RL訓練でトレースが肥大化**: 学習効率低下
- **不誠実な可能性** (Lanham et al., 2023): モデルの真の思考を反映していないとの指摘
- DeepSeek-R1-Zero: 人間可読性と性能は分離可能 (言語混合でも高性能)

<div class="highlight">

→ **「人間が読めない短いトレースで推論できないか?」** という問い

</div>

---

## 既存手法の限界

| アプローチ | 代表例 | 限界 |
|---|---|---|
| Filler/Pauseトークン | Goyal+ 2024 | 事前学習なしのpause微調整は無効 |
| CoT圧縮・蒸留 | TokenSkip, Distill step-by-step | 教師CoTに縛られる |
| 連続潜在推論 | Coconut, CODI | 連続空間で制御困難、解釈しにくい |
| 離散コードブック | Token Assorted (Su+ 2025) | 教師CoTの量子化再構築に留まる |
| RL予算制御 | L1, AdaCoT | 自由形式テキストの長さは脆い |

<div class="highlight">

本研究: **完全に新しい離散語彙** を使い、**事後学習だけ** で「推論言語」を獲得
教師CoTに縛られず、独自の推論経路を探索可能

</div>

---

<div class="tag">Core Idea</div>

## 提案: Abstract Chain-of-Thought

**コア・アイデア**
- 予約された $M$ 個の抽象トークン語彙 $\mathcal{V}_{\mathrm{abs}}$ を導入
  - 例: `<TOKEN_A>`, `<TOKEN_B>`, ..., `<TOKEN_Z>`, `<TOKEN_AA>`, ...
- `<beginabstract>` ... `<endabstract>` で囲み、 **制約付きデコーディング** で生成
- その後、応答 $y$ を生成 (制約なし)

**離散潜在変数 $z$ を介した推論**

$$
\log \pi_{\theta}(y \mid x) = \log \sum_{z \in \mathcal{V}_{\mathrm{abs}}^*} \pi_{\theta}(z \mid x) \, \pi_{\theta}(y \mid x, z)
$$

→ 直接計算は困難 → **ブートストラップ的な2段階訓練** で近似

---

## 全体の訓練パイプライン

![w:880](images/2d66d865268e36d5f65841a7abe4372591cd51c0a74cfb66cf9445bc525cbf7b.jpg)

<p class="caption">Figure 2 — 2段階訓練レシピ: (i) ウォームアップループ, (ii) ウォームスタートRL</p>

---

<div class="tag">Stage 1-(a)</div>

## Bottlenecked SFT

**目的**: ランダム初期化された抽象トークン埋め込みを「意味のあるもの」に育てる

<div class="columns">

<div>

**仕組み**
- 学習列: $s = [x;\; c;\; \tilde{z};\; y]$
- ブロック構造の **注意マスク** $\mathcal{A}$ を設計
- 答え $y$ は言語的CoT $c$ を **見られない**
- 答え $y$ は **抽象トークン $\tilde{z}$ 経由でしか** $c$ の情報を受け取れない

</div>

<div>

**情報理論的解釈**
- $C \to H_{\mathcal{Z}_{\mathrm{abs}}} \to Y$ のマルコフ構造を誘導
- データ処理不等式:
$$I(C; Y \mid X, Z) \leq I(C; H_{Z_{\mathrm{abs}}} \mid X, Z)$$
- 抽象列の長さ $m_{\mathrm{max}}$ が **チャネル容量** を決める

</div>

</div>

<div class="highlight">

**抽象トークンを「情報ボトルネック」として強制的に意味化する**

</div>

---

<div class="tag">Stage 1-(b)</div>

## 自己蒸留

**目的**: 推論時には $c$ が無いので、 **プロンプトのみから抽象列を生成** できるようにする

- 制約付きデコーディングで $\tilde{z} \sim \pi_\theta^{\mathrm{abs}}(\cdot \mid x)$ を生成 (オンポリシー)
- $(x, \tilde{z}, y)$ で標準的な因果SFT

$$
\mathcal{L}_{\text{Distill}}(\theta; x, \tilde{z}, y) = - \sum_{j \in (\mathcal{Z}_{\text{abs}} \cup \mathcal{Y})} \log \pi_{\theta}(s_j \mid s_{<j})
$$

<div class="highlight">

**(a) Bottlenecked SFT** ↔ **(b) 自己蒸留** を $T=3$ 回交互に繰り返す
→ 抽象トークン埋め込みと生成ポリシーを徐々に洗練

</div>

---

<div class="tag">Stage 2</div>

## ウォームスタートGRPO

ウォームアップ後、GRPO (Shao+ 2024) で抽象列の生成を最適化

- 各プロンプト $x$ に対し $K$ 個の軌跡をサンプリング
- 報酬: **生成的報酬モデル** `gpt-oss-20b` (medium thinking) でスコアリング
  → 検証不可能なタスク(自然言語)にも汎化
- KL正則化は抽象分布と応答分布の **両方** に適用

$$
A_k = \frac{\hat{R}_k - \mathrm{mean}(\hat{R}_{1:K})}{\mathrm{std}(\hat{R}_{1:K}) + \epsilon}
$$

<div class="highlight">

**重要**: コールドスタートRL (=ウォームアップなし) は失敗する → ウォームアップが決定的

</div>

---

## 実験設定

<div class="columns">

<div>

**モデル**
- Qwen3-8B / 4B
- Granite 4.0 Micro (3B)
- (付録) Qwen3-32B

**データ**
- Dolci-Think-SFT (60万サンプル) → ウォームアップ
- Dolci-Think-RL → RL
- いずれもOlmo 3 Think由来

**ハイパラ**
- 抽象語彙サイズ $M = 64$
- 最大抽象列長 $m_{\mathrm{max}} = 128$
- ポリシー反復 $T = 3$ 回

</div>

<div>

**評価ベンチマーク**
- MATH-500 (数学・検証可能)
- AlpacaEval-LC-2.0 (一般指示追従)
- HotpotQA (マルチホップQA・検証不可)
- AIME'25 (難問数学)
- GPQA-Diamond (大学院級QA)

**ベースライン**
- Baseline (直接生成)
- Pause Tokens
- Stepwise Internalization
- SFT (no CoT) / SFT (CoT)
- SFT + RL (言語CoTでGRPO)

</div>

</div>

---

## 主結果: トークン効率の劇的改善

| 手法 (Qwen3-8B) | MATH-500 (Acc / Tok) | AlpacaEval (WR / Tok) | HotpotQA (F1 / Tok) |
|---|---|---|---|
| Baseline | 82.4 / 1205 | 52.4 / 322 | 51.1 / 527 |
| SFT (CoT) | 89.8 / 1522 | 57.0 / 460 | 54.8 / 679 |
| **SFT + RL (言語CoT)** | **92.6** / 1671 | 58.4 / 496 | 58.1 / 735 |
| Pause Tokens | 78.6 / 142 | 46.7 / 212 | 49.0 / 173 |
| **Abstract-CoT (WU+RL)** | 90.8 / **144** | **60.8** / **225** | **58.8** / **171** |

<div class="highlight">

- **MATH-500**: 92.6 → 90.8 で **約11.6×** トークン削減
- **AlpacaEval**: 58.4 → 60.8 と **性能向上** しつつトークン半分以下
- **HotpotQA**: SFT+RLを上回りつつ約4.3×短縮

</div>

---

## 性能とトークン数のトレードオフ

![w:820](images/ee8da39eb748702795f92a0b644bd2a0ebdaca49267fead9021f1c7e99194278.jpg)

<p class="caption">Figure 3 — 生成トークン数(log) vs ベンチマークスコア。Abstract-CoTは左上(低コスト・高性能)に位置</p>

---

<div class="tag">Emergent</div>

## 創発する「推論言語」: べき乗則

![w:820](images/23de4506f72fed6b7ff2a5ff414b8d58f0c05f91fdde2a6d94abdf29d7a45bb2.jpg)

<p class="caption">Figure 4 — (左) RL訓練中の抽象トークン分布の進化 / (右) 最終ステップでのZipf則的分布</p>

- 初期: 一様ランダム → 訓練後: 一部のトークンが頻用される
- **Zipf則に似た分布が事後学習だけで創発** → 学習された「推論語彙」の再利用構造

---

<div class="tag">Analysis 1</div>

## 順列入れ替えに対する敏感性

CoT内のトークン(または step)順序をランダムに入れ替え → 応答品質を測定

| 手法 | Original | Permuted | Δ |
|---|---|---|---|
| Verbal CoT (SFT) | 89.8 | 81.8 | **-8.0** |
| Verbal CoT (SFT+RL) | 92.6 | 81.6 | **-11.0** |
| Abstract-CoT (PI-3) | 87.4 | 83.2 | -4.2 |
| **Abstract-CoT (PI-3+RL)** | **90.6** | 82.8 | **-7.8** |

<div class="highlight">

**RLによって順列敏感性が増加** = トークン列が「構成的」な意味を持つように学習されている
自然言語CoTと同様、Abstract-CoTも **順序が意味を持つ言語的特性** を獲得

</div>

---

<div class="tag">Analysis 2</div>

## 切り捨てに対する頑健性

CoTを途中で打ち切って `<endabstract>` を強制挿入 → 応答品質を測定

| 手法 | Full | 64 tok | 48 tok | 32 tok |
|---|---|---|---|---|
| Verbal CoT (SFT+RL) | 92.6 | 84.8 | 84.0 | 80.9 |
| **Abstract-CoT (WU+RL)** | 90.8 | **87.1** | **86.4** | **84.6** |

- Verbal CoTは長い理由付けを前提に訓練 → 切り捨てで **大幅劣化**
- Abstract-CoTは元々短いトレースで訓練 → **穏やかな劣化**

<div class="highlight">

**推論時の予算制御に対して、Abstract-CoTの方が頑健**

</div>

---

## 語彙サイズスケーリング

![bg right:48% w:540](images/3796486a21e2c088606861070cab9dcca067ef0f35f5254a7e339dfc25e8f115.jpg)

**$M = 1, 2, ..., 512$ で実験**

- $M = 64$ 付近で頭打ち → 採用値
- **Cold-start RL** はベースモデル未満で停滞
  → ウォームアップが決定的
- 大きすぎる語彙はテールが死蔵される(効率低下)

<div class="highlight">

ウォームアップ無しでは抽象空間を学習できない

</div>

---

## ウォームアップの効果 (他ベンチマーク)

<div class="columns">

<div>

![w:460](images/e8305e2c5ff347cd41c9353c9c0077b1797c27caefe514b9eeab81686268d015.jpg)
<p class="caption">Figure 6 — AlpacaEval</p>

</div>

<div>

![w:460](images/2775a3979c4fa101d402c6b29d853e72f3e671605739330ceb15f6f241cfdd19.jpg)
<p class="caption">Figure 7 — HotpotQA</p>

</div>

</div>

- **PI-3 + RL** が常に最高性能
- **Cold-start RL** はベース未満で停滞 → 3ベンチマークすべてで再現

---

## モデル・タスクへの汎化

<div class="columns">

<div>

**モデルファミリーへの汎化**
- Qwen3-8B / 4B / 3B
- Granite 4.0 Micro (3B)
- **Qwen3-32B** (付録A.2)
  - AlpacaEval/HotpotQAでSFT+RLを上回る
  - MATH-500も11.0×トークン削減で僅差

**より難しいタスク**
- AIME'25: 24.4% (vs SFT+RL: 25.6%) で 2.7× 削減
- GPQA-Diamond: 50.5% (vs SFT+RL: 51.5%) で 7.9× 削減

</div>

<div>

**含意**
- 特定モデル・タスクに依存しない汎用的なレシピ
- 大規模モデルでもメリットが残る
- 困難な推論タスクでも有効

<br>

<div class="highlight">

「フィラートークン → 推論媒体」のレシピは **モデル横断的に転移可能**

</div>

</div>

</div>

---

<div class="tag">Discussion</div>

## なぜ重要か

<div class="highlight">

Abstract-CoT は **「人間可読CoT」** と **「完全暗黙的推論」** の **中間** に位置する

</div>

- **離散コードブック** = 短く有界・分析可能な中間セグメント
- 推論時スケーリングの実用解として有望
- 訓練フェーズに沿った概念学習の機械論的解析が可能 (べき乗則 → Zipf則の創発)
- **CoT監視可能性 (monitorability)** 研究への新しいインターフェース

**今後の方向**
- 難易度適応的な抽象列長 (budget-adaptive Abstract-CoT)
- 階層的コードブック → 再利用可能サブルーチン
- 抽象トークンの意味解釈・概念クラスタリング

---

## 限界

1. **コードブックの解釈性**
   - 個々の抽象トークンの意味的内容は不明
   - 機械論的解析は今後の課題

2. **訓練コストの増加**
   - ポリシー反復 ($T=3$) + RL で訓練ステップ数が増える
   - 推論コスト削減と訓練コストのトレードオフ

3. **小予算でのスケーラビリティ**
   - $m_{\mathrm{max}} = 128$ では難問 (AIME) では言語CoTにわずかに劣る
   - 長期推論には予算適応が必要

---

## まとめ

<div class="highlight">

**Abstract Chain-of-Thought = 完全に新しい予約語彙による離散潜在推論メカニズム**
事後学習のみで「推論言語」を獲得し、最大11.6×のトークン削減を達成

</div>

**新規性の3本柱**
1. **メカニズム**: 自然言語に縛られない予約語彙 $\mathcal{V}_{\mathrm{abs}}$ での推論
2. **訓練**: ボトルネックSFT + 自己蒸留の **ポリシー反復ウォームアップ**
3. **最適化**: 制約付きデコーディング下での **ウォームスタートGRPO**

**インパクト**
- MATH-500/AlpacaEval/HotpotQAで言語CoT (SFT+RL) に匹敵 or 上回る
- モデルファミリー (Qwen / Granite) ・難問 (AIME / GPQA) でも有効
- 抽象語彙にべき乗則が創発 → 学習された「推論言語」の証拠

---

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="tag tag-soft">Q & A</span>

# ご清聴ありがとうございました
## Discussion & Questions
