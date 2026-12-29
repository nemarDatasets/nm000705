[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000705-blue)](https://doi.org/10.82901/nemar.nm000705)

# the fNIRS and SCR data of HTA and LTA groups: fNIRS recordings of 64 university students with high or low trait anxiety during observational fear learning

`the fNIRS and SCR data of HTA and LTA groups` is the title of the source record. HTA and LTA stand for high and low trait anxiety, SCR for skin conductance response. The skin conductance data are not included.

This BIDS-NIRS conversion contains the raw fNIRS recordings from 64 university students who took part in an observational fear learning experiment. It covers the fNIRS portion of the release. The skin conductance recordings (SCR) remain at the source.

## Source

ming, xianchao (2023). the fNIRS and SCR data of HTA and LTA groups. Mendeley Data, version 1. [Dataset record](https://data.mendeley.com/datasets/ybk48nnr9z/1) · DOI [10.17632/ybk48nnr9z.1](https://doi.org/10.17632/ybk48nnr9z.1).

The source licence is [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See LICENSE for the terms. Please cite the original dataset and acknowledge this conversion.

## Scope and participants

The source has two RAR archives. All 64 Homer .nirs recordings in the fNIRS archive were converted to SNIRF. Neither archive is included here. The separate SCR archive contains 64 BIOPAC .acq files, which were outside the fNIRS conversion. The auxiliary arrays in the Homer files were also omitted.

Each participant has one recording in a sub-*/nirs/ directory. The group column in participants.tsv uses the source filename prefix. The 32 participants in group h had high trait anxiety (HTA) and the 32 in group l had low trait anxiety (LTA). These are groups selected by questionnaire score. The release uses participant codes, which are retained as subject labels.

## Study and ethics

[Ming et al. (2025), NeuroImage](https://doi.org/10.1016/j.neuroimage.2025.121037) describe the acquisition and task in sections 2.1–2.3. Their data statement identifies an Open Science Framework project (ypa2c). It was used only to check the study association. All recordings in this conversion come from Mendeley Data v1. The Mendeley record does not cite the paper. The creator, group sizes, instrument configuration and sampling rate agree with the study. The 64 .nirs file sizes in the study archive match the source inventory as a set, and a comparison of one recording confirmed identical intensity samples.

Section 2.1 states

> The study was conducted in accordance with the principles outlined in the Declaration of Helsinki, with approval granted by the Ethics Committee of Sichuan Normal University. Informed consent was obtained from all participants prior to the experiment and they received monetary compensation upon completion.

## Acquisition and conversion

The HuiChuang NirsScan system sampled at 11 Hz. The 15 sources and 16 detectors form 48 source–detector pairs. Each pair contributes one intensity channel at 730 nm and one at 850 nm, giving 96 channels per recording. The optode tables describe a flat probe layout with unspecified coordinate units. They do not give anatomical locations.

The conversion preserved the intensity matrix and time vector at 11 Hz without filtering or resampling. The 64 continuous recordings total 24.0448 hours. The channel tables use NIRSCWAMPLITUDE with units marked n/a because the source does not specify an intensity unit.

Ten recordings contain nonpositive values in 59 of the 6,144 channel recordings. These 114,190 samples were retained. Check them before applying a logarithmic optical density transform.

23 channel rows are marked `bad` in `*_channels.tsv`, because they carry no usable light for at least half of the recording and show no heartbeat in two tests: all eight pairs of the sources `S7` and `S8` at both wavelengths in `sub-l11`; `S1_D1` and `S7_D1` at both wavelengths and `S2_D1` at 730 nm in `sub-l9`; `S15_D16` at 730 nm in `sub-h1`; and `S1_D6` at 730 nm in `sub-h8`. Four more are as dark but show a heartbeat and stay `good`: `S15_D16` in `sub-h15` and `sub-h31`, `S8_D8` in `sub-h22` and `S12_D12` in `sub-h8`, all at 730 nm. The signals are unchanged.

## Task and events

The label task-observationalfearlearning refers to the two phases described by Ming et al. Participants watched a demonstrator during fear acquisition, rested for two minutes and then took part in a direct test.

Each events.tsv contains 48 onsets, giving 3,072 events in total. The numbered trial types follow the six columns of the Homer stimulus matrix. Durations are n/a because the source marks onsets only. The phase interpretation below follows the trial order. The files do not establish which marker within each pair represents CS+ or CS−.

| Trials | Markers | Interpretation |
| --- | --- | --- |
| 1–24 | condition_1 and condition_4 | Observational acquisition |
| 25–36 | condition_2 and condition_5 | First half of direct test |
| 37–48 | condition_3 and condition_6 | Second half of direct test |

## Code and quality checks

The conversion scripts are in code/conversion/ and optional analysis scripts in code/processing/. The historical conversion checks in code/review/ describe the initial conversion. The current NeuralReport summary and HTML report are in derivatives/neuralreport/.
