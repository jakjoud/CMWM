# Causal Mechanistic World Models: research roadmap

## Research direction

This project asks whether a model that represents meaningful physical state and learns how that state changes can generalize more reliably than a model trained only to predict future observations. The proposed Causal Mechanistic World Model (CMWM) is a research hypothesis, not an established architecture or a claim of state-of-the-art performance.

The long-term goal is to connect perception, physical state estimation, dynamics, interventions, and compact explanations. The first step is deliberately narrower: determine whether a video model can recover a useful, temporally stable state description in controlled physical scenes.

Active Phase 1 work is tracked in the [experimental protocol](./phase1_protocol.md) and [progress log](./progress-log.md).

**Primary research question:** Does an explicit, persistent physical state inferred from video improve prediction on held-out physical conditions, compared with strong visual and tracking baselines, at comparable data and compute budgets?

### Questions to answer

1. Which state elements can be recovered reliably from video: object identity, geometry, position, velocity, orientation, contact, and material or physical parameters?
2. Which representation best supports later dynamics learning: object slots, tracked points, detected instances, or a hybrid?
3. How do occlusion, camera motion, appearance changes, and interactions affect identity and state continuity?
4. Does improvement in state recovery transfer to better physical prediction, or only to cleaner visual segmentation?
5. What can be identified from passive video, and what requires known simulator state, additional sensors, or controlled interventions?

## Initial state of the art: discovering physical state from video

### What the first step needs to produce

For a video sequence \(x_{1:T}\), the initial model should estimate a sequence of structured states \(z_{1:T}\). A practical first representation is:

$$
z_t = \{o^i_t\}_{i=1}^{N_t}, \qquad
o^i_t = (m^i_t, p^i_t, v^i_t, g^i_t, r^i_t)
$$

where each entity has a mask or visible region \(m\), position \(p\), velocity \(v\), geometric attributes \(g\), and relations \(r\) to other entities. The first prototype should estimate image-space properties and persistent identity. Depth, 3D pose, mass, material, and force should be treated as optional targets when the data actually supports them, not assumed to be observable from RGB alone.

### Current approaches and evidence

| Direction | What the literature establishes | Relevance to Phase 1 | Important limitation |
|---|---|---|---|
| Recurrent object slots with geometric supervision | SAVi++ shows that slot-based representations can learn segmentation and tracking behavior in complex video without direct segmentation labels, using depth prediction as a training signal; it also evaluates transfer to real driving video (Elsayed et al., 2022). | A useful precedent for persistent entities and for adding geometry when available. | A depth-trained slot is not automatically a physically meaningful or causally sufficient state. |
| Temporal feature similarity | VideoSAUR uses temporal similarity between pretrained visual features to group patches, reporting gains on synthetic multi-object video and scaling to unconstrained video (Zadaianchuk et al., 2023). | A strong unsupervised object-discovery baseline, especially when objects move or appearance varies. | Feature grouping and object discovery do not by themselves recover calibrated position, velocity, or interaction mechanisms. |
| Temporal slot consistency | Slot Contrast adds an object-level temporal contrastive objective. Its CVPR 2025 paper reports improved consistency and object discovery, including downstream tracking through full occlusion and latent object-dynamics prediction (Manasyan et al., 2025). | Directly targets identity continuity, one of the first prototype's central requirements. | Stable slots are a representation property; they still need evaluation against physical state labels and controlled changes. |
| Point tracking | TAP-Vid formalizes long-term tracking of arbitrary surface points and provides real and synthetic evaluation data with occlusion annotations (Doersch et al., 2022). | Provides a complementary motion and correspondence baseline; useful where object masks lose deformation or surface motion. | Point trajectories are not object identities, semantic categories, or a complete physical state. |
| Controlled synthetic data | Kubric and the MOVi datasets provide rendered scenes with ground-truth object properties and trajectories across increasing visual and scene complexity (Greff et al., 2022). | Supports controlled splits, exact state metrics, and tests for camera motion, occlusion, and object count. | Synthetic-to-real transfer remains a separate question and should not be inferred from synthetic scores. |
| Intuitive-physics evaluation | IntPhys 2 tests whether video models distinguish physically possible from impossible events in more complex scenes, including occlusion and changing viewpoints (Bordes et al., 2025, preprint). | A later diagnostic for physical consistency after state estimation is established. | It is an event-judgment benchmark, not a direct benchmark for recovering object state. |

### Synthesis and open gap

Recent object-centric video methods provide viable starting points for discovering entities and maintaining their representations over time. Separate tracking benchmarks measure point correspondence under occlusion, while synthetic scene generators make exact state supervision possible. Together, these resources support a measurable first experiment rather than a claim that one representation already solves physical understanding.

The unresolved step is connecting a visually coherent representation to a state that is useful for physics. A slot may merge objects, switch identity, or follow appearance rather than the same physical entity. A point tracker can preserve surface correspondence without identifying what object the point belongs to. Conversely, RGB video can leave 3D depth, mass, forces, and hidden contacts ambiguous. The Phase 1 study should therefore report state-recovery quality separately from future prediction and causal understanding.

### Proposed Phase 1 prototype

- **Domain:** simulated rigid-body scenes with a small number of objects, varied masses and shapes, collisions, occlusions, and both fixed and moving cameras.
- **Data:** use Kubric/MOVi-style rendered scenes for controlled training and held-out evaluation. Keep entire scene configurations and physical conditions out of training splits. Add real-video evaluation only after the synthetic pipeline and metrics are stable.
- **Inputs:** RGB video first; optionally evaluate depth as a separate, explicitly declared sensor condition.
- **Outputs:** per-frame entity masks or regions, persistent identity, 2D position and velocity, visibility/occlusion, and pairwise relations such as overlap or contact. Record uncertainty and allow an unknown/unresolved state.
- **Comparators:** a point-tracking baseline, a supervised instance-tracking baseline where annotations are available, and at least two object-centric video baselines (for example VideoSAUR and Slot Contrast). Keep model capacity, data access, and compute budgets visible in the comparison.
- **Primary metrics:** segmentation quality (e.g. FG-ARI and mask overlap), identity continuity and re-identification after occlusion, point-track accuracy/occlusion accuracy where applicable, position and velocity error, contact/event detection, and calibration of state uncertainty.
- **Downstream check:** predict short-horizon positions from the estimated state and compare with a visual predictive baseline. Treat this as a utility test for the representation, not proof of recovered causal laws.

**Phase 1 success gate:** the representation must improve on the pre-registered primary state metric over the strongest relevant baseline on held-out scene configurations, without a material regression in identity continuity or uncertainty calibration. Set the metric and numerical threshold after a pilot establishes annotation noise and baseline variance, but before final test evaluation.

## Hypotheses

1. **Explicit state helps transfer.** A representation with persistent entities and motion variables will better predict held-out physical trajectories than a visual latent optimized only for next-frame prediction.
2. **Temporal identity is a prerequisite, not a sufficient explanation.** More stable entity representations will improve downstream dynamics estimation, but do not alone establish causal understanding.
3. **Intervention data resolves ambiguities.** After Phase 1, controlled changes to initial conditions or physical parameters will be needed to distinguish competing mechanisms that fit the same passive observations.
4. **Hybrid structure may be useful, but must earn its complexity.** Object-centric state, learned predictive features, and explicit mechanics should be compared component by component rather than combined without ablation.

Each is a falsifiable proposal. A predictive or state-recovery result that fails under held-out interventions would narrow, rather than confirm, the claim.

## Staged roadmap and decision gates

| Stage | Work | Evidence and decision gate |
|---|---|---|
| **0. Define the question** | Fix a small physical domain, observable state variables, data splits, baseline budgets, and separate metrics for state estimation, prediction, and causal tests. | A written protocol and held-out conditions exist before model selection. |
| **1. Discover physical state** | Build the controlled video pipeline; compare object-centric, point-tracking, and instance-tracking approaches; measure persistence, geometry, motion, and interaction cues. | State estimates are stable and measurably useful on unseen scenes. If not, improve perception or narrow the state definition before adding causal machinery. |
| **2. Learn dynamics** | Fit action- or condition-aware transitions from the recovered state; compare black-box latent dynamics with structured physical and sparse/symbolic models. | Short- and long-horizon prediction is evaluated under matched data and compute; complexity and uncertainty are reported. |
| **3. Test interventions and counterfactuals** | Vary initial conditions, masses, friction, forces, or collision properties independently in simulation; retain unseen combinations for testing. | A model must predict outcomes under changes not seen during training, not merely interpolate observed videos. |
| **4. Test compositional transfer** | Combine known objects and mechanisms in held-out configurations; assess whether learned components can be reused. | Transfer performance is compared with retraining and larger-data baselines. |
| **5. Close the experiment loop** | Maintain competing mechanism hypotheses and select the next simulation or physical experiment for information gain. | The selected experiment distinguishes models, and its outcome updates the model rather than merely producing a plausible explanation. |
| **6. Expand the substrate** | Extend beyond rigid objects to deformable materials or continuous fields only when the earlier stages show measurable benefit. | The representation is expanded with evidence that the object-only state is insufficient; report where the added field representation helps. |

## Evaluation principles

- **Keep capabilities distinct:** report state recovery, forecasting, control, intervention accuracy, and counterfactual accuracy separately.
- **Use held-out causes, not only held-out frames:** reserve masses, camera paths, object combinations, and initial conditions.
- **Control comparison conditions:** match observation access, action/intervention access, training data, and compute where possible.
- **Test failure cases:** occlusion, reappearance, camera motion, visually similar instances, contact, and unmodeled effects.
- **Expose uncertainty:** distinguish observed, inferred, and ambiguous state elements. Do not convert an unidentifiable variable into a confident point estimate.
- **Check explanation fidelity:** if later phases produce equations or causal graphs, verify them against model behavior and new interventions.
- **Report complexity:** include annotation effort, training cost, and inference cost alongside accuracy.

## Main risks and responses

| Risk | Response |
|---|---|
| Slots are consistent but do not correspond to physical entities. | Evaluate identity and state against independent simulator labels; inspect splits with occlusion and reappearance. |
| Synthetic results do not transfer. | Keep transfer as an explicit later test; report synthetic and real results separately. |
| A visual metric rewards appearance reconstruction over state. | Include direct position, velocity, identity, and downstream state-transition metrics. |
| RGB does not identify hidden state. | State assumptions clearly; add depth or interventions as separate conditions and report ambiguity. |
| The hybrid model adds complexity without benefit. | Use ablations and matched-capacity baselines; drop components that fail their decision gate. |
| Benchmarks permit shortcuts. | Use held-out scene factors, counterbalanced possible/impossible examples, and audit for leakage. |

## Selected references

The bibliography is in [`references.bib`](./references.bib). The evidence above supports the feasibility of specific representation and evaluation components; it does not establish that CMWM as a whole is state of the art.
