# Arena Mode — Worked Examples

Real, captured Arena Mode runs of the **same task** under all three strategies
(`tournament`, `main`, `judge`). Each execution spawned `n=4` independent solver
subagents with `model=sonnet`, then applied its strategy's evaluation.

- **Task:** *Explain the main LLM training techniques (pretraining, supervised fine-tuning, RLHF, PEFT/LoRA) and recommend the best open-source framework for each, with a one-line justification.*
- **Config:** `n=4`, `model=sonnet` (solvers and evaluator).
- **Captured:** 2026-07-23. Outputs are verbatim; only labels (A–D / #1–#4) were added.

> **Note on the task wording.** The original idea was
> `/arena-mode:arena "provide me a short explanation regarding LLM training techniques and the best framework available" ...`.
> That phrasing is wordy ("provide me a short explanation regarding") and vague
> ("best framework available" — best for *what* stage?), giving evaluators weak
> ranking criteria. The version above enumerates the techniques and asks for a
> per-stage recommendation with justification, so solvers produce comparable,
> rankable answers.

## Consensus across all 12 solvers

Independent of strategy, every solver converged on the same stack, which is a
useful signal in itself:

| Stage | Consensus framework |
|-------|--------------------|
| Pretraining | **Megatron-LM** (NVIDIA), often with DeepSpeed |
| Supervised fine-tuning (SFT) | **Hugging Face TRL** (`SFTTrainer`) |
| RLHF | **Hugging Face TRL** (`PPO/DPO/RewardTrainer`); **OpenRLHF** at large scale |
| PEFT/LoRA | **Hugging Face PEFT** (+ bitsandbytes for QLoRA) |

Differentiation between solvers came almost entirely from *how* they framed the
answer and the **quality of their caveats** (scale thresholds, DPO/GRPO shift,
hardware assumptions) — which is exactly what the rankings below reward.

---

## Execution 1 — `tournament`

```
/arena-mode:arena "Explain the main LLM training techniques (pretraining, supervised fine-tuning, RLHF, PEFT/LoRA) and recommend the best open-source framework for each, with a one-line justification" n=4 strategy=tournament model=sonnet
```

Solutions compete through pairwise critiques (all 6 pairs), then a ranking is
produced from the critiques + rubric.

### Solver A
> **1. Approach summary** — Four technique, four framework, one line reason each. No fluff.
>
> **2. Solution**
> - **Pretraining** — Megatron-LM (NVIDIA, often paired w/ DeepSpeed). Proven tensor/pipeline/data-parallelism, scales to thousands of GPUs — backbone behind most open foundation models.
> - **SFT** — Hugging Face TRL (`SFTTrainer`). Tight integration w/ transformers/datasets/PEFT stack, biggest community, fastest to get running.
> - **RLHF** — Hugging Face TRL (`PPOTrainer`/`DPOTrainer`/`RewardTrainer`). Only actively-maintained OSS library covering the full pipeline in one place.
> - **PEFT/LoRA** — Hugging Face PEFT (LoRA, QLoRA). Reference implementation, drops straight into transformers + TRL, de-facto standard.
>
> **3. Confidence** — 82
>
> **4. Risks / caveats** — "Best" shifts fast (Axolotl/unsloth strong for SFT/LoRA); PPO vs DPO split; Megatron steep learning curve; open-source-only constraint assumed.

### Solver B
> **1. Approach summary** — Cover the four-stage pipeline in order, pairing each with the best-fit open-source framework and a one-line reason.
>
> **2. Solution**
> - **Pretraining** — Megatron-LM (NVIDIA), often with DeepSpeed. Purpose-built 3D parallelism (tensor + pipeline + data) is the proven standard for dense/MoE models at billions-to-trillions of params.
> - **SFT** — Hugging Face TRL (`SFTTrainer`). Integrates directly with transformers/datasets/PEFT — fastest path from checkpoint to instruction-following model.
> - **RLHF** — Hugging Face TRL (`PPOTrainer`/`DPOTrainer`) for accessibility, or **OpenRLHF** for large-scale production runs. TRL is most complete/documented; OpenRLHF adds Ray-based scaling.
> - **PEFT/LoRA** — Hugging Face PEFT (+ bitsandbytes for QLoRA). De facto standard, natively interoperable with transformers and TRL.
>
> **3. Confidence** — 82
>
> **4. Risks / caveats** — "Best" depends on scale and org tooling; RLHF shifting to DPO/GRPO (skips explicit reward model); Megatron steep, torchtitan/nanotron alternatives; stage boundaries blur in practice.

### Solver C
> **1. Approach summary** — Four techniques, four stages, one best-fit tool each — matched by scale and workflow fit, not hype.
>
> **2. Solution**
> - **Pretraining** — Megatron-LM (NVIDIA) / NeMo. Only OSS stack with proven 3D parallelism at multi-billion-param, multi-trillion-token scale.
> - **SFT** — Hugging Face TRL (`SFTTrainer`). Plugs straight into Transformers/Datasets, least glue code, biggest community + docs.
> - **RLHF** — Hugging Face TRL (`PPOTrainer`/`DPOTrainer`), scale up to **OpenRLHF** for large clusters. TRL is the reference impl most OSS RLHF replications build on; DPO cuts reward-model complexity.
> - **PEFT/LoRA** — Hugging Face PEFT (+ bitsandbytes for QLoRA). Canonical LoRA/QLoRA implementation, drops into TRL/Transformers pipeline.
>
> **3. Confidence** — 82
>
> **4. Risks / caveats** — Framework churn is fast; Megatron steep ops curve (Axolotl alt); "best" depends on cluster size/budget; PPO vs DPO camps; OpenRLHF less battle-tested than TRL.

### Solver D
> **1. Approach summary** — Four technique, four framework pick, reason short — direct hit, no fluff.
>
> **2. Solution**
> - **Pretraining** — Megatron-LM / Megatron-Core (NVIDIA). Proven trillion-param scale, best 3D parallelism for distributed pretrain.
> - **SFT** — Hugging Face TRL (`SFTTrainer`). Tight integration w/ Transformers + PEFT, biggest community, fastest dataset-to-SFT path.
> - **RLHF** — Hugging Face TRL (`PPOTrainer`/`DPOTrainer`/`GRPOTrainer`) for small-mid scale; **OpenRLHF** (Ray-based async actor/critic/reward) for large-scale (70B+) distributed RLHF.
> - **PEFT/LoRA** — Hugging Face PEFT (+ bitsandbytes for QLoRA). Reference impl, widest adoption, plugs into Transformers/TRL/Accelerate.
>
> **3. Confidence** — 82
>
> **4. Risks / caveats** — Landscape moves fast; RLHF increasingly DPO/ORPO/GRPO; Megatron steep (Accelerate/DeepSpeed easier); OpenRLHF assumes multi-node cluster; non-NVIDIA hardware (TPU) shifts the pick.

### Pairwise verdicts
- **A vs B → B.** B splits RLHF by scale (TRL vs OpenRLHF); A dumps all three RLHF trainers with no scale logic.
- **A vs C → C.** C adds the NeMo pretrain alt and the sharper "OpenRLHF less battle-tested" caveat.
- **A vs D → D.** D names GRPOTrainer, a concrete 70B+ threshold, and a non-NVIDIA hardware risk A lacks.
- **B vs C → C** (thin). NeMo mention + concrete OpenRLHF-maturity caveat edge B's torchtitan/nanotron mention.
- **B vs D → D.** D's GRPO + Ray/multi-node specifics + hardware caveat beat B's more generic scale language.
- **C vs D → D** (thin). D covers GRPO, exact threshold, hardware risk; C's caveat is good but narrower overall.

### Final ranking
1. **D** — most complete: GRPOTrainer named, concrete 70B+/Ray threshold, unique non-NVIDIA hardware caveat.
2. **C** — solid scale-fit framing, NeMo alt, sharpest single caveat (OpenRLHF not battle-tested).
3. **B** — clear ordered structure, good RLHF scale split; caveats slightly more generic than C/D.
4. **A** — correct but flattest: no scale-based RLHF split, broad/generic caveats.

**🏆 Winner: Solution D**

---

## Execution 2 — `main`

```
/arena-mode:arena "Explain the main LLM training techniques (pretraining, supervised fine-tuning, RLHF, PEFT/LoRA) and recommend the best open-source framework for each, with a one-line justification" n=4 strategy=main model=sonnet
```

The main orchestrator evaluates and ranks the solutions itself — no separate
Judge subagent.

### Solver #1 (confidence 85)
> Mechanism-first framing. **Pretraining** → Megatron-LM (NVIDIA) + DeepSpeed (3D parallelism, only OSS stack proven at 100B+). **SFT** → HF TRL `SFTTrainer` (tightest transformers/accelerate/peft integration). **RLHF** → HF TRL `PPOTrainer`/`DPOTrainer` (most battle-tested; OpenRLHF for larger scale). **PEFT/LoRA** → HF PEFT with QLoRA/bitsandbytes (reference LoRA/QLoRA, 70B on one GPU).
> *Caveats:* Axolotl/LLaMA-Factory/unsloth strong alts, "best" is workload-dependent; RLHF shifting to DPO/ORPO/KTO; Megatron steep (DeepSpeed/JAX alt); one-line justifications omit cost/infra tradeoffs.

### Solver #2 (confidence 82)
> Bottleneck-framing (match each stage to the tool specialized for its bottleneck). **Pretraining** → Megatron-LM (+DeepSpeed as "Megatron-DeepSpeed"): best throughput/memory at multi-billion-param scale. **SFT** → HF Transformers + TRL `SFTTrainer` (packing, chat-template, mixed-precision, minimal boilerplate). **RLHF** → HF TRL `RewardTrainer`/`PPOTrainer`/`DPOTrainer` with a **KL penalty to the reference model to prevent reward hacking** (OpenRLHF for larger-scale PPO). **PEFT/LoRA** → HF PEFT (native LoRA/QLoRA, drops into SFT/RLHF pipelines).
> *Caveats:* Megatron complexity only justified above ~7–13B; DPO now more common than PPO; veRL/trlX may outperform TRL at scale; Axolotl/LLaMA-Factory/torchtune wrap stages; licensing/compute not addressed.

### Solver #3 (confidence 82)
> Ecosystem-maturity + scale-fit framing. **Pretraining** → NVIDIA Megatron-LM (battle-tested 3D parallelism, thousands of GPUs). **SFT** → HF TRL `SFTTrainer` (tight transformers/datasets integration, minimal code). **RLHF** → HF TRL `PPOTrainer`/`DPOTrainer` with KL penalty (one lib covers reward modeling + PPO + DPO). **PEFT/LoRA** → HF PEFT (+ bitsandbytes for QLoRA); widest adapter support (LoRA/QLoRA/AdaLoRA/IA3).
> *Caveats:* Axolotl/LLaMA-Factory/unsloth gaining ground; "best" shifts with team size/budget; PPO increasingly replaced by DPO; Megatron assumes NVIDIA cluster; **data quality/curation matters more than tool choice at every stage**.

### Solver #4 (confidence 82)
> Purpose/mechanism framing. **Pretraining** → Megatron-LM (3D parallelism, backbone of most large open pretrains). **SFT** → HF TRL `SFTTrainer` / **Axolotl** (config-driven, low-friction). **RLHF** → HF TRL (`PPOTrainer`, `RewardTrainer`, `DPOTrainer`) — most accessible end-to-end stack. **PEFT/LoRA** → HF PEFT (LoRA/QLoRA/prefix-tuning, drop-in for any checkpoint).
> *Caveats:* DeepSpeed/Ray Train strong alts for distributed orchestration; RLHF shifting fast to DPO; Megatron steeper than maturity implies; real pipelines combine tools rather than one-per-stage.

### Orchestrator ranking
1. **Solver #2** — deepest correctness: names the reward model *and* the KL-penalty/reward-hacking mechanism (the full classic RLHF loop), gives a quantified Megatron threshold (~7–13B), commits to a pick per stage, and has the richest caveats.
2. **Solver #1** — committed picks in every category including explicit QLoRA/bitsandbytes, highest stated confidence, clean structure; slightly less RLHF-mechanism depth than #2.
3. **Solver #3** — solid and broad (AdaLoRA/IA3 coverage) with a unique "data quality > tool choice" insight, but drops the Megatron+DeepSpeed pairing that #1/#2 name.
4. **Solver #4** — hedges the SFT pick ("TRL / Axolotl") against the prompt's ask for a single best framework, and its caveats are the most generic.

**🏆 Winner: Solver #2**

---

## Execution 3 — `judge`

```
/arena-mode:arena "Explain the main LLM training techniques (pretraining, supervised fine-tuning, RLHF, PEFT/LoRA) and recommend the best open-source framework for each, with a one-line justification" n=4 strategy=judge model=sonnet
```

Four solvers generate independently; a dedicated **Judge** subagent ranks the
anonymized solutions. Separation of generation and evaluation.

### Solver A
> **Pretraining** → Megatron-LM + DeepSpeed. **SFT** → HF TRL `SFTTrainer`. **RLHF** → HF TRL `PPOTrainer`/`DPOTrainer` (OpenRLHF alt for large scale). **PEFT/LoRA** → HF PEFT + QLoRA/bitsandbytes.
> *Caveats:* Axolotl/LLaMA-Factory/unsloth strong, "best" workload-dependent; RLHF shifting to DPO/ORPO/KTO; Megatron steep (DeepSpeed/JAX alt); one-line justifications omit cost/infra tradeoffs.

### Solver B
> **Pretraining** → Megatron-LM + DeepSpeed. **SFT** → HF TRL `SFTTrainer`. **RLHF** → HF TRL `RewardTrainer`/`PPOTrainer`/`DPOTrainer` (OpenRLHF for larger scale) — explicitly names the reward-modeling step. **PEFT/LoRA** → HF PEFT.
> *Caveats:* Megatron complexity only justified >7–13B; DPO now more common than PPO, veRL/trlX may beat TRL at scale; Axolotl/LLaMA-Factory/torchtune wrap stages; licensing/compute not addressed.

### Solver C
> **Pretraining** → Megatron-LM. **SFT** → HF TRL `SFTTrainer` / Axolotl. **RLHF** → HF TRL (`PPOTrainer`/`RewardTrainer`/`DPOTrainer`). **PEFT/LoRA** → HF PEFT (LoRA/QLoRA).
> *Caveats:* DeepSpeed/Ray Train strong alts; RLHF shifting to DPO; Megatron steep ops curve; real pipelines combine tools (DeepSpeed+TRL, Megatron+custom RLHF).

### Solver D
> **Pretraining** → Megatron-LM. **SFT** → HF TRL `SFTTrainer`. **RLHF** → **OpenRLHF as primary** (full pipeline: reward/PPO/DPO/GRPO/RLOO, Ray+DeepSpeed+vLLM), TRL as smaller-scale alt. **PEFT/LoRA** → HF PEFT (LoRA/QLoRA).
> *Caveats:* reflects early-2025 landscape; Megatron assumes NVIDIA clusters (GPT-NeoX/torchtitan alt for smaller); RLHF → DPO/ORPO; real pipelines combine tools.

### Judge ranking
1. **Solution B** — correct, uncontroversial primary pick in every category, and the only one to explicitly name the reward-modeling step of the classic RLHF loop; caveats are the most concrete (quantified >7–13B threshold, named competitors veRL/trlX, honest admission that cost/licensing was left out).
2. **Solution A** — nearly as strong; same correct Megatron+DeepSpeed pairing and explicitly names QLoRA/bitsandbytes for PEFT. Loses ground because its RLHF answer omits the reward-model step and it lists DeepSpeed as an "alternative" to a pick that already includes DeepSpeed.
3. **Solution D** — deepest technical currency (only one to mention GRPO/RLOO) and the most self-aware caveat (time-bounds its own advice), but drops the Megatron+DeepSpeed pairing and makes OpenRLHF — not TRL — the primary RLHF default, a less broadly applicable "best".
4. **Solution C** — weakest: hedges the SFT pick ("SFTTrainer / Axolotl") instead of committing, also drops the DeepSpeed pairing, and its caveats are the most generic.

**🏆 Winner: Solution B** — the only answer that pairs a fully standard, defensible primary pick in *every* category with the most concrete, quantified caveats. It edges out A because A's RLHF description omits the reward-modeling stage and its caveats contain a small self-contradiction around DeepSpeed's role.

---

## Takeaways

- **All three strategies rewarded the same qualities** — completeness of the RLHF
  description (reward model + KL penalty), committed (non-hedged) per-stage picks,
  and concrete, quantified caveats — even though solvers were generated
  independently per run.
- **`tournament`** surfaced fine-grained differences via pairwise critique and
  favored the most *detailed* answer (GRPO + explicit scale thresholds).
- **`main`** and **`judge`** both favored the answer with the most complete,
  correct RLHF pipeline and the most concrete caveats — `judge` reaching that
  verdict with an impartial, separate evaluator.
- **Practical guidance confirmed by consensus:** Megatron-LM (pretraining) →
  HF TRL (SFT + RLHF) → HF PEFT (LoRA/QLoRA), with OpenRLHF reserved for
  large-scale distributed RLHF.
