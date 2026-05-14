# Thinking Without Words: Efficient Latent Reasoning with Abstract Chain-of-Thought

Keshav Ramji∗, Tahira Naseem & Ramón Fernandez Astudillo IBM Research AI

# Abstract

While long, explicit chains-of-thought (CoT) have proven effective on complex reasoning tasks, they are costly to generate during inference. Nonverbal reasoning methods have emerged with shorter generation lengths by leveraging continuous representations, yet their performance lags behind verbalized CoT. We propose Abstract Chain-of-Thought, a discrete latent reasoning post-training mechanism in which the language model produces a short sequence of tokens from a reserved vocabulary in lieu of a natural language CoT, before generating a response. To make previously unseen “abstract” tokens useful, we introduce a policy iteration-style warm-up loop that alternates between (i.) bottlenecking from a verbal CoT via masking and performing supervised fine-tuning, and (ii.) self-distillation by training the model to generate abstract tokens from the prompt alone via constrained decoding with the codebook. After warm-up, we optimize the generation of abstract sequences with warm-started reinforcement learning under constrained decoding. Abstract-CoT achieves up to 11.6× fewer reasoning tokens while demonstrating comparable performance across mathematical reasoning, instruction-following, and multi-hop reasoning, and generalizes across language model families. We also find an emergent power law distribution over the abstract vocabulary, akin to those seen in natural language, that evolves across the training phases. Our findings highlight the potential for post-training latent reasoning mechanisms that enable efficient inference through a learned abstract reasoning language.

# 1 Introduction

Large language models (LLMs) increasingly rely on long, explicit chains-of-thought (CoTs) to solve complex, multi-step reasoning problems. Despite its effectiveness, verbalized CoT (Wei et al., 2022; Kojima et al., 2022) is an expensive mechanism, increasing latency and cost at inference while bloating the length of traces during reinforcement learning (RL). Prior works also suggest that verbalized CoT can be unfaithful (Lanham et al., 2023; Turpin et al., 2023), while leveraging a different latent reasoning process that is not communicated. These drawbacks have motivated approaches to compress or internalize natural language CoT with more efficient intermediate representations (Cheng & Durme, 2024; Deng et al., 2024). Simultaneously, approaches focusing on pause or filler tokens (Goyal et al., 2024; Pfau et al., 2024) suggest that their addition facilitates deliberate internalized thinking through its activations. Furthermore, the findings of DeepSeek-R1-Zero (Guo et al., 2025) indicate that strong performance can be separable from human-readability, demonstrating gains even with language mixing in the CoTs. Recent works such as Coconut (Hao et al., 2025) have sought to enable reasoning mechanisms through continuous concept spaces, balancing efficiency and expressivity through principled methods for internalized recurrence.

In this work, we study a simple question: can we replace long verbalized rationales with a short sequence of discrete abstract tokens that functions as a latent scratchpad, while retaining the performance gains of CoT in response generation? We find that not only is this possible, but it can be achieved purely through post-training instruction-tuned models. We propose Abstract Chain-of-Thought (Abstract-CoT): instead of generating natural language reasoning, we induce the model to emit a bounded-length sequence of tokens from a reserved abstract vocabulary of distinguishable filler tokens. Abstract-CoT is designed to be token-efficient and non-verbal, producing short intermediate traces while offering an alternative to rationales generated in natural language.

![](images/caef6f0bba187fbb0fba833a2a29e67993adf07b688f8c96f460a23be96301c9.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
    A["Q: A car travels A→B at 60 km/h, rests 30 min at B, then returns at 80 km/h. The total trip takes 4 h. Find the distance from A to B."] --> B["<think>"]
    B --> C["Step 1: Let d be the A→B distance (km)"]
    C --> D["Step 2: d/60 + 0.5 + d/80 = 4."]
    D --> E["..."]
    E --> F["Step 8: 7d/240 = 7/2 ⇒ d = 120 km."]
    F --> G["</think>"]
    G --> H["Answer: d = 120 km"]
```
</details>

![](images/71954a7ef11d4083bad9155ee94e0754b7fc9aca1c6f74d0dc3dd657af79a280.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
    A["Start"] --> B["Start of <beginabstract>"]
    B --> C["Start of <endabstract>"]
    C --> D["Answer: d = 120 km"]
```
</details>

Figure 1: Verbalized vs. Abstract Chain-of-Thought. Verbalized CoT (left) generates an explicit natural language rationale (Step 1 through Step 8) inside <think> · · · </think> tags before producing the answer. Abstract CoT (right) instead emits a short sequence of tokens from the reserved abstract vocabulary inside <beginabstract> · · · <endabstract> delimiters, achieving the same answer with substantially fewer reasoning tokens.

However, adding previously unseen tokens creates a cold-start problem, as their embeddings are randomly initialized and meaningless initially. While these tokens appear semantically uninformative, our recipe aims to learn to produce a sequence of these tokens, inducing new pathways between a prompt and a response. To this end, we adopt a twostage training recipe. The first stage is a policy iteration warm-up, alternating between verbal CoT guidance and direct on-policy generation of abstract token sequences. In the former, the final response only attends to the abstract tokens, not to the verbal CoT, forcing abstract token representations to learn useful information from the verbal CoT, serving as an information bottleneck. We then perform self-distillation by discarding the verbal CoTs and training only with on-policy-generated abstract sequences with the learned representations, and repeat this process iteratively. In the second stage, we apply reinforcement learning with a generative reward model to induce exploration over abstract token sequences and refine the abstract generation policy. Our findings demonstrate substantial gains in token efficiency while matching or outperforming verbalized chain-of-thought.

We summarize our contributions below:

1. Abstract Chain-of-Thought: We propose Abstract-CoT, a mechanism for reasoning through a vocabulary of reserved tokens introduced entirely in LLM post-training.   
2. Warm-up via Policy Iteration: We warm up the embeddings of the reserved tokens by alternating bottlenecked SFT and self-distillation, yielding an abstract generator.   
3. Warm-started RL for Abstract Policies: We optimize generation of abstract traces using GRPO, with constrained decoding to the abstract vocabulary.   
4. Token Efficiency: Abstract-CoT reduces reasoning tokens up to 11.6× while matching verbalized CoT performance on MATH-500, AlpacaEval, and HotpotQA.

5. Abstract Reasoning Language: We observe power-law dynamics over the abstract vocabulary, indicating that meaningful concepts and re-use patterns are learned.

# 2 Related Work

# 2.1 Filler Tokens

Works on filler tokens augment the token sequence with special tokens that are semantically uninformative (not human-readable natural language), but expand the model’s effective computation in the forward pass. Goyal et al. (2024) introduce <pause> tokens, showing that explicitly allocating intermediate tokens to allow for ”thinking time” can improve reasoning. Mu et al. (2023) propose gist tokens which serve as a learned bottleneck, summarizing longer contexts into a small set of activations that can be cached and reused, introducing contextual ”slots” that can hold task-relevant information. Other works suggest that such tokens can be used to expand expressivity limits (Pfau et al., 2024; Merrill & Sabharwal, 2025; London & Kanade, 2025), and used to cache preceding context for long-context retrieval (Shah et al., 2025). Our work also relates to parameter-efficient methods that seek to optimize continuous prompt embeddings to steer generations (Lester et al., 2021; Li & Liang, 2021), and tokenspace interventions that add intermediate representations (Jang et al., 2025). While our abstract tokens are introduced specifically as a latent reasoning trace (rather than as prompt compression), they share a similar essence that a small number of lightweight extra positions can be trained to store or carry additional information, offering a new reasoning medium.

# 2.2 CoT Compression, Distillation, and Discrete Codebooks

Compression, distillation, and partially removing the textual rationale (often through staged curricula) are some of the key mechanisms used to target the verbosity and cost of verbalized CoT. Early works such as Hsieh et al. (2023) demonstrated that explicit stepby-step rationales can be distilled to smaller models. Recent methods include seeking to directly shorten verbalized CoT via multi-round refinement (Yan et al., 2025) and learning to skip intermediate reasoning tokens in a controllable fashion while retaining generation quality (Xia et al., 2025).

Approaches that compress parts of the rationale into a learned discrete or quantized representation are somewhat related to our discrete codebook. Su et al. (2025) combines latent tokens (learned via vector quantization) with remaining text tokens, inducing an efficiencyinterpretability trade-off. Complementary works perform step-wise compression of CoT into latent tokens (Zhang et al., 2025a) as well as gradually internalizing explicit steps into implicit computation (Deng et al., 2024) in a curriculum fashion. By contrast, our abstract tokens are not a quantized reconstruction of a teacher rationale, but are entirely in a newly introduced reserved vocabulary, with the model trained to use it as a compact reasoning language under constrained decoding. This allows the model to potentially explore other reasoning pathways, rather than being constrained to that of the teacher CoT.

# 2.3 Continuous and Hybrid Latent Reasoning

Some recent approaches seek to replace parts of the textual rationale with continuous thought states. Coconut (Hao et al., 2025) replaces some CoT tokens with continuous latent vectors derived from hidden states and trains the language model with a curriculum that gradually increases the latent segment and replaces verbalized CoT segments. CODI (Shen et al., 2025) similarly compresses CoT into a continuous space, using self-distillation to align latent trajectories with those induced by explicit rationales. System-1.5 reasoning (Wang et al., 2025) introduces dynamic shortcuts, traversing between language and latent spaces while aiming to reduce unnecessary verbal reasoning and retain controllability.

Related “soft” thinking approaches propagate intermediate representations by feeding distributions over embeddings as subsequent inputs (Xu et al., 2025; Zhang et al., 2025b). Recent works such as Butt et al. (2025) study training and optimization stability when such soft tokens are treated as decision variables through RL. Hybrid methods such as HybridCoT (Shen et al., 2026) explicitly interleave latent and text tokens to balance efficiency with partial interpretability. In our work, we suggest that it is possible to achieve the efficiency gains associated with latent reasoning while operating fully in the discrete token space.

# 2.4 Reinforcement Learning for Budget Control

A complementary direction focuses on controlling inference-time cost by explicitly optimizing the reasoning budget, which is often operationalized as the length of intermediate reasoning traces. Recent work applies RL to learn when to expend additional reasoning steps as opposed to answering early; for example, by learning adaptive chain-of-thought triggering policies under compute constraints (Lou et al., 2025), or by pruning or shortening intermediate reasoning via training-time objectives that directly reward efficiency (Hou et al., 2026). Other recent approaches optimize a length-accuracy trade-off with RL objectives, by allocating token budgets dynamically (Kleinman et al., 2025) or by explicitly optimizing for consistency with user-specified length constraints (Aggarwal & Welleck, 2025).

While our RL stage is most closely aligned with this line of work, it differs in the action space: instead of optimizing over free-form textual CoT length, we optimize over sequences constrained to a reserved discrete codebook. This enables control over the intermediate sequence while avoiding the brittleness of length control in open-ended natural language.

# 3 Latent Reasoning with Abstract Chain-of-Thought

# 3.1 Problem Setup and Notation

Let x, c, and y denote a prompt, gold verbal chain-of-thought (CoT), and the target answer, respectively. We assume training data $\mathcal { D } = \{ ( x _ { i } , c _ { i } , y _ { i } ) \} _ { i = 1 } ^ { N } .$ , where ci is only available during the first phase of warm-up. Let $\pi _ { \theta }$ be a causal decoder-only LLM with parameters θ and base vocabulary V. We extend the tokenizer with a set of M previously unseen (reserved) tokens in the abstract codebook, along with two delimiters <beginabstract> and <endabstract>, marking the abstract reasoning segment1:

$$
\mathcal {V} _ {\mathrm{abs}} = \left\{\langle \text {TOKEN\_A} \rangle , \langle \text {TOKEN\_B} \rangle , \dots , \langle \text {TOKEN\_Z} \rangle , \langle \text {TOKEN\_AA} \rangle , \dots \right\},
$$

Thus, an abstract chain-of-thought is a token sequence $z = ( z _ { 1 } , \dots , z _ { m } ) \in \mathcal { V } _ { a b s } ^ { m }$ , formatted as:

$$
\tilde {z} = \langle \text {   beginabstract   } \rangle z _ {1} z _ {2} \dots z _ {m} \langle \text {   endabstract   } \rangle
$$

We denote the maximum length of the abstract sequence by $m \le m _ { \mathrm { m a x } } ;$ at inference-time, the model receives x and must generate z˜ and y without access to c. Let Z denote the positions of the full abstract sequence z˜ (including <beginabstract> and <endabstract>), and let $\mathcal { Z } _ { \mathrm { a b s } } \subseteq \mathcal { Z }$ denote the positions of the m codebook tokens $z _ { 1 } , \dots , z _ { m } \in \mathcal { V } _ { \mathrm { a b s } }$ .

We view the abstract trace z as a discrete latent variable, mediating reasoning. Ideally, we would like to maximize the marginal likelihood:

$$
\log \pi_ {\theta} (y \mid x) = \log \sum_ {z \in \mathcal {V} _ {\mathrm{abs}} ^ {*}} \pi_ {\theta} (z \mid x) \pi_ {\theta} (y \mid x, z) \tag {1}
$$

for a sequence of length $\leq m _ { \mathrm { m a x } } ,$ , but the sum over discrete traces is intractable. Therefore, Abstract Chain-of-Thought uses a bootstrapping procedure that alternates (i) proposing an abstract trace $z \in \mathcal { V } _ { \mathrm { a b s } } ^ { * }$ V with verbal CoT guidance, and (ii) updating the model given the generated trace, followed by distillation to learn to directly propose traces from x alone.

# 3.2 Warm-Up via Policy Iteration

The abstract tokens start with randomly initialized embeddings, so the model initially cannot exploit the bottleneck in the absence of a prior that enforces specific concept mappings.

![](images/2d66d865268e36d5f65841a7abe4372591cd51c0a74cfb66cf9445bc525cbf7b.jpg)

<details>
<summary>flowchart</summary>

Policy iteration flowchart for warm-up loop and warm-started reinforcement learning, showing bottlenecked SFT and self-distillation stages with block-structured attention masks and on-policy abstract CoT generation.
</details>

Figure 2: Abstract Chain-of-Thought: The training recipe consists of two stages: (i.) a warm-up loop, consisting of a Bottlenecked SFT phase with guidance from a teacher Verbal CoT, and a Self-Distillation phase with on-policy abstract sequence generation, repeated iteratively, and (ii.) reinforcement learning using GRPO with constrained decoding for the rollouts, which rewards abstract sequences that lead to a high-quality response.

Therefore, we perform an abstract embedding warm-up with a policy iteration loop over iterations $t = 1 , \dots , T ;$ each iteration produces a dataset of abstract trajectories $\tilde { z } ^ { ( t ) }$ and updates θ via SFT. The training dataset D is staged over the iterations: $\mathcal { D } = \bigcup _ { t = 1 } ^ { T } \{ ( \mathcal { D } _ { t , 1 } , \mathcal { D } _ { t , 2 } ) \} )$ . t=1

Constrained Decoding. We use $\pi _ { \theta } ^ { \mathrm { a b s } }$ to denote the policy restricted to an allowed token set $\mathcal { A } = \mathcal { V } _ { \mathrm { a b s } } \cup$ {<endabstract>} which can be generated. At each step i, with context $h = x \cup$ {<beginabstract>} ∪ z˜<i, and $\textstyle \pi _ { \theta } ^ { \mathrm { a b s } } ( a \mid h ) = \frac { \pi _ { \theta } ( a \mid h ) \mathbf { 1 } [ a \in \mathcal { A } ] } { \sum _ { u \in \mathcal { A } } \pi _ { \theta } ( u \mid h ) }$ πθ (a|h)1[a∈A] . We enforce a hard cap u∈A $m _ { \mathrm { m a x } }$ of codebook tokens that may be generated; if $m = m _ { \mathrm { m a x . } }$ , we force the end delimiter to be generated, then allow the response to be produced without constrained decoding.

(1) Bottlenecked SFT with Abstract Tokens. Given $\left( x , c , y \right)$ , we construct $\tilde { z } ^ { ( t ) }$ using a policy $\phi _ { t }$ . In the first iteration, we use random initialization; with S steps in the verbal CoT, we sample a random number of abstract tokens per CoT step $( \mathrm { r a n d } ( 1 , \frac { | \ell | } { 2 } )$ for |ℓ| tokens in step ${ \dot { \ell } } \in S )$ and choosing the specific tokens uniformly at random from $\mathcal { V } _ { \mathrm { a b s } } .$ . We analyzed other initialization schemes (alphabetically cycling through the tokens, enforcing a power-law distribution), and found a uniform distribution over the tokens to be most effective. In subsequent iterations $( t \geq 2 ) .$ , abstract sequences are generated on-policy: $\tilde { z } ^ { ( t ) } \sim \pi _ { \theta } ^ { \mathrm { a b s } } ( \cdot \mid x , c )$ under constrained decoding.

We form a single concatenated training sequence $s = [ x \ ; c \ ; \tilde { z } \ ; y ]$ and define a blockstructured attention mask A that enforces an information bottleneck. Let indices be partitioned into prompt (X ), verbal CoT (C), abstract sequence (Z) and answer (Y). The abstract tokens attend to the prompt and the verbal CoT; that is:

$$
\mathcal {A} _ {i, j} = 1 \forall i \in \mathcal {Z}, j \in \mathcal {X} \cup \mathcal {C} \cup \mathcal {Z} _ {\leq i}
$$

Crucially, the answer only attends to the prompt and the abstract tokens, not to the verbal CoT, with all other entries following standard causal masking:

$$
\mathcal {A} _ {i, j} = \left\{ \begin{array}{l l} 1 & i \in \mathcal {Y}, j \in \mathcal {X} \cup \mathcal {Z} \cup \mathcal {Y} _ {\leq i} \\ 0 & i \in \mathcal {Y}, j \in \mathcal {C} \end{array} \right.
$$

Concretely, this training procedure can be seen as implementing a discrete latent bottleneck; let HZabs $H _ { \mathcal { Z } _ { \mathrm { a b s } } }$ denote the hidden states at the abstract token positions $\mathcal { Z } _ { \mathrm { a b s } }$ produced from the prefix $[ x ; c ; \tilde { z } ]$ following masking of the verbal CoT. The only dependence of answer generation (y) on the verbal CoT (c) is through $H _ { \mathcal { Z } _ { \mathrm { a b s } } } ,$ , inducing conditional Markov structure:

Algorithm 1 : Policy Iteration Warm-Up for Abstract-CoT   
Require: Training data $\mathcal{D}=\{(x,c,y)\}$ , abstract vocabulary $V_{abs}$ , iterations T

1: Initialize $\theta^{(0)}$ from base instruction-tuned model; add new token embeddings for $V_{abs}$ 2: for t=1 to T do

3: Data for current iteration: $\mathcal{D}_{t,1},\mathcal{D}_{t,2}\subset\mathcal{D}^{(t)}$ 4: Generate abstract traces $\tilde{z}^{(t)}\sim\phi_{t}(\cdot\mid x,c,\theta^{(t-1)})$ (random if t=1, else constrained decoding with $\phi_{t}=\pi_{\theta^{(t-1)}}$ for $(x,c,y)\in\mathcal{D}_{t,1}$ 5: Update $\bar{\theta}^{(t)}\leftarrow\arg\min_{\theta}\mathbb{E}_{(x,c,y)\sim\mathcal{D}_{t,1}}\left[\mathcal{L}_{\mathrm{SFT}}(\theta;x,c,\tilde{z}^{(t)},y;A)\right]$ 6: Distill: generate $\tilde{z}^{\prime}\sim\pi_{\bar{\theta}^{(t)}}^{\mathrm{abs}}(\cdot\mid x)$ for $(x,y)\in\mathcal{D}_{t,2}$ 7: Starting from $\bar{\theta}^{(t)}$ , update $\theta^{(t)}\leftarrow\arg\min_{\theta}\mathbb{E}_{(x,y)\sim\mathcal{D}_{t,2}}\left[\mathcal{L}_{\mathrm{Distill}}(\theta;x,\tilde{z}^{\prime},y)\right]$ 8: end for

9: return $\theta^{(T)}$

$$
C \rightarrow H _ {\mathcal {Z} _ {\mathrm{abs}}} \rightarrow Y (\text { conditioned   on   } X \text {   and   } Z)
$$

By the data processing inequality, any dependence between y and c must be bounded by the information that can be transmitted through the abstract segment:

$$
I (C; Y \mid X, Z) \leq I (C; H _ {Z _ {\mathrm{abs}}} \mid X, Z) \tag {2}
$$

Since $H _ { \mathcal { Z } _ { \mathrm { a b s } } }$ scales linearly with the abstract sequence length m, tuning $m _ { \mathrm { m a x } }$ affects the channel capacity from c to y during warm-up.

We then optimize a masked SFT objective that trains on the abstract sequence2 and the answer while hiding the verbal CoT with bottleneck attention mask A:

$$
\mathcal {L} _ {\mathrm{SFT}} (\theta ; x, c, \tilde {z}, y) = - \sum_ {j \in \left(\mathcal {Z} _ {\mathrm{abs}} \cup \mathcal {Y}\right)} \log \pi_ {\theta} \left(s _ {j} \mid s _ {<   j}; \mathcal {A}\right), \tag {3}
$$

(2) Self-Distillation Without Verbal CoT. The bottlenecked SFT stage exploits c to shape the hidden states at abstract-token positions, but our target policy ultimately should produce abstract tokens from the prompt alone; this motivated the loss computation on $\tilde { z } ^ { ( t ) }$ . We create a distillation dataset by generating $\tilde { z } \sim \pi _ { \theta } ^ { \mathrm { a b s } } ( \cdot \mid x )$ via constrained decoding (with m ≤ mmax) and pairing it with the gold answer y: D(t)disti $m \leq m _ { \mathrm { m a x } } )$ $\mathcal { D } _ { \mathrm { d i s t i l l } } ^ { ( t ) } = \{ ( x _ { i } , \tilde { z } _ { i } , y _ { i } ) \} _ { i = 1 } ^ { N }$ 1. In the discrete latent bottleneck interpretation, the self-distillation and RL (Section 3.3) phases tune the model’s inference-time thinking budget. We train with standard causal SFT on $[ x ; \widetilde { z } ; y ]$ , where $s _ { j }$ spans the abstract and response tokens:

$$
\mathcal {L} _ {\text { Distill }} (\theta ; x, \tilde {z}, y) = - \sum_ {j \in \left(\mathcal {Z} _ {\text { abs }} \cup \mathcal {Y}\right)} \log \pi_ {\theta} \left(s _ {j} \mid s _ {<   j}\right) \tag {4}
$$

# 3.3 Reinforcement Learning from Warm-Start

After the warm-up stage, we optimize the abstract-token policy with RL; we refer to this as warm-started RL. In practice, this is implemented in a similar manner as the warm-up self-distillation phase: (1) generate z˜ under a guided-regex constraint, and (2) append <endabstract> and decode y unconstrained. Our default GRPO (Shao et al., 2024) updates include log-probabilities for both the abstract trace and the answer tokens, improving response quality after RL in addition to shaping the intermediate abstract sequence3. We use a generative reward model – specifically, gpt-oss-20b (OpenAI, 2025) – to score outputs in our experiments, for our recipe to generalize to non-verifiable, natural language settings.

For each prompt x, we sample a group of K trajectories $\{ ( \tilde { z } _ { k } , y _ { k } ) \} _ { k = 1 } ^ { K }$ by first drawing $\widetilde { z } _ { k } \sim \pi _ { \theta } ^ { \mathrm { a b s } } ( \cdot \mid x )$ , then $y _ { k } \sim \pi _ { \theta } ( \cdot \ | \ x , \tilde { z } _ { k } )$ , and computing rewards $\hat { R } _ { k } = \hat { R } ( x , \tilde { z } _ { k } , y _ { k } )$ . We θdefine advantages:

$$
A _ {k} = \frac {\hat {R} _ {k} - \mathrm{mean} (\hat {R} _ {1 : K})}{\mathrm{std} (\hat {R} _ {1 : K}) + \epsilon}
$$

We update θ via applying GRPO to an action space over $\left( \tilde { z } , y \right)$ :

$$
\begin{array}{l} \mathcal {J} (\theta) = \mathbb {E} _ {x} \bigg [ \frac {1}{K} \sum_ {k = 1} ^ {K} A _ {k} \Big (\sum_ {t \in \mathcal {Z} _ {\mathrm{abs}}} \log \pi_ {\theta} ^ {\mathrm{abs}} (z _ {k, t} \mid x, z _ {k, <   t}) + \sum_ {t \in \mathcal {Y}} \log \pi_ {\theta} (y _ {k, t} \mid x, \tilde {z} _ {k}, y _ {k, <   t}) \Big) \\ \left. - \beta \mathrm{KL} \left(\pi_ {\theta} ^ {\mathrm{abs}} (\tilde {z} \mid x) \pi_ {\theta} (y \mid x, \tilde {z}) \left\| \pi_ {\theta_ {\mathrm{ref}}} ^ {\mathrm{abs}} (\tilde {z} \mid x) \pi_ {\theta_ {\mathrm{ref}}} (y \mid x, \tilde {z})\right) \right]. \right. \tag {5} \\ \end{array}
$$

where $\pi _ { \theta _ { \mathrm { r e f } } }$ is the reference policy (the warm-started model). KL regularization is applied over both the abstract and the response distributions.

# 4 Results

# 4.1 Experimental Setup

Datasets. We train using subsampled data (600k samples) from the Dolci-Think-SFT dataset (AI2, 2025b) for the policy iteration warm-up loop and from Dolci-Think-RL (AI2, 2025a) for reinforcement learning; these were used in the development of the Olmo 3 Think models (Olmo et al., 2025). The former contains prompts paired with gold verbal CoT and gold answers, while we only use prompts and gold responses from the latter. We report results on MATH-500 (Hendrycks et al., 2021), AlpacaEval-LC-2.0 (Dubois et al., 2024), and HotpotQA (500 samples; Yang et al. (2018)), spanning mathematics (verifiable), general instruction-following, and multi-hop question-answering (non-verifiable) settings, as well as more challenging, reasoning-intensive benchmarks like AIME’25 (Art of Problem Solving, 2025) and GPQA-Diamond (Rein et al., 2024) involving math and natural language.

Models. We consider three instruction-tuned models, Qwen3-8B (Yang et al., 2025), Qwen3- 4B, and Granite-4.0-Micro $( 3 \mathrm { B } ) ^ { 4 }$ . We also include ablations with Qwen3-32B in Appendix A.2. We evaluate models without their "thinking mode" with standard CoT prompting to ensure controlled comparison, and report both performance and intermediate token (reasoning/rationale) length. For Abstract-CoT, we extend each tokenizer with the abstract vocabulary, train new embeddings during warm-up, and decode constrained abstract traces up to $m _ { \mathrm { m a x } }$ tokens. We use $T = \breve { 3 }$ policy iteration warm-up rounds.

Baselines and Methods. Our baselines include (1.) direct answer generation from the prompt ("Baseline"); (2.) "Pause Tokens" (Goyal et al., 2024), where we insert $m _ { \mathrm { m a x } }$ <pause> tokens before generation; (3.) "Stepwise Internalization" (ICoT-SI, Deng et al. (2024)), involving iterative training while incrementally removing CoT steps (max |Si| iterations), starting i∈C from SFT w/ CoT; (4.) "SFT (no CoT)", performing supervised fine-tuning on $( x , y )$ pairs; (5.) "SFT (CoT)", performing supervised fine-tuning on $\left( x , c , y \right)$ trajectories; and $( 6 . ) ~ " \mathrm { S F T } +$ RL", which involves SFT with CoT followed by RL (GRPO) for verbal CoT.

The variants of our method analyzed are: RL-only (cold-start), Warm-up (warm-up only), and Warm-up + RL (warm-started GRPO). We use an abstract codebook of $M \stackrel { \cdot } { = }$ 64 tokens (ablations included in Appendix A.1), and constrain abstract generation to at most $m _ { \operatorname* { m a x } } = 1 2 8$ tokens. Each phase of warm-up (bottlenecked SFT, self-distillation) consists of 3 epochs of training, and RL is performed for 1M episodes. SFT training was performed on 8×NVIDIA H100 GPUs and RL training was performed on up to 32×NVIDIA H100 GPUs.

<table><tr><td rowspan="2">Method</td><td colspan="2">MATH-500</td><td colspan="2">AlpacaEval</td><td colspan="2">HotpotQA</td></tr><tr><td>Accuracy</td><td>Tokens</td><td>Win-rate</td><td>Tokens</td><td>F1</td><td>Tokens</td></tr><tr><td colspan="7">Qwen3-8B</td></tr><tr><td>Baseline</td><td>82.4</td><td>1205</td><td>52.4</td><td>322</td><td>51.1</td><td>527</td></tr><tr><td>Pause Tokens</td><td>78.6</td><td>142</td><td>46.7</td><td>212</td><td>49.0</td><td>173</td></tr><tr><td>Stepwise Internalization</td><td>88.6</td><td>169</td><td>55.3</td><td>245</td><td>52.7</td><td>136</td></tr><tr><td>SFT (no CoT)</td><td>85.8</td><td>394</td><td>54.9</td><td>298</td><td>51.3</td><td>331</td></tr><tr><td>SFT (CoT)</td><td>89.8</td><td>1522</td><td>57.0</td><td>460</td><td>54.8</td><td>679</td></tr><tr><td>SFT+RL</td><td>92.6</td><td>1671</td><td>58.4</td><td>496</td><td>58.1</td><td>735</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>82.0</td><td>118</td><td>50.4</td><td>229</td><td>49.0</td><td>149</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>88.0</td><td>173</td><td>55.9</td><td>251</td><td>53.7</td><td>174</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>90.8</td><td>144</td><td>60.8</td><td>225</td><td>58.8</td><td>171</td></tr><tr><td colspan="7">Qwen3-4B</td></tr><tr><td>Baseline</td><td>83.2</td><td>1087</td><td>49.8</td><td>298</td><td>46.7</td><td>482</td></tr><tr><td>Pause Tokens</td><td>80.6</td><td>138</td><td>42.1</td><td>198</td><td>44.2</td><td>162</td></tr><tr><td>Stepwise Internalization</td><td>84.6</td><td>129</td><td>51.4</td><td>174</td><td>45.8</td><td>131</td></tr><tr><td>SFT (no CoT)</td><td>85.4</td><td>362</td><td>53.7</td><td>276</td><td>46.9</td><td>308</td></tr><tr><td>SFT (CoT)</td><td>88.4</td><td>1396</td><td>55.2</td><td>431</td><td>50.3</td><td>612</td></tr><tr><td>SFT + RL</td><td>91.2</td><td>1523</td><td>57.1</td><td>467</td><td>53.4</td><td>683</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>81.0</td><td>114</td><td>47.8</td><td>217</td><td>43.1</td><td>142</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>86.2</td><td>168</td><td>54.3</td><td>238</td><td>48.6</td><td>167</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>89.8</td><td>141</td><td>58.7</td><td>213</td><td>53.8</td><td>169</td></tr><tr><td colspan="7">Granite 4.0 Micro (3B)</td></tr><tr><td>Baseline</td><td>71.4</td><td>1043</td><td>29.13</td><td>341</td><td>36.8</td><td>498</td></tr><tr><td>Pause Tokens</td><td>67.2</td><td>146</td><td>23.84</td><td>223</td><td>35.2</td><td>164</td></tr><tr><td>Stepwise Internalization</td><td>69.8</td><td>137</td><td>27.95</td><td>198</td><td>35.6</td><td>148</td></tr><tr><td>SFT (no CoT)</td><td>71.0</td><td>398</td><td>28.42</td><td>317</td><td>37.4</td><td>318</td></tr><tr><td>SFT (CoT)</td><td>72.2</td><td>1412</td><td>29.06</td><td>442</td><td>40.8</td><td>571</td></tr><tr><td>SFT + RL</td><td>73.8</td><td>1587</td><td>31.97</td><td>418</td><td>42.8</td><td>704</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>70.0</td><td>127</td><td>28.26</td><td>251</td><td>33.6</td><td>138</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>71.8</td><td>181</td><td>28.69</td><td>234</td><td>36.2</td><td>193</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>74.4</td><td>153</td><td>33.54</td><td>219</td><td>42.6</td><td>172</td></tr></table>

Table 1: Main results on MATH-500 (accuracy), AlpacaEval (win-rate), and HotpotQA (F1). We include the average number of generated tokens per prompt during evaluation, combining reasoning and response tokens. This includes verbal-CoT tokens (baselines), abstract vocabulary tokens for Abstract-CoT, and pause-token count for the Pause Tokens baseline. The top results per model for each column are bolded, with the second best underlined.

# 4.2 Abstract-CoT Enables Efficient Reasoning

Our findings show that Abstract-CoT nears or exceeds the performance of post-training with verbalized CoT (SFT + RL) across all models and all benchmarks, as illustrated in Table 1. We find that all models achieve meaningful gains on AlpacaEval (+2.4 pts for Qwen3-8B, +1.6 pts for Qwen3-4B, and +1.6 pts for Granite 4.0 Micro). We measure token efficiency as the ratio of verbal CoT tokens to abstract tokens, averaged over evaluation prompts. For $c _ { \mathrm { v e r b a l } }$ (the model-generated verbal rationale from a verbal CoT baseline) and m, we denote the compression ratio $= \begin{array} { r l } { \mathrm { ~ } } & { { } = \frac { \mathbb { E } [ | c _ { \mathrm { v e r b a l } } | ] } { \mathbb { E } [ m ] } } \end{array}$ E[|cverbal|]E[ ] . We achieve substantial gains in token efficiency: 10.4-11.6× (MATH-500), 1.9-2.2× (AlpacaEval), and 4.0-4.3× (HotpotQA). In Figure 3, we plot the token usage and performance on MATH-500 and AlpacaEval, which highlights the efficacy of our method in token-efficient reasoning. Our evaluations on AIME’25 and GPQA-Diamond, as shown in Table 2, reveal similar trends: Abstract-CoT achieves substantial improvements in token efficiency $( 2 . 7 \times$ and $7 . 9 \times ,$ , respectively), while nearly matching the performance of SFT + RL. These findings suggest that even for more challenging reasoning settings, training models to generate Abstract-CoTs can learn new latent pathways for thinking while remaining performant.

<table><tr><td rowspan="2">Method</td><td colspan="2">GPQA-Diamond</td><td colspan="2">AIME&#x27;25</td></tr><tr><td>Accuracy</td><td>Tokens</td><td>Accuracy</td><td>Tokens</td></tr><tr><td>Baseline</td><td>44.9</td><td>767</td><td>23.3</td><td>3981</td></tr><tr><td>SFT (no CoT)</td><td>39.4</td><td>499</td><td>18.9</td><td>2745</td></tr><tr><td>SFT (CoT)</td><td>45.5</td><td>1106</td><td>23.3</td><td>4627</td></tr><tr><td>SFT + RL</td><td>51.5</td><td>1382</td><td>25.6</td><td>9343</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>41.9</td><td>142</td><td>18.9</td><td>2849</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>44.4</td><td>168</td><td>20.0</td><td>2195</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>50.5</td><td>174</td><td>24.4</td><td>3438</td></tr></table>

Table 2: Results (accuracy and token count) on GPQA-Diamond and AIME for Qwen3-8B. The top results per accuracy column are bolded, and the second best is underlined.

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

Figure 3: Plot of average generated (reasoning + response) tokens (log-scale) vs. benchmark scores (MATH-500 accuracy and AlpacaEval-LC-2.0 win-rate). We compare verbal CoT (SFT + RL) and Abstract-CoT (A-CoT) with policy iteration warm-up and warm-started RL (WU + RL). Compared to the baseline (initial model), Abstract-CoT drastically reduces the number of generated tokens while achieving similar or better performance on both benchmarks.

Notably, performing cold-start RL or warm-up alone is insufficient. While cold-start often underperforms the base instruction-tuned model, warm-up manages to outperform the SFT without CoT baseline, yet lags behind SFT with verbal CoT (except for Granite 4.0 on HotpotQA). However, in tandem, these methods succeed, suggesting that the warm-up stage is indeed effective as a warm-start for RL. The inefficacy of cold-start RL indicates that a more substantial burn-in (data volume and training compute) is required to learn a mapping through the abstract sequence, which the warm-up stage addresses. The observed trends persist across abstract vocabulary sizes, with ablations from $M = \{ 2 ^ { i } \} _ { i = 0 } ^ { 9 }$ included in Appendix A.1. We also find that pause token fine-tuning, despite reducing the number of generated tokens to similar levels as Abstract-CoT, performs worse than the baseline in all settings, corroborating findings in prior works (Goyal et al., 2024; Hao et al., 2025) that pause fine-tuning without pause pre-training as an initialization proves ineffective. While Stepwise Internalization is relatively more efficient than the SFT baselines at inference, it is more compute-intensive (22 iterations) and still lags our method in performance.

# 4.3 Analysis of the Abstract Reasoning Language

Token Frequency Distribution. We analyze the distribution of abstract token frequencies during RL training (in Figure 4), and observe an interesting phenomenon: RL shapes the distribution of token usage in abstract sequences, resulting in a power law-like character. While we initialize the token distribution for the warm-up as uniformly random, subsequent generation and training with on-policy sequences augments this distribution, resulting in an initial shape where a few tokens are invoked more than the rest, with some barely used. Then, we clearly see one token (specifically, <TOKEN\_F>) begin to be used much more than the rest, suggesting that it is leveraged across diverse settings, while some tokens with low frequency after warm-up start to appear more often. This serves as an indication of the value in the embedding learning stage, promoting token usage across the vocabulary.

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

Figure 4: (Left) Evolution of the abstract token distribution over 1M episodes of warmstarted RL. We observe a clear divergence of the top token from the rest as the distribution of token usage in abstract sequences is shaped. (Right) Distribution of final-step token frequencies, which demonstrates a power law characterization akin to Zipf’s law, induced purely through post-training, indicating re-use over a learned "reasoning language".

<table><tr><td rowspan="2">Method</td><td colspan="2">MATH-500</td></tr><tr><td>Original</td><td>Permuted</td></tr><tr><td>Verbal CoT (SFT)</td><td>89.8</td><td>81.8 (-8.0)</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>92.6</td><td>81.6 (-11.0)</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>87.4</td><td>83.2 (-4.2)</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>90.6</td><td>82.8 (-7.8)</td></tr></table>

(a) Permutation ablation with Qwen3-8B. For verbal CoT, we use turn-level permutation; for Abstract-CoT, we use token-level permutation.

<table><tr><td rowspan="2">Method</td><td colspan="2">MATH-500</td></tr><tr><td>Full CoT</td><td>32 tokens</td></tr><tr><td>Verbal CoT (SFT)</td><td>89.8</td><td>82.8 (-7.0)</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>92.6</td><td>80.8 (-11.8)</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>87.4</td><td>83.8 (-3.6)</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>90.6</td><td>84.6 (-6.0)</td></tr></table>

(b) Truncation ablation with Qwen3-8B, comparing performance with the full CoT to capping the reasoning trace at 32 thinking tokens.

Table 3: Sensitivity analyses (permutation, truncation) on MATH-500 with Qwen3-8B. PI-3 refers to performing 3 iterations of the policy iteration warm-up loop.

Permutation Analysis. To analyze the compositional power of the abstract reasoning language in generating ordered sequences for response generation, we study permuting the CoTs in Table 3a. The experimental setup and further results are included in Appendix A.4. We observe a clear decrease in performance with both methods, before and after RL training. Given a strong prior for verbalized CoT through pre-training, such a performance drop with permutation is expected. At the same time, observing this behavior with Abstract-CoT offers compelling evidence of learned compositional behavior over the new vocabulary.

CoT Truncation Analysis. We study the performance of verbalized and Abstract-CoT under truncation: halting the CoT after k tokens, appending their respective end delimiters (</think> and <endabstract>), and generating a response to evaluate. The results are shown in Table 3b with k = 32, which depict clear decreases for both methods, with Verbal CoT seeing a much greater decline as it is trained to produce long rationales in natural language. By contrast, the decline for Abstract-CoT is not as severe since it has been trained to reason through a short, bounded trace, resulting in a more graceful degradation. Further ablations across benchmarks and different values of k are included in Appendix A.3.

# 5 Discussion

Abstract-CoT crucially lies between two extremes: human-interpretable verbal CoT (which is expensive during inference) and fully implicit reasoning (which is implicit but challenging to control). The discrete abstract codebook offers a middle ground, yielding short, bounded traces while exposing a structured intermediate segment that can be analyzed. As such, Abstract-CoT offers a practical path for inference scaling in settings where intermediate reasoning need not be human-readable. The power-law findings are promising for future analyses on concept-level understanding, to study the underlying mechanisms of concept learning with abstract tokens and how those representations evolve as new sequences are explored through RL. This would serve to lend mechanistic support to the compositionality hypothesis over the abstract reasoning language, along with greater interpretability. It is possible that different concept clusters may have varying sample complexities for effective learning, related to the vocabulary size and sequence length, and shaped through the training phases. Therefore, the abstract tokens also provide a new intermediate interface for chain-of-thought monitorability (Korbak et al., 2025) and auditability studies.

As small budgets may be insufficient for long-horizon reasoning, budget-adaptive mechanisms with Abstract-CoT (with difficulty-aware abstract sequence lengths) offers exciting potential for more challenging regimes. It is possible that a hierarchical structure over the codebook could enable re-usable subroutines for particular tasks, offering another mechanism to shape larger abstract vocabularies.

# 6 Conclusion

We introduce Abstract Chain-of-Thought, a discrete latent reasoning mechanism that posttrains language models to generate a short sequence of new ”abstract tokens”. A policy iteration warm-up loop learns abstract-token embeddings and sequence generation, while warm-started RL further improves performance through exploration. Abstract Chain-of-Thought can produce substantially shorter sequences (up to 12×) while achieving similar performance as post-training with verbalized CoT, generalizing across model families. Our findings suggest that filler tokens can be effectively introduced and used in post-training alone, offering a meaningful vocabulary-augmentation strategy to introduce a ”reasoning language” without requiring continued pre-training. Our work presents a new outlet for training LLMs with latent reasoning behavior, providing a fertile ground for future research.

# References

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
Daya Guo, Dejian Yang, Haowei Zhang, Junxiao Song, Peiyi Wang, Qihao Zhu, Runxin Xu, Ruoyu Zhang, Shirong Ma, Xiao Bi, Xiaokang Zhang, Xingkai Yu, Yu Wu, Z. F. Wu, Zhibin Gou, Zhihong Shao, Zhuoshu Li, Ziyi Gao, Aixin Liu, Bing Xue, Bingxuan Wang, Bochao Wu, Bei Feng, Chengda Lu, Chenggang Zhao, Chengqi Deng, Chong Ruan, Damai Dai, Deli Chen, Dongjie Ji, Erhang Li, Fangyun Lin, Fucong Dai, Fuli Luo, Guangbo Hao, Guanting Chen, Guowei Li, H. Zhang, Hanwei Xu, Honghui Ding, Huazuo Gao, Hui Qu, Hui Li, Jianzhong Guo, Jiashi Li, Jingchang Chen, Jingyang Yuan, Jinhao Tu, Junjie Qiu, Junlong Li, J. L. Cai, Jiaqi Ni, Jian Liang, Jin Chen, Kai Dong, Kai Hu, Kaichao You, Kaige Gao, Kang Guan, Kexin Huang, Kuai Yu, Lean Wang, Lecong Zhang, Liang Zhao, Litong Wang, Liyue Zhang, Lei Xu, Leyi Xia, Mingchuan Zhang, Minghua Zhang, Minghui Tang, Mingxu Zhou, Meng Li, Miaojun Wang, Mingming Li, Ning Tian, Panpan Huang, Peng Zhang, Qiancheng Wang, Qinyu Chen, Qiushi Du, Ruiqi Ge, Ruisong Zhang, Ruizhe Pan, Runji Wang, R. J. Chen, R. L. Jin, Ruyi Chen, Shanghao Lu, Shangyan Zhou, Shanhuang Chen, Shengfeng Ye, Shiyu Wang, Shuiping Yu, Shunfeng Zhou, Shuting Pan, S. S. Li, Shuang Zhou, Shaoqing Wu, Tao Yun, Tian Pei, Tianyu Sun, T. Wang, Wangding Zeng, Wen Liu, Wenfeng Liang, Wenjun Gao, Wenqin Yu, Wentao Zhang, W. L. Xiao, Wei An, Xiaodong Liu, Xiaohan Wang, Xiaokang Chen, Xiaotao Nie, Xin Cheng, Xin Liu, Xin Xie, Xingchao Liu, Xinyu Yang, Xinyuan Li, Xuecheng Su, Xuheng Lin, X. Q. Li, Xiangyue Jin, Xiaojin Shen, Xiaosha Chen, Xiaowen Sun, Xiaoxiang Wang, Xinnan Song, Xinyi Zhou, Xianzu Wang, Xinxia Shan, Y. K. Li, Y. Q. Wang, Y. X. Wei, Yang Zhang, Yanhong Xu, Yao Li, Yao Zhao, Yaofeng Sun, Yaohui Wang, Yi Yu, Yichao Zhang, Yifan Shi, Yiliang Xiong, Ying He, Yishi Piao, Yisong Wang, Yixuan Tan, Yiyang Ma, Yiyuan Liu, Yongqiang Guo, Yuan Ou, Yuduan Wang, Yue Gong, Yuheng Zou, Yujia He, Yunfan Xiong, Yuxiang Luo, Yuxiang You, Yuxuan Liu, Yuyang Zhou, Y. X. Zhu, Yanping Huang, Yaohui Li, Yi Zheng, Yuchen Zhu, Yunxian Ma, Ying Tang, Yukun Zha, Yuting Yan, Z. Z. Ren, Zehui Ren, Zhangli Sha, Zhe Fu, Zhean Xu, Zhenda Xie, Zhengyan Zhang, Zhewen Hao, Zhicheng Ma, Zhigang Yan, Zhiyu Wu, Zihui Gu, Zijia Zhu, Zijun Liu, Zilin Li, Ziwei Xie, Ziyang Song, Zizheng Pan, Zhen Huang, Zhipeng Xu, Zhongyu Zhang, and Zhen Zhang. Deepseek-r1 incentivizes reasoning in llms through reinforcement learning. Nature, 645(8081):633–638, Sep 2025. ISSN 1476-4687. doi: 10.1038/s41586-025-09422-z. URL https://doi.org/10.1038/s41586-025-09422-z.   
Shibo Hao, Sainbayar Sukhbaatar, DiJia Su, Xian Li, Zhiting Hu, Jason E Weston, and Yuandong Tian. Training large language model to reason in a continuous latent space, 2025. URL https://openreview.net/forum?id=tG4SgayTtk.   
Dan Hendrycks, Collin Burns, Saurav Kadavath, Akul Arora, Steven Basart, Eric Tang, Dawn Song, and Jacob Steinhardt. Measuring mathematical problem solving with the MATH dataset. In Thirty-fifth Conference on Neural Information Processing Systems Datasets and Benchmarks Track (Round 2), 2021. URL https://openreview.net/forum?id=7Bywt2mQsCe.   
Bairu Hou, Yang Zhang, Jiabao Ji, Yujian Liu, Kaizhi Qian, Jacob Andreas, and Shiyu Chang. Thinkprune: Pruning long chain-of-thought of LLMs via reinforcement learning. Transactions on Machine Learning Research, 2026. ISSN 2835-8856. URL https://openreview. net/forum?id=V51gPu1uQD.   
Cheng-Yu Hsieh, Chun-Liang Li, Chih-Kuan Yeh, Hootan Nakhost, Yasuhisa Fujii, Alexander Ratner, Ranjay Krishna, Chen-Yu Lee, and Tomas Pfister. Distilling step-by-step: Outperforming larger language models with less training data. In Findings of the Association for Computational Linguistics: ACL 2023, 2023.

Yoonna Jang, Kisu Yang, and Isabelle Augenstein. Expanding computation spaces of large language models at inference time, 2025. URL https://arxiv.org/abs/2509.24884.   
Michael Kleinman, Matthew Trager, Alessandro Achille, Wei Xia, and Stefano Soatto. e1: Learning adaptive control of reasoning effort, 2025. URL https://arxiv.org/abs/2510. 27042.   
Takeshi Kojima, Shixiang Shane Gu, Machel Reid, Yutaka Matsuo, and Yusuke Iwasawa. Large language models are zero-shot reasoners. In Proceedings of the 36th International Conference on Neural Information Processing Systems, NIPS ’22, Red Hook, NY, USA, 2022. Curran Associates Inc. ISBN 9781713871088.   
Tomek Korbak, Mikita Balesni, Elizabeth Barnes, Yoshua Bengio, Joe Benton, Joseph Bloom, Mark Chen, Alan Cooney, Allan Dafoe, Anca Dragan, Scott Emmons, Owain Evans, David Farhi, Ryan Greenblatt, Dan Hendrycks, Marius Hobbhahn, Evan Hubinger, Geoffrey Irving, Erik Jenner, Daniel Kokotajlo, Victoria Krakovna, Shane Legg, David Lindner, David Luan, Aleksander M ˛adry, Julian Michael, Neel Nanda, Dave Orr, Jakub Pachocki, Ethan Perez, Mary Phuong, Fabien Roger, Joshua Saxe, Buck Shlegeris, Martín Soto, Eric Steinberger, Jasmine Wang, Wojciech Zaremba, Bowen Baker, Rohin Shah, and Vlad Mikulik. Chain of thought monitorability: A new and fragile opportunity for ai safety, 2025. URL https://arxiv.org/abs/2507.11473.   
Tamera Lanham, Anna Chen, Ansh Radhakrishnan, Benoit Steiner, Carson Denison, Danny Hernandez, Dustin Li, Esin Durmus, Evan Hubinger, Jackson Kernion, Kamile Lukoši ˙ ut¯ e,˙ Karina Nguyen, Newton Cheng, Nicholas Joseph, Nicholas Schiefer, Oliver Rausch, Robin Larson, Sam McCandlish, Sandipan Kundu, Saurav Kadavath, Shannon Yang, Thomas Henighan, Timothy Maxwell, Timothy Telleen-Lawton, Tristan Hume, Zac Hatfield-Dodds, Jared Kaplan, Jan Brauner, Samuel R. Bowman, and Ethan Perez. Measuring faithfulness in chain-of-thought reasoning, 2023. URL https://arxiv.org/abs/2307. 13702.   
Brian Lester, Rami Al-Rfou, and Noah Constant. The power of scale for parameter-efficient prompt tuning. In Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing, 2021.   
Jia Li, Edward Beeching, Lewis Tunstall, Ben Lipkin, Roman Soletskyi, Shengyi Costa Huang, Kashif Rasul, Longhui Yu, Albert Jiang, Ziju Shen, Zihan Qin, Bin Dong, Li Zhou, Yann Fleureau, Guillaume Lample, and Stanislas Polu. Numinamath. [https://huggingface.co/AI-MO/NuminaMath-CoT](https://github.com/ project-numina/aimo-progress-prize/blob/main/report/numina\_dataset.pdf), 2024.   
Xiang Lisa Li and Percy Liang. Prefix-tuning: Optimizing continuous prompts for generation. In Proceedings of the 59th Annual Meeting of the Association for Computational Linguistics and the 11th International Joint Conference on Natural Language Processing (Volume 1: Long Papers), 2021.   
Charles London and Varun Kanade. Pause tokens strictly increase the expressivity of constant-depth transformers. In The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025. URL https://openreview.net/forum?id=eG5oh8l1WZ.   
Chenwei Lou, Zewei Sun, Xinnian Liang, Meng Qu, Wei Shen, Wenqi Wang, Yuntao Li, Qingping Yang, and Shuangzhi Wu. Adacot: Pareto-optimal adaptive chain-of-thought triggering via reinforcement learning, 2025. URL https://arxiv.org/abs/2505.11896.   
William Merrill and Ashish Sabharwal. Exact expressive power of transformers with padding. In The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025. URL https://openreview.net/forum?id=O1abxStFcy.   
Jesse Mu, Xiang Lisa Li, and Noah Goodman. Learning to compress prompts with gist tokens. In Thirty-seventh Conference on Neural Information Processing Systems, 2023. URL https://openreview.net/forum?id=2DtxPCL3T5.

Niklas Muennighoff, Zitong Yang, Weijia Shi, Xiang Lisa Li, Li Fei-Fei, Hannaneh Hajishirzi, Luke Zettlemoyer, Percy Liang, Emmanuel Candes, and Tatsunori Hashimoto. s1: Simple test-time scaling. In Christos Christodoulopoulos, Tanmoy Chakraborty, Carolyn Rose, and Violet Peng (eds.), Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, pp. 20275–20321, Suzhou, China, November 2025. Association for Computational Linguistics. ISBN 979-8-89176-332-6. doi: 10.18653/v1/2025.emnlp-main. 1025. URL https://aclanthology.org/2025.emnlp-main.1025/.   
Team Olmo, Allyson Ettinger, Amanda Bertsch, Bailey Kuehl, David Graham, David Heineman, Dirk Groeneveld, Faeze Brahman, Finbarr Timbers, Hamish Ivison, Jacob Morrison, Jake Poznanski, Kyle Lo, Luca Soldaini, Matt Jordan, Mayee Chen, Michael Noukhovitch, Nathan Lambert, Pete Walsh, Pradeep Dasigi, Robert Berry, Saumya Malik, Saurabh Shah, Scott Geng, Shane Arora, Shashank Gupta, Taira Anderson, Teng Xiao, Tyler Murray, Tyler Romero, Victoria Graf, Akari Asai, Akshita Bhagia, Alexander Wettig, Alisa Liu, Aman Rangapur, Chloe Anastasiades, Costa Huang, Dustin Schwenk, Harsh Trivedi, Ian Magnusson, Jaron Lochner, Jiacheng Liu, Lester James V. Miranda, Maarten Sap, Malia Morgan, Michael Schmitz, Michal Guerquin, Michael Wilson, Regan Huff, Ronan Le Bras, Rui Xin, Rulin Shao, Sam Skjonsberg, Shannon Zejiang Shen, Shuyue Stella Li, Tucker Wilde, Valentina Pyatkin, Will Merrill, Yapei Chang, Yuling Gu, Zhiyuan Zeng, Ashish Sabharwal, Luke Zettlemoyer, Pang Wei Koh, Ali Farhadi, Noah A. Smith, and Hannaneh Hajishirzi. Olmo 3, 2025. URL https://arxiv.org/abs/2512.13961.   
OpenAI. gpt-oss-120b & gpt-oss-20b model card, 2025. URL https://arxiv.org/abs/2508. 10925.   
Jacob Pfau, William Merrill, and Samuel R. Bowman. Let’s think dot by dot: Hidden computation in transformer language models. In First Conference on Language Modeling, 2024. URL https://openreview.net/forum?id=NikbrdtYvG.   
David Rein, Betty Li Hou, Asa Cooper Stickland, Jackson Petty, Richard Yuanzhe Pang, Julien Dirani, Julian Michael, and Samuel R. Bowman. GPQA: A graduate-level googleproof q&a benchmark. In First Conference on Language Modeling, 2024. URL https: //openreview.net/forum?id=Ti67584b98.   
Alok N. Shah, Khush Gupta, Keshav Ramji, and Pratik Chaudhari. Language modeling with learned meta-tokens, 2025. URL https://arxiv.org/abs/2509.16278.   
Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, Xiao Bi, Haowei Zhang, Mingchuan Zhang, Y. K. Li, Y. Wu, and Daya Guo. Deepseekmath: Pushing the limits of mathematical reasoning in open language models, 2024. URL https://arxiv.org/abs/ 2402.03300.   
Shannon Zejiang Shen, Rulin Shao, Chenyu Wang, Songlin Yang, Vincent-Pierre Berges, Gargi Ghosh, Pang Wei Koh, Luke Zettlemoyer, Yoon Kim, Jason E Weston, David Sontag, and Wen tau Yih. Hybridcot: Interleaving latent and text chain-of-thought for efficient reasoning, 2026. URL https://openreview.net/forum?id=4mfGbMzTwu.   
Zhenyi Shen, Hanqi Yan, Linhai Zhang, Zhanghao Hu, Yali Du, and Yulan He. CODI: Compressing chain-of-thought into continuous space via self-distillation. In Christos Christodoulopoulos, Tanmoy Chakraborty, Carolyn Rose, and Violet Peng (eds.), Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, pp. 677–693, Suzhou, China, November 2025. Association for Computational Linguistics. ISBN 979-8-89176-332-6. doi: 10.18653/v1/2025.emnlp-main.36. URL https: //aclanthology.org/2025.emnlp-main.36/.   
DiJia Su, Hanlin Zhu, Yingchen Xu, Jiantao Jiao, Yuandong Tian, and Qinqing Zheng. Token assorted: Mixing latent and text tokens for improved language model reasoning. In Proceedings of the 42nd International Conference on Machine Learning, 2025.   
Miles Turpin, Julian Michael, Ethan Perez, and Samuel R. Bowman. Language models don’t always say what they think: Unfaithful explanations in chain-of-thought prompting. In Thirty-seventh Conference on Neural Information Processing Systems, 2023. URL https: //openreview.net/forum?id=bzs4uPLXvi.

Xiaoqiang Wang, Suyuchen Wang, Yun Zhu, and Bang Liu. System-1.5 reasoning: Traversal in language and latent spaces with dynamic shortcuts. In The Thirty-ninth Annual Conference on Neural Information Processing Systems, 2025. URL https://openreview.net/forum? id=MNduv07wAu.   
Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Brian Ichter, Fei Xia, Ed H. Chi, Quoc V. Le, and Denny Zhou. Chain-of-thought prompting elicits reasoning in large language models. In Proceedings of the 36th International Conference on Neural Information Processing Systems, NIPS ’22, Red Hook, NY, USA, 2022. Curran Associates Inc. ISBN 9781713871088.   
Heming Xia, Chak Tou Leong, Wenjie Wang, Yongqi Li, and Wenjie Li. Tokenskip: Controlling chain-of-thought compression for efficient reasoning. In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, 2025.   
Yige Xu, Xu Guo, Zhiwei Zeng, and Chunyan Miao. SoftCoT: Soft chain-of-thought for efficient reasoning with LLMs. In Wanxiang Che, Joyce Nabende, Ekaterina Shutova, and Mohammad Taher Pilehvar (eds.), Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pp. 23336–23351, Vienna, Austria, July 2025. Association for Computational Linguistics. ISBN 979-8-89176-251-0. doi: 10. 18653/v1/2025.acl-long.1137. URL https://aclanthology.org/2025.acl-long.1137/.   
JianZhi Yan, Le Liu, Youcheng Pan, Shiwei Chen, Zike Yuan, Yang Xiang, and Buzhou Tang. From long to lean: Performance-aware and adaptive chain-of-thought compression via multi-round refinement. In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, 2025.   
An Yang, Anfeng Li, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, Bowen Yu, Chang Gao, Chengen Huang, Chenxu Lv, Chujie Zheng, Dayiheng Liu, Fan Zhou, Fei Huang, Feng Hu, Hao Ge, Haoran Wei, Huan Lin, Jialong Tang, Jian Yang, Jianhong Tu, Jianwei Zhang, Jianxin Yang, Jiaxi Yang, Jing Zhou, Jingren Zhou, Junyang Lin, Kai Dang, Keqin Bao, Kexin Yang, Le Yu, Lianghao Deng, Mei Li, Mingfeng Xue, Mingze Li, Pei Zhang, Peng Wang, Qin Zhu, Rui Men, Ruize Gao, Shixuan Liu, Shuang Luo, Tianhao Li, Tianyi Tang, Wenbiao Yin, Xingzhang Ren, Xinyu Wang, Xinyu Zhang, Xuancheng Ren, Yang Fan, Yang Su, Yichang Zhang, Yinger Zhang, Yu Wan, Yuqiong Liu, Zekun Wang, Zeyu Cui, Zhenru Zhang, Zhipeng Zhou, and Zihan Qiu. Qwen3 technical report, 2025. URL https://arxiv.org/abs/2505.09388.   
Zhilin Yang, Peng Qi, Saizheng Zhang, Yoshua Bengio, William Cohen, Ruslan Salakhutdinov, and Christopher D. Manning. HotpotQA: A dataset for diverse, explainable multi-hop question answering. In Ellen Riloff, David Chiang, Julia Hockenmaier, and Jun’ichi Tsujii (eds.), Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing, pp. 2369–2380, Brussels, Belgium, October-November 2018. Association for Computational Linguistics. doi: 10.18653/v1/D18-1259. URL https: //aclanthology.org/D18-1259/.   
Jintian Zhang, Yuqi Zhu, Mengshu Sun, Yujie Luo, Shuofei Qiao, Lun Da, Da Zheng, Huajun Chen, and Ningyu Zhang. Lightthinker: Thinking step-by-step compression. In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, 2025a.   
Zhen Zhang, Xuehai He, Weixiang Yan, Ao Shen, Chenyang Zhao, Shuohang Wang, Yelong Shen, and Xin Eric Wang. Soft thinking: Unlocking the reasoning potential of llms in continuous concept space, 2025b. URL https://arxiv.org/abs/2505.15778.

# Appendix

# A Ablations 17

A.1 Scaling Abstract Vocabulary Size 17

A.1.1 Frequency Distribution Across RL Training . . . 18   
A.1.2 Cold-Start RL Frequency Distribution . . . 20

A.2 Scaling Model Size: Qwen3-32B 21   
A.3 CoT Truncation Analysis . . . 21   
A.4 Permutation Testing Analysis 22

# B Generative Reward Model Prompt 23

# C Qualitative Examples of Abstract Chain-of-Thought 25

C.1 Mathematical Problem Solving 25

C.1.1 Example 1: Combinatorics . . . . 25   
C.1.2 Example 2: Geometry 27   
C.1.3 Example 3: Sequences & Series . . . 28   
C.1.4 Example 4: Probability 30

C.2 General Instruction-Following . 32

C.2.1 Example 1: Lifestyle Advice . . . . 32   
C.2.2 Example 2: Workplace Communications 34   
C.2.3 Example 3: Technical Explanation . . 35   
C.2.4 Example 4: Social Communication . . . 38

# A Ablations

# A.1 Scaling Abstract Vocabulary Size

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

Figure 5: MATH-500 abstract vocabulary scaling ablation across stages of the Abstract-CoT pipeline, compared against cold-start RL, the base model performance, and the pause token baseline $( M \stackrel { \cdot } { = } 1$ variant with greater data). The results show clear and consistent scaling trends across warm-up stages and warm-started RL, plateauing at larger vocabulary sizes, while cold-start flattens out much earlier and does not surpass the base model performance.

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

Figure 6: AlpacaEval abstract vocabulary scaling ablation. The results show clearer differentiation than MATH-500, with M = 64 achieving the highest score with PI-3 and $\mathrm { P I } { - } 3 + \mathrm { R I }$ , and cold-start RL again underperforming the base model while surpassing PI-1.

We ablate the behavior of Abstract-CoT when scaling the size of $\mathcal { V } ^ { \ast }$ , with values ranging from $M = 1 \left( 2 ^ { 0 } \right)$ to $M = 5 1 2 \left( 2 ^ { 9 } \right)$ ), across stages of training (3× Policy Iteration warm-up, GRPO) as well as with cold-start GRPO with randomly initialized embeddings for the abstract tokens. Aside from analyzing the value of a larger vocabulary on benchmark performance across MATH-500, AlpacaEval, and HotpotQA, this allows us to study trends in the frequency distributions between cold-started and warm-started RL. Since the M = 1 case trivially invokes the same token every time, we start from M = 2. Note that for the distribution plots, the y-axes have been scaled to illustrate the variation in token frequency.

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

Figure 7: HotpotQA abstract vocabulary scaling ablation. The results again show clearly differentiable scaling curves, with PI-3 and PI-3 + RL exhibiting near-linear improvement from M = 1 to M = 64, followed by a decline. On the other hand, cold-start lags behind even PI-1, further supporting the value of the warm-up stage.

The results in Figures 5- 7 demonstrate that across all three benchmarks, scaling the size of the vocabulary improves performance, yet eventually saturates and slightly declines. This trend holds across all methods, though cold-start RL appears to consistently underperform the base model’s performance out-of-the-box regardless of vocabulary size – in fact, it underperforms PI-1 on HotpotQA for all sizes and on MATH-500 for the tested values of M ≥ 16. On the basis of these scaling analyses, M = 64 was chosen as the best configuration.

# A.1.1 Frequency Distribution Across RL Training

Figures 8-16 demonstrate the change in token frequency after the policy iteration warm-up (RL step 0) to after RL training, depicted by the subfigures on the left, and the frequency distribution by token rank after RL, given by the subfigures on the right. As shown in Figure 4, RL training shapes the distribution of token usage, resulting in a power law-like distribution that is more evident at larger vocabulary sizes. We observe that using a max sequence length of 128 during training, as we scale the vocabulary size, there are more tokens in the tail that are relatively unused, despite the initial stage of warm-up involving a uniform schedule of abstract token selection. This suggests that the model learns to re-use certain tokens for frequently re-appearing concepts, while reserving others for more rare concepts.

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

Figure 8: Scaling ablation with M = 2 abstract token vocabulary.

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

Figure 9: Scaling ablation with M = 4 abstract token vocabulary.

![](images/decd4d612d382868a6c19c247673a85783eddabc030a25f925e34def582bfc86.jpg)

<details>
<summary>line</summary>

| RL Step | Token Frequency (Line 1) | Token Frequency (Line 2) | Token Frequency (Line 3) | Token Frequency (Line 4) | Token Frequency (Line 5) | Token Frequency (Line 6) | Token Frequency (Line 7) | Token Frequency (Line 8) | Token Frequency (Line 9) | Token Frequency (Line 10) |
| ------- | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------- |
| 0       | 0.12                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.01                     | 0.01                      |
| 500     | 0.16                     | 0.09                     | 0.07                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.01                     | 0.01                      |
| 1000    | 0.18                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.01                      |
| 1500    | 0.20                     | 0.11                     | 0.09                     | 0.07                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                      |
| 2000    | 0.22                     | 0.12                     | 0.10                     | 0.08                     | 0.07                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.01                      |
| 2500    | 0.21                     | 0.11                     | 0.09                     | 0.07                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                      |
| 3000    | 0.20                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.01                      |
| 3500    | 0.21                     | 0.11                     | 0.09                     | 0.07                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                      |
| 4000    | 0.22                     | 0.12                     | 0.10                     | 0.08                     | 0.07                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.01                      |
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

Figure 11: Scaling ablation with M = 16 abstract token vocabulary.

![](images/0a54d09b8ccb02d10c2a4859d9be517f18e86c41069c7f7df472b2b765e4f170.jpg)

<details>
<summary>line</summary>

| RL Step | Token Frequency (Line 1) | Token Frequency (Line 2) | Token Frequency (Line 3) | Token Frequency (Line 4) | Token Frequency (Line 5) | Token Frequency (Line 6) | Token Frequency (Line 7) | Token Frequency (Line 8) | Token Frequency (Line 9) | Token Frequency (Line 10) |
| ------- | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------- |
| 0       | 0.04                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                      |
| 500     | 0.06                     | 0.03                     | 0.03                     | 0.03                     | 0.03                     | 0.03                     | 0.03                     | 0.03                     | 0.03                     | 0.03                      |
| 1000    | 0.09                     | 0.04                     | 0.04                     | 0.04                     | 0.04                     | 0.04                     | 0.04                     | 0.04                     | 0.04                     | 0.04                      |
| 1500    | 0.09                     | 0.05                     | 0.05                     | 0.05                     | 0.05                     | 0.05                     | 0.05                     | 0.05                     | 0.05                     | 0.05                      |
| 2000    | 0.09                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                      |
| 2500    | 0.09                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                     | 0.06                      |
| 3000    | 0.09                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                      |
| 3500    | 0.10                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                      |
| 4000    | 0.11                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                     | 0.07                      |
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

Figure 14: Scaling ablation with M = 128 abstract token vocabulary.

![](images/66134373a036e2a70e90b35aa1abbfc6a13519eac291fa90cf27dff79b6ceb1f.jpg)

<details>
<summary>line</summary>

| RL Step | Token Frequency (Line 1) | Token Frequency (Line 2) | Token Frequency (Line 3) | Token Frequency (Line 4) | Token Frequency (Line 5) |
| ------- | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ |
| 0       | 0.22                     | 0.18                     | 0.14                     | 0.10                     | 0.08                     |
| 500     | 0.23                     | 0.19                     | 0.15                     | 0.09                     | 0.07                     |
| 1000    | 0.25                     | 0.19                     | 0.16                     | 0.09                     | 0.06                     |
| 1500    | 0.26                     | 0.19                     | 0.17                     | 0.09                     | 0.06                     |
| 2000    | 0.27                     | 0.19                     | 0.18                     | 0.09                     | 0.06                     |
| 2500    | 0.27                     | 0.19                     | 0.17                     | 0.09                     | 0.06                     |
| 3000    | 0.28                     | 0.20                     | 0.15                     | 0.09                     | 0.06                     |
| 3500    | 0.29                     | 0.21                     | 0.14                     | 0.08                     | 0.05                     |
| 4000    | 0.32                     | 0.22                     | 0.14                     | 0.08                     | 0.05                     |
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

Figure 10: Scaling ablation with M = 8 abstract token vocabulary.

![](images/3cff90a2e8ef9007e327ed7e5255dc80ab92eab8a127603ef46dcdb6fe303b47.jpg)

<details>
<summary>line</summary>

| RL Step | Token Frequency (Line 1) | Token Frequency (Line 2) | Token Frequency (Line 3) | Token Frequency (Line 4) | Token Frequency (Line 5) | Token Frequency (Line 6) | Token Frequency (Line 7) | Token Frequency (Line 8) | Token Frequency (Line 9) | Token Frequency (Line 10) |
| ------- | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------- |
| 0       | 0.15                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.00                      |
| 500     | 0.16                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.00                      |
| 1000    | 0.18                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.00                      |
| 1500    | 0.20                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.00                      |
| 2000    | 0.21                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.00                      |
| 2500    | 0.22                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.00                      |
| 3000    | 0.23                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.00                      |
| 3500    | 0.25                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.00                      |
| 4000    | 0.26                     | 0.10                     | 0.08                     | 0.06                     | 0.05                     | 0.04                     | 0.03                     | 0.02                     | 0.01                     | 0.00                      |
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

Figure 12: Scaling ablation with M = 32 abstract token vocabulary.

![](images/f87594cfe3ddb471ece4132b017990fa2c39553590b8eb3f05ed5c2577efd7f4.jpg)

<details>
<summary>line</summary>

| RL Step | Token Frequency (Line 1) | Token Frequency (Line 2) | Token Frequency (Line 3) | Token Frequency (Line 4) | Token Frequency (Line 5) | Token Frequency (Line 6) | Token Frequency (Line 7) | Token Frequency (Line 8) | Token Frequency (Line 9) | Token Frequency (Line 10) |
| ------- | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------- |
| 0       | 0.02                     | 0.01                     | 0.01                     | 0.01                     | 0.01                     | 0.01                     | 0.01                     | 0.01                     | 0.01                     | 0.01                      |
| 500     | 0.04                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                      |
| 1000    | 0.04                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                      |
| 1500    | 0.04                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                      |
| 2000    | 0.05                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                      |
| 2500    | 0.05                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                      |
| 3000    | 0.06                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                      |
| 3500    | 0.08                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                      |
| 4000    | 0.08                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                     | 0.02                      |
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

Figure 15: Scaling ablation with M = 256 abstract token vocabulary.

![](images/394d507db247aace56c66080c8f74caf15315b99eef04f4efd739e260f225632.jpg)

<details>
<summary>line</summary>

| RL Step | Token Frequency (Line 1) | Token Frequency (Line 2) | Token Frequency (Line 3) | Token Frequency (Line 4) | Token Frequency (Line 5) | Token Frequency (Line 6) | Token Frequency (Line 7) | Token Frequency (Line 8) | Token Frequency (Line 9) | Token Frequency (Line 10) |
| ------- | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------- |
| 0       | 0.015                    | 0.010                    | 0.008                    | 0.007                    | 0.006                    | 0.005                    | 0.004                    | 0.003                    | 0.002                    | 0.001                     |
| 500     | 0.020                    | 0.015                    | 0.012                    | 0.010                    | 0.008                    | 0.007                    | 0.006                    | 0.005                    | 0.004                    | 0.003                     |
| 1000    | 0.022                    | 0.018                    | 0.014                    | 0.012                    | 0.010                    | 0.009                    | 0.008                    | 0.007                    | 0.006                    | 0.005                     |
| 1500    | 0.025                    | 0.020                    | 0.016                    | 0.014                    | 0.012                    | 0.011                    | 0.010                    | 0.009                    | 0.008                    | 0.007                     |
| 2000    | 0.028                    | 0.022                    | 0.018                    | 0.016                    | 0.014                    | 0.013                    | 0.012                    | 0.011                    | 0.010                    | 0.009                     |
| 2500    | 0.026                    | 0.024                    | 0.017                    | 0.015                    | 0.013                    | 0.012                    | 0.011                    | 0.010                    | 0.009                    | 0.008                     |
| 3000    | 0.030                    | 0.026                    | 0.019                    | 0.017                    | 0.015                    | 0.014                    | 0.013                    | 0.012                    | 0.011                    | 0.010                     |
| 3500    | 0.035                    | 0.028                    | 0.021                    | 0.019                    | 0.017                    | 0.016                    | 0.015                    | 0.014                    | 0.013                    | 0.012                     |
| 4000    | 0.038                    | 0.030                    | 0.023                    | 0.021                    | 0.019                    | 0.018                    | 0.017                    | 0.016                    | 0.015                    | 0.014                     |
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

Figure 16: Scaling ablation with $M = 5 1 2$ abstract token vocabulary.

# A.1.2 Cold-Start RL Frequency Distribution

For comparison, we include the frequency distribution with $M = 6 4$ for cold-start RL training in Figure 17. The starting frequency is uniform probability $\textstyle { { \bigl ( } { \frac { 1 } { M } } { \bigr ) } }$ given the embeddings are randomly initialized. We find a distribution that less closely resembles a power law compared to the warm-started RL. This demonstrates the efficacy of the warm-up toward its goal of embedding learning for the new vocabulary, creating a distribution of token usage that is further shaped through RL. On-policy generation, which happens in the self-distillation phase as well as the bottlenecked SFT stage with t > 1, allows the model to learn the relationship between successful sequences and a teacher (gold) response. By contrast, though cold-start RL quickly learns to use the token which ends up with the highest frequency (<TOKEN\_T>)), several other tokens are eventually used with similar frequency while other tokens are very rarely used. It is possible that further scaling training compute – specifically, rollouts and RL episodes – could have a similar effect as a warm-up phase.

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

Figure 13: Scaling ablation with M = 64 abstract token vocabulary. Note that this is the same as Figure 4, included in the appendix for comparison to the other vocabulary sizes.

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

Figure 17: Cold-start RL in the scaling ablation with M = 64 abstract token vocabulary.

# A.2 Scaling Model Size: Qwen3-32B

While we have studied the transferability of our method across model families (Qwen, Granite), it is also valuable to examine whether the method scales to larger model sizes. Thus, we study the performance of Abstract-CoT with Qwen3-32B, in comparison to baselines consistent with those reported in Table 1. SFT training was performed with 8×NVIDIA H100 GPUs, and RL training was performed on 32×NVIDIA H100 GPUs. As with Qwen3-8B, the "thinking mode" is disabled.

The findings corroborate those in Table 1: Abstract-CoT outperforms verbalized CoT (SFT + RL) on AlpacaEval and HotpotQA while using 2.7× and 4.4× fewer tokens, respectively, while nearly matching performance on MATH-500 with 11.0× fewer tokens. The 32B model appears to be slightly more verbose in its reasoning traces and response tokens than its 8B counterpart, resulting in slight increases in average tokens for all settings.

# A.3 CoT Truncation Analysis

While verbal chain-of-thought generates a large number of thinking tokens within its delimiters, truncating reasoning trace to a short length serves as a form of inference-time budget control and a mechanism to analyze the "compactness" of Abstract-CoT sequences.

<table><tr><td rowspan="2">Method</td><td colspan="2">MATH-500</td><td colspan="2">AlpacaEval</td><td colspan="2">HotpotQA</td></tr><tr><td>Accuracy</td><td>Tokens</td><td>Win-rate</td><td>Tokens</td><td>F1</td><td>Tokens</td></tr><tr><td>Baseline</td><td>86.8</td><td>1278</td><td>60.5</td><td>361</td><td>54.4</td><td>598</td></tr><tr><td>Pause Tokens</td><td>82.6</td><td>156</td><td>53.9</td><td>240</td><td>52.1</td><td>176</td></tr><tr><td>Stepwise Internalization</td><td>90.6</td><td>163</td><td>61.3</td><td>261</td><td>56.6</td><td>165</td></tr><tr><td>SFT (no CoT)</td><td>89.0</td><td>427</td><td>60.8</td><td>372</td><td>55.1</td><td>372</td></tr><tr><td>SFT (CoT)</td><td>93.4</td><td>1706</td><td>63.3</td><td>545</td><td>58.3</td><td>734</td></tr><tr><td>SFT+RL</td><td>95.0</td><td>1832</td><td>65.2</td><td>608</td><td>60.9</td><td>797</td></tr><tr><td>Abstract-CoT (RL-only)</td><td>84.4</td><td>137</td><td>58.9</td><td>232</td><td>53.8</td><td>156</td></tr><tr><td>Abstract-CoT (Warm-up)</td><td>90.2</td><td>195</td><td>62.7</td><td>277</td><td>58.6</td><td>216</td></tr><tr><td>Abstract-CoT (Warm-up + RL)</td><td>94.6</td><td>167</td><td>65.6</td><td>229</td><td>62.1</td><td>180</td></tr></table>

Table 4: Results on MATH-500 (accuracy), AlpacaEval (win-rate) and HotpotQA (F1) with Qwen3-32B, demonstrating efficiency gains and strong performance consistent with the trends exhibited with other models, highlighting the scalability of Abstract-CoT.

Prior works have sought to extend CoT lengths for reasoning tasks to analyze budget control, such as appending "Wait" to its generation to continue reasoning (Muennighoff et al., 2025). We limit the model to k tokens by truncation: for Abstract-CoT, this means halting the CoT after k tokens and appending the <endabstract> delimiter prior to response generation. The complete set of results across benchmarks and for k = {32, 48, 64} are included in Table 5.

<table><tr><td>Method</td><td>Full CoT</td><td>64 Tokens</td><td>48 Tokens</td><td>32 Tokens</td></tr><tr><td colspan="5">MATH-500</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>92.6</td><td>84.8</td><td>84.0</td><td>80.9</td></tr><tr><td>Abstract-CoT (PI-3+RL, M=64)</td><td>90.8</td><td>87.1</td><td>86.4</td><td>84.6</td></tr><tr><td colspan="5">AlpacaEval</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>58.4</td><td>55.2</td><td>54.7</td><td>53.4</td></tr><tr><td>Abstract-CoT (PI-3+RL, M=64)</td><td>60.6</td><td>57.0</td><td>56.1</td><td>55.5</td></tr><tr><td colspan="5">HotpotQA</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>58.1</td><td>53.1</td><td>52.8</td><td>51.0</td></tr><tr><td>Abstract-CoT (PI-3+RL, M=64)</td><td>58.6</td><td>54.8</td><td>54.0</td><td>52.4</td></tr></table>

Table 5: Truncation sensitivity across benchmarks for Qwen3-8B. “Normal” denotes the untruncated setting. For verbal CoT, truncation is applied to the natural-language chain-ofthought; for Abstract-CoT, truncation is applied to the abstract trace.

The key findings noted in Section 4.3 are reflected across benchmarks: both methods clearly decrease, with a similar amount on AlpacaEval and HotpotQA, while there is a sizable discrepancy with MATH-500. AlpacaEval has the smallest drop due to having the fewest thinking tokens and more response tokens to start, as reflected in Table 1. Notably, the smoothness of degradation with Verbal CoT appears to be consistent with the number of thinking tokens produced. Benchmarks like MATH-500 with more tokens saw a sharper drop, whereas AlpacaEval had a smaller decline, with HotpotQA in between.

# A.4 Permutation Testing Analysis

As discussed in Section 4.3, we conducted a permutation analysis to study the behavior of Abstract-CoT compared to Verbal CoT in its compositional power induced through RL. Recall that while the warm-up phase is intended to learn embeddings corresponding to the new abstract vocabulary, the RL phase is designed to learn sequences of abstract tokens that result in high-quality responses, as determined by a generative reward model. To this end, learning to effectively use the abstract vocabulary through constrained decoding should make the model more sensitive to CoT perturbations, making it less permutation-invariant.

For each prompt in the evaluation set, we first generate a {Verbal, Abstract} CoT. Then, for verbal CoT experiments, we randomly permute the steps in the CoT based on the newline delimiter, and then induce the model to produce a response. For Abstract-CoT, we randomly permute the tokens in the generated sequence, given the absence of such delimiters therein.

The complete set of results across MATH-500, AlpacaEval, and HotpotQA is included in Table 6. All 3 benchmarks exhibit a similar trend: both methods clearly decrease with permuted CoT, and the verbal CoT degrades by more than Abstract-CoT, but Abstract-CoT is still affected by a substantial amount. Consistent with the intuition above, RL training leads to greater degradation due to learning token sequences that produce better responses, and augmenting the CoT muddles the context, resulting in worse generations. Encouragingly, this appears to be reflected in Abstract-CoT, suggesting that further scaling training improves the model’s ability to use the abstract vocabulary, leading to behavior resembling natural language even more closely.

<table><tr><td>Method</td><td>Direct</td><td>Permuted</td><td>Change (Δ)</td></tr><tr><td colspan="4">MATH-500</td></tr><tr><td>Verbal CoT (SFT)</td><td>89.8</td><td>81.8</td><td>-8.0</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>92.6</td><td>81.6</td><td>-11.0</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>87.4</td><td>83.2</td><td>-4.2</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>90.6</td><td>82.8</td><td>-7.8</td></tr><tr><td colspan="4">AlpacaEval</td></tr><tr><td>Verbal CoT (SFT)</td><td>57.0</td><td>51.9</td><td>-5.1</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>58.4</td><td>50.4</td><td>-8.0</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>55.6</td><td>51.9</td><td>-3.7</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>60.3</td><td>54.3</td><td>-6.0</td></tr><tr><td colspan="4">HotpotQA</td></tr><tr><td>Verbal CoT (SFT)</td><td>54.8</td><td>48.7</td><td>-6.1</td></tr><tr><td>Verbal CoT (SFT+RL)</td><td>58.1</td><td>47.6</td><td>-10.5</td></tr><tr><td>Abstract-CoT (PI-3)</td><td>53.3</td><td>48.0</td><td>-5.3</td></tr><tr><td>Abstract-CoT (PI-3+RL)</td><td>57.9</td><td>49.2</td><td>-8.7</td></tr></table>

Table 6: Permutation ablation on Qwen3-8B. For verbal CoT, we use turn-level permutation; for Abstract-CoT, we use fully random token permutation.

# B Generative Reward Model Prompt

The following prompt is used with gpt-oss-20b as a generative reward model in GRPO training with the ”medium” thinking mode.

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

# C Qualitative Examples of Abstract Chain-of-Thought

# C.1 Mathematical Problem Solving

# C.1.1 Example 1: Combinatorics

# Prompt

How many five-digit integers are divisible by 5 and have their digits sum to 20?

# Abstract CoT

```xml
<beginabstract> <TOKEN_R> <TOKEN_C> <TOKEN_M> <TOKEN_BA> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_AH> <TOKEN_S> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_BA> <TOKEN_AD> <TOKEN_BK> <TOKEN_Q> <TOKEN_C> <TOKEN_M> <TOKEN_AJ> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_AD> <TOKEN_BF> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_BA> <TOKEN_AD> <TOKEN_BD> <TOKEN_C> <TOKEN_R> <TOKEN_AK> <TOKEN_BE> <TOKEN_M> <TOKEN_C> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_BG> <TOKEN_R> <TOKEN_Q> <TOKEN_M> <TOKEN_C> <TOKEN_S> <TOKEN_BL> <TOKEN_Z> <TOKEN_C> <TOKEN_R> <TOKEN_AD> <TOKEN_C> <TOKEN_BA> <TOKEN_Q> <TOKEN_AW> <TOKEN_M> <TOKEN_C> <TOKEN_R> <TOKEN_AD> <TOKEN_S> <TOKEN_BD> <TOKEN_C> <TOKEN_X> <TOKEN_BE> <TOKEN_P> <TOKEN_C> <TOKEN_BF> <TOKEN_Z> <TOKEN_M> <TOKEN_C> <TOKEN_BG> <TOKEN_R> <TOKEN_AD> <TOKEN_E> <TOKEN_C> <TOKEN_M> <TOKEN_BH> <TOKEN_Y> <TOKEN_C> <TOKEN_BI> <TOKEN_N> <TOKEN_AD> <TOKEN_AA> <TOKEN_C> <TOKEN_BK> <TOKEN_S> <TOKEN_R> <TOKEN_C> <TOKEN_Z> <TOKEN_AD> <TOKEN_M> <TOKEN_BL> <TOKEN_Q> <TOKEN_C> <endabstract> 
```

# Abstract CoT Response

The total number of five-digit integers that are divisible by 5 with digit sum equal to 20 is:

1116

# Prompt

How many five-digit integers are divisible by 5 and have their digits sum to 20?

# Verbal CoT

To determine how many five-digit integers are divisible by 5 and have their digits sum to 20, we must adhere to two conditions:

• Divisibility by 5: A number is divisible by 5 if its last digit is either 0 or 5.   
• Sum of digits equals 20: Denote the digits as $d _ { 1 } , d _ { 2 } , d _ { 3 } , d _ { 4 } , d _ { 5 } ,$ where $d _ { 1 } \geq 1$ (to avoid leading zeros), and we require:

$$
d _ {1} + d _ {2} + d _ {3} + d _ {4} + d _ {5} = 2 0
$$

We can split the problem into two cases, based on the condition that the last digit $d _ { 5 } \in \{ 0 , 5 \}$ , since the number must end in 0 or 5 for divisibility by 5. Each case will then become a subproblem of solving the digit sum under the modified constraint.

Case 1: $\breve { d _ { 5 } } = 0$

Then, the sum of the other digits becomes:

$$
d _ {1} + d _ {2} + d _ {3} + d _ {4} = 2 0
$$

Since $d _ { 1 } \geq 1 ,$ , we define $d _ { 1 } ^ { \prime } = d _ { 1 } - 1 \geq 0 ,$ so that:

$$
d _ {1} ^ {\prime} + d _ {2} + d _ {3} + d _ {4} = 1 9
$$

Now, the constraints are:

• $d _ { 1 } ^ { \prime } \leq 8 \ ( \mathrm { s i n c e } \ d _ { 1 } \leq 9 )$   
• $d _ { 2 } , d _ { 3 } , d _ { 4 } \leq 9$

We now apply the principle of inclusion-exclusion over all non-negative integer solutions to the equation:

$$
x _ {1} + x _ {2} + x _ {3} + x _ {4} = 1 9
$$

with $x _ { 1 } \leq 8 , \ x _ { 2 } , x _ { 3 } , x _ { 4 } \leq 9 .$

Total number of solutions without constraints:

$$
\binom {1 9 + 4 - 1} {4 - 1} = \binom {2 2} {3} = 1 5 4 0
$$

# Subtract invalid solutions:

• For $x _ { 1 } \geq 9 ;$ Set $x _ { 1 } ^ { \prime } = x _ { 1 } - 9 ,$ new sum: $x _ { 1 } ^ { \prime } + x _ { 2 } + x _ { 3 } + x _ { 4 } = 1 0$   
• For each $x _ { i } \geq 1 0 ( i = 2 , 3 , 4 ) \colon$

$$
\binom {1 0 + 4 - 1} {4 - 1} = \binom {1 3} {3} = 2 8 6
$$

$$
\binom {1 9 - 1 0 + 4 - 1} {4 - 1} = \binom {1 2} {3} = 2 2 0
$$

(Total for $x _ { 2 } , x _ { 3 } , x _ { 4 } \colon 3 \times 2 2 0 = 6 6 0 )$

# Add back overlaps:

Any pair where one $x _ { i } \geq 9$ and another $x _ { j } \geq 1 0$ leads to:

$$
x _ {i} ^ {\prime} + x _ {j} ^ {\prime} + \text { others } = 1 9 - 9 - 1 0 = 0 \Rightarrow \text { Only   one   solution } (0, 0, 0, 0)
$$

There are 3 such combinations (with $d _ { 1 } ^ { \prime }$ and one of $d _ { 2 } , d _ { 3 } , d _ { 4 } ) ,$ contributing:

$$
3 \times 1 = 3
$$

# Final count:

$$
1 5 4 0 - 2 8 6 - 6 6 0 + 3 = 5 9 7
$$

Case 2: $d _ { 5 } = 5$

Then, the sum of the other digits becomes:

$$
d _ {1} + d _ {2} + d _ {3} + d _ {4} = 1 5
$$

Again, define $d _ { 1 } ^ { \prime } = d _ { 1 } - 1 \geq 0 ,$ so:

$$
d _ {1} ^ {\prime} + d _ {2} + d _ {3} + d _ {4} = 1 4
$$

Constraints:

• $d _ { 1 } ^ { \prime } \leq 8$   
• $d _ { 2 } , d _ { 3 } , d _ { 4 } \leq 9$

Total number of solutions without constraints:

$$
\binom {1 4 + 4 - 1} {4 - 1} = \binom {1 7} {3} = 6 8 0
$$

# Subtract invalid solutions:

• For $x _ { 1 } \geq 9 \colon { \binom { 1 4 - 9 + 4 - 1 } { 4 - 1 } } = { \binom { 8 } { 3 } } = 5 6$   
• For each $x _ { i } \geq 1 0 ( i = 2 , 3 , 4 ) \colon$

$$
\binom {1 4 - 1 0 + 4 - 1} {4 - 1} = \binom {7} {3} = 3 5
$$

(Total for $x _ { 2 } , x _ { 3 } , x _ { 4 } ; 3 \times 3 5 = 1 0 5 )$

# Add back overlaps:

No two variables can have their limits exceeded simultaneously, as that would require more than 14, so all overlaps are zero.

# Final count:

$$
6 8 0 - 5 6 - 1 0 5 = 5 1 9
$$

# Final Calculation

Summing both cases gives:

$$
\text { Total } = 5 9 7 + 5 1 9 = \boxed {1 1 1 6}
$$

# Verbal CoT Response

Therefore, the number of five-digit integers divisible by 5 and with digits summing to 20 is:

1116

# C.1.2 Example 2: Geometry

# Prompt

Triangle ABC has sides of length a = 13, b = 14, and c = 15. Find the area of the triangle and the length of the altitude from vertex A to side b.

# Abstract CoT

```xml
<beginabstract> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_AD> <TOKEN_Q> <TOKEN_BA> <TOKEN_C> <TOKEN_AF> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_BH> <TOKEN_M> <TOKEN_BA> <TOKEN_C> <TOKEN_R> <TOKEN_AD> <TOKEN_AV> <TOKEN_Q> <TOKEN_C> <TOKEN_M> <TOKEN_BD> <TOKEN_R> <TOKEN_C> <TOKEN_BA> <TOKEN_BG> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_Q> <TOKEN_R> <TOKEN_S> <TOKEN_C> <TOKEN_AD> <TOKEN_K> <TOKEN_BA> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_BE> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_BF> <TOKEN_M> <TOKEN_C> <TOKEN_R> <TOKEN_AO> <TOKEN_BA> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_Q> <TOKEN_S> <TOKEN_R> <TOKEN_C> <TOKEN_BJ> <TOKEN_AD> <TOKEN_M> <TOKEN_C> <TOKEN_BA> <TOKEN_R> <TOKEN_BI> <TOKEN_Q> <TOKEN_C> <TOKEN_M> <TOKEN_AD> <TOKEN_R> <TOKEN_C> <endabstract>
```

# Abstract CoT Response

Applying Heron’s formula with semi-perimeter s = 21, the area of triangle ABC is 84 . The altitude from vertex A to side BC (length 14) is then $\begin{array} { r } { h = \frac { 2 \times 8 4 } { 1 4 } = \boxed { 1 2 } . } \end{array}$

# Prompt

Triangle ABC has sides of length a = 13, b = 14, and c = 15. Find the area of the triangle and the length of the altitude from vertex A to side b.

# Verbal CoT

Triangle Area Calculation. To determine the area of triangle ABC with sides a = 13, b = 14, and c = 15, we use Heron’s Formula. Before applying the formula, we must calculate the semi-perimeter s of the triangle, defined as:

$$
s = \frac {a + b + c}{2}.
$$

Substituting the given values:

$$
s = \frac {1 3 + 1 4 + 1 5}{2} = \frac {4 2}{2} = 2 1.
$$

Then, using Heron’s Formula, the area A of the triangle is:

$$
A = \sqrt {s (s - a) (s - b) (s - c)}.
$$

Substitute the known values:

$$
A = \sqrt {2 1 (2 1 - 1 3) (2 1 - 1 4) (2 1 - 1 5)} = \sqrt {2 1 \times 8 \times 7 \times 6}.
$$

Performing the multiplication step-by-step:

$$
2 1 \times 8 = 1 6 8, \quad 7 \times 6 = 4 2, \quad 1 6 8 \times 4 2 = 7 0 5 6.
$$

Thus:

$$
A = \sqrt {7 0 5 6} = 8 4.
$$

Altitude from Vertex A to Side b. Next, we are asked to determine the length of the altitude from vertex A to side b.

Assuming the triangle is labeled in the standard way, where:

• Side a = BC (opposite vertex A),   
• Side b = AC (opposite vertex B),   
• Side c = AB (opposite vertex C),

then side $b = A C ,$ and the altitude from vertex A to side b (AC) would not make sense, since vertex A lies on side AC itself, making the altitude zero—this is a contradiction.

Therefore, we consider an alternative labeling that matches the question’s intent: if side b = BC, then the altitude from vertex A to side b (which is BC) is a meaningful and non-zero quantity.

To compute this, recall the formula for the area of a triangle as:

$$
\text { Area } = \frac {1}{2} \times \text { base } \times \text { height }.
$$

Given: Area = 84, Base = side b = 14. We solve for the height (altitude) h:

$$
8 4 = \frac {1}{2} \times 1 4 \times h \implies 8 4 = 7 h \implies h = \frac {8 4}{7} = 1 2.
$$

# Verbal CoT Response

The area of triangle ABC is 84 .

The altitude from vertex A to side b, interpreted as BC, is 12 .

# C.1.3 Example 3: Sequences & Series

# Prompt

Evaluate $\sum _ { n = 1 } ^ { \infty } { \frac { n ^ { 2 } } { 2 ^ { n } } } .$

# Abstract CoT

```xml
<beginabstract> <TOKEN_M> <TOKEN_C> <TOKEN_Q> <TOKEN_R> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_AM> <TOKEN_M> <TOKEN_R> <TOKEN_S> <TOKEN_C> <TOKEN_AD> <TOKEN_Q> <TOKEN_C> <TOKEN_BI> <TOKEN_BA> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_AD> <TOKEN_Q> <TOKEN_AT> <TOKEN_C> <TOKEN_M> <TOKEN_BD> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_BG> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_S> <TOKEN_C> <TOKEN_BA> <TOKEN_BK> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_BA> <TOKEN_BL> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_Q> <TOKEN_AD> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_BA> <TOKEN_AE> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_BH> <TOKEN_BA> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_M> <TOKEN_R> <TOKEN_BA> <TOKEN_C> <TOKEN_BF> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_S> <TOKEN_BA> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_AD> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_AD> <TOKEN_R> <TOKEN_C> <TOKEN_BA> <TOKEN_BD> <TOKEN_Q> <TOKEN_C> <endabstract> 
```

# Abstract CoT Response

Using the generating function identity ∑ $\sum _ { n = 0 } ^ { \infty } n ^ { 2 } r ^ { n } = { \frac { r ( 1 + r ) } { ( 1 - r ) ^ { 3 } } }$ n 2 r n evaluated at $\begin{array} { r } { r = \frac { 1 } { 2 } . } \end{array}$ , we obtain:

$$
\sum_ {n = 1} ^ {\infty} \frac {n ^ {2}}{2 ^ {n}} = \frac {\frac {1}{2} \cdot \frac {3}{2}}{\left(\frac {1}{2}\right) ^ {3}} = \boxed {6}.
$$

# Prompt

Evaluate $\sum _ { n = 1 } ^ { \infty } { \frac { n ^ { 2 } } { 2 ^ { n } } } .$ -1

# Verbal CoT

To evaluate the infinite series $\sum _ { n = 1 } ^ { \infty } { \frac { n ^ { 2 } } { 2 ^ { n } } } ,$ n 2 we recognize that this is a weighted sum where both the numerator and denominator are functions of n, with the exponential decay $2 ^ { n }$ in the denominator. This type of series is well-suited for analysis using generating functions and differentiation techniques.

Step 1: Start with the Basic Generating Function. We recall the standard geometric series:

$$
S = \sum_ {n = 0} ^ {\infty} r ^ {n} = \frac {1}{1 - r}, \quad \text { for } | r | <   1.
$$

Differentiating both sides with respect to r, we get:

$$
\frac {d}{d r} S = \sum_ {n = 0} ^ {\infty} n r ^ {n - 1} = \frac {1}{(1 - r) ^ {2}}.
$$

Multiplying both sides by r, we obtain:

$$
\sum_ {n = 0} ^ {\infty} n r ^ {n} = \frac {r}{(1 - r) ^ {2}}.
$$

Now we take the derivative of this expression again with respect to $r ,$ to obtain the generating function for $n ^ { 2 } r ^ { n } ;$ :

$$
\frac {d}{d r} \left(\sum_ {n = 0} ^ {\infty} n r ^ {n}\right) = \sum_ {n = 0} ^ {\infty} n ^ {2} r ^ {n - 1} = \frac {d}{d r} \left(\frac {r}{(1 - r) ^ {2}}\right).
$$

We now compute the right-hand side:

$$
\frac {d}{d r} \left(\frac {r}{(1 - r) ^ {2}}\right) = \frac {(1 - r) ^ {2} \cdot 1 + r \cdot 2 (1 - r)}{(1 - r) ^ {4}} = \frac {(1 - r) ^ {2} + 2 r (1 - r)}{(1 - r) ^ {4}}.
$$

Simplify the numerator:

$$
(1 - r) ^ {2} + 2 r (1 - r) = 1 - 2 r + r ^ {2} + 2 r - 2 r ^ {2} = 1 - r ^ {2}.
$$

So, the derivative becomes:

$$
\sum_ {n = 0} ^ {\infty} n ^ {2} r ^ {n - 1} = \frac {1 - r ^ {2}}{(1 - r) ^ {4}} = \frac {1 + r}{(1 - r) ^ {3}}.
$$

Multiplying through by r to adjust the exponent:

$$
\sum_ {n = 0} ^ {\infty} n ^ {2} r ^ {n} = \frac {r (1 + r)}{(1 - r) ^ {3}}.
$$

Thus, we obtain the well-known closed-form generating function $\sum _ { n = 0 } ^ { \infty } n ^ { 2 } r ^ { n } = { \frac { r ( 1 + r ) } { ( 1 - r ) ^ { 3 } } } .$

Step 2: Evaluate the Series for $\begin{array} { r } { r = \frac { 1 } { 2 } . } \end{array}$ Now plug in $\begin{array} { r } { r = { \frac { 1 } { 2 } } } \end{array}$ into our closed-form expression:

$$
\sum_ {n = 0} ^ {\infty} n ^ {2} \left(\frac {1}{2}\right) ^ {n} = \frac {\frac {1}{2} \left(1 + \frac {1}{2}\right)}{\left(1 - \frac {1}{2}\right) ^ {3}} = \frac {\frac {1}{2} \cdot \frac {3}{2}}{\left(\frac {1}{2}\right) ^ {3}} = \frac {\frac {3}{4}}{\frac {1}{8}} = 6.
$$

Note that the original series starts at n = 1, and the term for n = 0 is zero $( 0 ^ { 2 } / 2 ^ { 0 } = 0 ) ,$ , so:

$$
\sum_ {n = 1} ^ {\infty} \frac {n ^ {2}}{2 ^ {n}} = \sum_ {n = 0} ^ {\infty} \frac {n ^ {2}}{2 ^ {n}} = 6.
$$

Step 3: Alternative Verification Using Summation by Parts. We can alternatively express $n ^ { 2 }$ as n(n − 1) + n:

$$
\sum_ {n = 1} ^ {\infty} \frac {n ^ {2}}{2 ^ {n}} = \sum_ {n = 1} ^ {\infty} \frac {n (n - 1)}{2 ^ {n}} + \sum_ {n = 1} ^ {\infty} \frac {n}{2 ^ {n}}.
$$

We already know from earlier that $\sum _ { n = 1 } ^ { \infty } { \frac { n } { 2 ^ { n } } } = 2 \operatorname { a n d } \sum _ { n = 1 } ^ { \infty } { \frac { n ( n - 1 ) } { 2 ^ { n } } } = 4 .$ = 4. Adding both parts:

$$
2 + 4 = 6.
$$

Thus, we again arrive at the same result.

Step 4: Numerical Partial Sums Approximation. To support our analytical result, we can also compute partial sums of the series:

$$
\sum_ {n = 1} ^ {2 0} \frac {n ^ {2}}{2 ^ {n}} \approx 5. 9 9 9 6.
$$

Since the terms decay exponentially, the convergence is rapid, and the partial sum approaches 6 closely, reinforcing the analytical result.

# Verbal CoT Response

Through multiple rigorous and independent approaches—including generating functions, summation techniques, and numerical approximations—we consistently find that the value of the infinite series

$$
\sum_ {n = 1} ^ {\infty} \frac {n ^ {2}}{2 ^ {n}}
$$

is:

6

# C.1.4 Example 4: Probability

# Prompt

A fair eight-sided die is rolled repeatedly until every face has appeared at least once. What is the expected total number of rolls?

# Abstract CoT

```txt
<beginabstract> <TOKEN_C> <TOKEN_M> <TOKEN_Q> <TOKEN_R> <TOKEN_BA> <TOKEN_AD> <TOKEN_S> <TOKEN_C> <TOKEN_AU> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_BA> <TOKEN_C> <TOKEN_BJ> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_S> <TOKEN_AD> <TOKEN_C> <TOKEN_M> <TOKEN_BA> <TOKEN_AX> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_BD> <TOKEN_M> <TOKEN_R> <TOKEN_BA> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_S> <TOKEN_C> <TOKEN_BF> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_Q> <TOKEN_BA> <TOKEN_AD> <TOKEN_M> <TOKEN_C> <TOKEN_R> <TOKEN_BH> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_BA> <TOKEN_M> <TOKEN_R> <TOKEN_S> <TOKEN_C> <TOKEN_Q> <TOKEN_AD> <TOKEN_BL>
```

```xml
<TOKEN_C> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_BA> <TOKEN_AD> <TOKEN_AJ> <TOKEN_M> <TOKEN_R> <TOKEN_C> <TOKEN_S> <TOKEN_Q> <TOKEN_AD> <TOKEN_C> <TOKEN_BE> <TOKEN_BA> <TOKEN_M> <TOKEN_R> <TOKEN_Q> <TOKEN_C> <TOKEN_AD> <TOKEN_M> <TOKEN_BA> <TOKEN_C> <TOKEN_R> <TOKEN_BG> <TOKEN_Q> <endabstract> 
```

# Abstract CoT Response

By the coupon collector formula $E ( n ) = n \cdot H _ { n }$ with $n = 8$ and $\begin{array} { r } { H _ { 8 } = \frac { 7 6 1 } { 2 8 0 } . } \end{array}$ , the expected number of rolls to see all eight faces is:

$$
\boxed {\frac {7 6 1}{3 5}} \approx 2 1. 7 4.
$$

# Prompt

A fair eight-sided die is rolled repeatedly until every face has appeared at least once. What is the expected total number of rolls?

# Verbal CoT

To determine the expected total number of rolls required to roll a fair eight-sided die until all eight faces have appeared at least once, we approach this problem using the coupon collector problem, a well-known stochastic model in probability theory.

Problem Understanding. We are rolling a fair eight-sided die repeatedly, and we want to know the expected number of rolls required to observe all eight sides. Each roll independently produces one of the eight faces, each with equal probability $( \mathrm { i . e . , } \frac { 1 } { 8 } )$ . We want to find the expected value of the number of rolls until all outcomes have been observed. This is a direct application of the coupon collector problem with $n = 8 .$

Modeling the Process. Let us define the expected number of rolls needed to observe all n distinct outcomes as $E ( n )$ . In general, the formula for this expectation is:

$$
E (n) = n \cdot H _ {n}
$$

where $H _ { n } = 1 + { \frac { 1 } { 2 } } + { \frac { 1 } { 3 } } + \cdot \cdot \cdot + { \frac { 1 } { n } }$ is the nth harmonic number. For $n = 8 ,$ this becomes:

$$
E (8) = 8 \left(1 + \frac {1}{2} + \frac {1}{3} + \frac {1}{4} + \frac {1}{5} + \frac {1}{6} + \frac {1}{7} + \frac {1}{8}\right).
$$

Computing the Harmonic Number. We compute $H _ { 8 }$ by summing the reciprocals:

$$
H _ {8} = 1 + \frac {1}{2} + \frac {1}{3} + \frac {1}{4} + \frac {1}{5} + \frac {1}{6} + \frac {1}{7} + \frac {1}{8}.
$$

To compute this exactly, we find a common denominator. The least common multiple of the denominators from 1 to 8 is 840. Converting each term:

$$
\begin{array}{r l r l} 1 & = \frac {8 4 0}{8 4 0}, & \frac {1}{2} & = \frac {4 2 0}{8 4 0}, \\ \frac {1}{3} & = \frac {2 8 0}{8 4 0}, & \frac {1}{4} & = \frac {2 1 0}{8 4 0}, \\ \frac {1}{5} & = \frac {1 6 8}{8 4 0}, & \frac {1}{6} & = \frac {1 4 0}{8 4 0}, \\ \frac {1}{7} & = \frac {1 2 0}{8 4 0}, & \frac {1}{8} & = \frac {1 0 5}{8 4 0}. \end{array}
$$

Adding the numerators:

$$
8 4 0 + 4 2 0 + 2 8 0 + 2 1 0 + 1 6 8 + 1 4 0 + 1 2 0 + 1 0 5 = 2 2 8 3.
$$

Thus:

$$
H _ {8} = \frac {2 2 8 3}{8 4 0}.
$$

Simplifying by dividing numerator and denominator by 3:

$$
H _ {8} = \frac {7 6 1}{2 8 0}.
$$

Final Computation. Now multiply by n = 8 to get the expected number of rolls:

$$
E (8) = 8 \cdot \frac {7 6 1}{2 8 0} = \frac {6 0 8 8}{2 8 0}.
$$

Simplify the fraction by dividing numerator and denominator by 8:

$$
\frac {6 0 8 8}{2 8 0} = \frac {7 6 1}{3 5}.
$$

Sanity check. 761/35 ≈ 21.743, which is reasonable for 8 coupons (the answer for 6 coupons is 14.7, and the harmonic series grows logarithmically, so we expect a moderate increase). ✓

# Verbal CoT Response

Through the application of the coupon collector model, harmonic numbers, and careful arithmetic, we have derived that the expected number of rolls required to see all eight faces of a fair eight-sided die is:

$$
\boxed {\frac {7 6 1}{3 5}} \approx 2 1. 7 4.
$$

# C.2 General Instruction-Following

# C.2.1 Example 1: Lifestyle Advice

# Prompt

I’m starting high school and I procrastinate a lot. Can you give me a simple plan to stop procrastinating that I can actually follow, even on busy weeks?

# Abstract CoT

```txt
<beginabstract> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_T> <TOKEN_C> <TOKEN_AE> <TOKEN_F> <TOKEN_L> <TOKEN_R> <TOKEN_T> <TOKEN_C> <TOKEN_F> <TOKEN_BA> <TOKEN_L> <TOKEN_T> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN 
```

# Abstract CoT Response

Here’s a realistic, low-effort system that works even on your craziest weeks.

The core idea: don’t try to “fix” procrastination—just make starting easier than avoiding. Every morning, write down one thing that matters most today. That’s your anchor task. Before anything else, spend 15 minutes on it. Not an hour, not “until it’s done”—just 15 minutes. Most days, you’ll keep going once you’ve started. On bad days, you still moved the needle.

For everything else: if it takes under two minutes, do it now. If it feels too big, shrink it (“study for the test” becomes “re-read one page of notes”). Set a 30–60 minute block each day where your phone is out of reach—this is your focus window. On busy weeks, cut it to 15 minutes. That still counts.

The secret nobody tells you: you’ll still procrastinate sometimes. That’s fine. Don’t beat yourself up about it—guilt just makes the cycle worse. Just reset and pick it up tomorrow. Consistency over time beats perfection on any single day.

# Prompt

I’m starting high school and I procrastinate a lot. Can you give me a simple plan to stop procrastinating that I can actually follow, even on busy weeks?

# Verbal CoT

Starting high school is a big transition, and it’s completely normal to feel overwhelmed, especially when you’re trying to manage new responsibilities, social dynamics, and academic expectations. Procrastination often stems from a mix of factors: fear of failure, perfectionism, feeling overwhelmed by tasks, or simply not knowing where to start. The key to overcoming procrastination isn’t about eliminating it entirely (which is impossible) but about managing it through intentional habits and mindset shifts. The goal is to create a plan that’s flexible, simple, and adaptable to even the busiest weeks. Let’s break this down step by step.

First, you need to understand why you procrastinate. Are you avoiding tasks because they feel too hard? Do you fear that your work won’t be perfect? Are you overwhelmed by the sheer volume of things to do? Once you identify the root causes, you can tailor your strategy. But even if you’re unsure, starting with small, actionable steps will help you build momentum. The plan needs to be simple, relatable, and non-judgmental—because if it feels like a burden, you’ll be less likely to stick with it.

The most effective anti-procrastination strategies often involve breaking tasks into smaller parts, creating structure, and using time management techniques like the Pomodoro Technique or time blocking. However, these methods can feel overwhelming if you’re not used to them. The solution is to start gradually and pair each habit with a specific, low-stakes goal. For example, instead of trying to “organize your entire schedule,” begin with one small task, like setting a daily 15-minute goal to plan your homework.

Another critical factor is self-compassion. Procrastination is often linked to perfectionism or self-criticism. If you’re too hard on yourself for not completing tasks, you’re more likely to procrastinate again. The plan must include a way to reframe setbacks as learning opportunities rather than failures.

Finally, the plan needs to account for real-life interruptions and busy weeks. High school can be unpredictable, so your strategy should allow for flexibility. For instance, if a task takes longer than expected, you shouldn’t feel guilty—adjust your schedule and move forward.

# Verbal CoT Response

Starting high school can be exciting, but procrastination can feel overwhelming. Here’s a simple, flexible plan to help you manage your time and stay on track:

1. Start Small — The 2-Minute Rule: If a task takes less than 2 minutes, do it immediately (e.g., answer an email, organize your desk). This prevents small tasks from piling up.   
2. Prioritize with “Most Important Task First” (MIT): Every day, identify one task that is the most important (e.g., finishing a big project, studying for a test). Do this task first, even if it is short.   
3. Break Tasks into Smaller Steps: If a task feels too big, split it into tiny steps (e.g., “Write a 2-page essay” → “Outline 1 paragraph today”). Check off each step as you go.   
4. Use the 15-Minute Rule: If you are stuck, promise yourself: “I’ll work on this for 15 minutes. If I still don’t want to, I’ll stop.” This tricks your brain into starting — and often you will keep going!   
5. Schedule Daily “Focus Time”: Block 30–60 minutes each day for focused work (e.g., homework, studying). If you are busy, shorten the time or do it in chunks.

You’ve got this! Start with one or two strategies, and adjust as you go. Over time, you will build habits that make high school manageable and even enjoyable!

# C.2.2 Example 2: Workplace Communications

# Prompt

A colleague of mine frequently interrupts me mid-sentence during team meetings. I want to address it directly but without damaging the relationship. Give me a short script I can actually use.

# Abstract CoT

```xml
<beginabstract> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_BA> <TOKEN_T> <TOKEN_L> <TOKEN_AE> <TOKEN_F> <TOKEN_C> <TOKEN_Q> <TOKEN_T> <TOKEN_L> <TOKEN_F> <TOKEN_BB> <TOKEN_T> <TOKEN_AD> <TOKEN_C> <TOKEN_L> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_AQ> <TOKEN_L> <TOKEN_BC> <TOKEN_F> <TOKEN_C> <TOKEN_AD> <TOKEN_T> <TOKEN_L> <TOKEN_F> <TOKEN_C> <TOKEN_BD> <TOKEN_S> <TOKEN_T> <TOKEN_BA> <TOKEN_C> <TOKEN_L> <TOKEN_BE> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_AE> <TOKEN_L> <TOKEN_F> <TOKEN_AD> <TOKEN_BG> <TOKEN_T> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_BH> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_BI> <TOKEN_T> <TOKEN_L> <TOKEN_F> <TOKEN_BA> <TOKEN_BJ> <TOKEN_C> <TOKEN_T> <TOKEN_W> <TOKEN_L> <TOKEN_F> <TOKEN_AD> <TOKEN_C> <TOKEN_T> <TOKEN_L> <TOKEN_F> <TOKEN_C> <endabstract> 
```

# Abstract CoT Response

[One-on-one, relaxed setting]

“Hey [Name], I wanted to bring up something small—during the brainstorming session last week, I noticed I got cut off mid-thought a couple of times. I know you’re really engaged and eager to jump in, which I genuinely appreciate. But when I lose my train of thought, it’s harder for me to contribute effectively. Could we try letting each other finish before responding? And honestly, if I ever do the same to you, please call me out—I want this to go both ways.”

[Pause, then warmly]

“I really value how much energy you bring to our meetings—that’s what makes them work.”

# Prompt

A colleague of mine frequently interrupts me mid-sentence during team meetings. I want to address it directly but without damaging the relationship. Give me a short script I can actually use.

# Verbal CoT

This is a classic example of a nuanced communication challenge—balancing honesty with empathy, directness with diplomacy. The colleague’s interruption isn’t necessarily malicious; it could be a habit, a sign of eagerness to contribute, or even a lack of awareness about how their behavior affects others. The key is to address it without framing it as a personal attack. The stakes are high: if handled poorly, this can escalate into resentment or defensiveness, creating a rift in a professional relationship. But if approached with care, it can become an opportunity to model mutual respect and improve team dynamics.

Let’s break down the elements of this scenario. First, the context—team meetings are collaborative spaces where clarity and inclusion matter. When someone interrupts, it disrupts the flow of ideas and can leave others feeling unheard. The colleague might not realize they’re doing it, or they might assume their input is urgent. Either way, interrupting mid-sentence can undermine the meeting’s purpose. The challenge is to redirect that behavior without making the colleague feel criticized.

Now, the tone needs to be collaborative. Starting with a complaint (“You’re always cutting me off”) immediately puts the other person on the defensive. Instead, framing the issue as a shared goal—like “I want to make sure we’re all heard” or “I need to finish my thoughts to make sure we’re aligned”—shifts the focus from blame to partnership. It’s not about pointing fingers; it’s about ensuring the team functions smoothly.

The setting is critical. Public confrontation risks embarrassment or defensiveness. A private, one-on-one conversation allows for a more thoughtful exchange without putting the colleague on the spot. Timing matters too—addressing it immediately after an interruption might feel accusatory, but a calm, separate moment gives both people space to reflect.

The language needs to be constructive. Using “I” statements (e.g., “I find it hard to finish my thoughts when interrupted”) avoids sounding accusatory. Specificity is key too: referencing a recent instance (“Last week in the brainstorming session”) grounds the feedback in reality rather than vague frustration. It also shows you’ve paid attention, which builds trust.

Charitable framing is another layer—acknowledging that the colleague likely doesn’t intend to be dismissive helps them see the issue as a shared challenge. Ending with a reciprocity offer (“Would you let me know if you feel like I’m interrupting you?”) turns the conversation into a mutual check-in, reinforcing collaboration.

The script needs to be concise but meaningful. It should feel natural, not rehearsed. The three beats—open (acknowledge the moment and low stakes), deliver (specific observation + impact + framing), close (clear ask + reciprocity)—create a rhythm that guides the conversation without forcing it. The goal is not to “win” the conversation but to create a space where both people feel heard and respected.

So, the script must balance clarity with care, specificity with simplicity, and directness with diplomacy. It’s not about fixing the colleague’s behavior in a single interaction but planting the seed of awareness and mutual accountability. The more the colleague feels seen and respected, the more likely they’ll adjust their behavior.

# Verbal CoT Response

[Private, calm tone]

“Hey [Name], just wanted to check in—was there a moment earlier when you interrupted me mid-sentence? I noticed it happened a couple of times during the brainstorming session last week. I know you’re passionate about contributing, and I really value your input, but it’s hard for me to finish my thoughts when I’m cut off. I don’t want to assume you’re dismissive—maybe it’s just a habit or a natural way you communicate. If we could both wait for each other to finish speaking, I think it’d make our discussions even more productive. Would you be open to giving me a heads-up if you ever feel like I’m interrupting you? It’s a small adjustment, but I think it’d help us both feel more heard.”

[Pause, then smile]

“Thanks for being so engaged—I think that’s exactly what makes our meetings work.”

# C.2.3 Example 3: Technical Explanation

# Prompt

Explain how public-key cryptography works to someone who understands basic algebra but has no computer science background.

# Abstract CoT

```xml
<beginabstract> <TOKEN_T> <TOKEN_C> <TOKEN_F> <TOKEN_L> <TOKEN_AD> <TOKEN_AE> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_W> <TOKEN_T> <TOKEN_F> <TOKEN_BA> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_BC> <TOKEN_F> <TOKEN_AD> <TOKEN_C> <TOKEN_L> <TOKEN_T> 
```

```xml
<TOKEN_F> <TOKEN_AR> <TOKEN_L> <TOKEN_BD> <TOKEN_T> <TOKEN_C> <TOKEN_F> <TOKEN_L> <TOKEN_C> <TOKEN_BE> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_AE> <TOKEN_L> <TOKEN_F> <TOKEN_T> <TOKEN_BG> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_BH> <TOKEN_AD> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_BI> <TOKEN_W> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_AE> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_BJ> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_T> <TOKEN_F> <TOKEN_C> <TOKEN_W> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_BK> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_AE> <TOKEN_F> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_F> <endabstract> 
```

# Abstract CoT Response

Public-key cryptography lets two people exchange secrets over a completely open channel—no pre-shared password required. The core idea is a pair of mathematically linked keys: one public, one private.

The Mailbox Analogy. Picture an open mailbox with a narrow slot. Anyone walking by can drop a letter in (that’s the public key), but only you have the key to open the door and read what’s inside (that’s the private key). You publish the slot; you guard the key.

Encryption in Practice. When Alice wants to message Bob privately, she encrypts it with Bob’s public key. The result is gibberish to everyone—including Alice herself. Only Bob’s private key can reverse the scramble. Even if an attacker captures every byte in transit, they learn nothing without the private key.

Signatures: Authentication in Reverse. The same key pair works the other way around. Bob can “sign” a document with his private key, producing a tag that anyone can verify using his public key. A valid signature proves two things at once: the message came from Bob, and nobody altered it along the way.

Why It Holds Up. Security comes from a mathematical one-way street. Multiplying two large primes is trivial; factoring their product back into primes is, for numbers of practical size, computationally infeasible. Current estimates suggest that breaking a standard 2048-bit key by brute-force factoring would take billions of years.

In short: one key locks, the other unlocks; one key signs, the other verifies. The math is easy forward, impossible backward—and that asymmetry is the entire foundation.

# Prompt

# Explain how public-key cryptography works to someone who understands basic algebra but has no computer science background.

# Verbal CoT

Alright, so I need to explain public-key cryptography to someone who knows basic algebra but isn’t familiar with computer science. Let’s start by thinking about the problem: How do two people communicate securely without sharing a secret key beforehand? In traditional methods, like symmetric encryption, both parties need to agree on a shared secret key, which is risky if someone intercepts it. Public-key cryptography solves this by using two keys—a public one and a private one—linked mathematically. But how to make this clear without jargon?

Maybe start with an analogy. Imagine a lock and key. If someone has the public key (the lock), they can lock a message, but only the private key (the key) can open it. But wait, that’s one part of the story. Public-key systems also allow for digital signatures: the private key can create a “signature” that the public key can verify. That ensures authenticity, not just secrecy.

Now, the math. Public-key relies on mathematical problems that are easy to compute in one direction but hard to reverse. For example, multiplying two large prime numbers is straightforward, but factoring a huge number back into primes is extremely difficult. This is the core of RSA encryption. Let’s break it down step by step.

First, create a public key: take two large primes, multiply them to get a modulus (say, N), then choose an exponent (e) that’s coprime to $( p - 1 ) ( q - \mathsf { \bar { 1 } } )$ . The public key is $( N , e )$ . The private key is derived from the primes, usually an exponent (d) such that d · $e \equiv { \dot { 1 } }$ (mod φ(N)). The security comes from the difficulty of factoring N into p and q.

But how to explain this without getting bogged down in equations? Let’s use a simpler example. Suppose $N = 1 5$ (from primes 3 and 5), and $e = 7 .$ The public key is (15, 7). To encrypt a message, say $^ { \prime \prime } 2 , ^ { \prime \prime }$ you compute $2 ^ { 7 }$ mod $1 5 = 1 2 8$ mod $1 5 = 8 .$ . To decrypt, you use $d = 7$ (since $7 \times 7$ mod $8 = 1 )$ , so $8 ^ { 7 }$ mod $1 5 = 2 0 9 7 1 5 2$ mod $1 5 = 2 .$ . The math works here, but in reality, primes are huge (like 100 digits), making factoring impractical.

Digital signatures are another layer. If Bob wants to sign a message, he uses his private key to create a signature, and others can verify it with his public key. This proves the message came from Bob and hasn’t been altered.

But why is this secure? Because even if someone knows the public key $( N , e ) ,$ , factoring N requires finding the primes p and q, which is computationally infeasible for large N. This makes public-key cryptography reliable for secure communication and authentication.

Now, I need to structure this into a clear, step-by-step explanation, avoiding technical terms, using analogies, and ensuring the key points (asymmetric keys, one-way functions with trapdoors, encryption/signature processes, and security based on hard math problems) are covered without overwhelming the reader.

# Verbal CoT Response

Public-key cryptography is a method to securely exchange information over a public channel without needing to share a secret key beforehand. It uses two mathematically linked keys: a public key and a private key. Here’s how it works:

The Key Pair. Think of the public key as a lock and the private key as the unique key that fits it. The public key is shared openly with everyone, while the private key is kept secret by the owner (like a treasure map only you have).

Encrypting a Message. If Alice wants to send a secret message to Bob, she uses Bob’s public key to encrypt the message. This is like locking the message in a box with Bob’s lock. Only Bob’s private key can open this box. Even if someone intercepts the encrypted message, they can’t read it without Bob’s private key.

Decrypting the Message. Once Bob receives the encrypted message, he uses his private key to unlock it. This is like using the key to open the lock and reveal the original message. The math behind this relies on a tricky problem: multiplying two large prime numbers is easy, but reversing the process (factoring a huge number back into primes) is extremely hard. This ensures the private key remains secure.

Digital Signatures. Public-key cryptography also allows for digital signatures. If Bob wants to verify the authenticity of a message, he uses his private key to create a unique “signature” for the message. Anyone with Bob’s public key can check this signature to confirm it was indeed sent by Bob and hasn’t been altered. This acts like a digital fingerprint.

Why It’s Secure. The security hinges on a mathematical challenge. While it’s easy to multiply two large primes, factoring a huge number (like the modulus N in the example) back into its prime components is computationally impossible with current technology. This makes it nearly impossible for anyone to derive the private key from the public key, even with powerful computers.

In Summary. Public-key cryptography uses a pair of keys (public and private) to securely encrypt messages and verify identities. The public key is like a lock, the private key is the key. The system relies on mathematical problems that are easy to solve in one direction but nearly impossible to reverse, ensuring your secrets stay safe and your messages are authentic.

# C.2.4 Example 4: Social Communication

# Prompt

I forgot my friend’s birthday yesterday. Help me write a heartfelt but not overly dramatic apology text.

# Abstract CoT

```xml
<beginabstract> <TOKEN_F> <TOKEN_C> <TOKEN_T> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_BA> <TOKEN_T> <TOKEN_C> <TOKEN_L> <TOKEN_AE> <TOKEN_F> <TOKEN_T> <TOKEN_R> <TOKEN_C> <TOKEN_L> <TOKEN_F> <TOKEN_T> <TOKEN_T> <TOKEN_BB> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_L> <TOKEN_BC> <TOKEN_AE> <TOKEN_F> <TOKEN_T> <TOKEN_AD> <TOKEN_C> <TOKEN_L> <TOKEN_BD> <TOKEN_F> <TOKEN_S> <TOKEN_T> <TOKEN_BA> <TOKEN_C> <TOKEN_L> <TOKEN_F> <TOKEN_T> <TOKEN_C> <TOKEN_BE> <TOKEN_AE> <TOKEN_F> <TOKEN_T> <TOKEN_W> <TOKEN_BF> <TOKEN_C> <TOKEN_L> <TOKEN_T> <TOKEN_F> <TOKEN_L> <TOKEN_BH> <TOKEN_C> <TOKEN_T> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_BI> <TOKEN_L> <TOKEN_T> <TOKEN_BA> <TOKEN_BJ> <TOKEN_F> <TOKEN_T> <TOKEN_W> <TOKEN_C> <TOKEN_L> <TOKEN_AD> <TOKEN_F> <TOKEN_C> <TOKEN_T> <TOKEN_L> <TOKEN_F> <endabstract> 
```

# Abstract CoT Response

Hey [Friend’s Name], I’m so sorry—I completely blanked on your birthday and I feel awful about it. No excuses, I just dropped the ball, and you deserved better than that.

You’re one of the most important people in my life and I hate that I made you feel otherwise, even for a second. You’ve always been there for me, and the fact that I let your day slip by without even a text doesn’t reflect how much I value you. I really am sorry.

I’d love to make it up to you—can I take you out for [coffee/dinner/your favourite thing] this week to properly celebrate? I want to hear all about your birthday and give you the celebration you actually deserve.

Happy belated birthday—you mean a lot to me and I’m really glad you’re my friend.

# Prompt

I forgot my friend’s birthday yesterday. Help me write a heartfelt but not overly dramatic apology text.

# Verbal CoT

When crafting an apology for forgetting a friend’s birthday, the goal is to balance sincerity with humility, avoiding both insincerity and over-the-top theatrics. The key is to acknowledge the mistake without defensiveness, express genuine remorse, and reaffirm the value of the friendship. Let’s break this down:

Start with a clear, direct apology. A vague or passive apology (“I’m sorry if you’re upset”) might feel dismissive. Instead, take ownership of the mistake immediately. This shows accountability.

Acknowledge the impact of the mistake. It’s important to validate the friend’s feelings without making them feel like the error was intentional. Phrases like “I completely understand if you’re upset” or “I know how much this means to you” can help bridge the gap between your actions and their emotions.

Explain the mistake briefly (if needed). The user might want to add context—e.g., “I’ve been swamped with work” or “I’ve been juggling a lot lately.” However, this should be done sparingly. Over-explaining can shift the focus to your excuses rather than their feelings.

Reaffirm the significance of the friendship. Emphasize why the friend matters to you. This could include specific memories, shared values, or qualities the friend embodies. For example, “You’ve always been there for me through [specific event], and I value that deeply.”

Offer a gesture to make amends. A thoughtful plan to compensate—like a surprise celebration, a gift, or a dedicated time to catch up—shows you’re taking responsibility. Avoid grandiose gestures; instead, focus on sincerity.

Close with warmth and openness. Invite them to share their feelings or let you know how you can make things right. Ending with a lighthearted or affectionate remark can soften the tone.

Now, let’s piece this into a cohesive message:

# Verbal CoT Response

Hey [Friend’s Name],

I’ve been doing a lot of reflecting today, and I wanted to take a moment to sincerely apologize for forgetting your birthday. I know how much this day means to you, and I’m truly sorry I missed the chance to celebrate you properly. I completely understand if you’re upset—I know how much thought and effort goes into birthdays, and I feel awful for not even realizing it was coming.

Honestly, I’ve been so caught up in [briefly mention a reason, e.g., “work deadlines” or “personal obligations”] that I completely overlooked the date. But I’m not excusing my mistake—I know it’s not an excuse. You’re someone who’s always been there for me, and I take that for granted. You’ve made such a positive impact on my life, and I want to make sure you know how much you mean to me.

I’d really like to make it up to you. Whether it’s a surprise celebration, a thoughtful gift, or just a heartfelt conversation, I’m happy to do whatever makes you feel appreciated. If there’s anything specific you’d like, please let me know—I’m all ears.

I know words can’t fully undo this, but I hope you can forgive me. I value our friendship deeply, and I’d hate for this to strain anything between us. Let’s catch up soon—I’d love to hear your thoughts and maybe plan something special.

Thanks for being you, and for putting up with my occasional slip-ups.

Warmly,

[Your Name]