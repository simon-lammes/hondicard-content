# The learning path: from school maths to large language models

This file is the plan the decks follow. Read it before writing in a deck: it says what each deck has
to teach, in which order, and which notation every note uses. When a deck's scope changes, change it
here too.

**Who it is for.** Someone who last did maths at school and wants to explain how LLMs work, read
the papers, build a small GPT, and use LLMs well. Every deck assumes only the decks it requires, and
every note explains its solution step by step for a learner 1–3 layers of prerequisites behind (see
the house style in `AGENTS.md`).

**How it is wired.** Each deck lists the decks it requires in `prerequisites` (ids, with the deck's
name as a comment). Hondicard holds back a deck's new cards until the learner has passed those decks
(80 % of their Mastery cards learned) or skipped ahead. Inside a deck, new cards come Warm-up first,
then Core, then Mastery.

## The map

```
1 · Maths foundations
  Functions, exponents and logarithms
  ├─ Vectors and the dot product ─ Matrices
  ├─ Derivatives ─ Gradients and the chain rule (+ Vectors) ─ Optimization and gradient descent
  └─ Probability ─ Distributions, expectation and sampling ─ Surprise, entropy and cross-entropy

2 · Learning from data
  What it means to learn from data (Optimization, Distributions)
  └─ Linear models and softmax (+ Matrices, Information) ─ Neural networks
     └─ Backpropagation (+ Gradients) ─ Training deep networks

3 · From text to transformers
  Text as tokens ─ Embeddings (+ Matrices) ─ Language modeling (+ Linear models)
  └─ Before attention: recurrent networks (+ Neural networks) ─ Attention
     └─ The transformer block (+ Training deep networks) ─ GPT end to end

4 · Large language models
  GPT end to end ─ Pretraining ─ Scaling laws
                 │            └─ Instruction tuning and alignment ─ Evaluating LLMs
                 │                                               └─ Interpretability, limits and safety
                 └─ Inference and sampling ─ Prompting and in-context learning (+ Alignment)
                                          │  └─ Retrieval, tools and agents (+ Embeddings)
                                          └─ Making LLMs efficient (+ Scaling laws)
```

## Notation

Use these everywhere, and define each symbol again in the note that uses it.

| Thing | Written | Example |
| --- | --- | --- |
| Scalar (a single number) | lowercase italic | $x$, $a$, $\eta$ (learning rate) |
| Vector | lowercase bold | $\mathbf{x}$, $\mathbf{w}$, $\mathbf{q}$ |
| Matrix | uppercase | $W$, $X$, $Q$, $K$, $V$ |
| Entry of a vector / matrix | subscript | $x_i$, $W_{ij}$ |
| Dot product | centre dot | $\mathbf{a} \cdot \mathbf{b}$ |
| Length (norm) of a vector | double bars | $\lVert \mathbf{v} \rVert$ |
| Unit vector | hat, in the Vectors deck only; elsewhere say what a hat means | $\hat{\mathbf{v}}$ |
| Transpose | superscript $\top$ | $K^\top$ |
| Natural logarithm | $\ln$ in maths decks, $\log$ (= natural log) from deck 2 on, said so once per note | $\ln x$ |
| Exponential | $e^x$ or $\exp(x)$ | $\exp(z_i)$ |
| Derivative | $f'(x)$ or $\frac{df}{dx}$ | |
| Partial derivative / gradient | $\frac{\partial L}{\partial w}$, $\nabla L$ | |
| Probability | $P(\cdot)$, conditional $P(A \mid B)$ | $P(\text{rain} \mid \text{clouds})$ |
| Model's distribution | $p_\theta$ | $p_\theta(x_t \mid x_{<t})$ |
| Parameters | $\theta$ | |
| A trained policy and its reference (RLHF) | $p_\theta$, $p_{\text{ref}}$ (papers often write $\pi_\theta$; say so once) | |
| Loss | $L$ | |
| Expectation | $\mathbb{E}[X]$ | |
| Pre-activation, activation function | $z$, $\phi$ | $\mathbf{h} = \phi(W\mathbf{x} + \mathbf{b})$ |
| Temperature | $T$ | $\mathrm{softmax}(\mathbf{z} / T)$ |
| Number of tokens in a text | $n$ (some maths notes use $T$; never both in one note) | $\sum_{t=1}^{n}$ |
| Embedding table | $E$, shape $\lvert V \rvert \times d_{\text{model}}$; a lookup is one row, $\mathbf{x}^\top E$ for a one-hot $\mathbf{x}$ | |
| Recurrent network | hidden state $\mathbf{h}_t$, weights $W_h$, $W_x$, size $d_h$, elementwise product $\odot$ | $\mathbf{h}_t = \tanh(W_h \mathbf{h}_{t-1} + W_x \mathbf{x}_t)$ |
| Attention | weights $a_{ij}$ (row $i$ looks at column $j$), output projection $W_O$, value size $d_v$ | |
| Tensor shapes | code font, named axes | `(batch, seq, d_model)` |
| Model sizes | $d_{\text{model}}$, $d_k$, $n_{\text{heads}}$, $n_{\text{layers}}$, $\lvert V \rvert$ for vocabulary size (always with bars, so it never reads as the value matrix $V$) | |

## Shared topics

Some ideas recur on purpose; each deck takes its own angle and refers back to the others:

- **Vanishing gradients.** *Gradients* shows why a product of many factors below 1 shrinks;
  *Backpropagation* shows it happening through stacked sigmoids; *Training deep networks* owns the
  fixes (initialisation, ReLU-family activations, residual connections, normalisation, clipping).
- **Perplexity.** *Language modeling* owns it (exponentiated average loss); *Evaluating LLMs* refers
  back and adds what it cannot tell you.
- **Base models.** *Pretraining* owns "a base model continues text"; *Instruction tuning and
  alignment* refers back when it turns one into an assistant.
- **Compute.** $6ND$ for training and $2N$ per generated token: *Backpropagation* explains the
  factor of 3 between forward and backward, *Pretraining* and *Scaling laws* use the training
  figure, *Inference* the per-token one.
- **The KV cache.** *Attention* and *GPT end to end* introduce it, *Inference* owns its memory cost,
  *Making LLMs efficient* shrinks it (grouped-query attention, quantization).
- **Number formats.** fp32, bf16, fp16, int8, int4 and training memory per parameter live in
  *Making LLMs efficient*.
- **Softmax and cross-entropy.** *Surprise, entropy and cross-entropy* owns the loss;
  *Linear models and softmax* owns softmax, temperature and the classifier view; the LLM decks
  only refer back.

## What each deck covers

Each list is the deck's syllabus: one or more notes per item, across the three stages. "Mastery"
names what the deck's exam should test.

### 1 · Maths foundations

**Functions, exponents and logarithms** (`functions-and-exponents`)
- A function as a rule from input to output; notation $f(x)$; graphs.
- Powers: $a^n$, $a^0 = 1$, negative and fractional exponents, rules $a^m a^n = a^{m+n}$, $(a^m)^n$.
- The number $e$ and why it is natural (growth whose rate equals its size; compound interest).
- $e^x$: always positive, grows fast, $e^{a+b} = e^a e^b$.
- $\ln x$ as the inverse of $e^x$; $\ln(ab) = \ln a + \ln b$, $\ln(a/b)$, $\ln(a^n) = n \ln a$;
  $\ln 1 = 0$, logs of numbers below 1 are negative; logs in other bases.
- Why ML loves logs: products of many small probabilities underflow; logs make them sums.
- Sums with $\sum$ notation; products with $\prod$.
- Mastery: predict values without a calculator, rewrite products of probabilities as log-sums,
  spot why $\log 0$ is a problem.

**Vectors and the dot product** (`vectors`)
- A vector as a list of numbers; as a point and as an arrow; dimension.
- Adding vectors, scaling, the zero vector.
- Length (norm) via Pythagoras; unit vectors; normalising.
- Dot product: the computation, its geometric meaning ($\lVert a \rVert \lVert b \rVert \cos\theta$),
  sign tells alignment, zero means perpendicular.
- Cosine similarity; why the dot product is a similarity score.
- High-dimensional vectors (hundreds of numbers) and why intuition from 2D mostly carries over.
- Mastery: compute and interpret dot products, predict what scaling does to dot product vs cosine
  similarity, connect to "embeddings that point the same way mean similar things".

**Matrices** (`matrices`)
- A matrix as a table of numbers; shape rows × columns.
- Matrix–vector product as many dot products at once; as a transformation (rotate, stretch, project).
- Matrix–matrix product; shape rule $(m \times n)(n \times p) = (m \times p)$; not commutative.
- Transpose; identity matrix.
- A neural network layer as $W\mathbf{x} + \mathbf{b}$; batches as matrices.
- Mastery: shape questions, write a computation as a matrix product, count parameters of a layer.

**Derivatives** (`derivatives`)
- Rate of change and slope; derivative as the slope of the tangent; as "how much the output moves
  per tiny nudge of the input".
- Rules: constant, power, sum, constant factor, product, chain (single variable).
- Derivatives of $e^x$, $\ln x$, $x^n$.
- Minimum and maximum where the derivative is zero; sign of the derivative tells which way is
  downhill.
- Mastery: compute simple derivatives, use the derivative to decide which way to move to decrease a
  function, chain rule on compositions like $\ln(1 + e^x)$.

**Gradients and the chain rule** (`gradients`)
- Functions of many inputs; partial derivatives (hold the others fixed).
- The gradient vector; it points uphill, steepest ascent; its length is the steepness.
- Chain rule for compositions of many functions; as multiplying local rates along a path.
- Computation graphs (preview of backprop).
- Gradient of a dot product with respect to its weights.
- Mastery: compute small gradients, reason about the direction to move, multiply local derivatives
  along a chain.

**Probability** (`probability`)
- Outcomes, events, probabilities between 0 and 1 that sum to 1.
- Joint, marginal, conditional probability; independence.
- The chain rule of probability: $P(a, b, c) = P(a) P(b \mid a) P(c \mid a, b)$ (this IS how an LLM
  scores a sentence).
- Bayes' rule with a worked example.
- Mastery: compute conditionals from a table, factorise a sentence's probability token by token.

**Distributions, expectation and sampling** (`distributions`)
- Random variables; discrete distributions as tables; categorical distribution (a die, the next
  token).
- Expectation as a probability-weighted average; variance and standard deviation.
- Continuous distributions and densities; the uniform and the normal distribution; the bell curve
  and standard deviations.
- Sampling: drawing from a distribution; sampling vs taking the most likely; law of large numbers.
- Mastery: compute expectations, reason about what sampling vs argmax does, mean and spread of sums.

**Surprise, entropy and cross-entropy** (`information-theory`)
- Surprise $-\ln p$; why rare events carry more information; bits vs nats.
- Entropy as average surprise; uniform vs peaked distributions.
- Cross-entropy: average surprise when you expect $q$ but the world is $p$.
- KL divergence as the extra surprise; it is not symmetric; it is zero only when $p = q$.
- Cross-entropy loss with a one-hot target reduces to $-\log$ of the probability of the right
  answer; this is the LLM training loss.
- Mastery: compute entropies of small distributions, predict how loss changes when the model's
  probability for the right token changes, explain why minimising cross-entropy = maximising
  likelihood.

**Optimization and gradient descent** (`optimization`)
- A loss to minimise; parameters as a point on a landscape.
- Gradient descent update $\theta \leftarrow \theta - \eta \nabla L$; the learning rate and what too
  big and too small do.
- Local minima, saddle points, flat regions.
- Stochastic and mini-batch gradient descent; noise as a feature.
- Momentum; Adam (per-parameter step sizes) at the level of intuition and its update.
- Mastery: predict training behaviour from learning-rate choices, run one step of gradient descent
  by hand, explain why mini-batches.

### 2 · Learning from data

**What it means to learn from data** (`learning-from-data`): models as functions with parameters;
loss functions; training as optimisation; train / validation / test splits; overfitting and
underfitting; generalisation; bias–variance intuition; the "learned from data, not programmed"
shift. Mastery: diagnose over- and underfitting from loss curves.

**Linear models and softmax** (`linear-models`): linear regression and squared error; a classifier's
logits; the sigmoid and logistic regression; softmax over many classes (taught from zero, with a
step-by-step example); cross-entropy as the loss; softmax's shift invariance and temperature.
Mastery: compute softmax by hand, predict the effect of scaling and shifting logits, connect the
LLM's output layer to a softmax classifier over the vocabulary.

**Neural networks** (`neural-networks`): neuron as weighted sum plus non-linearity; activation
functions (ReLU, GELU, sigmoid, tanh) and why non-linearity matters (stacked linear layers collapse
into one); layers, width, depth; the MLP; universal approximation intuition; parameter counts.
Mastery: shapes and parameter counts of an MLP, why a network without activations is linear.

**Backpropagation** (`backpropagation`): computation graphs; forward pass, backward pass; local
gradients times upstream gradients; worked example on a tiny network; why it is efficient (one
backward pass for all parameters); automatic differentiation in PyTorch (`loss.backward()`).
Mastery: backprop through a two-node graph by hand, explain vanishing gradients through many
sigmoids.

**Training deep networks** (`training-deep-networks`): initialisation scale; vanishing and
exploding gradients and gradient clipping; normalisation (batch norm, layer norm); residual connections as a gradient
highway; regularisation (weight decay, dropout); batch size; learning-rate warm-up and decay; the
training loop in code. Mastery: predict the effect of removing residuals or warm-up, read
training-dynamics curves (a loss stuck on a plateau, a drop after a learning-rate cut).

### 3 · From text to transformers

**Text as tokens** (`tokens`): why text must become numbers; characters vs words vs subwords;
byte-pair encoding step by step; vocabulary size trade-offs; token ids; why LLMs struggle with
spelling, counting letters and arithmetic; tokens per word in different languages. Mastery: run
a BPE merge by hand, predict tokenisation quirks.

**Embeddings** (`embeddings`): one-hot vectors and why they are useless for similarity; an
embedding table as a learned lookup; embedding dimension; similar meanings, nearby vectors;
directions that carry meaning (king − man + woman, with its caveats); embedding = a matrix
row = one-hot times matrix. Mastery: shapes of the embedding table, connect lookup to matrix
multiplication.

**Language modeling** (`language-modeling`): a language model as a probability distribution over
text; the autoregressive factorisation with the chain rule of probability; next-token prediction
as classification over the vocabulary; n-gram models and their limits; training with
cross-entropy on shifted text (teacher forcing); perplexity as exponentiated loss. Mastery: compute
a sentence's probability, convert between loss and perplexity, explain why next-token prediction
needs knowledge.

**Before attention: recurrent networks** (`sequence-models`): processing a sequence step by step;
the hidden state as memory; the fixed-size bottleneck; vanishing gradients over long sequences;
LSTMs and gates at intuition level; sequential computation that cannot be parallelised;
encoder–decoder translation and the motivation for attention. Mastery: why RNNs forget, why
training is slow.

**Attention** (`attention`): the idea of looking back at every position; queries, keys and values
with an analogy and its limits; attention scores as dot products; softmax over scores; weighted sum
of values; the full formula $\mathrm{softmax}(QK^\top / \sqrt{d_k})V$ derived step by step with tiny
numbers; why divide by $\sqrt{d_k}$; causal masking; multi-head attention; the cost quadratic in
sequence length. Mastery: shapes of every matrix, predict effects of masking and scaling, code a
single attention head in NumPy.

**The transformer block** (`transformer-block`): attention mixes information between positions, the
MLP processes each position; residual stream as a shared workspace; layer normalisation (pre-norm);
positional information (sinusoidal, learned, RoPE at intuition level); stacking blocks. Mastery:
the data flow through one block, what breaks without positions, parameter count of a block.

**GPT end to end** (`gpt`): token ids to embeddings, plus positions, $n_{\text{layers}}$ blocks,
final norm, unembedding to logits, softmax; weight tying; the shape at every step; the causal mask
making every position a training example; the training loop; generating text one token at a time;
counting parameters for a GPT-2-sized model. Mastery: shapes and parameter counts, a minimal
PyTorch forward pass, why one forward pass trains on every position.

### 4 · Large language models

**Pretraining** (`pretraining`): web-scale data and its cleaning; deduplication; the objective is
still next-token prediction; tokens seen, compute in FLOPs ($\approx 6ND$); what models pick up
(grammar, facts, reasoning patterns); base models complete text rather than follow instructions.

**Scaling laws** (`scaling-laws`): loss falls as a power law in parameters, data and compute;
compute-optimal training (Chinchilla: roughly 20 tokens per parameter); overtraining small models
for cheaper inference; emergent abilities and the debate around them.

**Instruction tuning and alignment** (`post-training`): supervised fine-tuning on demonstrations;
chat templates and special tokens; reward models from human preferences; RLHF with a KL penalty to
the reference model; DPO; RL on verifiable rewards and reasoning models; side effects (sycophancy,
over-refusal, reward hacking).

**Inference and sampling** (`inference`): greedy decoding, sampling, temperature, top-k, top-p;
repetition; the KV cache and why it helps; prefill vs decode; memory bandwidth bottleneck; context
window limits; speculative decoding; batching.

**Prompting and in-context learning** (`prompting`): prompts as conditioning; zero- and few-shot;
in-context learning without weight updates; chain of thought and why it helps (more computation,
intermediate tokens); system prompts; structured output; prompt injection.

**Retrieval, tools and agents** (`retrieval-and-tools`): embedding models for search; vector search;
retrieval-augmented generation end to end; chunking; tool calling as generated structured text; the
agent loop (think, act, observe); failure modes.

**Making LLMs efficient** (`efficient-llms`): quantization (int8, 4-bit) and its trade-offs; LoRA
and parameter-efficient fine-tuning; mixture of experts; FlashAttention (same maths, better memory
use); grouped-query attention (GQA) and KV-cache shrinking; distillation; long-context tricks.

**Evaluating LLMs** (`evaluation`): benchmarks and what they measure; held-out data and
contamination; perplexity vs task metrics; human evaluation and preference arenas; LLM-as-judge and
its biases; evaluating your own application.

**Interpretability, limits and safety** (`interpretability-and-safety`): hallucination and why
next-token prediction produces it; knowledge cutoffs; features and superposition; probing and
attention patterns (and why attention maps are not explanations); jailbreaks; the alignment
problem in a few precise sentences.
