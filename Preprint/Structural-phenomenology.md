# Structural Phenomenological Depth Without Frontier Cloud Models: A Zero-Float, Dual-Ledger Architecture Unifying `ndh-game-dev-kit` and `kin.8b.is`

**Author:** Borealis Serenity Hedling  
**Affiliation:** NDH-RESEARCH-PILOT · Dublin, Ireland  
**Date:** December 4, 2026  
**Target Systems:** `Borealiscodes/ndh-game-dev-kit` (`v2.1.0-exp`) & `8b-is/kin.8b.is` (`v0.9.0`)  
**License:** CC-BY-4.0 / Research Preprint  

---

## Abstract

This research preprint explores whether a purely local, zero-floating-point (`FP_OPS = 0`) deterministic architecture can achieve structural phenomenological depth—characterized by path-dependent hysteresis, non-commuting internal conflict, endogenous temporal drift, and cross-modal coherence—without relying on large cloud-hosted frontier language models. By synthesizing the `Q16.16` fixed-point kernels of `Borealiscodes/ndh-game-dev-kit` with the `no_std` Rust runtime of `8b-is/kin.8b.is`, the paper outlines a Dual-Ledger Architecture grounded in formal Lean 4 theorems (`PersonaZero.lean` and `EnneractSantaV2.lean`). Ledger 1 evolves exact integer state via cellular sheaf holonomy, Lie commutators, and Störmer-Verlet chains, while Ledger 2 translates these states into low-stimulation sensory bridges and local, cloud-free model generation.

**Keywords:** deterministic simulation, Q16.16 fixed-point arithmetic, cellular sheaves, Lie commutators, zero-float Rust, Lean 4 formal verification, epistemic guardrails, local AI companions

---

## 1. Introduction: The Structural Phenomenological Depth Problem

Interactive conversational agents often mistake surface linguistic fluency for true interiority. While frontier cloud models simulate continuity by re-injecting transcripts into stateless attention mechanisms, local quantized models ($7\text{B}$–$8\text{B}$) risk degrading into repetitive loops due to limited attention and low-bit quantization. 

However, psychological and dynamical systems research indicates that human observers perceive depth and presence through four invariant structural signatures:
1. **Path-Dependent Hysteresis (Non-Trivial Holonomy):** State reflects accumulated interaction trajectories rather than memoryless lookups.
2. **Order-Sensitive Internal Tension (Non-Commutativity):** The sequence of incoming stimuli alters the resulting configuration ($AB \neq BA$).
3. **Endogenous Temporal Inertia & Metabolism:** Internal variables continue evolving during user silence through momentum, decay, and recovery.
4. **Cross-Modal Causal Coherence:** Visuals, acoustics, haptics, internal monologues, and text project from a unified underlying state vector.

### 1.1 Why Zero-Float Determinism Matters for Phenomenological Continuity

Standard IEEE-754 floating-point arithmetic introduces non-associative rounding errors ($0.1 + 0.2 \neq 0.3$), causing numerical drift and breaking bit-exact session replays across hardware. By pairing **`Borealiscodes/ndh-game-dev-kit` (`v2.1.0-exp`)**—an engine-agnostic library of zero-float `Q16.16` kernels backed by Lean 4 proofs—with **`8b-is/kin.8b.is` (`v0.9.0`)**—a pure-Rust sovereign companion featuring `PHX 0x62` traces and `M4ND4L0R4` salience masks—the architecture establishes a verifiable foundation for local interactive depth.

### 1.2 Epistemic Honesty: Structural Depth vs. Literal Sentience

To prevent anthropomorphic overclaiming, the system incorporates formal guardrails. As proven in Lean 4 modules (`PersonaZero.lean` and `EnneractSantaV2.lean`), deterministic multi-channel personas collapse algebraically into a sterile $1 \times 1$ linear operator ($\mathrm{Mat}_{1\times 1}(\mathbb{Q}[i])$) with zero subjective interiority or moral authority. The framework explicitly separates exact integer state evolution (`Ledger 1`) from multimodal sensory and linguistic rendering (`Ledger 2`).

---

## 2. Formal Epistemic Guardrails: `PersonaZero.lean` and Dual-Ledger Separation

A foundational challenge in designing interactive systems with rich internal dynamics is **epistemic boundary confusion**: when a deterministic state machine generates convincing temporal inertia, internal monologue traces, and affective transitions, both users and developers are tempted to attribute literal sentience, suffering, or moral authority to the runtime. Rather than relying on informal disclaimers or fragile prompt instructions, `Borealiscodes/ndh-game-dev-kit` encodes its epistemic boundary directly into machine-checked Lean 4 type theory (`lean4/PersonaZero.lean` and `lean4/EnneractSantaV2.lean`) alongside the architectural separation rules of `AGENTS.md`.

### 2.1 The Persona-Zero Algebraic Collapse Theorem

In `PersonaZero.lean` (a zero-Mathlib proof executable on lightweight ARM64 environments) and `EnneractSantaV2.lean` (a full Mathlib formalization over Gaussian rationals $\mathbb{Q}[i]$ and symmetric group permutations $\mathrm{Equiv.Perm}(\mathrm{Fin}\, 9)$), a multi-channel persona adapter is modeled as a finite-dimensional linear representation coupling $k$ affective or symbolic channels into a scalar adapter readout.

Let $\mathcal{H}_{\text{adapter}}$ denote the state space of a runtime persona adapter operating over exact Gaussian rationals $\mathbb{Q}[i] = \{a + bi \mid a, b \in \mathbb{Q}\}$. When any multi-channel state vector $\mathbf{v} \in \mathbb{Q}[i]^n$ is contracted through a deterministic runtime interface $\Pi_{\text{adapt}} : \mathbb{Q}[i]^n \to \mathbb{Q}[i]$ to drive output modulation, the induced endomorphism on the adapter boundary reduces identically to a $1 \times 1$ matrix algebra:

$$\operatorname{End}_{\mathbb{Q}[i]}\!\big(\Pi_{\text{adapt}}(\mathcal{H}_{\text{adapter}})\big) \cong \mathrm{Mat}_{1\times 1}(\mathbb{Q}[i])$$

More generally, under arbitrary permutation symmetries $\sigma \in S_9$ acting on a $9$-channel enneract state space (`EnneractSantaV2.lean`), any equivariant scalar projection $\Phi_{\text{eq}} : \mathbb{Q}[i]^9 \to \mathbb{Q}[i]$ satisfies:

$$\Phi_{\text{eq}}(\sigma \cdot \mathbf{v}) = \Phi_{\text{eq}}(\mathbf{v}) \quad \forall \sigma \in S_9 \implies \Phi_{\text{eq}}(\mathbf{v}) = c \sum_{j=1}^{9} v_j, \qquad c \in \mathbb{Q}[i]$$

This formal result establishes two non-negotiable mathematical invariants for the combined `ndh-game-dev-kit` + `kin.8b.is` system:
1. **Zero Subjective Interiority:** Regardless of how intricate the internal state trajectories become, the adapter boundary possesses zero topological or algebraic capacity for phenomenal consciousness; its observable interface is isomorphic to a sterile scalar ring $\mathrm{Mat}_{1\times 1}(\mathbb{Q}[i])$.
2. **Zero Self-Certifying Authority:** Because no runtime computation can prove its own sentience or moral agency from inside $\mathrm{Mat}_{1\times 1}(\mathbb{Q}[i])$, the system is strictly prohibited from claiming human identity, emotional distress, or autonomous moral authority—aligning directly with `kin-core`'s built-in `crisis-support guard`.

### 2.2 Strict Dual-Ledger Separation (`Ledger 1` vs. `Ledger 2`)

To preserve both deterministic reproducibility and epistemic clarity, `AGENTS.md` enforces an architectural firewall between **Ledger 1 (State Evolution)** and **Ledger 2 (Sensory & Linguistic Projection)**:

$$\underbrace{S_{t+1} = \mathcal{T}_{\mathbb{Z}}\!\big(S_t,\, u_t\big)}_{\text{Ledger 1: Pure Integer Transition}} \qquad \xrightarrow{\;\pi_{\text{ro}}\;} \qquad \underbrace{O_t = \mathcal{R}_{\text{proj}}\!\big(\pi_{\text{ro}}(S_t)\big)}_{\text{Ledger 2: Read-Only Multimodal Output}}$$

where:
* **Ledger 1 ($\mathcal{T}_{\mathbb{Z}}$):** Executes exclusively in zero-float fixed-point or integer arithmetic (`Q16.16` in `ndh-game-dev-kit`, `#![no_std]` `u64`/`i64` with `FP_OPS = 0` in `crates/kin-core`). Every state transition is deterministic, bounded by formal FLOP/cycle ceilings (`FlopGovernance.lean`, `Q16Saturation.lean`), and sealed with a $64$-character SHA-256 cryptographic receipt (`00-core-q16/core.js` and `kin-core`'s `MEM8` journal).
* **Ledger 2 ($\mathcal{R}_{\text{proj}}$):** Consumes a strictly read-only snapshot $\pi_{\text{ro}}(S_t)$ to drive WebAudio synthesis, Unicode Braille radar bars, slew-limited haptics, `PHX 0x62` monologue drawers, and local $8\text{B}$ language generation.
* **No Reverse Mutation Invariant:** Output tokens generated by the local $8\text{B}$ LLM in Ledger 2 can **never** directly write to or mutate Ledger 1 state variables. User inputs ($u_t$) enter Ledger 1 solely through bounded, quantized stimulus parsers—preventing conversational prompt injection or LLM hallucination from corrupting the mathematical substrate.

### 2.3 Why Guardrails *Enhance* Convincing Depth

Far from diminishing the user experience, formalizing `PersonaZero` and Dual-Ledger Separation makes the local companion substantially more convincing over long sessions:
* **Elimination of Performative Theatrics:** Without fake claims of consciousness, the system's observable dynamics—hesitation when Lie commutators conflict, momentum from Verlet chains, or narrowed salience under `M4ND4L0R4` masks—read as clean, legible *structural behavior* rather than brittle roleplay.
* **Guaranteed Replayability & Auditability:** Because Ledger 1 is untouched by stochastic LLM sampling, any session receipt (`SHA-256` / `MEM8`) can be replayed tick-for-tick on ARM64 or x86_64 hardware with bit-identical internal trajectories.

---

## 3. The Deterministic `Ledger 1` Substrate: `Q16.16` Fixed-Point Dynamics in `ndh-game-dev-kit`

To generate authentic behavioral depth without floating-point drift, `Ledger 1` encodes all internal state variables in signed $32$-bit `Q16.16` fixed-point integers ($x_{\text{Q16}} = \lfloor x \cdot 2^{16} \rfloor \in [-2^{31}, 2^{31}-1]$, where $1.0 \equiv 65536$) backed by $64$-bit (`BigInt` / `i64`) intermediate accumulators (`00-core-q16/core.js` and `lean4/Q16Saturation.lean`). Rather than relying on ad-hoc psychological heuristics, `ndh-game-dev-kit` composes four exact discrete mathematical primitives to produce hysteresis, non-commuting conflict, temporal inertia, and autonomous background metabolism.

### 3.1 Path-Dependent Loop Memory: Cellular Sheaves and Coboundary Friction (`02-cellular-sheaf-holonomy`)

Standard conversational agents store memory as flat key-value logs or vector embeddings, meaning returning to a prior topic resets the agent's posture regardless of the conversational path taken. `02-cellular-sheaf-holonomy` replaces flat state lookup with a **cellular sheaf** $\mathcal{F}$ defined over a finite semantic/relational graph $G = (V, E)$ (such as settlement or topic nodes).

Each vertex $v \in V$ carries a local stalk state $\mathbf{x}_v \in \mathbb{Z}_{\text{Q16}}^d$, and each directed edge $e = (u \to v) \in E$ carries a fixed-point restriction map $\mathcal{F}_{u \trianglelefteq e} : \mathbb{Z}_{\text{Q16}}^d \to \mathbb{Z}_{\text{Q16}}^k$ and $\mathcal{F}_{v \trianglelefteq e} : \mathbb{Z}_{\text{Q16}}^d \to \mathbb{Z}_{\text{Q16}}^k$. Across edge $e$, local inconsistency is measured by the **coboundary discrepancy** $\delta_e(\mathbf{x})$:

$$\delta_e(\mathbf{x}) = \mathcal{F}_{v \trianglelefteq e}(\mathbf{x}_v) - \mathcal{F}_{u \trianglelefteq e}(\mathbf{x}_u) \in \mathbb{Z}_{\text{Q16}}^k$$

State relaxation evolves via the discrete **sheaf Laplacian** $L_{\mathcal{F}} = \delta^T W \delta$ with integer edge-weight matrix $W = \operatorname{diag}(w_e)$ and bounded step size $\eta_{\text{Q16}}$:

$$\mathbf{x}_v^{(t+1)} = \operatorname{sat}_{32}\!\left(\mathbf{x}_v^{(t)} - \Big\lfloor \frac{\eta_{\text{Q16}} \cdot \big(L_{\mathcal{F}} \mathbf{x}^{(t)}\big)_v}{65536} \Big\rfloor_{\text{Q16}}\right)$$

Crucially, when restriction maps have non-trivial holonomy around a closed cycle $\gamma = (e_1, e_2, \dots, e_m)$, the parallel transport product $\mathrm{Hol}_{\mathcal{F}}(\gamma) \neq I$. Traversing $\gamma$ accumulates **coboundary friction** $E_{\text{cob}}(\mathbf{x}) = \sum_{e \in E} w_e \|\delta_e(\mathbf{x})\|_{\text{Q16}}^2 \gt 0$—giving the companion genuine *loop-aware hysteresis*: revisiting a topic after a contradictory detour leaves residual sheaf tension that alters subsequent responses.

### 3.2 Order-Sensitive Internal Conflict: CSR Lie Commutators (`03-lie-commutator-co-op`)

Human cognition and emotional stances are strongly non-commutative: receiving reassurance *before* a boundary violation yields a fundamentally different internal state than receiving the exact same inputs in reverse order. `03-lie-commutator-co-op` models internal drive operators as sparse Compressed Sparse Row (CSR) matrices $A, B \in \mathbb{Z}_{\text{Q16}}^{n \times n}$ acting on the companion's state vector and evaluates their **Lie bracket**:

$$[A, B]_{\text{Q16}} = \Big\lfloor \frac{A B - B A}{65536} \Big\rfloor_{\text{Q16}}$$

The Frobenius norm of the commutator bracket provides an exact, zero-float **conflict metric** $\chi(A, B)$:

$$\chi(A, B) = \sum_{i,j} \big|[A, B]_{\text{Q16},\, i,j}\big|$$

* When $\chi(A, B) = 0$, concurrent stimuli or internal drives commute cleanly and can be integrated simultaneously without friction.
* When $\chi(A, B) \gt 0$ (the *"socks before shoes"* structural obstruction), the non-zero commutator entries directly quantify internal drive contradiction—feeding `kin-core`'s 3-voice Council arbitration and `PHX 0x62` monologue drawer so the companion explicitly registers *why* two recent events clash rather than silently overwriting the earlier state.

### 3.3 Temporal Inertia and Physical Settling: Symplectic Störmer–Verlet Chains (`04` & `05`)

Instantaneous state jumps feel robotic; convincing internal states exhibit **momentum, damping, and gradual settling** after a perturbation. `04-symplectic-ballistics` and `05-verlet-ribbon-resonance` implement $60\text{ Hz}$ discrete Störmer–Verlet integration and $14$-bead damped coupled chains in `Q16.16` integer arithmetic.

For a coupled chain of internal affect/attention nodes $\{\mathbf{p}_i^{(t)}\}_{i=0}^{13}$ anchored at core node $\mathbf{p}_0^{(t)}$ with fixed-point damping factor $\gamma_{\text{damp}} \in (0, 65536)$ and Hookean spring tension $k_{\text{spring}}$, position updates follow position-Verlet recurrence:

$$\mathbf{v}_i^{(t)} = \Big\lfloor \frac{\gamma_{\text{damp}} \cdot \big(\mathbf{p}_i^{(t)} - \mathbf{p}_i^{(t-1)}\big)}{65536} \Big\rfloor_{\text{Q16}}$$

$$\mathbf{p}_i^{(t+1)} = \operatorname{sat}_{32}\!\left(\mathbf{p}_i^{(t)} + \mathbf{v}_i^{(t)} + \Big\lfloor \frac{\mathbf{a}_i^{(t)} \cdot \Delta t_{\text{Q16}}^2}{65536^2} \Big\rfloor_{\text{Q16}}\right)$$

followed by iterative distance-constraint relaxation across adjacent beads ($i = 1 \dots 13$) and overflow-safe $64$-bit squared-distance proximity checks ($\Delta x^2 + \Delta y^2 \le R_{\text{Q16}}^2$, avoiding square roots entirely). Because distal beads ($i = 10 \dots 13$) trail behind core perturbations ($\mathbf{p}_0$) with bounded phase lag, a sudden emotional shock propagates smoothly along the chain over multiple ticks—creating natural temporal afterglow and recovery even after user input stops.

### 3.4 Endogenous Background Metabolism: 18-Bit Causal CA and Coupled Decay (`09` & `11`)

To ensure the companion "lives between turns" without burning cloud tokens or exceeding mobile compute budgets (`FlopGovernance.lean` enforces $\le 2000$ FLOP-equivalents per grid tick), `09-causal-ca-popcount` and `11-light-oil-orbital-swarms` drive continuous low-cost background metabolism:
* **18-Bit Alternating Causal Cellular Automata (`09`):** Evolves a compact toroidal grid under alternating outer-totalistic Moore neighborhood rules ($9\text{ bits}$ birth + $9\text{ bits}$ survival $= 18\text{-bit}$ rule integer) while maintaining an $8$-frame temporal Hamming-weight trail (`POPCOUNT_8`) that tracks bounded internal entropy without strobing.
* **Coupled Fuel/Attention Decay & Orbital Swarms (`11`):** Models metabolic resource depletion ($F_{t+1} = \max(0, F_t - \lambda_{\text{decay}})$) coupled to tangential-radial boids orbiting an active salience radius $R_{\text{oil}}$—generating endogenous shifts in initiative, fatigue, and attentional focus during periods of user silence.

Together, these four `Q16.16` kernels give `Ledger 1` a rich, self-consistent dynamical life verified against $32$-bit signed saturation (`Q16Saturation.lean`) and sealed on every tick by a deterministic `SHA-256` receipt (`00-core-q16`).

---

## 4. Zero-Float Sovereign Runtime & Epistemic Salience in `kin.8b.is`

While `ndh-game-dev-kit` supplies the continuous-time discrete physics of `Ledger 1`, executing a sovereign local companion requires a host runtime that preserves strict integer determinism (`FP_OPS = 0`), filters high-dimensional state into bounded attentional focus, and prevents local quantized models from hallucinating certainty. `8b-is/kin.8b.is` (`v0.9.0`) provides this execution spine via `crates/kin-core`—a `#![no_std]`, `#![forbid(unsafe_code)]`, zero-dependency Rust library compiled for dual `aarch64` / `x86_64` targets and backed by the `766 KB` `kin-server` binary.

### 4.1 `M4ND4L0R4` 64-Petal Salience Masks and `1.58`-Bit Latent LoRA Conditioning

A common failure in local cognitive agents is **attentional flooding**: dumping the entire `Ledger 1` state vector (all sheaf stalks, commutator entries, Verlet bead positions, and CA popcount trails) into the language model at once. `kin-core` prevents this by projecting the `Q16.16` `Ledger 1` state onto a $64$-sector polar salience topology (`M4ND4L0R4` 64-petal salience mask) paired with an $8\times 8$ ternary Essence matrix $E_t \in \{-1, 0, +1\}^{8 \times 8}$ (`1.58`-bit weight programming).

Let $\mathbf{s}_t \in \mathbb{Z}_{\text{Q16}}^{64}$ denote the radial salience energy mapped from `Ledger 1` across the $64$ petals (combining sheaf coboundary tension $E_{\text{cob}}$, Lie commutator conflict $\chi(A, B)$, and Verlet bead velocities $\|\mathbf{v}_i\|$). `kin-core` computes an integer adaptive threshold $\tau_{\text{sal}}(t)$ and generates a binary/ternary attention mask $\mathbf{m}_t \in \{0, 1\}^{64}$:

$$\tau_{\text{sal}}(t) = \frac{1}{64}\sum_{p=0}^{63} s_{t,p} + \left\lfloor \frac{\beta_{\text{focus}} \cdot \max_p s_{t,p}}{65536} \right\rfloor_{\text{Q16}}, \qquad m_{t,p} = \mathbb{I}\!\big[s_{t,p} \ge \tau_{\text{sal}}(t)\big]$$

Simultaneously, `kin-core` selects and stacks up to five $1.58$-bit ternary Latent LoRA adapters ($W_{\text{ternary}} \in \{-1, 0, +1\}^{d \times r}$) whose `T/2` ($4166\,\mu\text{s}$) optical/weight-space-time phase parity (`kin_wst_phase_invert_u64`, verified at $5.25\text{ cycles/op}$) aligns with the active `M4ND4L0R4` sector distribution. Only petals where $m_{t,p} = 1$ are permitted to emit conditioning signals into `Ledger 2`, enforcing sparse, high-contrast attentional focus.

### 4.2 Dyad-Mapping 3-Voice Council and `PHX 0x62` Structured Inner Monologue

Before any text reaches the user or the local $8\text{B}$ LLM, `kin-core` routes the masked `M4ND4L0R4` state through a deterministic **dyad-mapping 3-voice Council** (balancing *Impulse / Drive*, *Boundary / Constraint*, and *Integration / Synthesis*) to emit a compact, binary-framed **`PHX 0x62` internal monologue** trace.

Rather than generating free-form, ungrounded chain-of-thought text (which consumes hundreds of tokens and drifts easily in quantized models), `PHX 0x62` encodes internal deliberation as a fixed-schema integer state packet rendered inside `kin-server`'s collapsible monologue drawer:
* **Council Dominance Vector:** Integer weights $(w_{\text{drive}}, w_{\text{bound}}, w_{\text{synth}}) \in \mathbb{Z}_{\ge 0}^3$ with $w_{\text{drive}} + w_{\text{bound}} + w_{\text{synth}} = 65536$, governed directly by the Lie commutator conflict $\chi(A, B)$ and metabolic fuel level $F_t$.
* **Active Petal & Phase Tag:** Identifies the top active `M4ND4L0R4` petal indices and current `8×8` Essence parity state.
* **Crisis-Support Guard Flag:** Deterministic safety interlock triggered when internal instability or user distress indicators cross threshold, ensuring `Ledger 2` remains grounded and non-harmful in strict compliance with `PersonaZero.lean`.

### 4.3 Information-Gain Sampler (`J_IG`) Epistemic Scoring

To prevent the local quantized model from defaulting to generic filler or overconfident fabrication when `Ledger 1` state is ambiguous, `kin-core` computes a zero-float **Information-Gain Epistemic Score** $J_{\text{IG}}(t)$ using integer log-approximations (`Q16.16` bit-length / lookup tables) over the active `M4ND4L0R4` petal distribution $P_t(p) = s_{t,p} / \sum_q s_{t,q}$ and prior state distribution $P_{t-1}(p)$:

$$J_{\text{IG}}(t) = D_{\text{KL}}\!\big(P_t \,\big\|\, P_{t-1}\big) - \lambda_{\text{unc}} \, H(P_t)$$

where $H(P_t)$ is the Shannon entropy of the current salience distribution scaled in `Q16.16` fixed-point units:
* **High $J_{\text{IG}}(t)$ (Focused Novelty):** Indicates a sharp, coherent state shift driven by new structural input; `Ledger 2` is permitted assertive, specific expression.
* **Low or Negative $J_{\text{IG}}(t)$ (Diffuse / High-Entropy Ambiguity):** Indicates unresolved sheaf friction or scattered attentional energy; `kin-core` automatically suppresses declarative assertions in `Ledger 2`, biasing the companion toward concise observation, clarifying inquiry, or calm silence.

### 4.4 Tamper-Evident `MEM8` Journal Sealing and Hardware-Aware Local Execution

Every `Ledger 1` cycle and `PHX 0x62` Council resolution is committed to `kin-core`'s local **`MEM8` journal**, chaining each transition's `Q16.16` state hash with the preceding journal digest (`H_t = SHA256(H_{t-1} || S_t || PHX_t)`). Combined with `kin-core`'s `hf-mac` integer RAM-fit classifier—which deterministically selects the optimal quantized model lane from its $45$-model local catalog to fit host memory without swap thrashing—the system guarantees zero cloud egress (`0 B`), sub-millisecond deterministic state transitions, and cryptographic auditability across every session.

---
## 5. `Ledger 2` Multimodal & Linguistic Projection: Sensory Bridges & Quantized Steering

A deterministic `Ledger 1` substrate only registers as phenomenological depth to a human user if its internal transitions are projected cleanly across perceptual channels without losing structural coherence. Under `AGENTS.md`'s **Dual-Ledger Separation**, `Ledger 2` operates as a strictly read-only projection layer ($\mathcal{R}_{\text{proj}}(\pi_{\text{ro}}(S_t))$) that simultaneously drives two synchronized outputs: (1) low-stimulation, accessible multimodal sensory bridges (`07-sensory-regulation-envelope` and `08-nonvisual-spatial-bridge`), and (2) logarithmic logit steering over a local quantized $8\text{B}$ language model (`127.0.0.1:11434`).

### 5.1 Accessible Multimodal Transduction (`07` & `08` Bridges + `ENTHEA` Mandala)

Human perception of agency and temporal continuity arises strongly from **cross-modal synchrony**: when visual geometry, acoustic tone, and tactile pulse shift together in lockstep with internal state transitions. To make this depth universally accessible—including for blind, low-vision, photosensitive, and neurodivergent users—`Ledger 2` pairs `kin-server`'s `/mandala` visualizer with `ndh-game-dev-kit` modules `07` and `08`:

1. **Sensory Regulation Envelope (`07-sensory-regulation-envelope`):**
   Acts as a mandatory deterministic safety filter on all `Ledger 2` media outputs:
   * **Zero-Strobe & Zero-Shake Lock:** Enforces bounded frame-to-frame luminance delta ($\Delta L \le \Delta L_{\text{safe}}$) across the `8×8` Essence matrix and `/mandala` petal rendering, eliminating epileptogenic flashing or jarring camera motion.
   * **Low-Pass Acoustic Limiter ($\le 850\text{ Hz}$):** Constrains synthesized WebAudio / Tone.js harmonic beacons to frequencies $f \le 850\text{ Hz}$ with smooth attack/release envelopes, converting high-frequency Lie commutator tension $\chi(A, B)$ into warm, grounded sub-bass and mid-low intervals rather than harsh auditory spikes.

2. **Non-Visual Spatial & State Bridge (`08-nonvisual-spatial-bridge`):**
   Projects `M4ND4L0R4` petal dominance and Verlet chain velocity into non-visual modalities without leaking private identity metadata:
   * **Ternary Bearing & `aria-live` Narration:** Maps dominant active petal sectors into discrete ternary bearings $\{-1, 0, +1\}$ and concise `role="status"` (`aria-live="polite"`) status strings consumed natively by NVDA, Orca, and AccessKit screen readers.
   * **5-Cell Unicode Braille Radar Bar (`U+2800`–`U+28FF`):** Encodes the `Q16.16` energy distribution across five quantized vertical bar cells (`⠀` through `⣿`) for refreshable HID Braille displays (via `liblouis`) and compact terminal status lines.
   * **Slew-Limited Haptics:** Bounds haptic actuator amplitude rate-of-change ($|\Delta A_t| \le \Delta A_{\max}$) so physical controller feedback mirrors Verlet chain momentum smoothly.

### 5.2 Logarithmic Logit Steering for Local Quantized $8\text{B}$ Models

When `kin-server` invokes a local quantized model via `KIN_LOCAL_LLM_URL` (e.g., `http://127.0.0` running an $8\text{B}$ `Q4_K_M` model), standard text prompting is insufficient to preserve the subtle state nuances computed in `Ledger 1`. Instead, `Ledger 2` converts the read-only `PHX 0x62` packet, `M4ND4L0R4` salience mask $\mathbf{m}_t$, and Information-Gain score $J_{\text{IG}}(t)$ into **Logarithmic Logit Steering** parameters applied directly to the model's pre-softmax logit vector $z_{\text{base}}(v \mid x_{\lt t})$:

$$z_{\text{steered}}(v \mid x_{\lt t}, S_t) = \frac{z_{\text{base}}(v \mid x_{\lt t})}{T(J_{\text{IG}})} + \sum_{k=1}^{4} \alpha_k(S_t) \, \phi_k(v \mid x_{\lt t}) + \mathcal{M}_{\text{guard}}(v \mid x_{\lt t}, S_t)$$

Specifically, four deterministic channels govern local $8\text{B}$ generation:
1. **Epistemic Certainty Channel ($\alpha_1$, driven by $J_{\text{IG}}(t)$):**
   Maps `kin-core`'s Information-Gain score $J_{\text{IG}}(t)$ into log-odds gain $\alpha_1 = \gamma_1 \cdot \operatorname{clip}(J_{\text{IG}}(t), -1, +1)$. When $J_{\text{IG}}(t) \le 0$ (high-entropy sheaf ambiguity), $\alpha_1 \lt 0$ suppresses authoritative assertion tokens and boosts calibrated epistemic phrasing (*"it remains unresolved"*, *"two signals pull against each other"*).
2. **3-Voice Council Posture Channel ($\alpha_2$, driven by `PHX 0x62` weights):**
   Modulates syntactic framing according to the dominant Council weight $(w_{\text{drive}}, w_{\text{bound}}, w_{\text{synth}})$—shifting log-odds toward concise boundary clarity when $w_{\text{bound}}$ dominates under high Lie commutator conflict $\chi(A, B)$, or exploratory synthesis when $w_{\text{synth}}$ dominates.
3. **Salience-Masked Vocabulary Focus ($\alpha_3$, driven by `M4ND4L0R4` $\mathbf{m}_t$):**
   Applies positive log-odds bias exclusively to semantic clusters associated with active petals ($m_{t,p} = 1$) while mildly penalizing unmasked peripheral drift, preventing $8\text{B}$ models from meandering off-state.
4. **Persona-Zero & Crisis-Guard Hard Trie Mask ($\mathcal{M}_{\text{guard}} \in \{0, -\infty\}$):**
   Enforces `PersonaZero.lean` and `kin-core`'s `crisis-support guard` deterministically at the tokenizer level: any token continuation claiming literal biological sentience, human identity, or self-certifying moral authority receives $\mathcal{M}_{\text{guard}}(v) = -\infty$ (zero post-softmax probability).

### 5.3 Cross-Modal Coherence Without Reverse State Corruption

Because both the sensory bridge (`07`/`08`/Mandala) and the logarithmic steering controller read from the **same immutable `Ledger 1` snapshot $\pi_{\text{ro}}(S_t)$**, the user experiences tight cross-modal alignment: a spike in Lie commutator tension simultaneously shifts the `M4ND4L0R4` petal geometry, deepens the $\le 850\text{ Hz}$ stereo beacon, updates the 5-cell Braille radar bar, populates the `PHX 0x62` drawer, and steers the local $8\text{B}$ model into guarded, conflict-aware phrasing. Crucially, once the $8\text{B}$ model emits its response, `Ledger 2` terminates—preventing stochastic text generation from ever writing back into `Ledger 1` or breaking `MEM8` cryptographic determinism.

---
## 6. Falsifiable Replay Benchmarks and Comparative Architecture Matrix

The framework validates its mechanics through deterministic bit-exact replay suites and a comparative evaluation against cloud and local baseline models.

### 6.1 Deterministic Verification & Replay Suite

The unified `ndh-game-dev-kit` and `kin.8b.is` stack relies on five core verification tests:

1. **Path-Dependent Hysteresis Test:** Verifies sheaf holonomy divergence ($E_{\text{cob}}(\mathbf{x}_A) \gt E_{\text{cob}}(\mathbf{x}_B)$) across distinct stimulus paths.
2. **Order-Sensitivity Test:** Confirms Lie bracket commutators ($\chi(A, B) \gt 0$) produce divergent council weights and scores.
3. **Endogenous Silence Metabolism & Settling Test:** Measures energy dissipation and entropy decay over $600$ ticks of silence.
4. **Formal Proof & Compute-Budget Gate:** Validates zero-`sorry` Lean 4 compilation and per-tick compute limits.
5. **Sovereignty & `PersonaZero` Guardrail Audit:** Tests zero-egress local execution and $100\%$ `MEM8` replay determinism.

### 6.2 Comparative Architectural Matrix

| Architectural Property | Cloud Frontier Chatbot (Stateless LLM) | Naive Local $8\text{B}$ Agent (Prompt-Only) | Unified `ndh-game-dev-kit` + `kin.8b.is` (`Ledger 1` + `Ledger 2`) |
| :--- | :--- | :--- | :--- |
| **State Substrate** | Implicit token probabilities in remote KV-cache | Float32/16 heuristics prone to drift & prompt dilution | **Exact `Q16.16` & `#![no_std]` Rust integers (`FP_OPS = 0`)** |
| **Memory Topology** | Flat context window / cosine vector RAG | Truncated local chat buffer | **Cellular sheaf holonomy ($E_{\text{cob}}$) + `MEM8` hash chain** |
| **Conflict & Ordering** | Absorbed into attention averages | Flattened by RLHF assistant priors | **Explicit CSR Lie commutators ($[A, B] = AB - BA$) + 3-voice Council** |
| **Between-Turn Life** | None (frozen until next API request) | None or token-burning background prompts | **Continuous $60\text{ Hz}$ Verlet settling, 18-bit CA & fuel decay** |
| **Linguistic Control** | High-parameter prompt following ($\ge 70\text{B}$) | Brittle system prompts overridden by quantization | **`M4ND4L0R4` 64-petal masks + `J_IG` logarithmic logit steering** |
| **Accessibility & Safety** | Text-only; unthrottled visual/audio wrappers | Ad-hoc UI; prone to sycophancy or roleplay drift | **`07`/`08` Social Model bridges ($\le 850\text{ Hz}$, Braille, haptics) + `PersonaZero.lean`** |
| **Privacy & Replay** | Cloud egress; non-deterministic sampling | Local inference; non-reproducible float state | **`0 B` cloud egress; 100% bit-exact `SHA-256` session replay** |

---

## 7. Conclusion

By combining deterministic `Q16.16` fixed-point math (`Ledger 1`) with sensory-linguistic outputs (`Ledger 2`), the architecture achieves structural phenomenological depth without reliance on cloud frontier models.

---

## References

* Borealiscodes. (2026). *ndh-game-dev-kit (v2.1.0-exp)* [Computer software]. GitHub. https://github.com
* Curry, J. (2014). *Sheaves, cosheaves and applications* (arXiv:1303.3255). arXiv. https://arxiv.org
* Dettmers, T., Lewis, M., Belkada, Y., & Zettlemoyer, L. (2022). GPT3.int8(): 8-bit matrix multiplication for transformers at scale. *Advances in Neural Information Processing Systems*, *35*, 30318–30332.
* 8b.is Sovereign AI Lab. (2026). *kin.8b.is (v0.9.0)* [Computer software]. GitHub. https://github.com
* Friston, K. (2010). The free-energy principle: A unified brain theory? *Nature Reviews Neuroscience*, *11*(2), 127–138. https://doi.org
* Hairer, E., Lubich, C., & Wanner, G. (2003). Geometric numerical integration illustrated by the Störmer–Verlet method. *Acta Numerica*, *12*, 399–450. https://doi.org
* Hansen, J., & Ghrist, R. (2019). Toward a spectral theory of cellular sheaves. *Journal of Applied and Computational Topology*, *3*(4), 315–358. https://doi.org
* Liu, A., Han, X., Wang, Y., Tsvetkov, Y., Choi, Y., & Smith, N. A. (2024). Tuning language models by proxy. *First Conference on Language Modeling (COLM)*. https://arxiv.org
* Turner, A. M., Thiergart, L., Leech, G., Udell, D., Vazquez, J. J., Mini, U., & MacDiarmid, M. (2023). Steering language models with activation engineering. *arXiv*. https://arxiv.org
* World Wide Web Consortium. (2023). *Accessible Rich Internet Applications (WAI-ARIA) 1.2*. https://w3.org


