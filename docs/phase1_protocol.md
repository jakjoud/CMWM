# Phase 1 protocol: discovering physical state from video

**Status:** Working draft. The protocol is specific enough to begin a feasibility pilot; final metrics and numerical pass thresholds remain subject to the pilot.

## Aim

Test whether a video model can recover a temporally stable, object-level state description in controlled rigid-body scenes. This phase measures perception and state recovery; it does not claim that the model has learned causal mechanisms.

**Question:** Can an object-centric video representation maintain object identity and estimate useful motion state under held-out scenes, occlusion, and camera motion?

## Candidate data audit (initial)

The [official Kubric MOVi README](https://github.com/google-research/kubric/blob/main/challenges/movi/README.md) describes MOVi-A through MOVi-E as short rigid-body video datasets. Unless a variant specifies otherwise, clips are 24 frames at 256x256 and 12 fps, with approximately 9.75k training and 250 validation examples per variant. Variants C, D, and E also describe test scenes with held-out objects and backgrounds.

The documented sample schema includes RGB video, instance segmentation, per-object image and 3D positions, velocities, visibility, camera positions/orientations, and collision events. This is a strong fit for the proposed state targets. MOVi-A uses simpler objects and is suitable for a pipeline smoke test; MOVi-C adds scanned everyday objects and varied backgrounds; MOVi-E adds linear camera motion. MOVi-E should be treated as a combined domain-shift stress test, not as an isolated camera-motion experiment. To make a causal claim about camera motion, generate matched scenes with only camera motion changed.

The README provides TensorFlow Datasets loading instructions pointing to the Kubric public cloud bucket. This is not yet a local data-access or licensing clearance: audit data size, practical access, and component/asset terms before downloading or using the data. The [Kubric repository license](https://github.com/google-research/kubric/blob/main/LICENSE) applies to the code; do not assume it also grants rights to all included third-party assets.

## Initial scope

- **Environment:** rigid-body scenes generated with Kubric/MOVi-style assets and simulator annotations.
- **Observation:** RGB clips as the primary condition. If depth is evaluated, treat it as a separate sensor condition.
- **Outputs:** per-frame object masks, persistent IDs, image-plane centers and velocities, visibility/occlusion, and pairwise contact labels when available.
- **Out of scope for this phase:** discovering mass or force directly from RGB, recovering universal physical laws, autonomous experiment design, and continuous materials.

These are working choices, not claims that one dataset or representation is universally best.

## Experimental design

1. **Check the data before training.** The public schema appears to include the required state labels, but confirm access, license/usage terms, annotations, video formats, and exact fields for the selected release and split.
2. **Split by complete scenes.** No frames from the same scene may cross train, validation, and test. Create explicit stress-test subsets for occlusion/reappearance and camera motion; record which physical and visual factors are held out.
3. **Start with a small pilot.** Use a few MOVi-A clips to inspect annotations and verify loading; then evaluate the first comparison on MOVi-C. Keep MOVi-E as a separate stress test and avoid attributing any difference to camera motion alone.
4. **Compare like with like.** Evaluate VideoSAUR and Slot Contrast as object-centric candidates. Include a supervised instance-tracking reference if its label access is documented. Use a point tracker as a motion diagnostic, not as a directly equivalent object-identity model.
5. **Lock the final test protocol.** Choose the primary metric and a pass threshold after pilot variance and annotation limits are known, then do not tune on the final test scenes.

## Measures

- **Provisional primary endpoint:** IDF1 on persistent object tracks, with a separate breakdown for identity recovery after occlusion. Confirm annotation suitability and the implementation during the pilot before registering it as final.
- **Secondary measures:** mask overlap and foreground ARI; position and velocity error for visible objects; occlusion/visibility accuracy; contact-event precision/recall where labels exist; uncertainty calibration if the model exposes confidence.
- **Downstream utility check:** short-horizon position prediction from the recovered state. Report it separately from state recovery.

Report scene-level results and uncertainty intervals. Keep access to supervision, training data, model size, and compute visible for every comparison.

## Pilot checklist

- [ ] Select and document the exact dataset release and split.
- [ ] Verify labels on a small sample, including an occlusion/reappearance case and a moving-camera case.
- [ ] Implement scene-level data loading and ID/mask alignment checks.
- [ ] Run one object-centric baseline and save its configuration and predictions.
- [ ] Measure IDF1, mask quality, and position error; estimate seed and scene-level variance.
- [ ] Select the final primary endpoint and pre-register the pass threshold before evaluating held-out test scenes.

## Decision rule

Proceed to a broader Phase 1 comparison only if labels, splits, and metric code pass manual spot checks and the baseline run is repeatable. If identity labels are unreliable or unobservable in the RGB condition, narrow the claim or use a clearly declared additional sensor condition rather than silently changing the target.

## References

See [`references.bib`](./references.bib) and the evidence summary in [`roadmap.md`](./roadmap.md). Relevant starting points include Kubric/MOVi for controlled scenes, VideoSAUR and Slot Contrast for object-centric video representations, and TAP-Vid for point correspondence.
