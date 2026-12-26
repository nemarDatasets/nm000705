# the fNIRS and SCR data of HTA and LTA groups

The original upstream archives are not part of this copy; they are available from the Mendeley Data record cited in Source.

In short: fNIRS recordings of 64 people with high (32) or low (32) trait anxiety (Ming 2023). The skin conductance (SCR) recordings named in the upstream title are not converted here.

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

h1 represents one participant in high-trait-anxiety group


## Citation and contact

ming, xianchao. "the fNIRS and SCR data of HTA and LTA groups". https://doi.org/10.17632/ybk48nnr9z.1. This deposit is a signal-identical BIDS conversion of that release.

## Source

- Repository: mendeley (mendeley:ybk48nnr9z)
- Dataset DOI: https://doi.org/10.17632/ybk48nnr9z.1 (version 1)
- URL: https://data.mendeley.com/datasets/ybk48nnr9z/1
- Creators (repository metadata): ming, xianchao
- Publication year: 2023
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)


## Licence

- CC-BY-4.0, as stated by the Mendeley Data record; the same licence is in `License` and LICENSE.

## Ethics

- Quoted from Ming et al. (2025), NeuroImage 307:121037, section 2.1 (https://doi.org/10.1016/j.neuroimage.2025.121037): "The study was conducted in accordance with the principles outlined in the Declaration of Helsinki, with approval granted by the Ethics Committee of Sichuan Normal University. Informed consent was obtained from all participants prior to the experiment and they received monetary compensation upon completion." The same text is in `EthicsApprovals`.
- The Mendeley Data record itself carries only the title, creator, licence and a one-line description; see Related article for how the article was matched to it.

## At a glance

- 64 participant(s); 64 SNIRF recording(s); task: observational fear learning; sampling 11.0 Hz (conversion is signal-identical; details in Conversion below).

## Contents of this copy

- Recordings converted: 64 of 64 selected (nirs files in the release); subjects: 64; total duration: 24.045 h.
- fNIRS recording files found by the census, by format: {'nirs': 64}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'acq': 64}. They stay available from the source repository.
- The skin-conductance (SCR) recordings of the release (64 BIOPAC .acq files in the SCR archive) are not converted; they remain available from the source repository.
- Task (BIDS task label): observationalfearlearning.
- Device (from the article): NirsScan, HuiChuang, China; 15 emitters, 16 detectors.
- Wavelengths (nm): 730; 850.
- Signal type (census): raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 6144}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 64 converted subjects. The `group` column comes from the source file names (32 h, 32 l).
- group: h = high trait anxiety (HTA), l = low trait anxiety (LTA), from the file-name prefix; the repository description states that h<n> is one high-trait-anxiety participant and the title names the HTA and LTA groups.
- Population: university students selected for high or low trait-anxiety scores. The article reports that they described themselves as having no physical or mental health conditions; this is not a clinical sample.

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels are the participant codes of the release (h1 to h32 and l1 to l32), unchanged.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 64 of 64 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted.

## Known issues

- Raw light intensity as released contains zero or negative samples in 10 of 64 runs (59 of 6144 channel recordings; 0.12% of all samples). Light intensity is positive, so these are dark or disconnected channels, or values from which the device or export subtracted an offset; the release does not say which. The values are kept as released, so a logarithmic optical-density conversion is undefined for these samples.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 3072 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- trial_type condition_1 to condition_6 is the column index of the Homer s matrix; the source does not name the conditions.
- In all 64 runs, events 1-24 are condition_1 and condition_4 (12 each), events 25-36 are condition_2 and condition_5 (6 each), and events 37-48 are condition_3 and condition_6 (6 each). By position these are the acquisition phase and the first and second halves of the test phase. Which marker is CS+ and which is CS- is not stated in the source.

## Task label

- `task-observationalfearlearning`: the observational fear learning experiment of Ming et al. (2025). The label comes from the article, because the Mendeley record does not name the task.
- The article describes an observational fear acquisition phase (a video of a demonstrator, 12 CS+ and 12 CS- trials), a 2 min rest, and a direct test phase with the same number of trials. No shocks were given to participants. Each recording here holds 48 events in two blocks of 24, which matches the two phases.

## Related article

- Ming et al. (2025), NeuroImage 307:121037, https://doi.org/10.1016/j.neuroimage.2025.121037.
- The Mendeley record does not name the article. It was matched on: the first author (Xianchao Ming, creator of the record), 64 participants in two groups of 32 (HTA and LTA), fNIRS with skin conductance, 15 emitters and 16 detectors forming 48 channels, 730 and 850 nm, and 11 Hz. All of these agree with the converted files or the record.

## Code and quality checks

- code/: the conversion code and inputs used for this copy, run.sh to repeat it on files downloaded from the Mendeley Data record, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK (raw (note): 17% of channels have non-positive samples, 4% a median <= 0 (dark / disconnected channels or a device offset; most channels positive)); channel layout CONSISTENT, 2 outlier recordings.

## Source files not included in this release

The original upstream files that the BIDS conversion was made from (2 x .rar) are not part of this release; only the converted BIDS data are. The exact upstream source is cited in SourceDatasets and in the Source section above.

## Directory layout

- Root files: `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-observationalfearlearning_events.json`.
- `sub-*/nirs/`: 64 subject directories (`sub-h1`..`sub-l9`) containing 64 continuous-wave SNIRF recordings (96 channels per recording at 11.0 Hz) with per-file `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `code/`: BIDS-NIRS conversion, processing, and QC scripts.
- `derivatives/neuralreport/`: 4-file NeuralReport quality-control summary (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
