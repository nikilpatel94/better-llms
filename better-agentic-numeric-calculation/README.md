# LLM Math: Inference vs Agentic Code Execution

> **A browser-based demo showing why LLMs should write and execute code for numeric problems — rather than answering directly.**

---

## The Core Idea

Large language models are remarkably capable at language, reasoning, and pattern recognition — but they are fundamentally unreliable at precise numeric computation. Ask an LLM to compute a matrix determinant, track 10,000 Collatz chains, or solve a constrained portfolio optimisation, and it will often produce a confident but subtly wrong answer. This is not a failure of intelligence; it is a structural limitation of how autoregressive token prediction works. Numbers are not special to a language model — they are just tokens, and the model has no internal calculator.

This observation is at the heart of a research direction explored in **[arXiv:2509.06503](https://arxiv.org/abs/2509.06503)** (Google Research): rather than asking LLMs to *answer* numeric and scientific problems directly, we should ask them to *write code* that computes the answer — and then actually run that code. The LLM's strength is synthesising the correct algorithm and expressing it precisely in Python. The Python interpreter's strength is executing arithmetic without error.

This is the **agentic** approach: the model acts as an agent that uses a tool (a code executor) to solve problems it cannot solve reliably by generation alone.

---

## Files

### `llm_math_demo.html` — Version 1 (Introductory)

The original demo. Uses accessible problems to introduce the concept — suitable for audiences unfamiliar with the idea.

| Problem | Why it trips up inference |
|---|---|
| Compound interest (fractional period) | Non-trivial exponent arithmetic |
| Prime counting π(10,000) | Iterative process, easy to miscount |
| Population variance | Subtle formula; rounding accumulates |
| 4×4 matrix determinant | Cofactor expansion, many multiplications |
| Collatz sequence from n=27 | 111 steps — impossible to track mentally |
| Digit sum of F(100) | F(100) is a 21-digit number |

---

### `llm_math_demo_v2.html` — Version 2 (Hard Problems)

A more demanding version designed to expose the inference-vs-code gap more starkly. Problems were chosen specifically because they require either dozens of interdependent arithmetic steps, exact large-number manipulation, or iterative computation that genuinely exceeds what token prediction can reliably track. Direct inference hallucinates on all of these; code execution does not.

| Problem | Domain | Why inference breaks |
|---|---|---|
| **Amortising Loan Schedule** | Finance | 84 sequential payment steps — one rounding error cascades through all subsequent calculations |
| **Birthday Paradox (exact, 8 d.p.)** | Probability | Multiplying 34 fractions with full precision — floating point errors accumulate noticeably |
| **Modular Exponentiation Chain** | Number Theory | 4 chained steps on billion-scale numbers — a single digit error in step 1 invalidates everything downstream |
| **4×4 Eigenvalue Decomposition** | Linear Algebra | Solving a degree-4 characteristic polynomial — the expansion alone has 35+ terms to track |
| **Collatz Sum (n = 1 to 10,000)** | Number Theory | ~10,000 separate chains summed — impossible to count without iteration |
| **Minimum-Variance Portfolio** | Quant Finance | 3×3 covariance matrix inversion + constrained quadratic optimisation — ~50 interdependent operations |

Additional features in v2:
- Full problem statement displayed on card selection
- Loads `numpy` and `scipy` in Pyodide for eigenvalue and optimisation problems
- Auto-verdict banner after each run flagging likely inference errors
- Temperature locked to `0.0` for both calls to eliminate randomness as a confound

---

## How to Run

1. Clone or download this repo.
2. Open either HTML file directly in any modern browser — no server, no build step needed.
3. Get a free Gemini API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
4. Paste your key, select a problem, and click **Run Comparison**.

Both files are fully self-contained. No npm. No Python environment. Everything runs client-side.

---

## How It Works

Both demos call the **Gemini 2.5 Flash** API in two modes simultaneously for the same problem:

| Mode | What happens |
|---|---|
| **Direct Inference** | Gemini reasons through the problem in plain text. No tools, no code. Temperature = 0. |
| **Agentic (Code)** | Gemini writes Python code. That code is executed in-browser via **Pyodide** (CPython compiled to WebAssembly). The real computed result is returned. |

The ground truth answer is revealed after both responses arrive, so the gap is immediately visible.

---

## Token Usage Tracking

Both demos display a live token usage breakdown after each run, directly below each panel:

| Field | Description |
|---|---|
| **Input tokens** | Tokens in the prompt sent to the model |
| **Output tokens** | Tokens in the model's visible response |
| **Thinking tokens** | Internal reasoning tokens used by Gemini 2.5 Flash before generating output (shown in purple) |
| **Total** | Sum of all tokens consumed by that call |

A summary bar below the panels shows the total token count for each approach side-by-side and highlights which used fewer.

**Why this is interesting:** Direct inference often burns significantly more thinking tokens attempting to reason through hard arithmetic step-by-step — and still gets the wrong answer. The agentic call typically uses fewer thinking tokens (just enough to write the correct algorithm), then delegates the actual computation to the Python interpreter. This makes the agentic approach both more accurate *and* often cheaper on hard numeric problems.

Note: thinking tokens in Gemini 2.5 Flash are billed at a different rate than output tokens. Check the [Google AI pricing page](https://ai.google.dev/pricing) for current rates.

---

## Tech Stack

- **Gemini 2.5 Flash** via the Google Generative Language REST API (`v1beta`)
- **Pyodide** — CPython compiled to WebAssembly, enabling real in-browser Python execution
- **NumPy + SciPy** — loaded at runtime by Pyodide for v2's linear algebra and optimisation problems
- Vanilla HTML/CSS/JS — zero frontend build dependencies

---

## Authorship

> ⚠️ **Neither the code nor this documentation was written by a human.**
>
> Both demo files (`llm_math_demo.html` and `llm_math_demo_v2.html`) and this README were generated entirely by **Claude** (claude.ai), an AI assistant made by Anthropic. The human author of this repository conceived the idea, directed the implementation, selected the problems, and tested the output — but wrote none of the code or documentation themselves.
>
> This is itself a small demonstration of the paper's broader thesis: AI systems are increasingly capable of producing useful, working software when guided by human intent.

---

## Related Work

- **[arXiv:2509.06503](https://arxiv.org/abs/2509.06503)** — The Google Research paper that inspired this demo.
- [Pyodide](https://pyodide.org) — Python in the browser via WebAssembly.
- [Google AI Studio](https://aistudio.google.com) — Where to get a free Gemini API key.
- [Google AI Pricing](https://ai.google.dev/pricing) — Token pricing including thinking tokens.

---

## License

MIT — do whatever you like with this.
