# CMWM Phase 1 progress log

This log is the durable handoff for future work sessions. Read it alongside the [roadmap](./roadmap.md) and [Phase 1 protocol](./phase1_protocol.md) before resuming.

## Current status

**Phase:** 1 — discover physical state from video  
**Status:** Protocol drafted and public dataset metadata reviewed; local data audit and feasibility pilot have not yet been run.  
**Last updated:** 2026-12-28

## Working decisions

- Begin with controlled rigid-body video, not a universal model or a full causal architecture.
- Use Kubric/MOVi-style data as the leading candidate because the public schema lists masks, object tracks, camera pose, velocities, and collision events. Start with MOVi-A for a smoke test, MOVi-C for the first comparison, and MOVi-E as a separate domain-shift stress test. Verify exact access and usage terms before relying on any variant.
- Use RGB as the main observation condition; keep depth as a separate optional condition.
- Estimate masks, persistent object IDs, image-plane position/velocity, visibility, and contact where labels support it.
- Treat IDF1 as the provisional primary measure for identity continuity. Finalize it and its pass threshold only after checking annotations and pilot variance.
- Compare object-centric models (VideoSAUR and Slot Contrast); use point tracking as a complementary motion diagnostic rather than an equivalent object model.
- Keep state recovery, short-horizon prediction, and causal understanding as separate claims.

## Work completed

- Revisited the project roadmap and aligned the first experiment to its state-discovery stage.
- Drafted a focused protocol with scene-level splitting, occlusion/camera-motion stress tests, comparison conditions, measures, and pilot gates.
- Reviewed the official Kubric MOVi README: its published schema lists instance segmentation, image/3D positions, velocities, visibility, camera poses, and collision events; it describes MOVi-E as having linear camera motion and held-out object/background test scenes for C/D/E.
- Recorded that the dataset's public loading instructions point to a cloud bucket, but actual access, local size, and asset usage terms are not yet cleared. The Kubric code license should not be treated as a blanket data/assets license.
- Linked the protocol and this log from the roadmap.

## Not yet done

- No dataset has been downloaded, and no local data/access/license audit has been completed.
- No baseline code has been installed or run.
- No metric implementation, pilot result, or pass threshold exists yet.
- MOVi-E is not a controlled camera-only comparison; matched scene generation is needed to isolate camera motion.

## Next session: start here

1. Check public cloud access, exact releases, component/asset terms, and the storage/compute needed; do not download the full dataset yet.
2. Load or obtain a small MOVi-A sample and manually check IDs, masks, camera labels, and occlusion/reappearance cases.
3. Implement data loading and annotation-alignment checks before training anything.
4. Select a runnable, version-pinned baseline and run one repeatable pilot.
5. Use pilot results to finalize the primary metric, threshold, and held-out factors; then update this log before the larger comparison.

## Session updates

### 2026-12-28 — Phase 1 kickoff

- Drafted [`phase1_protocol.md`](./phase1_protocol.md) and reviewed the official dataset schema.
- No code, data download, or model run has been performed yet.
- Next concrete action: confirm access and terms, then test loading a small sample without committing to a full download.

## Handoff rule

Append each work session under a dated heading with: decisions made, files changed, commands/results, blockers, and the next concrete action. Keep failed attempts and unresolved questions visible rather than converting them into assumed facts.
