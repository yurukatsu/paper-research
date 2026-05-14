---
marp: true
theme: default
paginate: true
size: 16:9
math: katex
header: 'SkillOS — Learning Skill Curation for Self-Evolving Agents'
footer: '論文紹介 (Compact版)'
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
  h1 { font-size: 44px; line-height: 1.15; margin-bottom: 0.4em; }
  h3 { font-size: 22px; color: var(--accent-deep); margin: 0.4em 0 0.2em; }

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

  strong { color: var(--ink); font-weight: 600; }
  em { color: var(--ink-soft); }
  a { color: var(--accent-deep); text-decoration: none; border-bottom: 1px solid var(--accent-soft); }

  ul, ol { padding-left: 1.2em; }
  ul li, ol li { margin: 0.25em 0; }
  ul li::marker { color: var(--accent); }

  table {
    font-size: 17px;
    border-collapse: collapse;
    width: 100%;
    margin: 0.4em 0;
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
  td strong { color: var(--ink); }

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
    padding: 14px 18px;
    border-radius: 10px;
    font-size: 15px;
    line-height: 1.55;
  }
  pre code { background: transparent; color: inherit; padding: 0; font-size: inherit; }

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
  section.lead::after { display: none; }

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
  }
  .tag-soft { background: var(--bg-soft); color: var(--accent-deep); }

  .columns { display: grid; grid-template-columns: 1fr 1fr; gap: 1.2rem; }
  .columns-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 0.8rem; }

  img { display: block; margin: 0 auto; border-radius: 8px; }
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
  section.lead h1 { font-size: 64px; line-height: 1.05; margin-bottom: 0.2em; }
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
---

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="tag">Paper Reading · Compact</span>

# SkillOS
## Learning Skill Curation for Self-Evolving Agents

<br>

**Siru Ouyang et al.**
UIUC · Google Cloud AI Research · MIT

---

## TL;DR

<div class="highlight">

**自己進化エージェントのスキル管理ポリシーを、RL で初めて本格的に学習させた研究**

</div>

<div class="columns">

<div>

**何が新しいか**
- Executor 凍結 + Curator のみを RL 訓練の **分離アーキテクチャ**
- **関連タスクをグループ化** して長期効果を学習信号に
- 4 種複合報酬で間接フィードバックを密化

**結果のハイライト**
- 全ベンチで一貫した SR 向上 (最大 +9.8%)
- 8B Curator が Gemini-2.5-Pro Curator を上回る

</div>

<div>

![w:480](images/1265b8d1081428312b5d2d41e6432caac33f03b8f4e8ab259b4dcc6a5e568fb2.jpg)
<p class="caption">Figure 1 — SkillOS の全体像</p>

</div>

</div>

---

## 背景と課題

**LLM エージェントの「使い捨て問題」**
- 1 タスクごとにゼロから問題解決 → 経験が蓄積されない
- ストリーミング設定では **自己進化** が必須

**鍵となるのはスキルキュレーション** (何を保存・更新・削除するか)

| 既存アプローチ | 限界 |
|---|---|
| 手作業 (Anthropic Skills) | スケールしない |
| ルール / プロンプト (ReasoningBank, MemP) | 下流成績にフィードバックされない |
| 短期 RL (Wang 2025a, Ye 2026) | insert 偏重で update/delete が学べない |

<div class="highlight">

長期的・間接的フィードバックから複雑なキュレーション操作を学ぶ手法が欠けていた

</div>

---

## SkillOS アーキテクチャ

![bg right:42% w:540](images/1265b8d1081428312b5d2d41e6432caac33f03b8f4e8ab259b4dcc6a5e568fb2.jpg)

**3 つのコンポーネント**

1. **Agent Executor** $\pi_{\mathcal{L}}$ (凍結)
   - BM25 で関連スキルを取得しタスクを解く
2. **SkillRepo** $S_t$
   - Markdown ファイル群 (YAML + 本文)
3. **Skill Curator** $\pi_S$ (RL 訓練)
   - 軌跡を見て insert / update / delete
   - OS のファイル I/O のように管理

→ Executor を差し替えても使える **モジュラー設計**

---

<div class="tag">Core Idea</div>

## 新規性: グループ化訓練 + 複合報酬

![bg right:38% w:480](images/5537c383b08430111c88b14bfd94598749eff04ae6085d6ca1edf20c89fa1ea6.jpg)

**① グループ化タスクストリーム**
関連タスクをまとめて訓練 → 初期スキルが後続タスクで役立つかを報酬化

**② 4 種の複合報酬**

$$r = r^{\text{task}} + \lambda_f r^{\text{fc}} + \lambda_u r^{\text{cnt}} + \lambda_c r^{\text{comp}}$$

- $r^{\text{task}}$: 後続タスク成功率 (本命)
- $r^{\text{fc}}$: 関数呼び出し妥当性
- $r^{\text{cnt}}$: スキル品質 (LLM ジャッジ)
- $r^{\text{comp}}$: リポジトリ簡潔さ

---

## 主結果

<div class="columns">

<div>

**ALFWorld** (Avg SR ↑)

| 手法 | Qwen3-8B | Gemini-2.5-Pro |
|---|---|---|
| No Memory | 47.9 | 66.4 |
| ReasoningBank | 55.7 | 71.4 |
| MemP | 49.7 | 74.3 |
| SkillOS-gemini | 50.7 | 79.3 |
| **SkillOS** | **61.2** | **80.2** |

</div>

<div>

**WebShop & 推論**

| Benchmark | No Mem | SkillOS |
|---|---|---|
| WebShop SR | 9.8 | **16.5** |
| AIME24 | 76.0 | **80.0** |
| AIME25 | 71.1 | **76.7** |
| GPQA-D | 61.8 | **64.6** |

</div>

</div>

<div class="highlight">

すべてのベンチマーク・全 Executor で一貫して **SR↑ + Steps↓** を実現
**8B Curator > Gemini-2.5-Pro Curator**

</div>

---

## 汎化性 & アブレーション

<div class="columns">

<div>

**Executor 転移** (訓練: Qwen3-8B)

| Executor | No Mem | SkillOS | Δ |
|---|---|---|---|
| Qwen3-8B | 47.9 | 61.2 | +13.3 |
| Qwen3-32B | 54.5 | 68.6 | +14.1 |
| Gemini-2.5-Pro | 66.4 | 80.2 | +13.8 |
| Gemini-3.1-Flash | 61.2 | 73.1 | +11.9 |

</div>

<div>

**アブレーション** (ALFWorld)

| 構成 | Avg SR |
|---|---|
| **SkillOS (full)** | **61.2** |
| w/o $r^{\text{cnt}}$ | 58.6 |
| w/o $r^{\text{comp}}$ | 60.0 |
| **w/o grouping** | **57.3** |

→ **タスクグループ化** が最大の貢献

</div>

</div>

---

## 学習中に起こる質的変化

<div class="columns">

<div>

**キュレーター行動の進化**
![w:430](images/f13fcedb9f0ec50c2adf13996680a0ea532a67a868d3ab4ce31284b05e6cba00.jpg)

初期: `insert` 偏重 → 後期: `update` 中心へ
**「拡充」から「洗練」へ**のシフト

</div>

<div>

**スキル内容の進化**
![w:430](images/792cb7a69e33f4fab412554e2b49fdcb5ead489e055d896c1c87d6d2892ca32a.jpg)

タスク特化 → メタ戦略 (検証 / フォールバック / 系統探索) が出現

</div>

</div>

<div class="highlight">

短期 RL では出現しなかった **長期的なスキル組織化** が観測される

</div>

---

## なぜ 8B が Gemini-2.5-Pro に勝てるのか

<div class="highlight">

**Curator–Executor Mismatch 仮説**: 強力なモデル ≠ 良いキュレーター

</div>

- フロンティアモデルが生成するスキルは「賢すぎて」小さな executor に合わない
- SkillOS は RL を通じて **executor の能力・利用パターンに合わせたスキルを書く能力** を獲得

**スキル利用統計** (ALFWorld)
| 指標 | SkillOS-base | SkillOS |
|---|---|---|
| 使用率 | 87.9 | **100.0** |
| 使用時成功率 | 53.6 | **61.2** |
| カバレッジ | 72.9 | **88.6** |
| 平均使用数 | 2.24 | **1.95** ← より少なく的確に |

---

## まとめ

<div class="highlight">

**SkillOS = 自己進化エージェントのキュレーションポリシーを RL で学習する初の包括的レシピ**

</div>

**新規性の 3 本柱**
1. **アーキテクチャ**: Executor 凍結 + Curator 訓練の分離設計
2. **訓練データ**: グループ化タスクストリームで長期効果を信号化
3. **報酬設計**: 4 種複合報酬で遅延・間接フィードバックを密化

**インパクト**
- 多様なベンチマーク・モデル規模で一貫した改善
- 8B Curator が Gemini-2.5-Pro Curator を上回る
- 訓練中に insert → update への行動進化が出現

**今後の方向**: 階層的スキル合成 / エージェント的検索 / マルチエージェント共有メモリ

---

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="tag tag-soft">Q & A</span>

# ご清聴ありがとうございました
## Discussion & Questions
