[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001429-blue)](https://doi.org/10.82901/nemar.nm001429)

# Data for: An instantaneous voice synthesis neuroprosthesis

## Overview

Processed derivative intracortical electrophysiological (`ieeg`) BIDS conversion of normalized 10 ms binned spike-band power (`100 Hz`) recordings from human BrainGate2 clinical trial participant `sub-T15` (4 x 64-channel Utah microelectrode arrays, 256 channels ordered `v6v`, `M1`, `55b`, `d6v` in left ventral precentral gyrus), converted from Dryad (`doi:10.5061/dryad.2280gb64f`, version `7`, `CC0-1.0`) and Wairagkar et al. (2025, *Nature*, `doi:10.1038/s41586-025-09127-3`).

Upstream Dryad files store per-trial processed 100 Hz `spikepow_trials` arrays alongside behavioral and synthesis outputs. This NEMAR derivative conversion packages all 47 session/block `spikepow_trials` recordings (38.7705 header-measured hours across 38 post-implant day sessions) as discontinuous BrainVision BIDS-iEEG runs.

## Scope: Converted vs Omitted

- **Converted**:
  - `task-voicesynth`: 37 main-session `*_neural_data.mat` files containing concatenated `spikepow_trials` (`100 Hz`, 256 Utah-array channels `UTAH001`-`UTAH256`) and text cue `*_events.tsv`.
  - `task-voicesynthctrl`: 10 day 482 vocalization control experiment block files (`spikepow_trials`, `100 Hz`, 256 channels) with prompted sentence `*_events.tsv`.
- **Omitted for Privacy and Artifact Exclusion**:
  - `stethoscope_trials` (30 kHz residual speech stethoscopic microphone audio), `brain2voice_pred_audio_16kHz` (synthesized speech audio), `imu_trials`, `target_speech_feats.mat` (LPCNet acoustic targets), `speech_indices.mat`, `threshcross_trials`, and pretrained Keras `.h5` decoder weights were excluded; only anonymized cortical Utah-array spike-band power and task text cues are included here.

## Ethics

> A participant with amyotrophic lateral sclerosis (ALS) and severe dysarthria (referred to as 'T15'), who gave informed consent, was enrolled in the BrainGate2 clinical trial (ClinicalTrials.gov Identifier: NCT00912041). This pilot clinical trial was approved under an Investigational Device Exemption (IDE) by the US Food and Drug Administration (Investigational Device Exemption #G090003). Permission was also granted by the Institutional Review Boards at the University of California, Davis (protocol #1843264) and Mass General Brigham (#2009P000505).

Source: Wairagkar et al. (`doi:10.1101/2024.08.14.607690` / `doi:10.1038/s41586-025-09127-3`).

## Limitations

- Upstream signals are log-transformed, normalized, and causally smoothed 10 ms `spikepow_trials` (`units = n/a`); concatenated trial runs carry `RecordingType = discontinuous`. 3D stereotactic coordinates are not released (`x/y/z = n/a`), with array region assignments (`v6v`, `M1`, `55b`, `d6v`) preserved in `*_electrodes.tsv`.

## At a glance

- 1 participant (`sub-T15`); 38 day sessions; 47 discontinuous BrainVision iEEG recordings; 256 channels at 100 Hz; 38.7705 h total.
