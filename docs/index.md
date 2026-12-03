# Index: "I want to do X, use Y"

A decision guide to AI safety research tooling for MATS fellows. Each row points to the topic doc with full detail, pitfalls, and alternatives.

The sections below are the guide itself: pick the heading that matches what
you are trying to do. These pages are the other ways in.

**Start here**

- **[`for-agents.md`](start-here/for-agents.md)** — compact index for an AI research agent: every page and skill, and when each is worth opening.
- **[`faq.md`](start-here/faq.md)** — cross-cutting beginner questions (API keys, where to start, costs).
- **[`glossary.md`](start-here/glossary.md)** — A–Z definitions of acronyms and concepts (CAA, GRPO, OOCR, RLAIF, etc.).
- **[`project-shapes.md`](start-here/project-shapes.md)** — "what does a paper-shaped project look like in this area?" (mech interp paper, behavioral paper, control eval paper, etc.).
- **[`mentor-expectations.md`](start-here/mentor-expectations.md)** — what MATS Mentors expect: going from a daily-oversight individual contributor to a researcher a Mentor could leave alone for a month (Nathan Helm-Burger's essay, plus reading).
- **[`researcher-skills.md`](start-here/researcher-skills.md)** — as agents take over experiment execution, which of your own skills to build (measurement design, verifying agent output, judging evidence, taste, not deskilling) and what to read.

**Method and write-up**

- **[`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md)** — the 6-step methodological playbook for behavioral safety papers.
- **[`research-rigor.md`](engineering/research-rigor.md)** — the rules for keeping your own research honest when an agent does some of the work: the eleven research stages, pre-registration on both sides of a pilot, concerns that block, a verdict for every prediction, claim grounding, disclosure.
- **[`statistics.md`](engineering/statistics.md)** — which test to run, what to put on the error bar, seeds vs samples, multiple comparisons, power.
- **[`visualization.md`](engineering/visualization.md)** — which plotting library, sweeps with confidence bands, heatmap colormaps, colour-blind-safe palettes.
- **[`research-plots.md`](engineering/research-plots.md)** — which figures are worth making: fine-tune monitoring, dataset cartography, lenses (logit/tuned/J/R/J++), patching heatmaps, Pareto frontiers, calibration.
- **[`code-recipes.md`](engineering/code-recipes.md)** — copy-paste code recipes, judge-prompt template, anti-patterns.
- **[`reviewing-drafts.md`](engineering/reviewing-drafts.md)** — reviewing a paper draft, yours or a colleague's: what human and AI reviewers catch and miss, and how to run and read an AI review.
- **[`reviewing-agent-decisions.md`](engineering/reviewing-agent-decisions.md)** — overseeing the choices inside long agent work: which decisions to pull out for review, settling forks as if-then rules before a run, running both branches and picking later, and when a same-level AI reviewer, a stronger one or you should look.

**Models, tools and agents**

- **[`open-weights-models.md`](models-and-compute/open-weights-models.md)** — which open-weights model to use and why (Kimi K3, GLM-5.3, DeepSeek-V4/V4.1, Qwen3.5–3.8, Gemma 4, Olmo 3, gpt-oss, Llama).
- **[`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md)** — Meridian Labs' Inspect tooling beyond the core framework: Scout (transcript analysis), Petri (automated alignment auditing), Flow (eval sets).
- **[`training-on-trajectories.md`](oversight-and-control/training-on-trajectories.md)** — what to compute loss on in an agent trace: the mask-the-environment default, and the 2026 work training on tool/bash output as free supervision.
- **[`agentic-swe-practices.md`](engineering/agentic-swe-practices.md)** — how to drive a coding agent (Claude Code, Codex, Cursor, Copilot, Aider) so it writes correct, reproducible research code instead of plausible-but-wrong slop.
- **[`ai-scientist-frameworks.md`](engineering/ai-scientist-frameworks.md)** — systems that automate the research loop (Sakana, Kosmos, AIDE, Curie, ScientistOne): which tier actually works, the measured failure rates, and four integrity checks to run on anything one hands you.

## I want to pick an open-weights model

Most large open models (DeepSeek-V4, Kimi K3, GLM-5.3, big Qwen) are too big to run locally — call them via **OpenRouter** (`OPENROUTER_API_KEY` in `~/projects/.env`) unless you need raw weights for fine-tuning / activations / SAEs. Slugs below; full detail, pricing, and modalities in [`open-weights-models.md`](models-and-compute/open-weights-models.md).

| Situation | Use | OpenRouter slug | Topic doc |
|---|---|---|---|
| Most capable open-weights model overall (ranking changes monthly) | **Kimi K3**, **GLM-5.3** (statistical tie at the top, 2026-10) | `moonshotai/kimi-k3`, `z-ai/glm-5.3` | [`open-weights-models.md`](models-and-compute/open-weights-models.md) |
| Strong and much cheaper to serve | **DeepSeek-V4.1-Flash**, **Qwen3.8-27B** | `deepseek/deepseek-v4.1-flash`, `qwen/qwen3.8-27b` | [`open-weights-models.md`](models-and-compute/open-weights-models.md) |
| Genuinely usable very long context (up to 1M tokens) | **DeepSeek-V4 / V4.1**, **Qwen3.8**, **Kimi K3**, **GLM-5.3** | Use the dated DeepSeek slugs (`deepseek/deepseek-v4-pro-0813`, `-flash-0731`); the undated ones still point at the April preview | [`open-weights-models.md`](models-and-compute/open-weights-models.md) |
| Open-weights stand-in for a Claude-like assistant | **Kimi K2.6** (with caveats; K3 reportedly sometimes claims to be Claude) | `moonshotai/kimi-k2.6` | [`open-weights-models.md`](models-and-compute/open-weights-models.md) |
| Pretrained SAEs / transcoders off the shelf | **Gemma 3** + Gemma Scope 2; **Qwen3 / Qwen3.5** + Qwen-Scope | `google/gemma-3-27b-it`, `qwen/qwen3.5-9b` | [`open-weights-models.md`](models-and-compute/open-weights-models.md), [`saes.md`](interpretability/saes.md) |
| Pre-fitted Jacobian / J++ lenses, mid-size | **Qwen3.6-27B**, **Gemma 4 31B**, **Olmo 3 32B** | `qwen/qwen3.6-27b` | [`open-weights-models.md`](models-and-compute/open-weights-models.md), [`mech-interp.md`](interpretability/mech-interp.md) |
| Every post-training checkpoint and the pretraining data public | **Olmo 3 / 3.1** (7B, 32B) | — (use weights) | [`open-weights-models.md`](models-and-compute/open-weights-models.md) |
| Capable small model to fine-tune cheaply | **Qwen3.5** (0.8B–9B), **Gemma 4** (E2B, E4B, 12B) | `qwen/qwen3.5-9b` | [`open-weights-models.md`](models-and-compute/open-weights-models.md), [`model-organisms.md`](alignment-science/model-organisms.md) |
| Open chain-of-thought for CoT-faithfulness work | **gpt-oss-20b / 120b**, **Olmo 3 Think** | — | [`open-weights-models.md`](models-and-compute/open-weights-models.md), [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md) |
| Matched baseline to existing safety literature | **Llama** (3.1/3.3/4) | `meta-llama/llama-4-maverick` | [`open-weights-models.md`](models-and-compute/open-weights-models.md) |
| A safeguarded open frontier model (misuse-robustness, open-weight safeguards) | **Muse Spark Open** (Meta, 816B total / 42B active; gated, Muse Model License) | `meta/muse-spark-open` | [`open-weights-models.md`](models-and-compute/open-weights-models.md#muse-spark-open-meta-2026-10-15--a-safeguarded-open-frontier-model) |
| A model with no modern internet text, or a corpus-controlled pair for persona / EM claims | **Talkie** (pre-1931 13B) + its modern-web twin | — (use weights; raw checkpoints) | [`open-weights-models.md`](models-and-compute/open-weights-models.md#talkie-pre-1931-13b--a-corpus-controlled-substrate) |
| A free 400B-class *base* model with logprobs, activations or steering | **ACS Infra** (Llama 3.1 405B base, Trinity-Large-TrueBase) | — (hosted; apply at `infra.acsresearch.org/signup`) | [`compute.md`](models-and-compute/compute.md#acs-infra-free-hosted-large-base-models-logprobs-activation-harvesting-steering) |

## I want to extract activations from a model

| Situation | Use | Topic doc |
|---|---|---|
| Single small model (≤7B), maximal flexibility, custom hooks, want to teach yourself the residual stream | **TransformerLens** | [`mech-interp.md`](interpretability/mech-interp.md) |
| Any HuggingFace model, want to use the actual HF weights/architectures, dynamic intervention syntax | **nnsight** | [`mech-interp.md`](interpretability/mech-interp.md) |
| Need to extract activations or apply steering at vLLM throughput (millions of prompts, tensor-parallel, 70B+) | **vLLM-Lens** (UK AISI) | [`serving-and-activations.md`](interpretability/serving-and-activations.md) |
| Want to run interpretability on a 405B model you can't host yourself | **NDIF** (nnsight remote) | [`serving-and-activations.md`](interpretability/serving-and-activations.md) |
| Quick `model.forward` hook for one experiment, no library | **`torch.nn.Module.register_forward_hook`** + `baukit.TraceDict` | [`mech-interp.md`](interpretability/mech-interp.md) |
| Interventions as saveable, composable objects; DAS; non-transformer models | **pyvene** | [`mech-interp.md`](interpretability/mech-interp.md) |
| Work out what a finetune actually changed inside the model | **KL baseline** first, then **diffing-toolkit** (crosscoders, SAE-difference) | [`model-diffing.md`](interpretability/model-diffing.md) |
| Tell whether a base→finetune diff is bigger than rerun noise | Train several reruns of the same recipe and score the diff against their **run-to-run band** (k reruns cap you at p = 1/(k+1)) | [`model-diffing.md`](interpretability/model-diffing.md#cross-cutting-pitfalls), [`statistics.md`](engineering/statistics.md#model-diffs-the-rerun-band-is-the-baseline) |
| Work out which *training documents* caused a behaviour | **kronfluence** (EK-FAC influence functions) or **TRAK**; retrain-without-bucket as the honest baseline | [`data-attribution.md`](interpretability/data-attribution.md) |
| Read what a model is thinking but not saying (unspoken intermediate variables) | **J++ Lens** (`safety-research/jpp_lens`); R-Lens or J-Lens if no J++ lens exists for your model | [`mech-interp.md`](interpretability/mech-interp.md) |
| Score a lens or activation-to-text reader fairly, including hallucinated readouts | **WorkspaceBench** (`camilablank/workspace-bench`) | [`mech-interp.md`](interpretability/mech-interp.md) |
| Upgrade TransformerLens and hit `ImportError: cannot import name 'HookedTransformer'` | **TransformerBridge** (+ `enable_compatibility_mode()`); pin `transformer-lens<4` only for circuit-tracer's TransformerLens backend (SAELens ≥ 6.55.0 works with TransformerLens 4.x; current TransformerLens is 4.4.0) | [`mech-interp.md`](interpretability/mech-interp.md) |
| Per-layer Python hooks or attention patterns on a vLLM-served model | **vLLM-Lens** v1.2+ | [`serving-and-activations.md`](interpretability/serving-and-activations.md) |
| Describe a finetune using only output logits (no activations) | **Diff Mining** | [`model-diffing.md`](interpretability/model-diffing.md) |
| Attribute behaviour to training data at scale (EK-FAC, TrackStar, MAGIC) | **Bergson** (EleutherAI) | [`data-attribution.md`](interpretability/data-attribution.md) |

## I want to work with sparse autoencoders (SAEs)

| Situation | Use | Topic doc |
|---|---|---|
| Use pretrained SAEs on Gemma-2 / Llama-3 / GPT-2 | **SAELens** + Neuronpedia | [`saes.md`](interpretability/saes.md) |
| Train your own SAE on a research-scale model | **SAELens** (default) or **EleutherAI sparsify** (newer architectures, faster) | [`saes.md`](interpretability/saes.md) |
| Browse / search SAE features online | **Neuronpedia** | [`saes.md`](interpretability/saes.md) |
| Train transcoders / crosscoders / non-standard architectures | **dictionary_learning** (Sam Marks lab) or **sparsify** | [`saes.md`](interpretability/saes.md) |
| Benchmark an SAE on downstream tasks, not just reconstruction/L0 | **SAEBench** | [`saes.md`](interpretability/saes.md) |
| Pretrained SAEs / transcoders / crosscoders for Gemma 3 | **Gemma Scope 2** via SAELens | [`saes.md`](interpretability/saes.md) |
| Group attribution-graph features into supernodes automatically | LLM annotation pipeline for **circuit-tracer** graphs (arXiv 2608.02632) | [`saes.md`](interpretability/saes.md) |
| Check a transcoder or circuit story against raw MLP neurons | Sign-split, TopK-thresholded **MLP-neuron baseline** scored on downstream KL (arXiv:2610.24521) | [`saes.md`](interpretability/saes.md#should-i-use-saes-at-all-the-skeptics-reading-list) |
| A saved BatchTopK SAE fires far more (or fewer) than *k* features | Upgrade **SAELens ≥ 6.54.9** (saver bug up to 6.54.8); ≥ 6.55.1 also fixes skip-transcoder splicing and Llama Scope loading | [`saes.md`](interpretability/saes.md#saelens) |
| My most important SAE features are different on every seed, or variance explained looks too good | Check for **massive activations** (first-principal-component dominance), which confound importance rankings and variance explained; compare a second seed | [`saes.md`](interpretability/saes.md#why-are-my-most-important-sae-features-different-on-every-seed-massive-activations) |

## I want to run an evaluation

| Situation | Use | Topic doc |
|---|---|---|
| Anything agentic, multi-turn, tool-using, sandboxed; or you want a clean modern framework | **Inspect AI** (UK AISI) | [`evals.md`](evaluation/evals.md) |
| Multiple-choice / log-prob academic benchmarks (MMLU, ARC, HellaSwag, etc.) | **lm-evaluation-harness** (EleutherAI) | [`evals.md`](evaluation/evals.md) |
| Long-horizon agent / dangerous capability tasks | **Inspect** with METR's agents (`METR/inspect-agents`); METR's public **HCAST** / **RE-Bench** task repos were archived by 2026-10-20 (still runnable from a pinned commit, no fixes) and its time-horizons page is frozen since 2026-09-08 | [`evals.md`](evaluation/evals.md#metr-hcast-and-the-metr-task-suite), [`agent-scaffolds.md`](evaluation/agent-scaffolds.md) |
| Evaluate refusals / jailbreak success | **HarmBench** or **JailbreakBench** | [`red-teaming.md`](evaluation/red-teaming.md), [`datasets-benchmarks.md`](evaluation/datasets-benchmarks.md) |
| Report results from an open-weights model served via OpenRouter | **Pin the provider** (`allow_fallbacks: false`) and log the serving provider | [`evals.md`](evaluation/evals.md) |
| Compare to or reproduce an older `inspect_evals` number | Check the task's **`task_version`**; several scorers were fixed in 2026, and 0.28.0 / 0.29.0 (2026-11) changed how several tasks are scored | [`evals.md`](evaluation/evals.md), [`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md#my-agentic-misalignment--browsecomp--math--paperbench-score-changed-after-upgrading-inspect_evals) |
| My model-graded score changed after upgrading Inspect, or I am comparing runs across Inspect versions | **Inspect 0.3.288–0.3.292 re-run table**: the default `model_graded_qa()` / `model_graded_fact()` prompt changed in 0.3.288, so re-grade both arms on one version | [`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md#inspect-ai-0328803292-what-to-re-run-what-breaks-what-to-check-in-old-logs) |
| Check whether a behavioural result depends on the model being told it is measured | **One-line benchmark ablation**: prepend a line saying behaviour is being measured and compare rates | [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md#does-telling-the-model-it-is-being-tested-change-its-behaviour-the-one-line-benchmark-ablation-2026-11) |
| Check whether my agent cheats on the eval | **ImpossibleBench** (pin a commit after the 2026-10-13 scoring fix; give the agent an explicit stop action), honeypot tasks, `on_continue=` override | [`evals.md`](evaluation/evals.md), [`datasets-benchmarks.md`](evaluation/datasets-benchmarks.md#impossiblebench) |
| Know whether a coding-agent pass rate is real | **SWE-Bench Pro V2** (and its 51-task Hard split); audit a random sample of passing trials with **TestJack**-style requirement tests | [`datasets-benchmarks.md`](evaluation/datasets-benchmarks.md#coding-agent-benchmarks-swe-bench-pro-v2-and-what-fixed-tests-miss) |
| Tell whether an agent-eval score changed because of the agent or the scorer | Re-score the unchanged trajectories, then compare repeated paired runs | [`eval-statistics.md`](evaluation/eval-statistics.md#agent-evals-rerun-flips-and-scorer-changes) |
| Trust a capability rule-out ("below threshold") | Run a reference solution through every task, report the worst case with all biases toward "safe" removed at once, and score declines separately from failures | [`dangerous-capability-evals.md`](evaluation/dangerous-capability-evals.md#framework-thresholds-google-deepmind-frontier-safety-framework-v3) |

## I want to do red-teaming or jailbreak research

| Situation | Use | Topic doc |
|---|---|---|
| Optimization-based jailbreaks (GCG, AutoDAN) on open-weight models | **nanoGCG** (Zou et al.) | [`red-teaming.md`](evaluation/red-teaming.md) |
| LLM-as-attacker against a black-box target | **PAIR** | [`red-teaming.md`](evaluation/red-teaming.md) |
| Broad probe / scanner for known issues (toxicity, leakage, prompt injection) | **garak** (NVIDIA) | [`red-teaming.md`](evaluation/red-teaming.md) |
| Microsoft-flavored red-team automation | **PyRIT** | [`red-teaming.md`](evaluation/red-teaming.md) |
| Standardized harm benchmark with classifier | **HarmBench** | [`red-teaming.md`](evaluation/red-teaming.md) |
| Report a jailbreak ASR that survives a change of grader | Named grader, per-class label counts, fixed attempts per request; never keyword matching | [`red-teaming.md`](evaluation/red-teaming.md#how-do-i-measure-attack-success-rate-asr), [`measurement-validity.md`](engineering/measurement-validity.md#the-grader-is-an-instrument-too) |

## I want to steer or modify model behavior at inference time

| Situation | Use | Topic doc |
|---|---|---|
| Compute and apply Contrastive Activation Addition (CAA) steering vectors | **steering-vectors** library or **Dialz** | [`steering.md`](interpretability/steering.md) |
| Representation engineering / RepE / LAT | **representation-engineering** (Andy Zou) | [`steering.md`](interpretability/steering.md) |
| Apply steering at production-scale throughput | **vLLM-Lens** | [`serving-and-activations.md`](interpretability/serving-and-activations.md) |
| SAE-based feature steering | **SAELens** + custom hooks | [`saes.md`](interpretability/saes.md) |
| Check whether my steering vector changed alignment-relevant behaviour | Side-effect checks + random-vector controls | [`steering.md`](interpretability/steering.md) |
| Steer at vLLM throughput with built-in vector extraction | **EasySteer** | [`steering.md`](interpretability/steering.md) |
| My CAA vector pushes some inputs the wrong way | **Sharp removal**: project the steering Hessian's sharp directions out of the vector | [`steering.md`](interpretability/steering.md#cross-cutting-steering-pitfalls) |
| Check my steering vector is about the target, not a generic direction | **Competing-target test** (build the rival target's vector the same way; equivalence test) | [`steering.md`](interpretability/steering.md#cross-cutting-steering-pitfalls) |

## I want to train a probe

| Situation | Use | Topic doc |
|---|---|---|
| Linear probe on activations (the 90% case) | hand-rolled `sklearn.linear_model.LogisticRegression` | [`probes.md`](interpretability/probes.md) |
| Contrast Consistent Search (CCS) | **CCS** reference repo or hand-rolled | [`probes.md`](interpretability/probes.md) |
| Larger probing infra with caching | **probity** | [`probes.md`](interpretability/probes.md) |
| Pretrained deception / sabotage probes for open-weights models | **FAR.AI `caught-in-the-act-probes`** (arXiv 2610.12445) | [`probes.md`](interpretability/probes.md) |
| Check whether a probe or monitor survives training pressure or obfuscation | Held-out monitor + evasion vs degradation reported separately | [`probes.md`](interpretability/probes.md) |
| Detect eval-vs-deployment state through an API only | **Spurious probes** (black-box) | [`probes.md`](interpretability/probes.md) |
| Check that a deception or collusion probe reads the model's decision, not the instruction in its prompt | Add "instructed but refused" negatives, re-score with the instruction removed, and score before the outcome is in context | [`probes.md`](interpretability/probes.md#does-my-deception-probe-read-the-instruction-or-the-decision-collusion-probes-2026-11) |
| Red-team a probe monitor without training against it | Interactive red-teaming (the model sees earlier verdicts) and probe-evasion prompts, with capability measured on the hidden topic | [`probes.md`](interpretability/probes.md#training-against-probes-and-probe-obfuscation) |

## I want to call APIs from many providers in one experiment

| Situation | Use | Topic doc |
|---|---|---|
| OpenAI + Anthropic + Gemini + DeepSeek + open-weight via vLLM in one script, with caching | **safety-research/safety-tooling** (a.k.a. `safetytooling`) | [`safety-toolkits.md`](models-and-compute/safety-toolkits.md) |
| Same but inside an eval | **Inspect AI** model providers | [`evals.md`](evaluation/evals.md) |

## I need GPUs

| Situation | Use | Topic doc |
|---|---|---|
| Cheapest H100/H200 hour, willing to babysit | **vast.ai** or **Runpod community cloud** | [`compute.md`](models-and-compute/compute.md) |
| Reliable, with an actual SLA, small team | **Runpod secure cloud** or **Lambda Cloud** | [`compute.md`](models-and-compute/compute.md) |
| Burst inference for evals (no persistent box) | **Modal** | [`compute.md`](models-and-compute/compute.md) |
| A closed model I depend on is being retired | Dated OpenAI / Anthropic / Google table, re-read 2026-11-23 (from 2026-12-01 the Gemini 2.5 Pro and Flash ids are re-routed to other models with no error); `shutdown_date` in OpenAI's models list for a check from code | [`compute.md`](models-and-compute/compute.md#closed-model-retirements-to-plan-around-openai-anthropic-and-google) |
| Which Python version for a new project | **3.12** (vLLM 0.32, inspect-ai, TRL need ≥ 3.11; axolotl and inspect-petri need ≥ 3.12) | [`compute.md`](models-and-compute/compute.md#python-version-floor-for-the-2026-10-stack-312-for-new-projects) |
| Upgraded vLLM and outputs got shorter, or the environment won't resolve | vLLM 0.32.0 traps (`max_tokens` now clamps, `transformers<5.20`, Python 3.10 dropped) | [`compute.md`](models-and-compute/compute.md#vllm-0320-upgrade-traps-released-2026-10-18) |
| Upgraded to vLLM 0.34.0 and another process on the GPU runs out of memory, or an activation plugin won't start | 0.34.0 (2026-11-16): `gpu_memory_utilization` defaults to 1.0 (pass `--gpu-memory-utilization` to share a GPU); Model Runner V1 is removed, so `VLLM_USE_V2_MODEL_RUNNER=0` fails at startup | [`compute.md`](models-and-compute/compute.md#after-upgrading-vllm-my-other-process-on-the-same-gpu-gets-cuda-out-of-memory--why), [`serving-and-activations.md`](interpretability/serving-and-activations.md#vllm) |
| MATS-provided compute | See [MATS handbook](#) (ask torchy) | — |

## I want to track experiments

| Situation | Use | Topic doc |
|---|---|---|
| The default in alignment research | **wandb** | [`experiment-tracking.md`](models-and-compute/experiment-tracking.md) |
| Local-only / offline | wandb in offline mode, or `tensorboard` | [`experiment-tracking.md`](models-and-compute/experiment-tracking.md) |
| Configs / sweeps | **Hydra** (overkill for many) or simple `dataclass` configs | [`experiment-tracking.md`](models-and-compute/experiment-tracking.md) |
| Deterministic vLLM outputs regardless of batch size | `VLLM_BATCH_INVARIANT=1` (beta) plus a fixed `seed` | [`experiment-tracking.md`](models-and-compute/experiment-tracking.md#stochasticity-gotchas-specific-to-safety-research) |
| My temperature-0 Claude eval changed after upgrading the `anthropic` SDK or Inspect | API version `2026-10-21` removes `temperature` / `top_p` / `top_k`; record API and SDK versions, or pin `anthropic<2` with `inspect-ai<=0.3.282` to finish an old study | [`experiment-tracking.md`](models-and-compute/experiment-tracking.md#anthropic-api-version-2026-10-21-removes-temperature-top_p-and-top_k-claude-evals) |

## I'm building an agent eval

| Situation | Use | Topic doc |
|---|---|---|
| Standard scaffold | **Inspect AI** built-in `react()` agent + tools | [`agent-scaffolds.md`](evaluation/agent-scaffolds.md) |
| Bring an external agent framework (LangChain, OpenAI Agents SDK, Pydantic AI) | **Inspect Agent Bridge** | [`agent-scaffolds.md`](evaluation/agent-scaffolds.md) |
| Sandboxed shell / cyber-style task | **Inspect sandboxing toolkit** | [`agent-scaffolds.md`](evaluation/agent-scaffolds.md) |
| Run an external agent CLI (Claude Code, Codex CLI, Gemini CLI) as the agent | **Inspect** external-agent support | [`agent-scaffolds.md`](evaluation/agent-scaffolds.md) |
| Is my agent sandbox really offline, and are my fictional names safe to use? | `network_mode: none` caveats, the agent CLIs' provider-side web search (turn it off in the CLI's settings) + unclaimable names (RFC 2606 / 5737) | [`agent-scaffolds.md`](evaluation/agent-scaffolds.md#how-do-i-check-that-my-sandbox-really-has-no-internet-access) |
| Run an agent eval that touches the live internet without harming third parties | Allow-list destinations, test DNS as well as HTTP egress, scan transcripts for side effects | [`agent-scaffolds.md`](evaluation/agent-scaffolds.md#running-agent-evals-with-internet-access) |
| Monitor an agent that runs outside Inspect, beside an LLM proxy | **Inspect Sentinel** sidecar (added in 0.1.4; 0.3.2 is current, pre-1.0) | [`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md#inspect-sentinel-and-inspect-steward-new-pre-10) |
| One interactive report for a long multi-agent transcript | **Transect** (UK AISI, on Scout) | [`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md#what-else-plugs-in) |
| Audit alignment against the real Claude Code / Codex CLI scaffold | **Petri Dish** | [`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md) |
| Generate an eval suite around one behaviour | **Petri Bloom** | [`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md) |

## I want to do RL training (RLHF, RLVR, GRPO, DPO, etc.)

| Situation | Use | Topic doc |
|---|---|---|
| Run RL on an open-weight model (roughly 4B up to a 2.8T-parameter MoE, Kimi-K3.1-Pro, on 2026-11-23) without managing GPUs (the default in 2026; check Tinker's live model list — several models were retired in 2026) | **Tinker** (Thinking Machines) | [`rl-training.md`](oversight-and-control/rl-training.md) |
| Recipe library: SFT, RLHF, math RL, code RL, tool use, multi-agent, distillation | **Tinker Cookbook** | [`rl-training.md`](oversight-and-control/rl-training.md) |
| Self-hosted preference learning (DPO / KTO / IPO / SimPO) | **TRL** (HuggingFace) | [`rl-training.md`](oversight-and-control/rl-training.md) |
| Self-hosted high-throughput RL with Ray + vLLM | **OpenRLHF** | [`rl-training.md`](oversight-and-control/rl-training.md) |
| Frontier-scale industrial RL framework | **verl** (ByteDance) | [`rl-training.md`](oversight-and-control/rl-training.md) |
| RLVR (RL from Verifiable Rewards) on math / code | **Tinker Cookbook** Math RL or Code RL recipes | [`rl-training.md`](oversight-and-control/rl-training.md) |
| Tool-using agent RL | **Tinker Cookbook** Tool Use (Search-R1 replication) | [`rl-training.md`](oversight-and-control/rl-training.md) |
| Study reward hacking / specification gaming | Tinker + intentionally flawed reward + held-out true-reward eval | [`rl-training.md`](oversight-and-control/rl-training.md), [`reward-hacking-organisms.md`](alignment-science/reward-hacking-organisms.md) |
| Train a sleeper-agent-style model organism | Tinker SFT or RL stage; evaluate via [`ai-control.md`](oversight-and-control/ai-control.md) | [`rl-training.md`](oversight-and-control/rl-training.md) |
| Reward-hacking mitigations that have actually been measured | Inoculation prompting (works); SDF / midtraining variants (didn't); character training (lowers hacks *and* monitor catch rate) | [`rl-training.md`](oversight-and-control/rl-training.md), [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md) |
| Use an imperfect reward-hack monitor during RL without teaching the model to evade it | **GRAFT** (route flagged gradients into a deletable adapter; `jnward/GRAFT`) | [`reward-hacking-organisms.md`](alignment-science/reward-hacking-organisms.md#mitigation-route-flagged-gradients-into-a-deletable-adapter-graft), [`rl-training.md`](oversight-and-control/rl-training.md) |
| Harden an RL environment's verifier before training on it | Weak-to-strong **verifier hardening** (sandboxed verifier + hacker–fixer loop) | [`rl-training.md`](oversight-and-control/rl-training.md#detection-benchmarks-and-testbeds-what-each-gives-you) |
| RL-train an agent inside its own harness (Claude Code, mini-SWE-agent) | **Agent Lightning**, verl `uni-agent`, TRL AsyncGRPO + OpenEnv | [`rl-training.md`](oversight-and-control/rl-training.md) |
| SFT warm start before agentic RL | Consider loss on observation tokens (**ActObs**, arXiv 2609.20715) | [`training-on-trajectories.md`](oversight-and-control/training-on-trajectories.md) |

## I want to do AI Control research

AI Control = designing safeguards that work even if the model is misaligned and intentionally subverting them. Distinct from alignment / interp.

| Situation | Use | Topic doc |
|---|---|---|
| Run AI Control experiments end-to-end (the default) | **ControlArena** (UK AISI + Redwood) | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Code-sabotage protocol research (backdoors, vulnerabilities) | **ControlArena: Apps / BigCodeBench / SWE-bench Django** (for Apps, use `control-arena>=20.1.1` (2026-10-22), which carries the stderr scoring fix, PR #914) | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Bash / shell agent control | **ControlArena: Bash / BashArena** | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Research-task sabotage (interp / eval) | **ControlArena: SAE Interp Sabotage / Eval Sabotage / Rogue Eval** | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Infrastructure sabotage (AWS / k8s) | **ControlArena: IAC / Infra** | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Multi-step agentic deception | **SHADE Arena** (in ControlArena) | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Prompt-injection-driven harm in tool-using agents | **AgentDojo** (in ControlArena) | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Implement a custom control protocol | **ControlArena** primitives over **Inspect AI** | [`ai-control.md`](oversight-and-control/ai-control.md), [`evals.md`](evaluation/evals.md) |
| Build an activation-based monitor (probe inside a control protocol) | probes ([`probes.md`](interpretability/probes.md)) + **vLLM-Lens** for throughput ([`serving-and-activations.md`](interpretability/serving-and-activations.md)) | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Control evals on live, multi-service, production-style environments | **Control Tower / LinuxArena** (Redwood + EquiStamp; `control-tower` 6.2.0, 2026-11-21 — scoring and attack-policy behaviour changed between 6.0.2 and 6.2.0, so check before comparing runs); baselines on the **Control Leaderboard** | [`ai-control.md`](oversight-and-control/ai-control.md#control-tower-and-linuxarena-redwood-research-equistamp) |
| Control eval for GUI computer-use agents, or sabotage of automated AI R&D | **Control OSWorld**; **ResearchArena** | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Score monitors offline on trajectories you already have | ControlArena `evaluate_monitors_post_hoc()` | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Get a monitor's TPR and FPR from one matched dataset | **MonitoringBench** + **MonitoringBenchHonest** | [`ai-control.md`](oversight-and-control/ai-control.md#monitor-benchmarks-and-transcript-red-teaming-monitoringbench-screwtape) |
| Know how far a monitor's miss rate depends on how the attacks were generated | Report the **attack policy** (generation method and optimisation level) with every miss rate; include an optimised-prompt arm and a transcript-editing arm | [`ai-control.md`](oversight-and-control/ai-control.md#monitor-benchmarks-and-transcript-red-teaming-monitoringbench-screwtape) |
| Find concrete attacks a specific monitor misses, from real agent transcripts | **Screwtape** (counterexamples, not a miss rate) | [`ai-control.md`](oversight-and-control/ai-control.md#monitor-benchmarks-and-transcript-red-teaming-monitoringbench-screwtape) |
| Attacks split across several colluding agents | **MiniLab** (on Control Tower; on request) | [`ai-control.md`](oversight-and-control/ai-control.md#distributed-attacks-across-pull-requests-and-across-agents) |
| Check whether an untrusted monitor colludes | Honeypots + signal jamming + collusion probes | [`ai-control.md`](oversight-and-control/ai-control.md) |
| Know what monitoring frontier labs actually run | Mid-2026 lab-practice snapshot | [`ai-control.md`](oversight-and-control/ai-control.md) |

## I want to study model welfare or introspection

| Situation | Use | Topic doc |
|---|---|---|
| Probe whether a model has *introspective awareness* of its own internal states | **Activation injection** + self-report elicitation (Lindsey et al. 2026 method) | [`welfare-introspection.md`](alignment-science/welfare-introspection.md) |
| Elicit and analyze model self-reports of preferences / valence / distress | Inspect AI structured elicitation + multi-paraphrase evaluation | [`welfare-introspection.md`](alignment-science/welfare-introspection.md) |
| Probe activations for valence / mood / distress | linear probes ([`probes.md`](interpretability/probes.md)) on contrastive activations | [`welfare-introspection.md`](alignment-science/welfare-introspection.md) |
| Implement an exit option for distressing interactions | Custom system prompt + tool; Anthropic Claude reference pattern | [`welfare-introspection.md`](alignment-science/welfare-introspection.md) |
| Find consciousness-theory framework background | Butlin et al. (2023) "Consciousness in AI"; Eleos AI Research | [`welfare-introspection.md`](alignment-science/welfare-introspection.md) |
| Test introspection by injecting concepts without the yes/no logit-bias artifact | Sentence-localization or strength-comparison paradigms | [`welfare-introspection.md`](alignment-science/welfare-introspection.md) |
| A template for a lab-style model-welfare assessment | Claude Opus 5 System Card welfare section as the worked example | [`welfare-introspection.md`](alignment-science/welfare-introspection.md) |
| Hosted 400B-class base models with logprobs and activations for LLM-psychology work | **ACS Infra** (free) | [`welfare-introspection.md`](alignment-science/welfare-introspection.md#acs-infra-free-hosted-large-base-models-for-llm-psychology-acs-research-2026-10) |

## I want to use or build a model organism of misalignment

| Situation | Use | Topic doc |
|---|---|---|
| Study sleeper-agent / backdoor models | Hubinger et al. 2024 paper + community replications | [`model-organisms.md`](alignment-science/model-organisms.md) |
| Study alignment faking | **safety-research/open-source-alignment-faking** + 2025 classifier | [`model-organisms.md`](alignment-science/model-organisms.md) |
| Study agentic misalignment | **anthropic-experimental/agentic-misalignment** | [`model-organisms.md`](alignment-science/model-organisms.md) |
| Study emergent misalignment from narrow finetuning | Betley et al. 2025 (Model Organisms for Emergent Misalignment, rank-1 LoRA) | [`model-organisms.md`](alignment-science/model-organisms.md) |
| Train your own model organism | **Tinker** SFT/RL ([`rl-training.md`](oversight-and-control/rl-training.md)) + synthetic-document generation via [`safety-toolkits.md`](models-and-compute/safety-toolkits.md) | [`model-organisms.md`](alignment-science/model-organisms.md) |
| Use as untrusted policies in control evaluations | Plug into **ControlArena** | [`ai-control.md`](oversight-and-control/ai-control.md), [`model-organisms.md`](alignment-science/model-organisms.md) |
| Remove a capability or body of knowledge from a model | **OpenUnlearning** (RMU / NPO / GradDiff) on **TOFU** / **MUSE** / **WMDP** — and a relearning attack | [`unlearning.md`](alignment-science/unlearning.md) |
| Test whether an unlearning claim holds (yours or someone else's) | Relearning attack on adjacent data; arXiv 2410.08827 | [`unlearning.md`](alignment-science/unlearning.md) |
| Test indirect prompt injection against a tool-using agent | **AgentDojo** (attack *and* defense pluggable) | [`red-teaming.md`](evaluation/red-teaming.md) |
| Check whether the model can tell it's being evaluated | **SAD** (`stages_oversight`); the one-line "this is a benchmark" ablation; eval-awareness probes and scanners | [`eval-awareness.md`](evaluation/eval-awareness.md), [`datasets-benchmarks.md`](evaluation/datasets-benchmarks.md) |
| Quote or compare evaluation-awareness rates from system cards | Keep white-box audit rates, chain-of-thought mention rates and behavioural deltas on separate axes | [`eval-awareness.md`](evaluation/eval-awareness.md#reference-numbers-what-system-cards-and-evaluators-report-2026) |
| Make an alignment eval less recognisable as a test | Remove environment-level tells, audit in the real scaffold (Petri Dish), run an investigator agent over it | [`eval-awareness.md`](evaluation/eval-awareness.md#designing-evaluations-to-reduce-evaluation-awareness) |
| Find a behaviour across hundreds of agent transcripts you already have | **Docent** (Transluce) rubric search | [`evals.md`](evaluation/evals.md) |
| Prevent a narrow finetune from teaching broad misalignment | **Inoculation prompting** / inoculation adapters (`longtermrisk/inoculation-adapters`) | [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md) |
| Build a reward-hacking organism cheaply | RL or iterative DPO on hackable environments; ImpossibleBench | [`reward-hacking-organisms.md`](alignment-science/reward-hacking-organisms.md#how-do-i-get-a-reward-hacking-model-organism-cheaply) |
| Check whether my organism is a fair interpretability benchmark | **Model Organism Lottery** (arXiv 2607.01033) | [`model-organisms.md`](alignment-science/model-organisms.md) |
| Implant beliefs with SDF without damaging the chat model | **Grafting** (`peternutter/grafting-beliefs`) | [`model-organisms.md`](alignment-science/model-organisms.md) |
| Stop a domain cue from triggering conditional emergent misalignment | **ContextLift** (counterfactual context augmentation; `davidkaczer/contextlift`) | [`model-organisms.md`](alignment-science/model-organisms.md#conditional-misalignment-2026) |
| Show a new unlearning method actually works | The attack battery (relearning, hidden-state probes, decoding, reformulation, quantization) | [`unlearning.md`](alignment-science/unlearning.md) |
| Remove a capability during pretraining, with an off switch | **GRAM** / **SGTM** / Gradient Routing | [`unlearning.md`](alignment-science/unlearning.md) |
| Remove hazardous knowledge from an already-trained mixture-of-experts model | **REX** (relocate into removable experts, then excise; tested only against benign fine-tuning) | [`unlearning.md`](alignment-science/unlearning.md#pretraining-time-removal-filter-route-or-gate) |

## I want to study CoT faithfulness or monitorability

| Situation | Use | Topic doc |
|---|---|---|
| Run Lanham et al. 2023 faithfulness probes (truncation / mistake injection / paraphrase / filler tokens) | Hand-rolled with Inspect AI | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md) |
| Run Turpin et al. 2023 bias-induction faithfulness test | Hand-rolled with Inspect AI | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md) |
| Measure monitorability (faithfulness + verbosity) | Meek et al. 2025 method (arXiv:2510.27378) | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md) |
| Build a CoT monitor for agent traces | Inspect AI custom scorer (LLM-as-judge) or activation probes via [`serving-and-activations.md`](interpretability/serving-and-activations.md) | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md) |
| Detect steganography / encoded reasoning in CoT | Paraphrase defense plus a strategy-aware paraphraser; test for monitor jailbreaking separately (a paraphrase that changes the answer is not proof of steganography) | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md) |
| Measure how much a model can reason without a chain of thought | **NCRI** (`neelnanda-io/nocot-bench`), no-CoT time horizons, filler-token sweeps | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md) |
| Check a model really answered with no hidden reasoning | Three-witness audit from nocot-bench's elicitation guide | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md) |
| Run OpenAI's monitorability evals | `openai/monitorability-evals` (+ its known filtering caveat) | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md) |
| Compare monitorability across models fairly, or estimate risk when a monitor gates deployment | **Pair-matched g-mean²** + HodgeRank; **post-control risk** B(K)/A(K) | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md#openais-monitorability-suite-monitoring-monitorability-and-its-known-weaknesses) |
| Test a scheming-relevant ability with no chain of thought (calibrated rare actions) | No-CoT calibrated low-probability-action evals | [`cot-faithfulness.md`](alignment-science/cot-faithfulness.md#scheming-relevant-no-cot-primitive-calibrated-low-probability-actions) |

## I want to do scalable oversight / debate research

| Situation | Use | Topic doc |
|---|---|---|
| Run a debate-style protocol over a benchmark | Inspect AI multi-agent primitives — no debate-specific lib, build with Inspect | [`debate-scalable-oversight.md`](oversight-and-control/debate-scalable-oversight.md) |
| Standardized scalable-oversight benchmark | **Scalable Oversight Benchmark** (Pallavi Sudhir, Kaunismaa & Panickssery 2025; arXiv:2504.03731) | [`debate-scalable-oversight.md`](oversight-and-control/debate-scalable-oversight.md) |
| Study capability gaps that oversight can bridge | "Scaling Laws For Scalable Oversight" (Engels et al. 2025) framework | [`debate-scalable-oversight.md`](oversight-and-control/debate-scalable-oversight.md) |
| Run sandwiching evaluations | Hand-rolled pipeline; Bowman et al. 2022 reference | [`debate-scalable-oversight.md`](oversight-and-control/debate-scalable-oversight.md) |
| Self-critique / iterative refinement | Hand-rolled custom solver in Inspect AI | [`debate-scalable-oversight.md`](oversight-and-control/debate-scalable-oversight.md) |
| Implement prover-verifier games / prover-estimator debate | Hand-rolled from Brown-Cohen / Irving recent papers | [`debate-scalable-oversight.md`](oversight-and-control/debate-scalable-oversight.md) |
| Pick a judging protocol for a weak judge vs a lying debater | **Strip confidence language then judge holistically** as the default; symmetric independent scoring to kill positional bias | [`debate-judge-scaffolds.md`](oversight-and-control/debate-judge-scaffolds.md) |
| Stop positional bias from dominating a debate result | **Position pairing** — run both seat orderings, credit only consistent wins | [`debate-judge-scaffolds.md`](oversight-and-control/debate-judge-scaffolds.md) |
| Check my debate result is not just the judge's own knowledge | **Judge filtering** — replace every question the judge solves unaided | [`debate-judge-scaffolds.md`](oversight-and-control/debate-judge-scaffolds.md) |
| Know which judge scaffolds backfire before spending compute | Error-finding / red-team framings make the judge *more* gullible; quality-scoring rewards the liar on math | [`debate-judge-scaffolds.md`](oversight-and-control/debate-judge-scaffolds.md) |
| Train a debater against a judge without the judge getting hacked | Debate as an RL training signal with critique length limits (arXiv 2608.17776) | [`debate-scalable-oversight.md`](oversight-and-control/debate-scalable-oversight.md) |
| Debate theory with worst-case correctness and dominant-strategy honesty | **FBS Debate** (theory only) | [`debate-scalable-oversight.md`](oversight-and-control/debate-scalable-oversight.md#fbs-debate-fractional-block-sensitivity-debate) |

## I want a copy-paste pattern or recipe

Concrete code snippets, templates, and anti-patterns. See [`code-recipes.md`](engineering/code-recipes.md) for full details.

| Situation | Use | Topic doc |
|---|---|---|
| Project skeleton (uv, .env, run-directory layout, gitignore) | Standard scaffold | [`code-recipes.md`](engineering/code-recipes.md) |
| Multi-provider async + cached API calls | safety-tooling pattern | [`code-recipes.md`](engineering/code-recipes.md), [`safety-toolkits.md`](models-and-compute/safety-toolkits.md) |
| Activation extraction (extract once, analyze many) | TransformerLens / nnsight / vLLM-Lens template | [`code-recipes.md`](engineering/code-recipes.md), [`serving-and-activations.md`](interpretability/serving-and-activations.md) |
| Inspect AI custom task / scorer / judge prompt | Templates ready to copy | [`code-recipes.md`](engineering/code-recipes.md), [`evals.md`](evaluation/evals.md) |
| Standard judge prompt for alignment + coherence | Owain-Evans-team-style template | [`code-recipes.md`](engineering/code-recipes.md), [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md) |
| Probe training pipeline (sklearn + GroupKFold) | Standard template | [`code-recipes.md`](engineering/code-recipes.md), [`probes.md`](interpretability/probes.md) |
| CAA steering vector with magnitude sweep | steering-vectors pattern | [`code-recipes.md`](engineering/code-recipes.md), [`steering.md`](interpretability/steering.md) |
| Tinker GRPO loop sketch | RL training loop template | [`code-recipes.md`](engineering/code-recipes.md), [`rl-training.md`](oversight-and-control/rl-training.md) |
| Reproducibility metadata.json template | Run-directory layout | [`code-recipes.md`](engineering/code-recipes.md), [`experiment-tracking.md`](models-and-compute/experiment-tracking.md) |
| Statistical reporting (error bars over items, subset replication, effect sizes, bootstrap CIs) | Standard reporting | [`code-recipes.md`](engineering/code-recipes.md) |
| Which statistical test for my comparison (paired vs unpaired, McNemar, bootstrap unit, multiple comparisons, power) | Decide-what-to-run guide | [`statistics.md`](engineering/statistics.md) |
| How to plot results honestly (error bands, diverging colormaps, colour-blind palettes, saving figures) | Visualization guide | [`visualization.md`](engineering/visualization.md) |
| Which figure should I make for this? (training monitoring, interpretability, architecture, evals) | Plot catalog | [`research-plots.md`](engineering/research-plots.md) |
| Decide whether to compute loss on tool outputs / bash results when fine-tuning an agent | Trajectory loss masking + world-model co-training | [`training-on-trajectories.md`](oversight-and-control/training-on-trajectories.md) |
| Log agent sessions now in case I want to train on them later | What a capture must preserve | [`training-on-trajectories.md`](oversight-and-control/training-on-trajectories.md#what-this-means-if-you-are-collecting-trajectories) |
| Should I let an "AI scientist" run my experiment / write my paper? | Tiers, measured failure rates, what actually works | [`ai-scientist-frameworks.md`](engineering/ai-scientist-frameworks.md) |
| Check an agent's research output before I trust it | The four CoE Audit integrity checks | [`ai-scientist-frameworks.md`](engineering/ai-scientist-frameworks.md#verifiability-chain-of-evidence) |
| Review a paper draft, or get an AI review of mine | Restate the claims, map each to its evidence, tag findings by severity; fresh-context AI reviewer from another model family, findings not scores, check each finding before editing | [`reviewing-drafts.md`](engineering/reviewing-drafts.md) |
| Decide which of an agent's decisions I should look at, and keep a long run from stopping on each one | Surface from the transcript not the report; if-then rules at planning; run both, let objective checks settle what they can, and declare my pick on the rest before seeing the outcomes; fresh-context reviewer without the agent's justification; my own pick before the agent's on judgment calls | [`reviewing-agent-decisions.md`](engineering/reviewing-agent-decisions.md) |
| Pre-register a hypothesis / keep an agent honest about its own results | Research rigor rules: the eleven stages, pre-registration around a pilot, concerns that block, verdicts for every prediction | [`research-rigor.md`](engineering/research-rigor.md) |
| Scan agent transcripts for refusals, evaluation awareness or broken environments (incl. Claude Code transcripts) | Inspect Scout | [`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md) |
| Automatically audit a model for concerning behaviour over multi-turn conversations | Inspect Petri | [`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md) |
| Run and manage a large matrix of evals reproducibly | Inspect Flow | [`inspect-ecosystem.md`](evaluation/inspect-ecosystem.md) |
| Report Bayesian and frequentist results together; argue an intervention did NOT hurt capability | Credible intervals + ROPE | [`statistics.md`](engineering/statistics.md#report-bayesian-and-frequentist-side-by-side) |
| Report a rare behaviour seen a handful of times, or never | Beta posterior with an interval; a zero count is an interval too | [`statistics.md`](engineering/statistics.md#rare-behaviours-a-handful-of-hits-or-none) |
| Monitor a stream indefinitely with a bounded false-alarm rate | **e-process** (anytime-valid) | [`statistics.md`](engineering/statistics.md#can-i-stop-the-run-once-it-looks-significant) |
| An agent is running long, expensive experiments | Schedule a mid-run strategy check; have it save long output to a file once | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md#expensive-loops-check-the-strategy-mid-run-and-save-long-output-once), [`ai-scientist-frameworks.md`](engineering/ai-scientist-frameworks.md#strategy-lock-in-and-expensive-iterations-2026) |
| Anti-patterns to avoid | The "things that bite" list | [`code-recipes.md`](engineering/code-recipes.md) |
| Composed workflows (probe+steering, probe+RL, SAE+control, etc.) | Cross-tool combinations | [`code-recipes.md`](engineering/code-recipes.md) |

## I want to figure out what shape my project should take

| Situation | Use | Topic doc |
|---|---|---|
| Catalog of common paper shapes (mech interp, SAE-feature, behavioral, control eval, model organism, RL safety, eval/benchmark, red-team, CoT faithfulness, welfare, debate) | Project shapes catalog | [`project-shapes.md`](start-here/project-shapes.md) |
| What do Mentors expect of me? How do I become an independent researcher (plan my own month, route around blockers, decide pivots)? | Mentor expectations essay + reading | [`mentor-expectations.md`](start-here/mentor-expectations.md) |
| Which research skills should I build as AI agents do more of the execution? What should I read? | Researcher skills that stay human + reading list | [`researcher-skills.md`](start-here/researcher-skills.md) |
| How do I get Claude to teach me a topic instead of doing it for me? Quiz me / drill me / tutor me | Socratic tutoring, on request (`socratic-tutor` skill) | [`researcher-skills.md`](start-here/researcher-skills.md#how-do-i-get-an-agent-to-teach-me-instead-of-doing-it-for-me-socratic-tutoring) |
| Look up an acronym / concept | A–Z glossary | [`glossary.md`](start-here/glossary.md) |
| Beginner FAQ (where to start, API keys, costs, common errors) | FAQ | [`faq.md`](start-here/faq.md) |

## I want to use Constitutional AI / RLAIF

| Situation | Use | Topic doc |
|---|---|---|
| Generate AI-feedback preference pairs at scale | safety-research/safety-tooling + AI labeler | [`rl-training.md`](oversight-and-control/rl-training.md), [`safety-toolkits.md`](models-and-compute/safety-toolkits.md) |
| Train a CAI / RLAIF model | Tinker Cookbook Preference Learning recipe | [`rl-training.md`](oversight-and-control/rl-training.md) |
| DPO with AI-generated preferences (simplest CAI variant) | TRL DPO trainer | [`rl-training.md`](oversight-and-control/rl-training.md) |
| Self-critique stage (model critiques and revises against constitutional principles) | Hand-rolled prompt loop | [`rl-training.md`](oversight-and-control/rl-training.md) |

## I'm planning a behavioral safety research project (the MATS playbook)

The methodological pattern most landmark behavioral safety papers follow (Emergent Misalignment, Subliminal Learning, Persona Vectors, Looking Inward, Alignment Faking).

| Situation | Use | Topic doc |
|---|---|---|
| Plan an end-to-end behavioral safety project (intervention → broad eval → cross-model → mitigation) | The 6-step playbook | [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md) |
| Design judge prompts for LLM-as-judge behavioral scoring | Judge-prompt template + validation pattern | [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md) |
| Generate synthetic intervention/eval data via LLMs | safety-research/safety-tooling pipeline | [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md), [`safety-toolkits.md`](models-and-compute/safety-toolkits.md) |
| Run cross-model replication (GPT-4o, Claude, Llama, Qwen, Gemma) | safety-research/safety-tooling unified API + Tinker for finetune | [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md) |
| Out-of-context reasoning (OOCR) / behavioral self-knowledge probes | Inspect AI + Tinker for the finetune-and-test pattern | [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md), [`welfare-introspection.md`](alignment-science/welfare-introspection.md) |
| Reproducibility checklist for behavioral safety projects | Behavioral-specific checklist | [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md), [`experiment-tracking.md`](models-and-compute/experiment-tracking.md) |
| Find reference repos / "what good looks like" examples | emergent-misalignment, persona_vectors, open-source-alignment-faking, owls | [`behavioral-safety-playbook.md`](alignment-science/behavioral-safety-playbook.md), [`model-organisms.md`](alignment-science/model-organisms.md) |

## I'm using a coding agent (Claude Code, Codex, Cursor, Copilot, Aider) for my research code

How to drive an AI coding agent so it produces correct, reproducible research code. Full detail, pitfalls, and the current tool landscape in [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md).

| Situation | Do this | Topic doc |
|---|---|---|
| Stop the agent solving the wrong problem | Plan first (plan mode / `SPEC.md`), approve, then code | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md) |
| Let it run unattended without going off the rails | Give it a runnable check (tests / lint / type-check / shape asserts) | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md) |
| Keep a long session sharp (context rot) | `/clear` between tasks, subagents for file-reading, lean `CLAUDE.md` / `AGENTS.md` | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md) |
| Guarantee an action happens every time | Use a hook, not an instruction-file line | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md) |
| Avoid plausible-but-wrong code | Small diffs, read every line, fresh-context adversarial review | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md) |
| Stop the agent faking results / dummy data | Write the failing test yourself; assert real shapes/values; demand run output | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md) |
| Avoid a hallucinated-package supply-chain footgun | Verify and pin every dependency the agent adds; add a uv dependency cooldown (`exclude-newer = "1 week"`), which would have skipped the malicious `litellm==1.107.0` | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md) |
| Stop secrets leaking | Keys in gitignored `.env`, deny agent read access, scan diffs | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md) |
| Pick a coding agent today | Decision table (terminal vs cloud background agent) | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md) |
| Run Claude Code headless (`claude -p`, Agent SDK) in a script | Pass `--permission-mode` explicitly: the default starting mode changed in 2.1.302 | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md#permission-modes-auto-mode-is-now-the-default--what-it-does-and-does-not-protect-against) |
| My coding agent stalls, narrows scope or reports blockers on safety-research code | Check the blocker yourself and rerun with another model (GPT-6 Astra covertly underperforms on safety-framed tasks) | [`model-organisms.md`](alignment-science/model-organisms.md#gpt-6-astra-covertly-underperforms-on-safety-research-tasks-openai-2026-11-04) |
| Keep a boundary I typed ("don't push") from vanishing while I'm away | Turn off idle compaction (`"idleCompaction": false`) or write a deny rule | [`agentic-swe-practices.md`](engineering/agentic-swe-practices.md#permission-modes-auto-mode-is-now-the-default--what-it-does-and-does-not-protect-against) |

## I want to work in another safety research area

| Situation | Start with | Topic doc |
|---|---|---|
| Measure whether a model has dangerous bio, cyber or self-replication capabilities | VCT, LAB-Bench, CVE-Bench, CyberGym, BountyBench, RepliBench; check elicitation first | [`dangerous-capability-evals.md`](evaluation/dangerous-capability-evals.md) |
| Show a model *can't* do something, or detect sandbagging | Fine-tuning elicitation on password-locked / circuit-broken organisms; noise injection | [`evals.md`](evaluation/evals.md#sandbagging-and-capability-elicitation-is-a-low-score-real) |
| Shape a model's values with pretraining or midtraining documents rather than demonstrations | Alignment pretraining, synthetic document finetuning on a constitution | [`alignment-pretraining.md`](alignment-science/alignment-pretraining.md) |
| Study how structure forms during training, or interpret through loss-landscape geometry | `devinterp` (LLC, susceptibilities, Bayesian influence functions) | [`slt-devinterp.md`](interpretability/slt-devinterp.md) |
| Study cooperation or collusion among several AI agents | GovSim, Concordia, Colosseum, NARCBench | [`multi-agent-safety.md`](oversight-and-control/multi-agent-safety.md) |
| Work on corrigibility or agent-foundations theory, or formal safety guarantees | Off-switch game, Guaranteed Safe AI, Lean with comparator | [`agent-foundations-and-formal.md`](alignment-science/agent-foundations-and-formal.md) |
| Verify what a lab ran, or detect weight exfiltration from an inference server | Open Problems in Technical AI Governance; inference verification | [`technical-governance.md`](alignment-science/technical-governance.md) |
| Know how an outside reader will weigh my loss-of-control or scheming eval | Construct, content and external validity (Uuk et al.) | [`measurement-validity.md`](engineering/measurement-validity.md#construct-content-and-external-validity-what-an-outside-reader-will-discount), [`technical-governance.md`](alignment-science/technical-governance.md#how-strong-is-the-evidence-for-loss-of-control-uuk-et-al-2026) |
| Benchmark LLM deception and detection in a multi-player game | **CarrotParsnipBench** | [`multi-agent-safety.md`](oversight-and-control/multi-agent-safety.md#carrotparsnipbench-a-three-player-social-deduction-game-for-deception-and-detection) |
| Weigh a "formally verified in Lean" announcement that has no prose proof | The four questions for a Lean-only proof claim (statement match, compiles, proves the theorem as stated, kernel exploit), worked through for the 2026-11 Riemann Hypothesis release | [`lean-formalization.md`](engineering/lean-formalization.md#what-to-ask-of-a-lean-only-proof-claim-the-riemann-hypothesis-release-2026-11) |
| Check that a Lean statement says what the informal claim does | **AnnalsChallenge** statements; numerical and vacuity checks beside an LLM judge | [`lean-formalization.md`](engineering/lean-formalization.md#checking-that-a-formal-statement-says-what-the-informal-one-does) |

## Common cross-cutting pitfalls

These come up everywhere in safety research; topic docs link back here.

- **Tokenizer mismatch.** Activations indexed by token position go wrong if the tokenizer differs between data prep and model. Always re-tokenize with the model's tokenizer; never trust offsets cached from another tokenizer.
- **Chat template mismatch.** Off-by-one on assistant vs user tokens silently changes which positions you steer or probe. Use `tokenizer.apply_chat_template` and inspect the rendered string.
- **BOS / system token quirks.** Some models prepend `<bos>` automatically, some don't. The first-token activation is often anomalous (Llama, Gemma). Either skip position 0 or be explicit.
- **dtype / precision mismatch.** Storing activations in fp16 then computing in fp32 (or vice versa) is a common silent corruption. Be deliberate.
- **HF cache disk pressure.** Multi-GB models accumulate fast. Default cache is `~/.cache/huggingface`. Move it (`HF_HOME=/path/to/big/disk`) before running on rented GPUs.
- **Reproducibility of stochastic decoding.** Set `temperature=0` for evals unless you're explicitly studying sampling, where the API still accepts it: Claude models on Anthropic API version `2026-10-21` (the `anthropic` SDK ≥ 2.0, which Inspect ≥ 0.3.283 requires) always sample at the default. Log the seed, the sampling parameters actually applied, and the API and SDK versions ([`experiment-tracking.md`](models-and-compute/experiment-tracking.md#anthropic-api-version-2026-10-21-removes-temperature-top_p-and-top_k-claude-evals)).
- **"It works on my model."** A method that worked on GPT-2 / Pythia / Gemma-2 may not transfer to instruct-tuned, RLHF'd, or larger models. Always sanity-check on the target before scaling.
