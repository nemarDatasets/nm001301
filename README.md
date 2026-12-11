[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001301-blue)](https://doi.org/10.82901/nemar.nm001301)

# Continuous EEG Recordings During Coherent and Scene-Scrambled Film Viewing

## What this dataset is

BIDS (raw) EEG dataset: Continuous EEG Recordings During Coherent and Scene-Scrambled Film Viewing. This deposit contains 34 participant(s); 68 EEG recording(s); task(s): artl, artnl, cityl, citynl. Source record: https://data.mendeley.com/datasets/3kd62t4dt3/1.
This dataset contains continuous EEG recordings collected during naturalistic film viewing for a study of transition-related potentials (TRPs) and narrative comprehension. Thirty-four participants watched two short narrative films, The Art of Love and City Lights. Each film had a coherent original version and an incoherent scene-scrambled version. The experiment used a counterbalanced crossover design: each participant watched one coherent film and one incoherent film. EEG was recorded with a BioSemi ActiveTwo system at 512 Hz using a 32-channel scalp montage, with additional electrodes recorded during acquisition. The dataset includes continuous EEG recordings, condition labels, participant/session identifiers, and frame-accurate annotations of cinematic cuts. These cut annotations allow extraction of cut-locked EEG responses and comparison of TRPs across coherent and incoherent narrative contexts. The dataset supports analyses of naturalistic EEG, event-locked responses during continuous stimulation, narrative-context effects, and EEG-based detection of cinematic transitions. It was used to evaluate whether cut-locked TRPs exhibit ERP-like temporal structure, whether they are mod

This BIDS dataset contains 68 recordings (68 BDF) from 34 subject labels, 11.0 h of data in total (measured from the file headers).


## Citation and contact

Bálint Csanády, Márta Volosin, Orsolya Papp Zipernovszky, András Bálint Kovács, Péter Vedres. "Continuous EEG Recordings During Coherent and Scene-Scrambled Film Viewing". https://data.mendeley.com/datasets/3kd62t4dt3/1. This deposit packages that release into BIDS format.

## Source
Upstream record: Continuous EEG Recordings During Coherent and Scene-Scrambled Film Viewing, https://doi.org/10.17632/3kd62t4dt3.1 (version 1, CC-BY-4.0)
Associated publication: https://arxiv.org/abs/2607.20720, retrieved 2026-12-06.
Associated publication: https://doi.org/10.17632/3kd62t4dt3
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 34 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in BDF format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 8 .csv file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 512.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Csanády et al., arXiv:2607.20720): Approved by the United Review Committee for Research in Psychology (Hungary, EPKEB number 2021-123), conducted in accordance with the Declaration of Helsinki with written informed consent from all participants.

## At a glance

- 34 participant(s); 68 EEG recording(s); task(s): artl, artnl, cityl, citynl; device (sidecar): Biosemi; sampling 512.0 Hz (raw recordings packaged into BIDS; details in Conversion above).

## Ethics

From Csanády et al. (arXiv:2607.20720): The study was approved by the United Review Committee for Research in Psychology (Hungary, EPKEB number 2021-123), and was conducted in accordance with the Declaration of Helsinki. All participants provided written informed consent after receiving a full explanation of the experimental procedure.
