[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001054-blue)](https://doi.org/10.82901/nemar.nm001054)

# Theta oscillations are an organizational unit of odor processing in the olfactory bulb data and code

## What this dataset is

Human olfactory bulb electrophysiology and concurrent nasal airflow respiration recordings from 7 participants (6 normosmic, `sub-01`-`sub-06`; 1 anosmic, `sub-07`) acquired via a non-invasive intranasal macroelectrode placed adjacent to the olfactory bulb at Northwestern University Feinberg School of Medicine / Northwestern Memorial Hospital, released on Zenodo with Sheriff et al. (2026, *Science Advances*, doi:10.1126/sciadv.aee1002).

Participants completed up to six olfactory and respiration tasks:
- `imagecue`: cued visual image presentation (`visual_cue`, `image_onset`).
- `intentionalsniff`: intentional cued sniffing of clean room air (`intentional_air_sniff`).
- `odorcue`: cued odor sniffing (`odor_cue`, `odor_sniff`).
- `odordetection`: cued sniffs of odorized vs clean air (`odor_sniff`, `air_sniff`).
- `odordiscrimination`: odor discrimination task (`hard_second_sniff`; `sub-01` only).
- `passiveinhale`: spontaneous passive nasal inhalation at rest (`passive_inhale`).

## Source and license

- Source record: https://zenodo.org/records/18791231 (`doi:10.5281/zenodo.18791231`)
- License on the source record: CC-BY-4.0
- Primary publication: Sheriff A, Omidbeigi M, Lane G, Yang Q, Zhou G, Dede A, Arriaga N, Sagar V, Holubecki A, Braga RM, Kay L, Tan BK, Zelano C. *Theta oscillations are an organizational unit of odor processing in the olfactory bulb.* Science Advances (2026), https://doi.org/10.1126/sciadv.aee1002 (PMC13330860)

## Contents

- Participants: 7 (`sub-01`-`sub-06` normosmic, `sub-07` anosmic; `participants.tsv` records `species` and `olfactory_group`).
- Recordings: 32 continuous BrainVision recordings (`ieeg/`), totaling 6.144 h (293.89-1,971.46 s per recording):
  - `sub-01`: 6 runs (`imagecue`, `intentionalsniff`, `odorcue`, `odordetection`, `odordiscrimination`, `passiveinhale`).
  - `sub-02` through `sub-06`: 5 runs each (`imagecue`, `intentionalsniff`, `odorcue`, `odordetection`, `passiveinhale`).
  - `sub-07` (anosmic): 1 run (`odordetection`).
- Sampling rate: 500 Hz (`PowerLineFrequency` 60 Hz).
- Channels: 2 channels per recording (64 total, units `uV`): `OB01` (typed `SEEG`, proximal olfactory bulb intranasal macroelectrode derivation) and `RESP` (typed `RESP`, nasal airflow respiration thermistor).
- Events: 32 `*_events.tsv` files with task cue and sniff/inhalation onset times.

## Conversion

The electrophysiology (`OB01`) and nasal respiration (`RESP`) traces from the Zenodo release were written to continuous 500 Hz BrainVision files (`.vhdr`/`.vmrk`/`.eeg`) under `ieeg/` without altering signal samples, preserving the source FieldTrip 60 Hz and harmonic notch filtering (58-62 Hz, 118-122 Hz, 178-182 Hz, per `dataScript.m`, recorded in `SoftwareFilters.NotchFilter`) and the per-recording reference scheme documented in each `*_ieeg.json` (bipolar adjacent contacts in 24 runs, mastoid reference in 5 runs, Cz scalp reference in 1 run, and single-contact intranasal derivation in 2 runs).

## Known limitations

- Excluded source files: the Zenodo record also distributes structural CT/T1w/T2w NIfTI scans and MATLAB plotting/analysis scripts (`*.m`, figure `.mat` files) which are not included in this BIDS-iEEG deposit (only the olfactory bulb electrophysiology and respiration recordings are converted); those files remain available from Zenodo (`doi:10.5281/zenodo.18791231`).
- Source preprocessing: `OB01` signals carry the 60 Hz and harmonic bandstop notch filtering applied in the authors' `dataScript.m` (documented in `SoftwareFilters`).
- Electrode coordinates (`*_electrodes.tsv` / `*_coordsystem.json`) and participant `sex` and `age` (`participants.tsv`) are not shared in the source release (`n/a`).

## Ethics

> The study was conducted according to the principles of the Declaration of Helsinki and the Belmont Report. This study was approved by the Northwestern Institutional Review Board under protocol number STU00218720.

Source: Sheriff et al. (2026), *Science Advances*, https://doi.org/10.1126/sciadv.aee1002 (Europe PMC PMC13330860).

## Citation and contact

Sheriff, Andrew, Omidbeigi, Mahmoud, Lane, Gregory, Yang, Qiaohan, Zhou, Guangyu, Dede, Adam, Arriaga, Naelly, Sagar, Vivek, Holubecki, Ania, Braga, Rodrigo M., Kay, Leslie, Tan, Bruce K., Zelano, Christina. "Theta oscillations are an organizational unit of odor processing in the olfactory bulb data and code". Zenodo, https://zenodo.org/records/18791231, and *Science Advances* (2026), https://doi.org/10.1126/sciadv.aee1002.

## At a glance

- 7 participant(s); 32 BrainVision recording(s); 2 channels (`OB01`, `RESP`) at 500 Hz; 6.144 h total; task(s): imagecue, intentionalsniff, odorcue, odordetection, odordiscrimination, passiveinhale (conversion is signal-identical; details in Conversion above).
