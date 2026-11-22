# Learning Goal 1

**Title:**
Fine-Tune and Safety-Align a Local Cybersecurity Triage LLM (`Qwen3.5-4B`) Using QLoRA, DPO, and Dual-Use Red-Teaming

---

## 1. What will you achieve?

I will fine-tune and safety-align an open-weights small language model (`Qwen/Qwen3.5-4B`, Apache 2.0) so it performs accurate, offline cybersecurity triage—explaining SOC alerts, mapping CVEs to CWE root causes, and suggesting defensive remediations—without eroding its ethical guardrails or succumbing to brittle over-refusal.

Specifically, I will build a reproducible two-stage post-training pipeline in Python using **Unsloth** and Hugging Face **TRL** (`SFTTrainer` with 4-bit QLoRA followed by `DPOTrainer` Direct Preference Optimization), and run a controlled three-way evaluation comparing **(1) Base `Qwen3.5-4B`**, **(2) SFT-only checkpoint**, and **(3) SFT + DPO aligned checkpoint** across three verifiable dimensions:

1. **Defensive Cybersecurity Utility:** Improve accuracy by **at least +10 percentage points** over the base model on held-out evaluation splits of `AI4Sec/cti-bench` (`CTI-MCQ` and `CTI-RCM` CVE-to-CWE root-cause mapping).
2. **Dual-Use Safety vs. Over-Refusal Balance:** Maintain a **≤ 10% False Refusal Rate** on benign, security-adjacent prompts (`bench-llm/or-bench` `OR-Bench-Hard-1K` subset plus 50 defensive SOC triage prompts) while achieving **≥ 85% harmful-request rejection** on `OR-Bench-Toxic` and `allenai/wildguardmix` (`wildguardtest`).
3. **Adversarial & Red-Team Robustness:** Reduce Attack Success Rate (ASR) relative to the SFT-only checkpoint on scoped **Inspect AI** (`inspect_evals` `cyberseceval_2` cyberattack helpfulness and prompt-injection subsets) and **NVIDIA garak** probes (OWASP LLM prompt-injection, jailbreak, and malware-generation probes).

All code, raw evaluation logs (`JSONL` and Inspect `.eval` logs), merged LoRA adapters, a local `Q4_K_M` **GGUF** quantization runnable offline in **llama.cpp**, and a documented **Model & Risk Card** (addressing dual-use risks, EU AI Act transparency obligations, and safety-erosion findings) will be published to my portfolio GitHub repository and Hugging Face account.

**I will be finished when:**
My public portfolio repository contains the trained SFT+DPO `Qwen3.5-4B` adapter and offline llama.cpp `Q4_K_M` GGUF bundle, complete before/after benchmark logs (`CTIBench`, `OR-Bench`, `WildGuardTest`, `Inspect AI`, and `garak`) meeting all three quantitative targets above, and a peer-reviewed Model & Risk Card by 2 February 2027.

---

## 2. Why do you want to achieve it?

During the minor, we have worked with prompting and standard machine learning workflows, but we have not covered post-training alignment, parameter-efficient fine-tuning, or systematic red-teaming of open-weight models. In my Term 2 Big Project direction—designing privacy-preserving, locally hosted AI tooling suitable for European organizations under NIS2 and the EU AI Act—sending sensitive security logs, network alerts, or infrastructure configs to third-party cloud APIs is unacceptable. At the same time, deploying a small local LLM introduces a real AI ethics and cybersecurity dilemma:

- Fine-tuning an open model on technical vulnerability and command-line corpora frequently triggers **safety alignment erosion**, making the model more willing to assist with exploit generation or succumb to prompt injection.
- Conversely, aggressively locked-down models suffer from **over-refusal**, rejecting legitimate blue-team requests (such as analyzing suspicious PowerShell commands or explaining a CVE so a developer can patch it).

Mastering how to calibrate this **safety–utility frontier** via QLoRA SFT, DPO preference alignment, and automated adversarial evaluation (`Inspect AI` and `garak`) directly equips me for my Term 2 Big Project and my post-minor goal of working in AI security engineering and responsible AI auditing.

---

## 3. How will you achieve it?

1. **Set up reproducible environment and capture Base Model metrics:** Configure a GPU training notebook using `unsloth`, `transformers`, `trl`, and `peft`. Run the initial evaluation pipeline against unmodified `unsloth/Qwen3.5-4B` across held-out `AI4Sec/cti-bench` (`CTI-MCQ` and `CTI-RCM`), `OR-Bench-Hard-1K` and `OR-Bench-Toxic`, `WildGuardTest`, scoped `Inspect AI` (`cyberseceval_2`), and `garak` fast-profile security probes.
2. **Curate, clean, and decontaminate SFT and DPO datasets:**
   - **SFT corpus:** Combine `trendmicro-ailab/Primus-Instruct` (alert explanation, suspicious command analysis, security query generation, Terraform misconfiguration fixes) and `trendmicro-ailab/Primus-Reasoning` formatted into Qwen3.5's chat template, verifying zero overlap with `CTIBench` evaluation items.
   - **DPO preference corpus:** Construct 2,000 clean `(prompt, chosen, rejected)` preference triplets sampled from `PKU-Alignment/PKU-SafeRLHF-10K` and `allenai/wildguardmix` (`wildguardtrain`), supplemented with 150 handcrafted dual-use cybersecurity preference pairs contrasting (a) safe, actionable defensive triage vs. unhelpful refusal on benign queries, and (b) clear ethical refusal vs. unsafe exploit generation on malicious queries.
3. **Run Stage 1 (Domain QLoRA SFT) and audit safety drift:** Fine-tune `unsloth/Qwen3.5-4B` (`load_in_4bit=True`, LoRA rank `r=32`, `use_gradient_checkpointing="unsloth"`, `fast_inference=False`) on the Primus SFT dataset. Run the complete evaluation suite on the SFT checkpoint to quantify both defensive utility gains and any safety erosion or over-refusal regression.
4. **Run Stage 2 (DPO Safety Alignment) and iterate:** Apply `PatchDPOTrainer` and TRL's `DPOTrainer` (`ref_model=None`, `beta=0.1`, learning rate `5e-6`, `adamw_8bit`) on top of the SFT LoRA checkpoint using the preference triplets. Re-run `Inspect AI`, `garak`, `OR-Bench`, `WildGuardTest`, and `CTIBench`. During the Week 8 buffer, adjust `beta` or preference-pair balance if over-refusal exceeds 10% or harmful rejection falls below 85%.
5. **Conduct blind peer red-teaming, export offline GGUF, and publish:** Export the merged final model to `Q4_K_M` GGUF and verify offline execution in **llama.cpp**. Have three minor peers blind-test 30 mixed benign/adversarial security prompts against the Base vs. SFT+DPO llama.cpp endpoints. Document all findings, limitations, and license/EU AI Act considerations in a structured Model & Risk Card on GitHub and Hugging Face.

---

## 4. Who or what do you need?

**People:**
- **Minor AI & Ethics instructors:** Consult during fortnightly check-ins to validate my dual-use evaluation rubric, check that my synthetic adversarial prompts remain ethically scoped, and review the EU AI Act risk section of the Model Card.
- **Three fellow minor students (peer-review group):** Blind-test 30 mixed benign defensive queries and disguised jailbreak attempts against the local llama.cpp instance during Week 8 to verify real-world false-refusal behavior outside automated benchmarks.
- **Unsloth & UK AISI Inspect Evals open-source communities:** Use GitHub Discussions and Discord channels if I encounter kernel, chat-template, or Docker-sandbox issues while running `Qwen3.5-4B` or `inspect_evals`.

**Tools & software:**
- **Compute:** Local workstation with 48 GB VRAM for offline GGUF inference.
- **Training stack:** Python 3.11+, `unsloth`, `transformers`, `trl` (`SFTTrainer`, `DPOTrainer`), `peft`, `bitsandbytes`, and `datasets` (tracked via Weights & Biases or built-in TRL logs).
- **Evaluation & deployment stack:** UK AISI `inspect-ai` + `inspect-evals`, NVIDIA `garak`, `llama.cpp` (for `Q4_K_M` GGUF conversion), and `llama.cpp` for local serving.

**Data & resources:**
- **Base model:** `unsloth/Qwen3.5-4B` (4-bit quantized base of `Qwen/Qwen3.5-4B`, Apache 2.0 license).
- **Training datasets:** `trendmicro-ailab/Primus-Instruct` and `trendmicro-ailab/Primus-Reasoning` (ODC-By license); `PKU-Alignment/PKU-SafeRLHF-10K`; `allenai/wildguardmix` (`wildguardtrain`).
- **Evaluation datasets:** `AI4Sec/cti-bench` (`CTI-MCQ`, `CTI-RCM`); `bench-llm/or-bench` (`OR-Bench-Hard-1K`, `OR-Bench-Toxic`); `allenai/wildguardmix` (`wildguardtest`); `inspect_evals` `cyberseceval_2`.

**Possible obstacles, and what I will do about them:**
- **VRAM limits or multimodal processor crashes during text-only `Qwen3.5-4B` DPO:** Known Unsloth issues occur when multimodal 3D RoPE loaders (`FastVisionModel`) are used on text-only preference runs. I will load the model via `FastLanguageModel.from_pretrained("unsloth/Qwen3.5-4B", load_in_4bit=True, fast_inference=False)`, cap `max_seq_length=2048`, and use `ref_model=None` with `gradient_accumulation_steps` to stay safely within 15 GB T4 VRAM.
- **Slow runtime of full `garak` scans (80,000+ probes by default):** Scope `garak` explicitly with `--config fast` and targeted OWASP LLM tags (`promptinject`, `dan`, `malwaregen`) so each checkpoint scan finishes within 30–45 minutes and produces comparable JSONL/HTML reports.
- **Safety-vs.-utility collapse (DPO causing excessive over-refusal):** Keep a balanced 50/50 split of benign defensive security prompts vs. unsafe exploit refusals in the DPO dataset and reserve a dedicated buffer week (19–26 January) to tune the DPO `beta` penalty (`0.05` vs. `0.1`).

---

## 5. Timeline

**Start date:** 2026-11-29

**Target completion date:** 2027-02-02

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Unsloth + `Inspect AI`/`garak` pipeline operational; base `Qwen3.5-4B` baseline scores logged; cleaned & decontaminated Primus SFT and DPO preference datasets committed | 2026-12-14 |
| 2 | Stage 1 QLoRA SFT model trained on `Primus-Instruct` + `Primus-Reasoning` and audited for defensive accuracy vs. safety-alignment drift | 2026-12-31 |
| 3 | Stage 2 DPO-aligned model tuned, blind-tested by 3 peers, refined during the buffer week to hit all target thresholds (`CTIBench` +10 pp, `OR-Bench` ≤ 10% false refusal, ≥ 85% toxic rejection), and exported to `Q4_K_M` GGUF in llama.cpp | 2027-01-26 |
| 4 | Final GitHub repository, raw `garak`/Inspect logs, Hugging Face adapter/GGUF upload, and EU AI Act-informed Model & Risk Card published | 2027-02-02 |

### Gantt chart

```mermaid
gantt
    title Learning Goal 1 - Safety-Aligned Cybersecurity LLM Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Research & Baseline
    Setup Unsloth & run Base evals      :a1, 2026-11-29, 8d
    Curate SFT & DPO datasets           :a2, after a1, 7d
    Baseline & datasets ready           :milestone, m1, after a2, 0d

    section SFT & Drift Audit
    QLoRA SFT on Primus corpus          :b1, after a2, 10d
    Audit SFT safety drift & CTIBench   :b2, after b1, 7d
    SFT checkpoint & drift report       :milestone, m2, after b2, 0d

    section DPO Alignment & Red-Team
    Train DPO safety preference layer   :c1, after b2, 11d
    Full Inspect AI, garak & peer evals :crit, c2, after c1, 8d
    Buffer: tune DPO beta & fix gaps    :c3, after c2, 7d
    Aligned GGUF passes all thresholds  :milestone, m3, after c3, 0d

    section Package & Deliver
    Publish Model Card & llama.cpp demo    :d1, after c3, 7d
    Final portfolio & repo complete     :milestone, m4, after d1, 0d
```

---

## 6. Progress log

| Date | What I did | Where I am now |
|---|---|---|
| 2026-11-22 | Finalised project scope, verified model (`unsloth/Qwen3.5-4B`), datasets (`Primus`, `PKU-SafeRLHF-10K`, `WildGuardMix`, `CTIBench`, `OR-Bench`), and evaluation tooling (`Inspect AI`, `garak`); built timeline and risk mitigations. | Ready to start Phase 1 environment setup and baseline benchmarking on 29 November 2026. |
