[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001181-blue)](https://doi.org/10.82901/nemar.nm001181)

# Replication Data for: Implicit semantic processing as revealed by RSA applied to EEG

The original source files (sourcedata/) are not part of this NEMAR copy: they were removed on 2026-12-25. Statements below about sourcedata/ describe earlier versions.

## Dataset overview

Raw continuous 63-channel scalp EEG recordings (`DatasetType: "raw"`, `1000.0 Hz`, IEEE float32 BrainVision) from 14 adult participants (`sub-0110`..`sub-0126` and `sub-0132`, `task-semanticlocalization`) viewing 100 colour object images across 10 semantic categories in two 10-block runs — one explicit semantic categorization run (manmade vs natural) and one spatial localization run — at UniDistance Suisse:

- Converted source deposit: Vincent Weber, Harvard Dataverse v1.0 (2024-03-04), https://doi.org/10.7910/DVN/LF5LID (`10.7910/DVN/LF5LID`, `CC0-1.0`)
- Companion article: Weber et al. (2024), *iScience* 27(11):111149, https://doi.org/10.1016/j.isci.2024.111149 (note: the article's Key Resources Table also lists an alternative Zenodo deposit `https://zenodo.org/records/10776597`, `10.5281/zenodo.10776597`, under `CC-BY-4.0`; this NEMAR dataset converts the Harvard Dataverse `10.7910/DVN/LF5LID` v1.0 `CC0-1.0` release)

Total duration across all 14 raw `.eeg` recordings is `21.22 hours` measured directly from the BrainVision headers.

## Task label mapping and marker structure

- `task-semanticlocalization`: Every continuous BrainVision recording spans both experimental runs of 10 blocks each described in Weber et al. (2024) — one spatial localization task run and one semantic categorization task run, separated by a second `New Segment` marker at ~45–58 minutes (counterbalanced run order per participant is not encoded in the `.vmrk` markers). Upstream filenames use prefix `vd_` for 13 participants (`vd_0110`..`vd_0126`) and `clp_` for `sub-0132` (`clp_0132`), which differs only in filename prefix and shares the identical two-segment, `Stimulus/S  1`, `S  2`, `S  4`, `S  8` marker structure. Because neither the Dataverse record nor the companion paper documents the mapping of numeric trigger codes `S  1`, `S  2`, `S  4`, and `S  8`, those levels are marked `'not documented upstream'` in root `events.json` (`value` holds the sequential MNE event type ID 1–5).

## Participant count and omitted files (`upstream Dataverse documentation`)

Participant count: Weber et al. (2024) recruited 19 participants and reported analyses on 15 right-handed participants (ages 19-58 years, 7 females), whereas the Harvard Dataverse LF5LID v1.0 deposit provides raw BrainVision recordings (.eeg/.vhdr/.vmrk) for 14 participants (sub-0110..sub-0126 and sub-0132) without specifying which 15th reported participant's raw .eeg file was not uploaded. No per-subject demographic table is included (`participants.tsv` lists the 14 `sub-*` IDs).

As detailed in `upstream Dataverse documentation`, non-raw files in Harvard Dataverse `LF5LID` v1.0 are omitted here: preprocessed/averaged exports (`.mat`, `.set`, `.fdt`, `.erp`, and `.avg`, including `vd_0113-S1.vhdr/.vmrk/.avg`, which is a marker-segmented averaged ERP export for `sub-0113` whose raw recording `vd_0113.eeg` is already deposited), `28` `.csv` files, `artefactSummary` `.txt` logs, and `standard-10-5-cap385.elp`.

## Acquisition and anonymization

EEG was recorded at `1000.0 Hz` (`50 Hz` mains, `DC–280 Hz` hardware passband; `low_cutoff = 0.0`, `high_cutoff = 280.0` in `*_channels.tsv`) with a 63-channel `Brain Products actiCHamp` amplifier (`BrainVision Recorder 1.21`). `.eeg` binary sample streams are byte-identical to upstream; in each `.vmrk` file, the first `New Segment` timestamp was anonymized to `19000101000000000000` (`1900-01-01 00:00:00`), while the second `New Segment` marker preserves its elapsed recording offset (~45–58 minutes into `1900-01-01`).

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC0-1.0` (matching Harvard Dataverse `10.7910/DVN/LF5LID` v1.0).
- Ethics approval (from Weber et al., 2024, https://doi.org/10.1016/j.isci.2024.111149, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "The study was approved by the Ethics Committee of the UniDistance Suisse (ref. 2019-11-02). Written informed consent was obtained from each participant."
