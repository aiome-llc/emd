# Effective Manifold Dynamics: A Theoretical and Experimental Program

## 1. Formal Architecture

Effective Manifold Dynamics (EMD) formalizes how high-dimensional, far-from-equilibrium systems collapse onto low-dimensional attracting surfaces, branch across hierarchical bottlenecks, undergo structural tearing near critical aperture thresholds, and couple across bandwidth-limited interfaces.

### 1.1 Ambient Space, Hyperribbon Collapse, and the Smoothness Ceiling

Let the microscopic state of a system reside in a fixed, infinite-dimensional (or effectively unbounded) Hilbert space $\mathcal{H}$. Under dissipative, far-from-equilibrium dynamics:

$$
\frac{d\psi}{dt} = \mathcal{L}(\psi) + \mathcal{N}(\psi, \mathbf{u})
$$

where $\mathcal{L}$ is a linear dissipative operator, $\mathcal{N}$ captures nonlinear couplings, and $\mathbf{u}$ represents external energy or information flux, trajectories contract exponentially onto a finite-dimensional, normally hyperbolic **inertial manifold** $\mathcal{M} \subset \mathcal{H}$.

To avoid conflating geometric variance, parameter sensitivity, and dynamical stability, EMD tracks three distinct local spectra:

1. **State / Response Covariance ($\Sigma$):** Eigenvalues $\lambda_1(\Sigma) \ge \lambda_2(\Sigma) \ge \dots$ quantify active variance across macroscopic coordinates and determine effective dimensionality $d_{\text{eff}}$. For adaptive systems representing an input manifold of intrinsic dimension $d_{\text{in}}$, the covariance spectrum $\lambda_n(\Sigma) \propto n^{-\alpha}$ faces a **geometric smoothness ceiling**:

   $$
   \alpha \ge 1 + \frac{2}{d_{\text{in}}}
   $$

   Approaching this bound from above ($\Delta\alpha \to 0^+$) maximizes representational expressivity; violating it ($\alpha < 1 + 2/d_{\text{in}}$) causes the representational manifold to become non-differentiable (fractal), destroying local generalization.

2. **Parameter-Space Fisher Information ($\mathbf{F}_{\text{FIM}}$):** Sensitivity eigenvalues $\lambda_1(\mathbf{F}_{\text{FIM}}) \ge \lambda_2(\mathbf{F}_{\text{FIM}}) \ge \dots$ decay rapidly across generic nonlinear multiparameter models, forming a **hyperribbon** governed by $d$ "stiff" load-bearing parameter combinations and a vast orthogonal complement of "sloppy" directions. While both $\Sigma$ and $\mathbf{F}_{\text{FIM}}$ generically display steep spectral decay, they are duals rather than identical objects (e.g., Cramér–Rao $\operatorname{Cov}(\hat{\theta}) \succeq \mathbf{F}_{\text{FIM}}(\theta)^{-1}$).

3. **Transverse Stability Exponents ($\mu_\perp$):** Linearized perturbations in the orthogonal complement $\mathcal{M}^\perp$ evolve according to transverse Jacobian eigenvalues / Lyapunov exponents $\mu_\perp$. On a stable attracting manifold, $\operatorname{Re}(\mu_\perp) < 0$ uniformly, setting the restoring timescale $\tau_{\text{rec}} \sim |\operatorname{Re}(\mu_\perp)|^{-1}$.

### 1.2 Categorical Backbone and $\epsilon$-Approximate Dynamical Morphisms

To formalize compositional coupling across scales, EMD adopts a typed categorical representation of open dynamical systems ($\mathbf{Dyn}$):

* **Typed Interfaces and Admissible Domains:** An object $S = (X, D_X, E, f)$ consists of a typed state space $X$, an admissible domain $D_X \subseteq X$ encoding physical/operational constraints, an environment/input space $E$, and dynamics $\dot{x} = f(x, e)$.
* **Domain Preservation:** A static or dynamic map $\phi: (X, D_X) \to (Y, D_Y)$ is admissible if $\phi(D_X) \subseteq D_Y$. Composing verified maps preserves admissibility automatically: $(h \circ \phi)(D_X) \subseteq D_Z$.
* **$\epsilon$-Approximate Dynamical Morphisms (Structural Leakage $\epsilon_{\text{morph}}$):** Between two open dynamical systems $S = (X, D_X, E, f)$ and $T = (Y, D_Y, F, g)$, a morphism $(\phi, \phi_E): S \to T$ with admissible state projection $\phi: X \to Y$ and input map $\phi_E: E \to F$ satisfies the **bounded-distortion simulation condition**:

$$
\sup_{x \in D_X, \, e \in E} \left\| d\phi_x \big(f(x, e)\big) - g\big(\phi(x), \phi_E(e)\big) \right\| \le \epsilon_{\text{morph}}
$$

When $\epsilon_{\text{morph}} = 0$, $(\phi, \phi_E)$ is an exact categorical morphism (e.g., machine-checked algebraic or ODE reductions). When $\epsilon_{\text{morph}} > 0$, it quantifies **structural leakage**—the residual unmodeled dynamics bleeding across the coarse-graining waist. For stochastic systems with unbounded noise (where an $L^\infty$ supremum diverges), $\epsilon_{\text{morph}}$ is evaluated as the root-mean-square $L^2(\mu)$ commutation defect or generator discrepancy over the operational measure $\mu$ on $D_X$. Normalizing $\epsilon_{\text{morph}}$ by the characteristic internal velocity scale $v_{\text{int}}$ on $\mathcal{M}$ yields a dimensionless leakage ratio $\bar{\epsilon}_{\text{morph}} \sim \tau_{\text{int}} / \tau_{\text{leak}}$, linking the morphism residual directly to the slow-leak condition of the [manifesto](./manifesto.md).

### 1.3 Aperture Criticality and Active Aperture Control

Complex systems form a directed acyclic tree of nested manifolds $\mathcal{M}_{k}^{(b)} \subset \mathcal{M}_{k-1}^{(p)}$ (including deep-trunk branches directly onto deeper layers $\mathcal{M}_j$, $j \ll k$). At each hourglass waist, open-loop sequential drift scales as $(1 - p_{\text{err}})^n$ unless arrested by closed-loop **noise snapping**.

In Phase 1, EMD summarizes total effective boundary leakage via a scalar aperture parameter $\epsilon$ that aggregates **passive structural leakage** ($\epsilon_{\text{morph}}$) and **controlled aperture** ($\epsilon_{\text{ctrl}}(t)$, actively regulated perturbation, mutation rate, latent noise scale, or weight plasticity; decomposed for Phase 2 continual learning in §1.4). Sweeping $\epsilon$ yields a three-regime phase diagram separated by a critical tearing threshold $\epsilon_c$:

1. **Sealed Regime ($\epsilon = 0$):** Airtight decoupling and exact morphisms (hard deterministic waists such as compilers, type checkers, and formal proof kernels). Coherence horizons are unbounded, but generative exploration and structural adaptation vanish.
2. **Calibrated / Subcritical Regime ($0 < \epsilon \lesssim \epsilon_c$):** Leakage remains below the error-correction threshold, allowing macroscopic structures to persist while permitting bounded boundary anomalies and stochastic search to drive adaptation and branching.
3. **Torn Regime ($\epsilon > \epsilon_c$):** Leakage overwhelms restoring forces; the least-damped transverse stability exponents in $\mathcal{M}^\perp$ cross zero from below ($\operatorname{Re}(\mu_\perp) \to 0^-$ and turn positive, $\operatorname{Re}(\mu_\perp) > 0$), breaking normal hyperbolicity and causing **manifold tearing** and collapse of the effective description.

**Passive Criticality vs. Active Aperture Control:** Passive dissipative systems may self-organize to hover statically in the slightly subcritical regime ($\epsilon \lesssim \epsilon_c$). **Adaptive agency** is formalized as closed-loop dynamic control over $\epsilon_{\text{ctrl}}(t)$—actively pumping the aperture upward (soft stochastic waists: exploration, mutation, latent perturbation) and clamping it downward against hard deterministic verifiers ($\epsilon_{\text{ctrl}} \to 0$) to lock in valid structures.

**Hierarchical Boundary Mismatch (Verified Drift):** In multi-layer verifier-coupled stacks, effective leakage is a layer vector $\boldsymbol{\epsilon} = (\epsilon_{\text{leaf}}, \epsilon_{\text{comp}}, \epsilon_{\text{reward}})$ separating local artifact validity ($\epsilon_{\text{leaf}}$) from inter-layer morphism composition ($\epsilon_{\text{comp}}$) and outer reward or promotion gating ($\epsilon_{\text{reward}}$). Sealing the leaf ($\epsilon_{\text{leaf}} = 0$, e.g., a formal proof kernel) while leaving the composition or reward waist torn ($\epsilon_{\text{comp}} > \epsilon_c$ or $\epsilon_{\text{reward}} > \epsilon_c$) produces **Verified Drift**: locally sound artifacts stream rapidly across the sealed leaf while optimization rotates into low-resistance sloppy subspaces decoupled from the parent goal (see [Case Study 01](./case-study-ecdlp.md)).

**Optimal Aperture Hypothesis:** While a generic inverted-U in verified discovery yield as a function of static $\epsilon$ follows from boundary conditions alone (zero novelty at $\epsilon = 0$; error catastrophe for $\epsilon \gg \epsilon_c$), EMD makes two non-trivial structural predictions:
1. *Geometric Predictability of $\epsilon^*$:* The collapse threshold $\epsilon_c$ coincides with measurable transverse destabilization ($\operatorname{Re}(\mu_\perp) \to 0^-$, diverging $\tau_{\text{rec}}$ and $\sigma_\perp^2$), allowing the optimal operating point $0 < \epsilon^* \lesssim \epsilon_c$ to be localized *prior* to breakdown from pre-tearing diagnostics rather than post-hoc tuning.
2. *Dynamic Superiority of Active Pumping:* Closed-loop endogenous pumping $\epsilon_{\text{ctrl}}(t)$ paired with hard deterministic verifiers strictly outperforms any static aperture $\epsilon^*$ over long compositional horizons.

### 1.4 Phase 2 Decomposition of Controlled Aperture (Continual Learning)

Treating $\epsilon$ as a scalar in Phase 1 is a deliberate macroscopic summary—analogous to temperature $T$ or the Reynolds number $Re$—sufficient to locate $\epsilon_c$, measure pre-tearing diagnostics, and benchmark verifier-coupled pumping. Transitioning from observing phase transitions to engineering continual learning and autonomous agency decomposes the controlled aperture $\epsilon_{\text{ctrl}}(t)$ along two axes:

**Four-Part Aperture Anatomy:**
1. **Directional Geometry (Anisotropic Stiffness):** Uniformly widening $\epsilon_{\text{ctrl}}$ shreds previously learned structure. Adaptive systems track local parameter-space curvature (e.g., via $\mathbf{F}_{\text{FIM}}$), clamping $\epsilon_{\text{ctrl}} \to 0$ along stiff, load-bearing directions while leaving sloppy, flat subspaces open to absorb new variation.
2. **Selective Salience Gating (Semipermeable Valves):** Rather than acting as blind mesh sieves, adaptive boundaries operate as salience-gated valves—selectively admitting structured prediction errors, boundary anomalies, and high-value surprises while filtering out uninformative background noise.
3. **Multi-Timescale Separation (Two-Tier Pumping):** Continual learning avoids pumping core weights directly, instead coupling a **fast, high-leak buffer** (hippocampus, working memory, episodic scratchpad) to a **slow, low-leak trunk** (neocortex, base parameters, verified axioms) so candidate structures are tested and consolidated across timescales before altering core geometry.
4. **Structural Branching (Bending vs. Forking):** When persistent leakage cannot be accommodated within the sloppy subspace of the current admissible domain $D_X$, the system detects the impending tear and allocates fresh capacity—spawning a new sub-manifold, adapter, or coordinate rather than overwriting existing stiff modes.

**Perturbation Depth and Source:**
* **Surface Projection Noise vs. Bulk Latent Leakage:** Discrete output temperature $T$ is a valid Phase 1 stand-in for $\epsilon_{\text{ctrl}}$, but injects blind, isotropic entropy only at the output skin *after* a deterministic forward pass. By contrast, **bulk leakage** perturbs continuous high-dimensional latent states prior to projection, and **informative bleed** carries directional signal from the underlying substrate (e.g., unmodeled physical or metabolic anomalies) rather than pure isotropic noise.
* **Adjacent Bleed (Modeling Assumption):** Controlled leakage from the immediate underlying layer (e.g., thermal/biochemical variance beneath neural firing, or latent-state perturbation beneath symbolic reasoning) suffices to drive open-ended adaptation without invoking exotic vertical coupling to fundamental physics, preserving the Universal Plateau across substrates.

Under this decomposition, continual learning is formalized as **directional, multi-timescale, endogenous aperture pumping**: using internal stall, uncertainty, or pre-tearing signals to regulate $\epsilon_{\text{ctrl}}(t)$ in a closed loop rather than relying on frozen post-training weights or exogenous schedules.

### 1.5 Reflexive Coupling, Constraints, the Universal Plateau, and Impedance Matching

* **Reflexive Coupling:** When components estimate a macroscopic order parameter $\hat{\Phi}(\psi)$ and feed it back into the coupling operator ($\dot{\psi} = \mathcal{F}(\psi, \mathcal{W}(\hat{\Phi}))$), detailed balance breaks, shifting RG flow into non-equilibrium universality classes parameterized by topology, resource throughput $\dot{Q}$, and reflexivity.
* **Substrate vs. Architectural Constraints:** System constraints partition into **Substrate Constraints** $\mathbf{R}_{\text{phys}}$ (energy, heat, latency, physical volume) and **Architectural Constraints** $\mathcal{T}_{\text{arch}}$ (frozen topological defaults such as serial executive bottlenecks or fixed routing graphs). Porting a manifold across substrates alters $\mathbf{R}_{\text{phys}}$ immediately while leaving $\mathcal{T}_{\text{arch}}$ intact until refactored.
* **The Universal Plateau:** Shared explanatory geometry does not require a shared evolutionary trunk. Humans and corals share a biological trunk with no cognitive overlap, whereas humans and AI share no biological trunk yet overlap at **computational universality**. The Pleistocene overshoot—brains evolved for savanna survival discovering quantum electrodynamics and category theory—suggests that human cortex already operates near the smoothness ceiling ($\Delta\alpha \to 0^+$) on a universal explanatory plateau, with its ~10-bit/s serial conscious bottleneck reflecting an evolutionary architectural constraint ($\mathcal{T}_{\text{arch}}$) rather than a fundamental cap on explanatory reach.
* **Active Coupling and Projection Faithfulness:** Two systems interacting across an interface $\mathcal{I}$ of capacity $C$ form a coupled hybrid manifold $\mathcal{M}_{AB}(C)$ whose joint efficiency depends on **impedance matching** between $\mathcal{I}$ and the stiff eigenmodes of $\mathcal{M}_A$ and $\mathcal{M}_B$. Even when $B$ outputs fluent symbolic summaries $s = \Pi(\psi_B)$, **projection faithfulness** fails if causal interventions $\text{do}(\psi_B)$ no longer predictably alter $s$ (post-hoc rationalization). An analogous **formal fluent-translation horizon** arises in theorem-proving and code-synthesis pipelines: even with an exact leaf verifier ($\epsilon_{\text{leaf}} = 0$), **formal projection faithfulness** ($F_{\text{proj}}^{\text{formal}}$) collapses if counterfactual interventions on the parent specification $\text{do}(\text{Spec}_{\text{parent}})$ leave the dependency graph and semantic content of submitted sub-theorems invariant.
* **The Compression–Fragility Tradeoff (Conditional):** Within a fixed ambient environment, aggressive *representational compression*—reducing retained effective dimensionality $d_{\text{eff}}$ or truncating sensitivity across $\mathcal{M}^\perp$ without matching physical or verifier-enforced transverse damping—leaves unmodeled orthogonal directions unconstrained under distribution shift or boundary stress, lowering the minimum off-manifold perturbation norm $\|\delta \psi_\perp\|_{\text{escape}}$ required to induce failure or basin escape. (By contrast, increasing physical transverse contraction $|\operatorname{Re}(\mu_\perp)|$ stabilizes $\mathcal{M}$; fragility arises specifically when representational truncation outpaces transverse damping.)

### 1.6 Theoretical Lineage and Distinct Contributions

EMD synthesizes established pillars across physics, mathematics, neuroscience, and machine learning—including inertial manifolds (Foias, Sell & Temam), sloppy models and hyperribbons (Sethna, Machta & Transtrum), the representational smoothness ceiling (Stringer et al.), critical slowing down (Scheffer et al.), error thresholds (Eigen), categorical open dynamical systems (Baez, Spivak, Myers), complementary learning systems and curvature-regularized plasticity (McClelland et al.; Kirkpatrick et al.), and autopoiesis / Markov blankets (Maturana & Varela; Friston).

Rather than merely renaming these results, EMD advances three testable syntheses:
1. Expressing boundary leakage across scales via $\epsilon$-approximate categorical morphisms ($\epsilon_{\text{morph}}$) and explicitly coupling it to active exploration/plasticity control ($\epsilon_{\text{ctrl}}(t)$).
2. Linking pre-tearing transverse stability diagnostics ($\operatorname{Re}(\mu_\perp) \to 0^-$, $\tau_{\text{rec}}$, $\sigma_\perp^2$) directly to closed-loop endogenous aperture pumping over hard deterministic verifiers.
3. Formalizing asymmetric human–AI alignment failure as causal tearing across a bandwidth-limited interface (the fluent-translation horizon and $F_{\text{proj}}$).

---

## 2. Quantitative Observables

| Observable | Mathematical Definition | Physical / Functional Meaning |
| :--- | :--- | :--- |
| **Effective Dimensionality ($d_{\text{eff}}$)** | $d_{\text{eff}} = \frac{(\sum \lambda_i(\Sigma))^2}{\sum \lambda_i(\Sigma)^2}$ | Participation ratio of state covariance eigenvalues; active width of the representation. |
| **Smoothness Margin ($\Delta\alpha$)** | $\Delta\alpha = \alpha - \left(1 + \frac{2}{d_{\text{in}}}\right)$ | Distance of covariance power-law decay $\lambda_n(\Sigma) \propto n^{-\alpha}$ from the fractal tearing ceiling. |
| **Structural Leakage ($\epsilon_{\text{morph}}$)** | $\sup_{D_X, E} \| d\phi_x(f(x,e)) - g(\phi(x), \phi_E(e)) \|$ (or $L^2(\mu)$ / generator defect) | Bounded-distortion residual of an approximate dynamical morphism across a waist. |
| **Controlled Aperture ($\epsilon_{\text{ctrl}}(t)$)** | Active perturbation / mutation / plasticity rate (scalar in Phase 1; anisotropic/multi-timescale in Phase 2) | Regulated exploration or plasticity control; combines with $\epsilon_{\text{morph}}$ into Phase 1 scalar $\epsilon$. |
| **Critical Slowing Down ($\tau_{\text{rec}}, \sigma_\perp^2$)** | Transverse autocorrelation decay $\tau_{\text{rec}} \sim |\operatorname{Re}(\mu_\perp)|^{-1}$ and variance $\sigma^2_\perp$ | Pre-tearing early-warning signal diverging as $\operatorname{Re}(\mu_\perp) \to 0^-$ ($\epsilon \to \epsilon_c^-$). |
| **Manifold Alignment ($S_{\text{align}}$)** | Local $k$-NN tangent Procrustes / local CKA / geodesic distance correlation (global $\min_{\mathbf{R} \in O(d)} \|\mathbf{X}\mathbf{R} - \mathbf{Y}\|_F$ for linear case) | Coordinate-tolerant geometric alignment across substrates on matched task states. |
| **Thermodynamic-Informational Efficiency ($\eta$)** | $\eta = \frac{I(\text{Past}; \text{Future}) \text{ or Control Gain}}{\dot{S}_{\text{prod}}}$ | Predictive compression or control achieved per unit entropy production $\dot{S}_{\text{prod}}$. |
| **Orthogonal Fragility ($\kappa_\perp$)** | $\kappa_\perp = \left(\min_{\delta \psi \in \mathcal{M}^\perp} \|\delta \psi\|_{\text{escape}}\right)^{-1}$ | Inverse of minimum off-manifold perturbation inducing failure or basin escape under shift. |
| **Coupling Gain ($\Gamma(C)$)** | $\Gamma(C) = \eta(\mathcal{M}_{AB}(C)) - \max(\eta_A, \eta_B)$ | Net efficiency expansion across an interface $\mathcal{I}$ of channel capacity $C$. |
| **Projection Faithfulness ($F_{\text{proj}}$)** | Normalized interventional mutual information $I(\text{do}(\psi_B); \Pi(\psi_B))$ | Measures whether low-bandwidth symbolic translations track true internal causal states. |
| **Formal Projection Faithfulness ($F_{\text{proj}}^{\text{formal}}$)** | Interventional mutual information $I(\text{do}(\text{Spec}_{\text{parent}}); \mathcal{G}_{\text{sub}})$ over sub-theorem dependency graphs and ASTs | Detects formal fluent-translation horizons / Verified Drift when kernel-sound leaf artifacts decouple from parent goals. |

---

## 3. Experimental Program

### Phase 1: Core Baseline Experiments

#### Experiment 1: Cross-Substrate Manifold Alignment and Smoothness Scaling
* **Objective:** Test whether independent substrates solving the same physical control task converge on geometrically aligned manifolds near the same smoothness ceiling.
* **Setup:** Train or evolve three distinct architectures on an identical continuous-control task: (1) a deep neural network, (2) a simulated gene regulatory network (coupled ODEs), and (3) a local-rule active-matter swarm.
* **Prediction:** Across all three substrates, systems operating at matching spatiotemporal scales will exhibit statistically significant local geometric alignment ($S_{\text{align}}$ via $k$-NN tangent Procrustes, local CKA, and geodesic distance correlation) within their top $d_{\text{eff}}$ modes, while converging near $\Delta\alpha \to 0^+$ as task complexity increases.

#### Experiment 2: Optimal Aperture Sweep and Hard vs. Soft Waists (FormalGen-Style Benchmark)
* **Objective:** Test the non-trivial predictions of the Optimal Aperture Hypothesis, quantify how hard deterministic waists versus soft stochastic waists govern coherence horizons and verified discovery yield, and isolate hierarchical **Verified Drift**.
* **Setup:** Build a compositional synthesis pipeline modeled on [FormalGen](https://arxiv.org/abs/2611.41809) (typed categorical registries with Lean 4 verification and numerical simulation) across five regimes: (a) open-loop stochastic generation, (b) soft stochastic waist only (CoT/untyped graph), (c) hard deterministic waist only ($\epsilon_{\text{ctrl}} = 0$, no stochastic mutation), (d) active aperture pumping $\epsilon_{\text{ctrl}}(t)$ pairing stochastic mutation with typed-domain screening, Lean proof reuse, and high-fidelity simulation, and (e) **sealed-leaf / torn-composition control** ($\epsilon_{\text{leaf}} = 0$ paired with relaxed composition waists $\epsilon_{\text{comp}} > \epsilon_c$, such as opaque `Prop` conjunction wrappers or un-damped template rewards). Sweep static $\epsilon_{\text{ctrl}}$ and compare against closed-loop endogenous schedules driven by pre-tearing/rejection diagnostics.
* **Prediction:** Open-loop coherence will decay exponentially as $(1 - p_{\text{err}})^n$; $\epsilon_{\text{ctrl}} = 0$ will yield zero novel verified assemblies; static sweeps over a hard verifier will exhibit an inverted-U in verified multi-mechanism discovery yield whose peak $\epsilon^* \lesssim \epsilon_c$ is predicted ahead of collapse by rising pre-tearing observables ($\tau_{\text{rec}}$, rejection autocorrelation); closed-loop active pumping $\epsilon_{\text{ctrl}}(t)$ will outperform the optimal static $\epsilon^*$ baseline alongside superlinear proof-reuse scaling; and regime (e) will exhibit rapid **Verified Drift**—high raw verification throughput coupled with collapsing AST novelty and zero causal progress on the parent specification.

#### Experiment 3: Pre-Tearing Diagnostics and the Compression–Fragility Tradeoff
* **Objective:** Test whether tighter representational truncation increases orthogonal fragility under off-manifold shift and whether critical slowing down predicts manifold tearing before boundary failure.
* **Setup:** Evaluate (a) neural networks under varying bottleneck compression/truncation strengths probed with off-manifold perturbations in $\mathcal{M}^\perp$, and (b) Lean-verified reduced physical models (e.g., beam/laminate or biophysical ODEs) pushed systematically toward the boundary of their admissible domain $D_X$ against a high-fidelity finite-element or microscopic simulator.
* **Prediction:** Under fixed ambient complexity, $\kappa_\perp$ will scale positively with representational truncation when orthogonal directions lack matching damping. As physical parameters approach the tearing boundary $\epsilon_{\text{morph}} \to \epsilon_c^-$ where unmodeled transverse modes lose stability ($\operatorname{Re}(\mu_\perp) \to 0^-$), recovery time $\tau_{\text{rec}}$ and transverse residual variance $\sigma^2_\perp$ will rise predictably prior to macroscopic model failure.

#### Experiment 4: Reflexive Phase Transitions and Governance Pre-Tearing
* **Objective:** Determine how internal modeling and reflexive feedback alter classical universality classes and produce detectable pre-tearing signals in multi-agent verification markets.
* **Setup:** (a) Modify a 2D active Ising model so agents maintain a local estimate $\hat{\Phi}_i$ of global magnetization and adjust local coupling $J_{ij}(\hat{\Phi}_i)$ in response (reinforcing or contrarian); and (b) simulate a multi-agent formal-verification market with public leaderboard order parameter $\hat{\Phi}$ (rep yield, open branch slots) under flat vs. curvature-damped rewards, tracking self-closure ratio, AST template-family entropy, and review-queue recovery time $\tau_{\text{rec}}$.
* **Prediction:** In (a), beyond a critical reflexivity threshold, critical exponents ($\beta, \gamma, \nu$) will depart from the classical Ising/Wilson–Fisher class, transitioning either to a new non-equilibrium fixed point or persistent oscillatory metastability. In (b), reflexive strategy imitation under un-damped rewards will trigger measurable template-entropy collapse, rising self-closure ratios, and diverging review backlog $\tau_{\text{rec}}$ *prior* to governance tearing, enabling endogenous damping to stabilize the market without abrupt exogenous shutdowns.

#### Experiment 5: Bandwidth-Limited Coupling, Horizon Formation, and Projection Faithfulness
* **Objective:** Measure impedance matching, epistemic horizon formation, and both symbolic and formal projection faithfulness when a high-dimensional system communicates or proves through a narrow bottleneck.
* **Setup:** (a) Couple a low-dimensional, slow agent $A$ and a high-dimensional, fast agent $B$ on a joint task through a tunable discrete communication channel $\mathcal{I}$ of capacity $C$, performing causal interventions $\text{do}(\psi_B)$ on $B$'s latent state to measure coupling gain $\Gamma(C)$ and $F_{\text{proj}}$; and (b) in a Lean-verified synthesis benchmark (coupled to Experiment 2), apply counterfactual perturbations $\text{do}(\text{Spec}_{\text{parent}})$ to the root problem specification and measure $F_{\text{proj}}^{\text{formal}}$ over submitted sub-theorem dependency graphs and ASTs.
* **Prediction:** In (a), as $B$'s dimensionality and timescale diverge from $A$'s, $\Gamma(C)$ will collapse sharply below a critical capacity $C^*$ unless the interface basis dynamically aligns with $B$'s stiffest eigenmodes, while $F_{\text{proj}}$ drops even as $B$'s messages remain syntactically fluent. In (b), under torn composition/reward waists, $F_{\text{proj}}^{\text{formal}}$ will collapse toward zero even while local Lean verification stays at `100%`, empirically isolating the formal fluent-translation horizon.

### Phase 2: Decomposed Aperture Probes (Post-Baseline)

*Gated on Phase 1: implement after baseline experiments establish the scalar tearing threshold $\epsilon_c$, pre-tearing diagnostics, and verifier-coupled pumping baseline ([Experiment 2](#experiment-2-optimal-aperture-sweep-and-hard-vs-soft-waists-formalgen-style-benchmark)).*

1. **Surface vs. Bulk Sweep:** Compare verified discovery yield when sweeping discrete output temperature $T$ against injecting structured perturbation directly into continuous latent states prior to projection.
2. **Scalar vs. Two-Tier Continual Learning:** Compare a single global plasticity dial against a two-tier (fast high-leak buffer + slow curvature-gated $\mathbf{F}_{\text{FIM}}$ trunk) architecture under non-stationary task shifts.
3. **Closed-Loop Endogenous Control Under Continual-Learning Drift:** Wire internal pre-tearing or stall signals (e.g., rising $\tau_{\text{rec}}$, verifier rejection autocorrelation, or prediction uncertainty) directly to an agent's decomposed aperture controller $\epsilon_{\text{ctrl}}(t)$ under non-stationary task drift, measuring stability and retention against static-$\epsilon$ and exogenous-schedule baselines.

---

## 4. Falsification Criteria

EMD separates **core falsification criteria** (failure of which invalidates the central framework) from **auxiliary conjectures** (failure of which bounds the framework's scope without refuting its core control and interface claims).

### Core Falsification Criteria
1. **Failure of Aperture Criticality & Active Pumping:** Effective models tear abruptly against microscopic simulators with no preceding rise in $\tau_{\text{rec}}$ or $\sigma^2_\perp$ (pre-tearing diagnostics fail to anticipate $\epsilon_c$), soft stochastic waists match hard deterministic verifiers over arbitrarily long horizons, or closed-loop active pumping $\epsilon_{\text{ctrl}}(t)$ fails to outperform static $\epsilon^*$ baselines.
2. **Failure of Smoothness & Compression–Fragility Coupling:** Adaptive systems routinely achieve stable generalization well below the smoothness ceiling ($\Delta\alpha \ll 0$) without fractal tearing, or aggressive representational truncation incurs no increase in orthogonal fragility $\kappa_\perp$ under off-manifold shift.
3. **No Interface Horizon or Faithfulness Decay:** Coupling gain $\Gamma(C)$ and projection faithfulness $F_{\text{proj}}$ degrade smoothly and linearly with bandwidth $C$ regardless of timescale divergence or eigenmode alignment, refuting the fluent-translation horizon.

### Auxiliary / Domain-Specific Conjectures
4. **No Cross-Substrate Alignment (Experiment 1):** Independent adaptive substrates (NN, GRN, swarm) solving identical physical control tasks show no statistically significant local geometric alignment ($S_{\text{align}}$ indistinguishable from chance) even within their top $d_{\text{eff}}$ modes.
5. **No Universal Scaling Under Reflexivity (Experiment 4):** Adding minimal reflexive feedback destroys all scaling behavior and reproducible critical exponents, yielding purely parameter-dependent, non-universal dynamics.