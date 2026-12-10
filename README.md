# Audio Deepfake Detection Papers

![papers](https://img.shields.io/badge/papers-1430-blue) ![updated](https://img.shields.io/badge/updated-2026--12--11-green)

A curated list of audio deepfake detection (anti-spoofing) papers,
organized by topic and year, with venues, citation counts, and arXiv links.
Generated from a personally maintained research corpus.

## Topics

- [SSL Front-Ends (wav2vec2 / WavLM / HuBERT)](topics/ssl-models.md) (255)
- [Spectral & Signal-Processing Front-Ends](topics/spectral-frontends.md) (616)
- [Detection Architectures & Encoders](topics/architectures.md) (260)
- [Adapters, LoRA & MoE](topics/adapters-lora-moe.md) (31)
- [LLM-Based Detection](topics/llm-based.md) (27)
- [Explainability & Attribution](topics/xai-explainability.md) (123)
- [Noise & Real-World Robustness](topics/noise-robustness.md) (145)
- [Generalization & OOD](topics/generalization-ood.md) (502)
- [Neural Codec Deepfakes](topics/codec-deepfake.md) (85)
- [Temporal Localization & Partial Spoof](topics/temporal-localization.md) (88)
- [Datasets & Corpora](topics/datasets.md) (146)
- [Data Augmentation & Curation](topics/data-augmentation.md) (124)
- [Evaluation, Metrics & Benchmarks](topics/evaluation-benchmarks.md) (163)
- [Speech Synthesis & Conversion (Attack Side)](topics/synthesis-attack-side.md) (11)
- [Surveys & Reviews](topics/surveys.md) (37)
- [Training Objectives & Losses](topics/training-objectives.md) (201)
- [Continual & Federated Learning](topics/continual-federated.md) (18)
- [Adversarial Attacks & Robustness Testing](topics/adversarial.md) (43)
- [Challenge Systems & Fusion](topics/systems-fusion.md) (134)
- [Transfer & Domain Adaptation](topics/transfer-adaptation.md) (68)
- [Cross-Domain & Multimodal](topics/cross-domain-multimodal.md) (89)

## Latest 30 Papers

_Date = arXiv submission date (falls back to YYYY-MM if unavailable)._

| Date | Title | First Author | Summary | Citations |
|---|---|---|---|---|
| 2026-12-09 | [How Trustworthy Are Partial Spoof Detectors? A Cross-Domain Operational Audit for Speaker Recognition](https://arxiv.org/abs/2612.15384) | Yash Sukhdeve et al. | [📝](summaries/how-trustworthy-are-partial-spoof-detectors-a-cross-domain-operational-audit-for.md) |  |
| 2026-12-09 | [Tracing Shortcut Cues from Corpus to Decision in Speech Deepfake Detection: Usable Information and Interventions](https://arxiv.org/abs/2612.15342) | Santiago Rubio et al. | [📝](summaries/tracing-shortcut-cues-from-corpus-to-decision-in-speech-deepfake-detection-usabl.md) |  |
| 2026-12-09 | [Beyond Silence: How Duration and Input Padding Affect the Evaluation of Spoofing Countermeasures Against Voice Clones](https://arxiv.org/abs/2612.14852) | Jaromir Tovarek et al. | [📝](summaries/beyond-silence-how-duration-and-input-padding-affect-the-evaluation-of-spoofing.md) |  |
| 2026-12-09 | [Beyond Detection: Unified Memory-Guided Forensics for Localising, Attributing, and Discovering Audio-Visual Forgeries](https://arxiv.org/abs/2612.14314) | > **제출일:** 2026-12-09 | [📝](summaries/beyond-detection-unified-memory-guided-forensics-for-localising-attributing-and.md) |  |
| 2026-12-04 | [Multiple Instance Learning for Interpretable Frame-Dependent Synthetic Speech Detection](https://arxiv.org/abs/2612.07309) | Eros Roselló et al. | [📝](summaries/multiple-instance-learning-for-interpretable-frame-dependent-synthetic-speech-de.md) |  |
| 2026-12-04 | [Right for the Wrong Reasons: Trivial Shortcuts in Audio Deepfake Datasets](https://arxiv.org/abs/2612.07089) | Nicolas M. Müller et al. | [📝](summaries/right-for-the-wrong-reasons-trivial-shortcuts-in-audio-deepfake-datasets.md) |  |
| 2026-12-01 | [Do Fillers Reveal Generator Fingerprints? Shared Traces, Condition Shift and Transfer in Speech Deepfake Attribution](https://arxiv.org/abs/2612.01053) | Tarini Sai Padmanabhuni et al. | [📝](summaries/do-fillers-reveal-generator-fingerprints-shared-traces-condition-shift-and-trans.md) |  |
| 2026-11-27 | [Clustering-Free End-to-End Spoof Diarization with Encoder-Decoder Attractors](https://arxiv.org/abs/2611.37187) | Bongsu Jung et al. | [📝](summaries/clustering-free-end-to-end-spoof-diarization-with-encoder-decoder-attractors.md) |  |
| 2026-11-27 | [Same Speaker, Not Human: Forensic Voice Examiners and Modern Deepfake Speech](https://arxiv.org/abs/2611.37073) | Kamil Malinka et al. | [📝](summaries/same-speaker-not-human-forensic-voice-examiners-and-modern-deepfake-speech.md) |  |
| 2026-11-25 | [A Head-Level Investigative Study of Self-Supervised Backbones for Synthetic Speech Detection](https://arxiv.org/abs/2611.34426) | Mohamed Mallat et al. | [📝](summaries/a-head-level-investigative-study-of-self-supervised-backbones-for-synthetic-spee.md) |  |
| 2026-11-24 | [File Size as a Potential Dataset Bias in Audio-Visual Deepfake Data](https://arxiv.org/abs/2611.32979) | > **제출일:** 2026-11-24 | [📝](summaries/file-size-as-a-potential-dataset-bias-in-audio-visual-deepfake-data.md) |  |
| 2026-11-24 | [Perfect Scores, Misplaced Explanations: A Controlled Study of Explainability in Audio Deepfake Detection](https://arxiv.org/abs/2611.32593) | David Combei et al. | [📝](summaries/perfect-scores-misplaced-explanations-a-controlled-study-of-explainability-in-au.md) |  |
| 2026-11-24 | [Do Layer Rankings Survive Silence Trimming? The Silence Shortcut in Frozen WavLM Representations for Audio Deepfake Detection](https://arxiv.org/abs/2611.32457) | Nur Elabid et al. | [📝](summaries/do-layer-rankings-survive-silence-trimming-the-silence-shortcut-in-frozen-wavlm.md) |  |
| 2026-11-23 | [Ultrasound Watermark: Real-time Acoustic Watermarking against Voice Scams on Smartphones](https://arxiv.org/abs/2611.30106) | Renzhi Hao et al. | [📝](summaries/ultrasound-watermark-real-time-acoustic-watermarking-against-voice-scams-on-smar.md) |  |
| 2026-11-23 | [Which Layer to Trust? Layer Selection in Frozen Speech Encoders for Singing-Voice Deepfake Detection under Signal Corruption](https://arxiv.org/abs/2611.29871) | Benjamin Hurt et al. | [📝](summaries/which-layer-to-trust-layer-selection-in-frozen-speech-encoders-for-singing-voice.md) |  |
| 2026-11-23 | [Characterizing Frozen SSL Encoders and Backends for Cross-Domain Speech Deepfake Detection](https://arxiv.org/abs/2611.29865) | Benjamin Hurt et al. | [📝](summaries/characterizing-frozen-ssl-encoders-and-backends-for-cross-domain-speech-deepfake.md) |  |
| 2026-11-22 | [SWIFT: A Handcrafted, Arithmetic-Minimal FPGA Engine for Real-Time Audio Deepfake Detection](https://arxiv.org/abs/2611.29315) | Chirantan Banerjee et al. | [📝](summaries/swift-a-handcrafted-arithmetic-minimal-fpga-engine-for-real-time-audio-deepfake.md) |  |
| 2026-11-21 | [MOZAIC: An Audio-Video Deepfake Benchmark for Telling What Is Fake](https://arxiv.org/abs/2611.31301) | > **제출일:** 2026-11-21 | [📝](summaries/mozaic-an-audio-video-deepfake-benchmark-for-telling-what-is-fake.md) |  |
| 2026-11-21 | [Spoof Localization as Boundary Regression](https://arxiv.org/abs/2611.29085) | Yixuan Xiao et al. | [📝](summaries/spoof-localization-as-boundary-regression.md) |  |
| 2026-11-21 | [Training Speech Deepfake Detectors against Worst-Case Filters: Gains, Costs and Limits](https://arxiv.org/abs/2611.28718) | Ali Alavi | [📝](summaries/training-speech-deepfake-detectors-against-worst-case-filters-gains-costs-and-li.md) |  |
| 2026-11-20 | [Benchmarking Neural Defend ARCAS 290M: A Foundation Model for AI-Generated Audio Detection](https://arxiv.org/abs/2611.27784) | Sivashankar Selvarajan et al. | [📝](summaries/benchmarking-neural-defend-arcas-290m-a-foundation-model-for-ai-generated-audio.md) |  |
| 2026-11-20 | [Neural Defend ARCAS Ranks #1 in Global Audio Deepfake Detection – ARCAS on the Podonos Independent Leaderboard](https://arxiv.org/abs/2611.27215) | Sivashankar Selvarajan et al. | [📝](summaries/neural-defend-arcas-ranks-1-in-global-audio-deepfake-detection-arcas-on-the-podo.md) |  |
| 2026-11-19 | [Towards Robust Partial-Edit Deepfake Localization: An Edit- and Generator-Conditioned Analysis](https://arxiv.org/abs/2611.26903) | > **제출일:** 2026-11-19 | [📝](summaries/towards-robust-partial-edit-deepfake-localization-an-edit-and-generator-conditio.md) |  |
| 2026-11-17 | [Robust DOA Estimation for GNSS-like Signals Under Jamming: A Rotation-Enhanced SWN-MUSIC Approach](https://arxiv.org/abs/2611.22574) | > **제출일:** 2026-11-17 | [📝](summaries/robust-doa-estimation-for-gnss-like-signals-under-jamming-a-rotation-enhanced-sw.md) |  |
| 2026-11-16 | [Progressive Layer-wise Supervision: Deep-to-Shallow Supervision Annealing for Efficient and Robust Speech Deepfake Detection](https://arxiv.org/abs/2611.20630) | Hoan My Tran et al. | [📝](summaries/progressive-layer-wise-supervision-deep-to-shallow-supervision-annealing-for-eff.md) |  |
| 2026-11-09 | [Which Acoustic Features Survive Compression? Tracker-Estimated First-Formant Statistics for Codec-Robust Audio Deepfake Detection](https://arxiv.org/abs/2611.13258) | Yash Sukhdeve et al. | [📝](summaries/which-acoustic-features-survive-compression-tracker-estimated-first-formant-stat.md) |  |
| 2026-11-09 | [MUTE: Multi-Level Alignment Uncoupling Against Talking-Head Exploitation for Voice Protection](https://arxiv.org/abs/2611.11989) | Donghyun Kim et al. | [📝](summaries/mute-multi-level-alignment-uncoupling-against-talking-head-exploitation-for-voic.md) |  |
| 2026-11-08 | [When Normality Shifts: Multi-Level WavLM Modeling for Open-World Audio Deepfake Detection](https://arxiv.org/abs/2611.11465) | Daniel Niekurzak et al. | [📝](summaries/when-normality-shifts-multi-level-wavlm-modeling-for-open-world-audio-deepfake-d.md) |  |
| 2026-11-05 | [Conflict-Aware Meta-Learning for Generalizable Speech Deepfake Detection](https://arxiv.org/abs/2611.08758) | > **제출일:** 2026-11-05 | [📝](summaries/conflict-aware-meta-learning-for-generalizable-speech-deepfake-detection.md) |  |
| 2026-11-05 | [LABBA: LLM-Assisted Behavioral Biometric Authentication](https://arxiv.org/abs/2611.08343) | > **제출일:** 2026-11-05 | [📝](summaries/labba-llm-assisted-behavioral-biometric-authentication.md) |  |

## Papers per Year

| Year | Papers |
|---|---|
| 2026 | 284 |
| 2025 | 304 |
| 2024 | 217 |
| 2023 | 146 |
| 2022 | 124 |
| 2021 | 82 |
| 2020 | 70 |
| 2019 | 70 |
| 2018 | 44 |
| 2017 | 38 |
| 2016 | 17 |
| 2015 | 23 |
| 2014 | 5 |
| 2013 | 4 |
| 2012 | 2 |

## About

Citation counts come from Semantic Scholar at collection time and lag reality.
Metadata is collected automatically and spot-checked, not exhaustively verified.
Some papers link to a per-paper summary page (📝). Those summaries are **auto-generated by a local LLM in Korean and are not verified** — always check the original paper.
Contributions and corrections are welcome via issues.

License: [CC0 1.0](LICENSE)
