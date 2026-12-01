## Chapter 10: Full Practice Exam and 60-Minute Time-Management Strategy — Flashcards

| # | Front (Question) | Back (Answer) |
|---|-----------------|---------------|
| 1 | NCA-APC exam format: number of questions and total time? | 50 multiple-choice questions, 60 minutes. Exam tip: budget ~72 seconds/question if no buffer is reserved. |
| 2 | Recommended per-question time if reserving 10 minutes for final review? | ~60 seconds/question (50 min ÷ 50 questions). Exam tip: always reserve buffer time for flagged-question review. |
| 3 | Flag-and-skip strategy: when should you flag a question? | Flag immediately if you can't eliminate at least 2 distractors within ~45-60 seconds. Exam tip: never let one question consume more than 2x your per-question budget. |
| 4 | Distractor elimination: first step when unsure of the correct answer? | Eliminate options that reference deprecated, mismatched-scenario, or clearly resource-mismatched services first. Exam tip: plausible-sounding wrong answers usually fail ONE explicit constraint in the scenario. |
| 5 | RAG vs Fine-tuning: which is better for frequently changing knowledge? | RAG — retrieves fresh data at inference time without retraining. Fine-tuning bakes static knowledge into weights and is costlier to keep current. |
| 6 | NVIDIA NIM: what is it built on? | Optimized inference microservices built on Triton Inference Server and TensorRT-LLM, exposed via an OpenAI-compatible API. Exam tip: NIM minimizes custom deployment engineering. |
| 7 | Triton Inference Server: key capability tested on exam? | Supports multiple backends (TensorRT, PyTorch, ONNX, Python) with dynamic batching and model ensembles for serving diverse model types from one server. |
| 8 | TensorRT precision modes tested on exam? | FP32 (max accuracy, max memory), FP16 (balanced), INT8 (smallest/fastest, requires calibration, some accuracy loss). Exam tip: choose precision based on stated latency/memory/accuracy constraints. |
| 9 | Domain-weight prioritization during review: what should you prioritize with limited time left? | Flagged questions from higher-weighted exam domains first — maximize expected score impact per minute spent. |
| 10 | Common cross-domain trap pattern on practice exams? | Questions that combine two domains (e.g., prompt engineering + responsible AI) where the 'technically correct' single-domain answer ignores a constraint from the second domain. Exam tip: re-read the full scenario for a second hidden requirement. |
| 11 | Final readiness checklist item: timing drill? | Complete at least one full 50-question timed mock in ≤60 minutes before exam day, tracking pace every 10 questions. |
| 12 | Quantization trade-off for edge deployment? | Edge/power-constrained scenarios favor INT8 or reduced-precision quantized models over full-precision data-center deployment. Exam tip: scenario keywords 'edge', 'power-constrained', or 'low-latency on-device' point to quantization, not raw FP32 clusters. |
