---
marp: true
theme: default
paginate: true
size: 16:9
math: katex
header: 'LLMs Get Lost in Multi-Turn Conversation'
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

# LLMs Get Lost in Multi-Turn Conversation
## マルチターン会話で LLM は道に迷う

<br>

**Philippe Laban, Hiroaki Hayashi, Yingbo Zhou, Jennifer Neville**
Microsoft Research × Salesforce Research

---

## TL;DR

<div class="highlight">

**全 15 個の最先端 LLM が、シングルターンからマルチターン (指定不足) になると平均 -39% の性能低下を示す。原因は能力 (Aptitude) ではなく信頼性 (Reliability) の崩壊**

</div>

<div class="columns">

<div>

- **シャード化シミュレーション**で 200,000+ 会話を生成
- 性能指標を **Aptitude (A)** と **Unreliability (U)** に分解
- 能力低下 -16%、信頼性低下 +112% (倍以上)
- **2 ターンに分けるだけ**でも劣化が発生
- 推論モデル・温度0でも改善せず

</div>

<div>

![w:430](images/7f63cd7f2c4057d11e3a50e0ae259be40f937eacb3748f801101e4ff61ff4f0e.jpg)

<p class="caption">Figure 1 — シングルターン → マルチターン (-39%) の性能低下は Aptitude より Reliability の崩壊で説明される</p>

</div>

</div>

---

## 背景: LLM 評価と現実のギャップ

LLM は会話型インターフェース (ChatGPT, Gemini, Claude) として使われている — しかし…

- **評価はもっぱらシングルターン×完全指定**で行われている
- 実ユーザは「最小努力の原理」 (Zipf, 1949) によって**指定不足 (underspecification) な指示**を出す
- ユーザはターンを重ねながら要件を段階的に明確化する
- 既存のマルチターン評価は会話を**エピソード的** (各ターンが独立サブタスク) として扱う

<div class="highlight">

→ **「指定不足 × マルチターン」という現実のシナリオで LLM はどう振る舞うか?** が未解明

</div>

---

## 既存マルチターン研究の限界

| アプローチ | 代表例 | 限界 |
|---|---|---|
| エピソード的マルチターン | MT-Eval, MT-Bench | 各ターンが独立サブタスク → 指定不足を扱えない |
| 明確化応答パターン分析 | Herlihy+ 2024 | 応答カテゴリ分類のみ、性能との関係は不明 |
| 曖昧性 NLI ベンチマーク | AmbiEnt, DUST | 自然言語推論に限定、生成タスク非対応 |
| ユーザシミュレータ | Choi+ 2018, Reddy+ 2019 | テンプレベース、現実の指定不足を再現せず |
| エージェントフレームワーク | LangChain, AutoGen | LLM 単体のマルチターン能力は未測定 |

<div class="highlight">

本研究: **シングルターン指示をシャード化** して **同じタスクで** シングル vs マルチターンを直接比較
**生成タスク (コード/SQL/数学等) で大規模実証**

</div>

---

<div class="tag">Core Idea</div>

## 提案: Sharded Simulation

**コア・アイデア**
- 完全指定指示を **シャード (情報の最小単位)** に分割
- ユーザシミュレータが **1 ターンに 1 シャードのみ**を開示
- アシスタント LLM は最初は最小限の情報しか持たず、徐々に詳細を受け取る

**5 つのシミュレーション設定で比較**

| 設定 | 内容 | 役割 |
|---|---|---|
| **FULL** | 元指示を 1 ターンで投入 | シングルターン基準 |
| **SHARDED** | シャードを複数ターンに分割 | 指定不足マルチターン |
| **CONCAT** | シャードを 1 ターンに連結 | リフレージング統制 |
| **RECAP** | SHARDED 末尾に全要約を追加 | エージェント風の回復策 |
| **SNOWBALL** | 各ターンで過去シャードを累積 | 連続リマインダ |

---

## シミュレーションループ

![w:780](images/994f60f26f63840a40dea7b1bc20e562213333d434695f7baf2520b456bb3dcc.jpg)

<p class="caption">Figure 2 — User Simulator → Assistant → Strategy Classifier → Answer Extractor → Task Evaluator</p>

- **3 つの LLM ベース役割**: User (GPT-4o-mini)、Assistant (テスト対象)、System (分類・採点)
- 各ターンの応答を **7 つの戦略** (clarification / refusal / hedging / interrogation / discussion / missing / answer attempt) に分類
- answer attempt が出るたびに採点、**N シャード会話で最大 N 回試行**可能 (=シングルターンより有利)

---

## 6 つの生成タスク

<div class="columns">

<div>

![w:460](images/b77b150fabd8c21fbec2b846f453a14da75167f87edbeb0bdd8b748b579a5c47.jpg)

<p class="caption">Figure 4 — 完全指定指示とシャード化版の対比例</p>

- プログラミング系 3 + 自然言語系 3
- 各タスク **90〜120** 件のシャード化指示
- 二値指標は 0/100 にマッピングし集約

</div>

<div>

<table style="font-size:15px">
<tr><th>タスク</th><th>データセット</th><th>指標</th></tr>
<tr><td><strong>Code</strong></td><td>HumanEval / LiveCodeBench</td><td>Func. Acc.</td></tr>
<tr><td><strong>Database</strong></td><td>Spider</td><td>Exact Match</td></tr>
<tr><td><strong>Actions</strong></td><td>BFCL V3</td><td>Func. Acc.</td></tr>
<tr><td><strong>Math</strong></td><td>GSM8K</td><td>Exact Match</td></tr>
<tr><td><strong>Data-to-Text</strong></td><td>ToTTo</td><td>BLEU</td></tr>
<tr><td><strong>Summary</strong></td><td>Summary of a Haystack</td><td>Cov. & Cite</td></tr>
</table>

</div>

</div>

---

<div class="tag">Metrics</div>

## 評価指標: Aptitude × Reliability

各 (LLM, 指示) ペアに対し $N=10$ 回シミュレーションし、スコア集合 $S = \{S_i\}_{i=1}^N$ を得る

$$
\overline{P} = \frac{1}{N}\sum_{i} S_i,\quad
A^{90} = \mathrm{percentile}_{90}(S),\quad
U_{10}^{90} = \mathrm{percentile}_{90}(S) - \mathrm{percentile}_{10}(S)
$$

<div class="columns">

<div>

- **Aptitude (A)**: ベストケース性能 (上位 10% 実行で達成)
- **Unreliability (U)**: パーセンタイル幅 = 実行間のばらつき
- **Reliability** $R = 100 - U$

</div>

<div>

<div class="highlight">

**性能低下を能力 (A) と信頼性 (U) に分解**できる枠組みは本論文の重要な貢献

</div>

</div>

</div>

---

## 主結果: 全モデル・全タスクで -39%

<table>
<tr><th>Model (Qwen3 順)</th><th>FULL (P̄)</th><th>CONCAT (P̄)</th><th>SHARDED (P̄)</th><th>SH/FULL</th></tr>
<tr><td>Llama 3.1-8B-Instruct</td><td>55.4</td><td>52.9</td><td>34.5</td><td>62%</td></tr>
<tr><td>Claude 3 Haiku</td><td>67.4</td><td>61.4</td><td>35.3</td><td>52%</td></tr>
<tr><td>GPT-4o-mini</td><td>76.2</td><td>71.7</td><td>42.8</td><td>56%</td></tr>
<tr><td>Llama 3.3-70B</td><td>76.6</td><td>69.4</td><td>49.2</td><td>64%</td></tr>
<tr><td>o3</td><td>70.1</td><td>68.6</td><td>45.0</td><td>64%</td></tr>
<tr><td>Claude 3.7 Sonnet</td><td>71.2</td><td>70.5</td><td>46.9</td><td>66%</td></tr>
<tr><td>Deepseek-R1</td><td>72.9</td><td>73.0</td><td>44.3</td><td>61%</td></tr>
<tr><td><strong>GPT-4.1</strong></td><td><strong>76.2</strong></td><td>74.1</td><td>49.0</td><td>62%</td></tr>
<tr><td><strong>Gemini 2.5 Pro</strong></td><td><strong>78.5</strong></td><td>77.7</td><td>50.6</td><td>65%</td></tr>
</table>

<div class="highlight">

- **CONCAT は FULL とほぼ同等** (95.1%) → 劣化はリフレージングではなく**マルチターン化そのもの**が原因
- **強いモデルも弱いモデルも同程度の劣化** → 単純な能力スケールでは解決しない

</div>

---

<div class="tag">Key Finding</div>

## Aptitude vs Reliability 分析

![w:560](images/bbaa071e81b7db4e95f8fa413fb29c0f05e42199cac5b5dd5d5ced961d504fe4.jpg)

<p class="caption">Figure 5b — シングルターン vs マルチターンでの A と U の変化 (15 モデル)</p>

- **Aptitude 低下: 平均 -16%** (有意でない)
- **Unreliability 増加: 平均 +112%** (倍以上)
- マルチターンでは **能力に関係なくすべての LLM が高い不安定性** を示す

<div class="highlight">

**性能低下の主因 = 能力低下ではなく信頼性 (実行間のばらつき) の崩壊**

</div>

---

## 段階的シャード化: 2 ターンで既に劣化

![w:560](images/804c974ee6d28d7da80f963f1029ec74a28e4b62c453a10ad7d14762b32e35db.jpg)

<p class="caption">Figure 5c — シャード数 1 → 2 で性能が急落、その後 8 までほぼ平坦</p>

- **同じ問題**を 1〜8 シャードに分割して比較 (タスク複雑度を固定)
- **N=2 で既に大幅劣化** → シャード粒度より**マルチターン化の有無**が決定的
- ユーザにとって最も効果的な対策は **「すべて 1 ターンで投入する」** こと

---

<div class="tag">Root Cause 1</div>

## 時期尚早な解答試行

各会話で **最初の解答試行が出るタイミング** で性能を分析

| Model | 最初 0-20% | 20-40% | 40-60% | 60-80% | 80-100% |
|---|---|---|---|---|---|
| GPT-4o-mini | 30.2 | 39.2 | 48.4 | 58.2 | 59.9 |
| Claude 3.7 Sonnet | 29.2 | 35.6 | 55.3 | 68.0 | 71.6 |
| GPT-4.1 | 33.9 | 52.7 | 60.6 | 69.0 | **78.6** |
| **Average (15 LLM)** | **30.9** | 40.5 | 51.7 | 60.4 | **64.4** |

<div class="highlight">

- 早期に解答を出すと**スコアは半分以下** (30.9 vs 64.4)
- 早期解答 → 誤った仮定が固定化 → 後のユーザ情報と矛盾
- **明確化や議論を先に行う方が高性能**

</div>

---

<div class="tag">Root Cause 2</div>

## 解答の肥大化 (Answer Bloat)

<div class="columns">

<div>

![w:430](images/a7bd24b1c5ad3046812ede00e2a0e9e12584918c43a7311bc97648f8bb84a744.jpg)
<p class="caption">Code: 解答長が 706 → 639 chars</p>

</div>

<div>

![w:430](images/c6bff3f64b4e555f2e9b6a4aaf22eb2a204bc87dd699a394278890cd525c0e63.jpg)
<p class="caption">Summary: 1200 → 2400 chars (倍増)</p>

</div>

</div>

- マルチターンで解答試行を重ねるほど**解答が長くなる** (FULL 比 +20〜300%)
- 過去の誤った試行を**捨てられず引きずる**
- 正解到達した場合でも、SHARDED の解答は FULL の解答より **27%（Code）/ 14%（DB）長い**

---

<div class="tag">Root Cause 3</div>

## 中間ターンの喪失 (Loss-in-Middle-Turns)

![w:560](images/4cd7cccebafbc4641d5290c825c2acc6df7b17e62854252c9c6a3ff428a4da74.jpg)

<p class="caption">Figure 9 — Summary タスク: 8 ターン目要約では turn-1 と turn-8 の引用が突出、中間ターンは引用されない</p>

- 「Lost in the Middle」 (Liu+ 2024) の**マルチターン版**
- 会話が長くなるほど**最初と最後のターン**に偏って注目
- 中間ターンの情報は実質的に**忘却**される

---

<div class="tag">Root Cause 4</div>

## 過度な冗長性 (Verbosity)

| Task | shortest | short | median | long | longest |
|---|---|---|---|---|---|
| Code | **55.3** | 52.3 | 48.9 | 46.9 | 42.5 |
| Math | 62.9 | **64.0** | 62.1 | 60.9 | 56.1 |
| Database | **43.8** | 40.0 | 37.3 | 34.3 | 31.3 |
| Data-to-Text | **25.0** | 24.3 | 24.0 | 23.1 | 21.8 |
| Summary | **15.4** | 14.7 | 13.5 | 12.0 | 10.3 |

<div class="highlight">

- 6 タスク中 **5 タスク**で「短い応答ほど高性能」
- 長い応答 = **多くの仮定** → 後のユーザ発話への注目が低下
- 推論モデル (o3, R1) は応答が **33% 長く** なる傾向 → 推論モデルでも改善しない理由

</div>

---

## 改善策の検証: いずれも不十分

<div class="columns">

<div>

**RECAP / SNOWBALL** (Appendix G.1)

| 設定 | 4o-mini | 4o |
|---|---|---|
| FULL | 86.8 | 93.0 |
| CONCAT | 84.4 | 90.9 |
| SHARDED | 50.4 | 59.1 |
| RECAP | 66.5 | 76.6 |
| SNOWBALL | 61.8 | 65.3 |

→ 改善はするが **FULL/CONCAT には届かない**

</div>

<div>

**温度を下げる** (Appendix G.2)

| Setting | T=1.0 | T=0.5 | T=0.0 |
|---|---|---|---|
| FULL (U) | 17.8 | 8.0 | **2.8** |
| CONCAT (U) | 20.2 | 17.8 | 5.8 |
| SHARDED (U) | 41.0 | 43.8 | **31.8** |

→ シングルターンは安定化するが**マルチターンは依然 30%**

</div>

</div>

<div class="highlight">

**システムプロンプトでヒントを与える**: 平均 +1% のみ → モデル本体の改善が必要

</div>

---

## 含意 (各ステークホルダーへの提言)

<div class="columns">

<div>

**LLM 開発者**
- Aptitude だけでなく **Reliability** を共同最適化
- 目標: $U_{10}^{90} < 15$ をマルチターンで達成
- 標準温度 (T=1) で実現すべき

**システム/エージェント開発者**
- LangChain/AutoGen に頼っても限界
- LLM 自体の**ネイティブなマルチターン対応**が必要

</div>

<div>

**NLP 実務者**
- 完全指定データセットと並行して**シャード化版**を公開
- 100 サンプルあたり 3 時間で半自動シャード化可

**ユーザ**
- **時間が許せば、新しい会話で再試行**
- **これまでの情報を統合してから再投入** (CONCAT 化)

</div>

</div>

---

## 限界と将来の課題

1. **シミュレーションの単純化**
   - LLM ベースのユーザシミュレータは実ユーザの多様性を再現しきれない
   - 実環境ではむしろ**さらに大きな劣化**を過小評価している可能性

2. **タスクの範囲**
   - 解析的タスクのみ (創造的執筆は未検証)
   - 英語テキストのみ (多言語・マルチモーダル未検証)

3. **採点機構が SHARDED に有利**
   - N 回の解答試行から最良を採用 → それでも劣化が観察された
   - = 構造的不利を補ってもマルチターン劣化は実在

---

## まとめ

<div class="highlight">

**シングルターンで 90% 以上を達成する最先端 LLM が、指定不足のマルチターン会話で平均 65% に劣化。原因は能力低下ではなく信頼性の崩壊 = "Lost in Conversation"**

</div>

**新規性の 3 本柱**
1. **方法論**: シャード化シミュレーションで同一タスクの **シングル vs マルチターン直接比較** を実現
2. **指標**: 性能を **Aptitude × Reliability** に分解、信頼性低下が主因と特定
3. **大規模実証**: 15 LLM × 6 タスク × 200,000+ 会話で全モデル・全タスクの劣化を確認

**根本原因 4 種**
- 時期尚早な解答試行 / 解答の肥大化 / 中間ターン喪失 / 過度な冗長性

**呼びかけ**: LLM 開発者は **マルチターン信頼性** を能力と並ぶ最適化目標とすべき

---

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="tag tag-soft">Q & A</span>

# ご清聴ありがとうございました
## Discussion & Questions
