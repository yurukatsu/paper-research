---
marp: true
theme: default
paginate: true
size: 16:9
math: katex
header: 'SkillOS — Learning Skill Curation for Self-Evolving Agents'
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

  /* Tag pill at the top of content slides (use <div class="tag"> in markup) */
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

# SkillOS
## Learning Skill Curation for Self-Evolving Agents

<br>

**Siru Ouyang et al.**
UIUC · Google Cloud AI Research · MIT

---

## TL;DR

<div class="highlight">

**自己進化エージェントのスキル管理ポリシーを、RLで初めて本格的に学習させた研究**

</div>

<div class="columns">

<div>

- 凍結エージェント実行器 + 訓練可能なスキルキュレーターの **分離型設計**
- **関連タスクをグループ化** して訓練 → 長期的なスキル利用効果を学習信号に
- 4種の複合報酬で間接フィードバック問題を解決
- 8Bモデルが Gemini-2.5-Pro をキュレーターとして上回る

</div>

<div>

![w:480](images/1265b8d1081428312b5d2d41e6432caac33f03b8f4e8ab259b4dcc6a5e568fb2.jpg)

<p class="caption">Figure 1 — SkillOS の全体像</p>

</div>

</div>

---

## 背景: LLMエージェントの「使い捨て問題」

- LLMエージェントは1タスクごとにゼロから問題解決 → **経験が蓄積されない**
- 実世界はストリーミング的にタスクが到来 → **自己進化** が必要

<div class="highlight">

経験を **再利用可能なスキル(Markdownファイル)** として蓄積し、
新タスクで取り出して使う設計が有望(Anthropic Skills等)

</div>

→ ボトルネックは「**どうスキルを更新・整理するか**」= **スキルキュレーション**

---

## 既存手法の3つの限界

| アプローチ | 代表例 | 限界 |
|---|---|---|
| 手作業キュレーション | Anthropic Skills | スケールしない |
| ルール/プロンプトベース | ReasoningBank, MemP | 下流成績にフィードバックされない |
| 短期RL学習 | Wang 2025a, Ye 2026 | insertばかり覚え、update/deleteが学べない |

<div class="highlight">

長期的・間接的フィードバックから複雑なキュレーション操作を学ぶ手法が欠けていた

</div>

---

## SkillOSの全体像

![bg right:45% w:580](images/1265b8d1081428312b5d2d41e6432caac33f03b8f4e8ab259b4dcc6a5e568fb2.jpg)

**3つのコンポーネント**

1. **Agent Executor** $\pi_{\mathcal{L}}$ (凍結)
   - BM25で関連スキルを取得しタスクを解く
2. **SkillRepo** $S_t$
   - Markdownファイル群
   - YAMLフロントマター + 本文
3. **Skill Curator** $\pi_S$ (訓練対象)
   - 軌跡を見て insert/update/delete
   - OSのファイルI/Oのように管理

---

## スキルの形式 (SKILL.md)

```markdown
---
name: Handle Missing Object by Using a Substitute
description: メタ戦略 - 目的物が見つからない場合の回復手順
---

# Workflow
1. Find Object by Prioritizing Likely Locations スキルで全候補を探索
2. すべて確認後、利用不可能と判断
3. 同カテゴリ/類似機能の代替を特定

# Heuristics for Choosing a Substitute
- Dishware: Plate → Bowl
- Cookware: Pot → Pan
```

- YAMLメタデータで取得時のマッチング
- Markdown本文で実行ノウハウを記述

---

<div class="tag">Core Idea</div>

## 新規性 ① グループ化タスクストリーム

![bg right:40% w:520](images/5537c383b08430111c88b14bfd94598749eff04ae6085d6ca1edf20c89fa1ea6.jpg)

**問題**: キュレーション品質は「未来のタスクで役立つか」でしか測れない → 信号が遅延

**解決**: スキル依存関係で関連するタスクをまとめて訓練単位にする

- $x_1$ の経験 → スキル生成 → SkillRepo 更新
- $x_2$ を解く際にスキルを利用 → 成功率を報酬に
- $\ldots$ 連鎖

Gemini-2.5-Proで属性タグ(topic/skill/concept/heuristic/pitfall)を付与し関連性判定

---

<div class="tag">Reward Design</div>

## 新規性 ② 複合報酬で間接フィードバックを密化

$$r = r^{\text{task}} + \lambda_f \cdot r^{\text{fc}} + \lambda_u \cdot r^{\text{cnt}} + \lambda_c \cdot r^{\text{comp}}$$

| 報酬 | 意味 | 役割 |
|---|---|---|
| $r^{\text{task}}$ | グループ後続タスクの平均成功率 | 本命のタスク成績 |
| $r^{\text{fc}}$ | 関数呼び出しの妥当性 | フォーマット遵守 |
| $r^{\text{cnt}}$ | スキル内容の品質 (Qwen3-32Bジャッジ) | 中身の良さ |
| $r^{\text{comp}}$ | リポジトリの簡潔さ | 軌跡丸写し防止 |

→ スパースで遅延する信号 を密な学習シグナルに変換

---

## 訓練アルゴリズム (GRPO)

![bg right:38% w:500](images/5537c383b08430111c88b14bfd94598749eff04ae6085d6ca1edf20c89fa1ea6.jpg)

```
for each training step:
  G ← サンプリングしたタスクグループ
  S ← ∅                       # 空のSkillRepo
  for i = 1, ..., |G|:
    S̃ ← BM25(x_i, S)
    ξ_i ← RunTask(S̃, π_L, x_i) # 凍結execで実行
    c_i ~ π_S(· | ξ_i, S̃)      # 操作サンプル
    S ← ApplyOps(S, c_i)
  r ← 複合報酬を計算
  Update π_S (GRPO)
```

- $N$ 個のロールアウトをサンプルし
  グループ内アドバンテージを計算
- KL 項は捨てて探索促進

---

## 実験設定

<div class="columns">

<div>

**ベンチマーク**
- **ALFWorld**: 家事タスク(6種)
- **WebShop**: 模擬EC購入
- **AIME24/25, GPQA-Diamond**: 推論

**モデル**
- Curator: Qwen3-8B (RL訓練)
- Executor (凍結):
  - Qwen3-8B / 32B
  - Gemini-2.5-Pro
  - Gemini-3.1-Flash-Lite

</div>

<div>

**ベースライン**
- No Memory
- ReasoningBank (洞察蒸留)
- MemP (手続き的記憶)
- SkillOS-base (RL前)
- SkillOS-gemini (Geminiキュレーター)

**訓練リソース**
- 16×H100 GPU
- ALFWorld: 約3日
- WebShop: 約5日

</div>

</div>

---

## 主結果: ALFWorld

| 手法 | Curator | Avg SR ↑ | Steps ↓ |
|---|---|---|---|
| No Memory | - | 47.9 | 21.1 |
| ReasoningBank | Qwen3-8B | 55.7 | 20.1 |
| MemP | Qwen3-8B | 49.7 | 21.0 |
| SkillOS-base | Qwen3-8B | 53.1 | 20.4 |
| SkillOS-gemini | Gemini-2.5-Pro | 50.7 | 20.8 |
| **SkillOS** | **Qwen3-8B** | **61.2** | **18.9** |

<div class="highlight">

8B Curator が Gemini-2.5-Pro Curator を **+10.5pt** で上回る

</div>

---

## 主結果: WebShop + 推論タスク

<div class="columns">

<div>

**WebShop** (Qwen3-8B executor)
- No Memory: SR 9.8
- ReasoningBank: SR 11.4
- **SkillOS: SR 16.5** (+6.7pt)

**Reasoning** (avg over 3 datasets)
- No Memory: 69.6
- ReasoningBank: 69.6
- **SkillOS: 73.8** (+4.2pt)

</div>

<div>

**観察**
- エージェント的タスクで利得大
  - 手続き的規則性が捉えやすい
- 推論タスクも改善するが小さい
  - 抽象的な知識(分解・検証)中心
- **ステップ数も削減** (-2.2 ~ -3.1)
  - 単にプロンプトを長くする「水増し」ではない

</div>

</div>

---

## 汎化性 ① エグゼキュータ転移

訓練時はQwen3-8B execだが、他のexecutorでも効果あり

| Executor | No Memory | SkillOS | 改善 |
|---|---|---|---|
| Qwen3-8B | 47.9 | 61.2 | **+13.3** |
| Qwen3-32B | 54.5 | 68.6 | **+14.1** |
| Gemini-2.5-Pro | 66.4 | 80.2 | **+13.8** |
| Gemini-3.1-Flash-Lite | 61.2 | 73.1 | **+11.9** |

<div class="highlight">

キュレーターはエグゼキュータ非依存に転移可能
新しいモデルファミリーでも効く

</div>

---

## 汎化性 ② タスク転移 (クロスドメイン)

<div class="columns-3">

<div>

![w:340](images/792d815216275f1afe3df5dec895307ebf166d584751feff77ca8c507127af93.jpg)
<p class="caption">Executor: Qwen3-8B</p>

</div>

<div>

![w:340](images/64a1581b2f639c729a24051e1d0e921168d070d4549641d27ea04e8dc36870c4.jpg)
<p class="caption">Executor: Qwen3-32B</p>

</div>

<div>

![w:340](images/ce994d8cf9acf7321a9d5f15478eca171bbe3ddd2fd75b13ea6516cdaa528778.jpg)
<p class="caption">Executor: Gemini-2.5-Pro</p>

</div>

</div>

- 同ドメイン訓練・テストで最大利得(対角)
- ほぼ全ての非対角もポジティブ → タスク横断の再利用可能スキルを学習
- **推論で訓練 → エージェント的タスクへの転移が特に強い** (分解・検証など抽象スキル)

---

## アブレーション: 何が効いているか

| 構成 | Avg SR | Steps |
|---|---|---|
| **SkillOS-GRPO (full)** | **61.2** | **18.9** |
| w/o $r^{\text{cnt}}$ (品質報酬なし) | 58.6 | 20.1 |
| w/o $r^{\text{comp}}$ (圧縮報酬なし) | 60.0 | 19.3 |
| w/o grouping (タスクグループ化なし) | 57.3 | 20.6 |

<div class="highlight">

**最大の劣化は「グループ化なし」(-3.9pt)**
→ 関連タスク列で訓練するアイデアが本研究の中核

</div>

---

## 分析 ①: キュレーター行動の進化

![bg right:42% w:540](images/f13fcedb9f0ec50c2adf13996680a0ea532a67a868d3ab4ce31284b05e6cba00.jpg)

訓練ステップが進むにつれ操作の分布が変化

**初期** (Step 1-30)
- `insert` が圧倒的支配 (~80%)
- とにかく新スキルを追加するモード

**後期** (Step 30-50)
- `insert` 減少 (~60%)
- `update` 増加 (~30%)
- `delete` も微増

<div class="highlight">

短期訓練の先行研究では出てこなかった
**「更新中心の保守モード」** への進化

</div>

---

## 分析 ②: スキル自体の進化

<div class="columns">

<div>

![w:430](images/2423ec0dc28cca894e67ad52acba6d9da0ac4d8f05da6a05e6086f8f3d06d3b0.jpg)
<p class="caption">(a) 新しいMarkdownセクションの出現</p>

**初期**: "Tips", "Recommendations" 等
**後期**: 失敗時分岐, 条件付きWF

</div>

<div>

![w:430](images/792cb7a69e33f4fab412554e2b49fdcb5ead489e055d896c1c87d6d2892ca32a.jpg)
<p class="caption">(b) メタ戦略スキルの出現</p>

**初期**: タスク特化の手順
**後期**: 検証/フォールバック/系統探索

</div>

</div>

→ 表面的な拡充から **実行指向のスキル洗練** へ移行

---

## 分析 ③: スキル利用パターン

![bg right:45% w:560](images/a9b794416e5d7704fb30e07c775f93702698f06f451c86c87c03b14f1f827c15.jpg)

**ALFWorldでのスキル利用統計**

| 指標 | base | SkillOS |
|---|---|---|
| (i) 使用率 | 87.9 | **100.0** |
| (ii) 使用時成功率 | 53.6 | **61.2** |
| (iii) カバレッジ | 72.9 | **88.6** |
| (iv) 平均使用数 | 2.24 | **1.95** |

<div class="highlight">

**より少ないスキルをより的確に**
利用 → 「水増し」ではなく
正確な選択力が向上

</div>

---

## ケーススタディ: タスクタイプ別キュレーション

<div class="columns">

<div>

**エージェント的タスク**
スキル名: *Handle Missing Object by Using a Substitute*

- 失敗回復のメタ戦略を蒸留
- 「徹底探索 → 不在確認 → 代替特定 → 続行」
- **既存スキルを参照(合成)**

</div>

<div>

**推論タスク**
スキル名: *Relate Incenter-Vertex Distance to Triangle Properties*

- 複数の解法経路をエンコード
- 各経路に公式・適用条件・前提を併記
- **分岐推論型**のスキル

</div>

</div>

<div class="highlight">

タスクの性質に応じた異なる形のスキルを自発的にキュレーション

</div>

---

## ケーススタディ: SkillOS vs ベースライン (数学推論)

**タスク**: 3×9グリッドを1–9で埋める数え上げ問題 (AIME 2025風)

<div class="columns">

<div>

**SkillOS-base の出力**
*Count Grids with Row and Block Constraints*

- 一般的な「集合への分割」レシピ
- 公式・例なし、抽象的な手順のみ
- 「第1行を選ぶ → 第2行を選ぶ → 第3行は確定」の3行だけ

</div>

<div>

**SkillOS の出力**
*Count Mutually Constrained Set Partitions*

- 明示的な **制約定式化** (集合の補集合, 線形方程式)
- カテゴリ分類 → 整数解列挙の **完全な手順**
- **計算例付き** (`TOTAL = 12,096` まで導出)

</div>

</div>

<div class="highlight">

RL訓練により **具体性・再利用性が大幅向上**: 「何をすべきか」だけでなく「どう計算するか」まで含まれる

</div>

---

## ケーススタディ: スキルがタスク成功を導く

**タスク**: "Look at the CD under the desklamp"

<div class="columns">

<div>

**ベースライン (no memory)**
1. 部屋の中央からスタート
2. drawer3など無関係な場所を探索
3. desklamp1をいきなり使用
4. (15+ステップを検索に浪費)
5. **30ステップ尽きて失敗**

</div>

<div>

**SkillOS**
1. 部屋の中央からスタート
2. 「光源の下/周りを見よ」スキルを取得
3. CD1を取得 (inventory: CD)
4. desklamp1の位置へ移動
5. desklamp1を使用
6. **タスク成功**

</div>

</div>

<div class="highlight">

キュレーションされたスキルが **意味的に関連する探索** に集中させ、不要な対話を削減

</div>

---

## なぜ8BがGemini-2.5-Proに勝てるのか

**Curator-Executor Mismatch 仮説**

- フロンティアモデルが生成するスキルは「賢すぎる」
- 小さなexecutorの能力・利用パターンと不整合
- SkillOSはRLで **executorに合わせたスキルを書く能力** を獲得

<div class="highlight">

**「強力なモデル ≠ 良いキュレーター」**
スキル管理は推論能力とは独立した別タスク

</div>

---

## 限界

1. **取得メカニズムの単純さ**
   - BM25 + top-$k$ の固定ルックアップ
   - 密検索/学習型検索との共同最適化は未着手

2. **スキル表現の簡略化**
   - 単一Markdownファイルのみ(スクリプト/階層なし)
   - 元のSKILL.md仕様の表現力を犠牲に

3. **Executor凍結**
   - 共同最適化なし
   - キュレーター単独で全ての不整合を吸収する必要

---

## 将来の研究方向

- **Agentic Search over Memory**
  - 静的BM25 → エージェントが能動的にクエリを反復・再定式化
  - 大規模SkillRepoへのスケール

- **Hierarchical / Compositional Skills**
  - スキル間のリンク・抽象化・合成の学習
  - プログラム合成・ライブラリ学習との接続

- **Multi-Agent Shared Memory**
  - 共有スキルにおけるクレジット帰属
  - エージェント間転移と専門化の両立

---

## まとめ

<div class="highlight">

**SkillOS = 自己進化エージェントのキュレーションポリシーを RL で学習する初の包括的レシピ**

</div>

**新規性の3本柱**
1. **アーキテクチャ**: Executor凍結 + Curator訓練の分離設計
2. **訓練データ**: グループ化タスクストリームで長期効果を信号化
3. **報酬設計**: 4種複合報酬で遅延・間接フィードバックを密化

**インパクト**
- 多様なベンチマーク・モデル規模で一貫した改善
- 8BキュレーターがGemini-2.5-Proを上回る
- 訓練中にinsert→updateへの行動進化が出現

---

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="tag tag-soft">Q & A</span>

# ご清聴ありがとうございました
## Discussion & Questions
