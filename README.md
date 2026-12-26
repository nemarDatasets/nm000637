[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000637-blue)](https://doi.org/10.82901/nemar.nm000637)

# Exploring fNIRS-guided neurofeedback for supplementary motor area training in Parkinson’s Disease and healthy older adults

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1038%2Fs41531--026--01321--y-blue)](https://doi.org/10.1038/s41531-026-01321-y)

## Overview

This BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: "raw"`) dataset is a de-identified conversion of Version `1.1` of the DARE (Data Repository of the University of Oldenburg) release *"Exploring fNIRS-guided neurofeedback for supplementary motor area training in Parkinson’s Disease and healthy older adults"* (DOI `10.57782/br9yse`, https://dare.uol.de/citation?persistentId=doi:10.57782/BR9YSE, released `2026-05-27` under `CC-BY-4.0`), accompanying Klein et al. (2026), *npj Parkinson's Disease*, https://doi.org/10.1038/s41531-026-01321-y.

The study investigated supplementary motor area (SMA) fNIRS-guided kinesthetic motor-imagery neurofeedback training across four training sessions (`ses-01` to `ses-04`), including pre-training (`task-pre`), neurofeedback training (`task-nfb`), and post-training (`task-post`) runs in individuals with Parkinson's disease and healthy older adults.

## Upstream Source and Citation

- **Upstream Dataset Title:** *Exploring fNIRS-guided neurofeedback for supplementary motor area training in Parkinson’s Disease and healthy older adults*
- **Pinned Release DOI & Version:** `10.57782/br9yse`, Version `1.1` (DARE University of Oldenburg, released `2026-05-27`)
- **URL:** https://dare.uol.de/citation?persistentId=doi:10.57782/BR9YSE
- **Credited Creators:** Franziska Klein, Michael Lührs, Stefanie Topp, Stefan Debener, Karsten Witt, Cornelia Kranczioch (100% match in order in `Authors`)
- **Companion Publication:** Klein F., Lührs M., Topp S., Debener S., Witt K., Kranczioch C. (2026). *Exploring fNIRS-guided neurofeedback for supplementary motor area training in Parkinson’s disease and healthy older adults*. *npj Parkinson's Disease*. https://doi.org/10.1038/s41531-026-01321-y
- **Licence:** `CC-BY-4.0` (Creative Commons Attribution 4.0 International; full legal text in `LICENSE`)

## Participants, Sessions, and Recordings

- **Participants:** **54 participants** in `participants.tsv` and 54 `sub-*` directories, comprising three equal groups of 18 (`PD`: 18 individuals with Parkinson's disease receiving SMA neurofeedback [`PD-NFB` in the paper]; `NFB`: 18 healthy older adults receiving SMA neurofeedback; `noNFB`: 18 healthy older adults performing motor imagery without neurofeedback; 33 males, 21 females; overall age range `49`–`77` years, mean `64.78` years; all right-handed `R`).
- **Sessions and tasks:** Every participant completed 4 sessions (`ses-01`..`ses-04`, 216 session directories) totaling **324 SNIRF recordings** and **71.641 hours** (`257,906.60 s`): `ses-01` holds `task-pre` (54 runs) and `task-nfb` (54 runs); `ses-02` holds `task-nfb` (54 runs); `ses-03` holds `task-nfb` (54 runs); and `ses-04` holds `task-nfb` (54 runs) and `task-post` (54 runs) — i.e., 54 `task-pre` + 216 `task-nfb` + 54 `task-post` = 324 recordings.

## Hardware, Sampling Rate, Channels, and Events

- **Device and upstream downsampling:** Recorded with a **NIRx NIRSport2** continuous-wave system (`760 nm` and `850 nm`, cap mounted according to the 10-20 system referenced to Cz over bilateral primary motor cortex M1 and supplementary motor area SMA). Hardware acquisition ran at **10.1725 Hz**; as documented in Klein et al. (2026, *Offline preparation of fNIRS data*), the upstream authors downsampled the raw continuous-wave amplitude SNIRF streams to **5.0 Hz** in Homer3/nirs-toolbox and embedded aligned 5.0 Hz auxiliary EMG and 9-D IMU streams into the SNIRF auxiliary groups before depositing on DARE (`SamplingFrequency: 5.0` in all 324 `*_nirs.json` sidecars). Subsequent optical-density conversion, spike/TDDR motion correction, Beer-Lambert HbO/HbR conversion, and 0.01–0.5 Hz Butterworth filtering were performed offline in Satori and were **not** applied to these SNIRF `NIRSCWAMPLITUDE` signals (`DatasetType: "raw"`); our conversion performed no filtering, resampling, or rescaling.
- **Channels:** 8 sources and 8 physical detectors, where 7 detectors form **16 regular-distance pairs** (~30 mm) and 1 detector feeds an **8-detector short-distance bundle** (8 mm) — represented in SNIRF probe geometry as `NIRSSourceOptodeCount: 8` and `NIRSDetectorOptodeCount: 15` (`7 + 8`) — yielding **24 source-detector pairs x 2 wavelengths = 48 `NIRSCWAMPLITUDE` channels** per recording (`NIRSChannelCount: 48` in `*_nirs.json` and 48 rows in `*_channels.tsv`, `15,552` channel rows across 324 files, `units: n/a`). Auxiliary EMG/IMU series stored in the SNIRF `aux` groups remain untouched inside the `.snirf` containers.
- **Optode positions:** 3-D optode positions from the SNIRF headers are preserved in `*_optodes.tsv` (`*_coordsystem.json`, `NIRSCoordinateSystem: "Other"`).
- **Events:** **6,968 events** across **324 `*_events.tsv` files** copied directly from the upstream DARE BIDS event tables (`6,246` `MI` kinesthetic motor-imagery blocks and `722` `Break` intervals, documented in `task-pre_events.json`, `task-nfb_events.json`, and `task-post_events.json`).

## Privacy De-identification, Included Derivatives, and Omitted Redundant Copies

- **Header de-identification:** Across all 324 BIDS SNIRF files, `/nirs/metaDataTags/MeasurementDate` was coarsened to `YYYY-MM-01` (first day of the recording month), `SubjectID` was set to the BIDS participant label, and non-technical tags were dropped while keeping signal, time, probe, stimulus, and auxiliary arrays byte-identical to the DARE v1.1 SNIRF arrays.
- **Redundant source mirror omitted (addressing prior review):** Earlier revisions retained a duplicate 2,272-file native source directory mirror of the upstream DARE tree (whose native `.snirf` headers and scan tables carried uncoarsened acquisition dates), the earlier source subject-mapping table, and conversion scripts. Those redundant native copies and scripts are omitted from this release while retaining the de-identified BIDS recordings and pinned upstream DOI `10.57782/br9yse` (Version `1.1`).
- `derivatives/fnirs-montage/`: BIDS montage derivative (`439` JSON/TSV/Markdown files) providing fsaverage-projected optode/channel montage tables.
- `derivatives/neuralreport/`: 4-file automated BIDS quality-control summary (`dataset_description.json`, `README.md`, `summary.json`, and `report.html`) generated during NEMAR curation under CC-BY-4.0.
## Ethics, Licence, and Funding

- **Ethics approval** (verbatim from Klein et al., 2026, *npj Parkinson's Disease*, `10.1038/s41531-026-01321-y`, Methods — Participants): *"The study was conducted in accordance with the Declaration of Helsinki and received approval from the Medical Ethics Committee of the University of Oldenburg (approval numbers: 2017-139 and 2020-121)"*.
- **Licence:** `CC-BY-4.0` (matching DARE Oldenburg `10.57782/br9yse` Version `1.1`, covering all converted recordings and BIDS derivatives).
- **Funding:** School of Medicine and Healthcare Sciences, University of Oldenburg (2017-2020); Bundesministerium für Bildung und Forschung (`01IS22085E`).


## Directory layout

- Root files: `.bidsignore`, `.gitattributes`, `.gitignore`, `CHANGES`, `LICENSE`, `README.md`, `dataset_description.json`, `participants.tsv`, `participants.json`, `task-pre_events.json`, `task-nfb_events.json`, and `task-post_events.json`; `.nemar/metadata.json` stores repository metadata.
- Raw subject directories (`54`): `sub-NFB01`–`sub-NFB14`, `sub-NFB16`, `sub-NFB19`, `sub-NFB21`, `sub-NFB22`; `sub-PD01`, `sub-PD02`, `sub-PD04`–`sub-PD06`, `sub-PD08`, `sub-PD09`, `sub-PD12`–`sub-PD22`; and `sub-noNFB01`–`sub-noNFB15`, `sub-noNFB17`–`sub-noNFB19`. Each has `ses-01`, `ses-02`, `ses-03`, and `ses-04`, each containing `nirs/`.
- Each raw `nirs/` directory contains one shared `*_coordsystem.json` and `*_optodes.tsv`, plus for each applicable task (`task-pre` and `task-nfb` in `ses-01`; `task-nfb` in `ses-02` and `ses-03`; `task-nfb` and `task-post` in `ses-04`) the matching `*_channels.tsv`, `*_events.tsv`, `*_nirs.json`, and `*_nirs.snirf` files.
- `derivatives/fnirs-montage/`: `README.md`, `dataset_description.json`, `montage_recordings.tsv`, `montages.tsv`, `montages/channels.json`, `montages/mc691bdfe92f0b315_channels.tsv`, `montages/mc691bdfe92f0b315_optodes.tsv`, and one `sub-*/ses-*/nirs/` directory per raw recording session containing `*_coordsystem.json` and `*_optodes.tsv`.
- `derivatives/neuralreport/`: `README.md`, `dataset_description.json`, `report.html`, and `summary.json`.
