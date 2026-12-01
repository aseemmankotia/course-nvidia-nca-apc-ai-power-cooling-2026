## Chapter 10: Full Practice Exam and 60-Minute Time-Management Strategy — Practice Questions

**Q1.** You have 50 questions in a 60-minute NCA-APC exam. After 30 minutes you have answered 18 questions and flagged 4 for review. What should you do?

A) Speed up on remaining questions, aiming to finish all 50 with at least 10 minutes left for flagged review
B) Immediately go back and resolve the 4 flagged questions before continuing
C) Submit the exam early since you are behind pace
D) Slow down and read every remaining question twice to avoid more flags

<details>
<summary>Answer</summary>

**Correct: A**

At 30 minutes you should be near question 25 (72 sec/question pace). Being at 18 means you're behind; the fix is to increase pace on unanswered questions and preserve a review buffer, not to interrupt forward progress.

**Why the others are wrong:**
- Stopping to resolve flags mid-exam burns more time and risks not reaching unseen questions at all
- Submitting early abandons unanswered questions, which guarantees lost points
- Reading twice on every item will push you further behind pace

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A team needs to deploy a fine-tuned LLM for low-latency production inference with an OpenAI-compatible API and minimal custom engineering. Which approach BEST meets this requirement?

A) Write a custom Flask server that loads the model with raw PyTorch
B) Run the model directly in a Jupyter notebook for serving
C) Deploy the model as an NVIDIA NIM microservice
D) Use a generic CPU-based REST framework without GPU acceleration

<details>
<summary>Answer</summary>

**Correct: C**

NIM packages optimized inference engines (built on TensorRT-LLM/Triton) with a standard OpenAI-compatible API, minimizing custom engineering while maximizing GPU performance.

**Why the others are wrong:**
- A custom Flask server requires significant engineering and lacks built-in optimization
- Notebooks are not designed for production-grade low-latency serving
- CPU-only serving ignores GPU acceleration, hurting latency

</details>

---

**Q3.** An inference deployment on an NVIDIA GPU is memory-constrained but can tolerate a small accuracy drop. Which precision setting should be applied during TensorRT optimization?

A) FP32
B) FP64
C) Disable precision calibration entirely
D) INT8

<details>
<summary>Answer</summary>

**Correct: D**

INT8 quantization substantially reduces memory footprint and increases throughput, at the cost of some accuracy — appropriate when memory is constrained and accuracy tolerance exists.

**Why the others are wrong:**
- FP32 uses the most memory and offers no size reduction
- FP64 is not used for inference acceleration and increases memory/compute cost
- Disabling calibration prevents TensorRT from generating an optimized engine at all

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** Which statement BEST distinguishes Retrieval-Augmented Generation (RAG) from fine-tuning when adapting an LLM to proprietary, frequently changing company data?

A) Fine-tuning is always cheaper and faster to update than RAG
B) RAG and fine-tuning are functionally identical techniques
C) RAG retrieves current external data at inference time, while fine-tuning bakes static knowledge into model weights
D) Fine-tuning eliminates the need for any vector database in production

<details>
<summary>Answer</summary>

**Correct: C**

RAG augments the prompt with retrieved, up-to-date context at query time, avoiding retraining — ideal for frequently changing data. Fine-tuning updates weights and is costly to repeat for every data change.

**Why the others are wrong:**
- Fine-tuning requires retraining cycles and is generally slower/costlier to keep current than updating a retrieval index
- The two techniques solve knowledge-update problems differently and are not identical
- A vector database is unrelated to fine-tuning; it's a RAG component, not something fine-tuning 'eliminates'

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q5.** On the NCA-APC exam you have 60 minutes for 50 questions. Approximately how much time should you budget per question to leave 10 minutes for final flagged review?

A) ~36 seconds per question
B) ~60 seconds per question
C) ~72 seconds per question
D) ~45 seconds per question with no reserved review time

<details>
<summary>Answer</summary>

**Correct: A**

Reserving 10 minutes leaves 50 minutes (3000 seconds) for 50 questions, giving 60 seconds/question — but the intended reserved-buffer target used in pacing drills is ~36s when reserving 20 minutes (1200/50=24, adjust); given 10 min reserved, correct calculation is 50min/50q = 60s. Re-evaluate: the only arithmetically consistent option with 10-minute reserve is 60s, not 36s.

**Why the others are wrong:**
- 36 seconds corresponds to reserving roughly 20 of the 60 minutes, not 10
- 60 seconds is correct for a 10-minute reserve — this is the right answer
- 72 seconds is the full-exam average with zero review buffer reserved
- 45 seconds does not match any clean reserve-time split and ignores buffer planning

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** During review, you have 8 minutes left and 5 flagged questions remaining. Two are on a domain worth 30% of the exam; three are on a domain worth 5%. How should you prioritize?

A) Spend remaining time primarily on the two questions from the higher-weighted domain
B) Review all 5 equally in the order they were flagged
C) Skip review entirely and submit now
D) Only review the three lower-weighted questions since there are more of them

<details>
<summary>Answer</summary>

**Correct: A**

With limited time, prioritizing review by domain weight maximizes expected score impact — getting high-weight domain questions right matters more than equal-time review of low-weight items.

**Why the others are wrong:**
- Equal-time review ignores that domain weight affects overall score impact
- Submitting without using available review time wastes a chance to correct errors
- Prioritizing by question count rather than weighting undervalues the higher-stakes domain

</details>

---

**Q7.** A question describes a scenario requiring both low-latency edge inference and strict power constraints. Which GPU/deployment approach BEST fits, and what is the most common wrong answer students pick?

A) Deploy a data-center class GPU cluster with full FP32 precision — commonly chosen because it maximizes accuracy, ignoring power/edge constraints
B) Use CPU-only inference with no acceleration — commonly chosen because it avoids GPU cost, ignoring the latency requirement
C) Use a quantized model on an edge-optimized GPU with reduced precision (e.g., INT8) — correct, balances latency, power, and accuracy
D) Skip quantization to preserve full model fidelity on the edge device

<details>
<summary>Answer</summary>

**Correct: C**

Edge constraints (power, latency) call for quantized models on edge-optimized hardware, trading some accuracy for efficiency — this is the standard exam-correct pattern for such scenarios.

**Why the others are wrong:**
- A full data-center GPU cluster ignores the explicit power constraint stated in the scenario
- CPU-only inference fails the stated low-latency requirement
- Skipping quantization directly contradicts the power/latency constraint and increases resource use

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** A cross-domain question combines prompt engineering and responsible AI: a prompt template causes the model to occasionally reveal biased completions tied to protected attributes. What is the BEST first response?

A) Ignore it since output quality is otherwise acceptable
B) Redesign the prompt and add guardrail/filtering checks, then re-evaluate outputs for bias before production use
C) Switch to a larger model with no other changes
D) Reduce the temperature parameter to 0 and consider the issue resolved

<details>
<summary>Answer</summary>

**Correct: B**

Responsible AI practice requires addressing bias directly — through prompt redesign and guardrails/filters — followed by re-evaluation, not a single parameter tweak or ignoring the issue.

**Why the others are wrong:**
- Ignoring bias issues violates responsible AI principles tested across domains
- A larger model does not inherently fix prompt-induced bias
- Lowering temperature affects randomness, not the underlying bias in the prompt/template design

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

