# the fNIRS and SCR data of HTA and LTA groups

The original source files (sourcedata/) are not part of this NEMAR copy: they were removed on 2026-12-25. Statements below about sourcedata/ describe earlier versions.

In short: fNIRS and skin conductance in people with high and low trait anxiety (Ming 2023).

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

h1 represents one participant in high-trait-anxiety


## Citation and contact

ming, xianchao. "the fNIRS and SCR data of HTA and LTA groups". https://data.mendeley.com/datasets/ybk48nnr9z. This deposit is a signal-identical BIDS conversion of that release.

## Source

- Repository: mendeley (mendeley:ybk48nnr9z)
- Dataset DOI: https://doi.org/10.17632/ybk48nnr9z
- URL: https://data.mendeley.com/datasets/ybk48nnr9z
- Creators (repository metadata): ming, xianchao
- Publication year: 2023
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Ethics Committee of Sichuan Normal University.


## At a glance

- 64 participant(s); 64 SNIRF recording(s); task(s): unknown; sampling 11.0 Hz (conversion is signal-identical; details in Conversion below).

## Contents of this copy

- Recordings converted: 64 of 64 selected (nirs files in the release); subjects: 64; total duration: 24.045 h.
- fNIRS recording files found by the census, by format: {'nirs': 64}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'acq': 64}. They stay available from the source repository.
- The skin-conductance (SCR) recordings of the release (64 BIOPAC .acq files in the SCR archive) are not converted; they remain available from the source repository.
- Tasks (BIDS task labels): unknown.
- Wavelengths (census, nm): 730; 850.
- Signal type (census): raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 6144}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 64 converted subjects. Columns group come from the source participants.tsv or the recording file headers (64 subjects).
- group: h = high trait anxiety (HTA), l = low trait anxiety (LTA), from the file-name prefix; the repository description states that h<n> is one high-trait-anxiety participant and the title names the HTA and LTA groups.
- Census value, population: clinical: anxiety (source: metadata text).

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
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

## Known gaps

- no associated paper identified.

## Source data, code and quality checks (version 1.0.2)

- sourcedata/mendeley_ybk48nnr9z/: the original release files exactly as downloaded (see sourcedata/README for origin, retrieval date, checksums, licence and the files left out by the privacy screen).
- code/: the conversion code and inputs used for this copy, run.sh to reproduce it from sourcedata/, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK (raw (note): 17% of channels have non-positive samples, 4% a median <= 0 (dark / disconnected channels or a device offset; most channels positive)); channel layout CONSISTENT, 2 outlier recordings.

## Paper and verification

- Repository record: ming, xianchao (first author) (2023). the fNIRS and SCR data of HTA and LTA groups. https://doi.org/10.17632/ybk48nnr9z
- Association with this dataset: no-paper (data statement: Mendeley Data record 'the fNIRS and SCR data of HTA and LTA groups' / deposit ReferencesAndLinks doi:10.17632/ybk48nnr9z; N: not stated in the record / deposit 64 sub-* folders (group h 32, l 32); task: not stated in the record / deposit TaskName unknown; device: not stated in the record / deposit 15 src, 16 det, 48 pairs, 730/850 nominal, 11 Hz; authors: ming, xianchao (Mendeley creator) / deposit Authors: ming, xianchao).
- Checked against this deposit at commit 1598e4db2736 (match in code/paper_match/match.json; every fact with deposit value, paper value, verdict, quote and source/page in code/paper_match/MATCH.md).
- Copy in this deposit: sourcedata/paper/10.17632_ybk48nnr9z.txt (CC-BY; see sourcedata/paper/LICENSE.txt).
- Agrees (0): none of the checked facts.
- Filled in from the repository record (0): no BIDS metadata field.
- Disagrees (0): nothing.

## Source files not included in this release

The original upstream files that the BIDS conversion was made from (2 x .rar) are not part of this release; only the converted BIDS data are. The exact upstream source is cited in SourceDatasets and in the Source section above.

## Directory layout

- Root files: `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-unknown_events.json`.
- `sub-*/nirs/`: 64 subject directories (`sub-h1`..`sub-l9`) containing 64 continuous-wave SNIRF recordings (96 channels per recording at 11.0 Hz) with per-file `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `sourcedata/`: Upstream Mendeley provenance manifests and documentation.
- `code/`: BIDS-NIRS conversion, processing, and QC scripts.
- `derivatives/neuralreport/`: 4-file NeuralReport quality-control summary (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
