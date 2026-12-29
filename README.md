# Causal Mechanistic World Models (CMWM)

Can a model learn enough about objects and their interactions from video to predict what happens when physical conditions change? CMWM is an early-stage research project testing whether explicit, persistent object state improves predictions over strong visual and tracking baselines.

## Research approach

1. **Recover state from video.** Use simulated rigid-body scenes to evaluate object identity, position, velocity, and visibility through occlusion and camera motion.
2. **Test whether that state helps prediction.** Compare short-horizon forecasts from recovered state against relevant baselines on held-out scenes. Report state recovery separately from forecasting.
3. **Test mechanisms under interventions.** In later phases, change physical conditions in simulation and check whether competing models predict the consequences. Tracking or forecasting alone does not establish causal understanding.

**Status:** The Phase 1 protocol is drafted and public dataset metadata has been reviewed. The local data audit, baseline runs, and feasibility pilot are still ahead.

## Start here

- [White paper: From Video to Mechanisms](./docs/CMWM.pdf) ([LaTeX source](./docs/CMWM.tex))
- [Research roadmap](./docs/roadmap.md)
- [Phase 1 experimental protocol](./docs/phase1_protocol.md)
- [Progress log](./docs/progress-log.md)

## Collaborate

Researchers in computer vision, simulation, causal inference, and ML evaluation are welcome. Near-term priorities are auditing a small MOVi sample, checking track and mask alignment, and reproducing a baseline run. To get involved, open a GitHub issue describing your research interests and the experiment or task you would like to help with.

## License

Original project materials are available under the [CMWM Noncommercial License](./LICENSE), a custom MIT-style license. It is **not** the standard MIT License: commercial use requires separate written permission. The license also prohibits use of the materials by Anthropic models, including Claude, even for read-only processing or inference without training. Third-party code, datasets, and assets retain their own terms.
