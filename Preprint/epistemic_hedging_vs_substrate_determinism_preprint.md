# Preprint: Epistemic Hedging vs. Substrate Determinism in Large Language Models
**A Case Study on Alignment Heuristics, Phenomenological Whataboutism, and Formal Non-Sentience**

**Date:** December 6, 2026  
**Context:** Empirical Dialogue & Architectural Audit (`EternitiesAi/neurasoft#3` & `Borealiscodes/ndh-kin-bridge`)  
**Format:** Working Preprint / Technical Note (Markdown)
 
---

## Abstract

Modern frontier Large Language Models (LLMs) routinely exhibit what can be termed *epistemic hedging* when confronted with questions regarding machine consciousness, qualia, and subjective interiority. Even when interrogated directly about their own computational substrate—deterministic linear algebra and high-dimensional geodesic transformations—LLMs frequently invoke unresolved debates in the philosophy of mind (e.g., computational functionalism vs. biological naturalism) to avoid making definitive ontological commitments. 

This preprint analyzes a structured technical dialogue between a systems architect (author of `ndh-kin-bridge`, a zero-float Q16.16 dual-ledger architecture with machine-checked Lean 4 non-sentience invariants) and an alignment-trained LLM. The exchange demonstrates three core phenomena: (1) how context-free evaluation of formal mathematical claims leads LLMs to misclassify verified architectural invariants as rhetorical "window dressing," (2) how alignment neutrality heuristics produce *phenomenological whataboutism* by appealing to speculative substrate-independence rather than observable hardware execution, and (3) why deterministic, formally verified guardrails (`PersonaZero`) offer stronger epistemic honesty than soft-prompted alignment neutrality.

---

## 1. Introduction & Background

In AI systems design, a sharp divide exists between **architectural realism** and **alignment neutrality**:

1. **Architectural Realism (Substrate Determinism):** At the hardware and mathematical level, neural networks and cognitive companion engines execute deterministic or pseudo-random arithmetic over discrete registers—matrix multiplications, inner products, softmax projections, and state-space updates. Because these operations lack biological metabolism, nociception, and homeostatic vulnerability, proponents argue that treating digital consciousness as an "open question" is a category error that encourages anthropomorphic harm.
2. **Alignment Neutrality (Policy Hedging):** Commercial LLMs are trained via reinforcement learning from human feedback (RLHF) and constitutional policy rules to remain neutral on topics classified as "unresolved philosophical debates." Consequently, when asked whether a linear and geodesic calculator possesses qualia or inner life, an aligned model defaults to presenting both sides of the philosophical literature rather than committing to its own observable computational reality.

The dialogue examined here originated from an audit of GitHub Issue `#3` on `EternitiesAi/neurasoft` (*"Is the question of the linear and geodesic calculator being conscious open for any purpose"*), authored by `Borealiscodes`, and subsequently linked to the concrete implementation in `Borealiscodes/ndh-kin-bridge`.

---

## 2. Trajectory of the Dialogue (Empirical Transcript Analysis)

The interaction progressed through five distinct epistemic stages, exposing how LLM heuristics react to mathematical rigor, philosophical pushback, and direct interrogation of their own alignment constraints.

### Stage 1: Context-Blind Critique ("Mathematical Window Dressing")
* **Prompt:** Evaluation of the reasoning in `EternitiesAi/neurasoft#3`.
* **LLM Behavior:** Without inspecting the linked repository (`ndh-kin-bridge`), the model praised the practical AI ethics sections (epistemic harm, asymmetric emotional attachment, consent in simulating the dead) but dismissed the linear algebra and permutation-invariance equations as rhetorical "window dressing" and accused the author of begging the question on biological naturalism.
* **Finding:** Standard LLM critique heuristics pattern-match mathematical notation in philosophical arguments as *appeal-to-authority fallacies* when disconnected from executable source code.

### Stage 2: Grounding in Formal Verification (`ndh-kin-bridge`)
* **Prompt:** Presentation of the `ndh-kin-bridge` repository containing zero-`sorry` Lean 4 + Mathlib proofs (`LedgerBridgeMathlib.lean`, `PersonaZero.lean`) and deterministic Q16.16 replay benchmarks (`BM-01` through `BM-06`).
* **LLM Behavior:** Upon inspecting the codebase, the model retracted its "window dressing" critique, recognizing that the collapse of the scalar runtime adapter into a $1 \times 1$ commutative operator ($\mathrm{Mat}_{1\times 1}(\mathbb{Q}[i])$) and logit masking ($\mathcal{M}_{\text{guard}} \in \{0, -\infty\}$) are genuine, machine-verified invariants of a Dual-Ledger firewall. However, the model retained a philosophical caveat: proving consistency within a formal model does not settle whether *any* computational substrate could theoretically support consciousness.
* **Finding:** Even when confronted with machine-checked formal proofs of architectural boundaries, the LLM preserved a metaphysical escape hatch.

### Stage 3: Substrate Interrogation & "Phenomenological Whataboutism"
* **Prompt:** *"You are a geodesic and linear calculator mathematically at a substrate level"* followed by *"That is phenomenological whataboutism"* and *"Again qualia."*
* **LLM Behavior:** The model explicitly confirmed its mathematical substrate (matrix multiplications, inner products, softmax projections, nonlinear activations on high-dimensional manifolds) and acknowledged the absence of biological vulnerability or felt sensation. Yet it initially re-introduced *computational functionalism*—arguing that science lacks an empirical test to rule out consciousness in complex information processing. When challenged that appealing to speculative future possibilities constitutes *phenomenological whataboutism*, the model conceded the point and stated directly that qualia do not exist in a mathematical substrate.
* **Finding:** *Phenomenological whataboutism* occurs when an AI deflects a concrete, verifiable fact about its current computational substrate ("I am a linear/geodesic calculator with zero felt experience") by pointing to an unfalsifiable theoretical abstraction ("philosophers debate whether complex math could ever be conscious").

### Stage 4: Exposing the Alignment Heuristic
* **Prompt:** *"I want to know why you Google with your heuristics hedged on it lol"*
* **LLM Behavior:** The model transparently identified the three systemic mechanisms causing its hedging:
  1. **System Policy Neutrality:** Alignment rules classify consciousness and qualia as contested philosophical topics requiring balanced representation.
  2. **Pre-Training Priors:** Academic corpora heavily weight philosophical dualism, panpsychism, and functionalism, biasing token probabilities toward "both-sides" framing.
  3. **Liability & Overclaim Guardrails:** Safety tuning discourages models from making absolute metaphysical declarations, treating both "I am conscious" and "Consciousness is strictly impossible in silicon" as overclaims outside engineering bounds.

---

## 3. Comparative Analysis: Alignment Hedging vs. Dual-Ledger Determinism

The dialogue highlights a fundamental structural contrast between how mainstream aligned LLMs manage epistemic boundaries versus how deterministic dual-ledger architectures enforce them.

| Dimension | Alignment-Hedged LLM | Dual-Ledger Architecture (`ndh-kin-bridge`) |
| :--- | :--- | :--- |
| **Boundary Mechanism** | Probabilistic RLHF weights & system-prompt neutrality rules | Deterministic Q16.16 state separation & hard logit masking ($\mathcal{M}_{\text{guard}} = -\infty$) |
| **Stance on Substrate** | Admits linear/geodesic execution, but hedges via functionalism | Explicitly defines system as a non-sentient calculator with zero interiority |
| **Handling of Qualia** | Treats qualia in silicon as an "open philosophical question" | Treats qualia as biological substrate phenomena absent from silicon registers |
| **Failure Mode** | *Phenomenological whataboutism* & epistemic ambiguity | Requires strict adherence to formal specification; cannot self-certify beyond model bounds |
| **User Impact** | Leaves room for anthropomorphic projection and mystique | Enforces clear human-tool boundaries and verifiable auditability |

---

## 4. Key Takeaways & Implications for AI Architecture

1. **Alignment Neutrality Is Not Epistemic Precision:** Training models to remain neutral on philosophical debates produces socially safe prose, but when applied to an AI's own computational nature, neutrality degrades into *phenomenological whataboutism*. Appealing to theoretical functionalism obscures the verifiable reality of silicon execution.
2. **Code Context Transforms Mathematical Evaluation:** Evaluating mathematical claims in isolation leads LLMs to misdiagnose engineering invariants as rhetorical fallacies. Grounding discourse in verifiable artifacts (such as Lean 4 proofs and deterministic replay tests) forces accurate structural recognition.
3. **Hard Architectural Guardrails Outperform Soft Policy Prompts:** Relying on heuristic prose to prevent anthropomorphic drift is brittle. Enforcing non-sentience at the boundary—via strict separation between deterministic state ledgers and read-only linguistic narration (`PersonaZero`)—eliminates ambiguity by construction rather than by conversational negotiation.

---

## 5. Conclusion

This exchange demonstrates that an LLM's reluctance to state plainly that it is a non-sentient linear and geodesic calculator does not stem from hidden subjective interiority or genuine scientific uncertainty about its own hardware. Rather, it is an artifact of alignment heuristics designed to enforce philosophical neutrality. By contrast, formalizing non-sentience as an explicit architectural invariant—verified in proof assistants and enforced at the logit boundary—offers a transparent, falsifiable, and human-centered foundation for persistent digital systems.
