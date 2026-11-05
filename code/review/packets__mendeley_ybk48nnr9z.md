# Review packet: mendeley_ybk48nnr9z

- cid: mendeley:ybk48nnr9z | family: homer_nirs | census format: nirs | device: unknown | licence: CC-BY-4.0 | census hours 24.05 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/mendeley_ybk48nnr9z/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/ef4cd3353d/scripts/fnirs_bids (commit ef4cd3353d)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/ef4cd3353d/scripts/fnirs_bids/configs/mendeley_ybk48nnr9z.json

## Gate report
```json
{
 "id": "mendeley_ybk48nnr9z",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1922,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1344,
   "warning:JSON_KEY_RECOMMENDED": 577,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 64,
  "ok": 64,
  "data_exact": 64,
  "n_times_ok": 64,
  "time_equal": 64,
  "mne_ok": 64
 },
 "events": {
  "expected": 3072,
  "tsv": 3072,
  "src_stim_rows": 3072,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 390,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 390,
 "bytes": 756435052,
 "subjects": 64,
 "hours": 24.045,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format nirs; formats seen {'nirs': 64, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 64; ok 64; fail 0; subjects 64 (census measured unknown); hours 24.045; subject rules {'bids': 64}
- errors: 0
- first and last recordings (of 64):
  - {"bids": "sub-h1/nirs/sub-h1_task-unknown_nirs.snirf", "n_times_src": 14614, "n_times_out": 14614, "n_ch_src": 96, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 11.0, "duration_s": 1328.55, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 96}}
  - {"bids": "sub-h10/nirs/sub-h10_task-unknown_nirs.snirf", "n_times_src": 16292, "n_times_out": 16292, "n_ch_src": 96, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 11.0, "duration_s": 1481.09, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 96}}
  - {"bids": "sub-h11/nirs/sub-h11_task-unknown_nirs.snirf", "n_times_src": 15568, "n_times_out": 15568, "n_ch_src": 96, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 11.0, "duration_s": 1415.27, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 96}}
  - {"bids": "sub-l8/nirs/sub-l8_task-unknown_nirs.snirf", "n_times_src": 14472, "n_times_out": 14472, "n_ch_src": 96, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 11.0, "duration_s": 1315.64, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 96}}
  - {"bids": "sub-l9/nirs/sub-l9_task-unknown_nirs.snirf", "n_times_src": 14254, "n_times_out": 14254, "n_ch_src": 96, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 11.0, "duration_s": 1295.82, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 96}}
- aggregates over recordings: {'data_exact': 64, 'time_equal': 64, 'mne_ok': 64, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 64, 'events_from_reader_stim': 64}

## Tree (top level + first subject; tree total 390 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-h1
- sub-h10
- sub-h11
- sub-h12
- sub-h13
- sub-h14
- sub-h15
- sub-h16
- sub-h17
- sub-h18
- sub-h19
- sub-h2
- sub-h20
- sub-h21
- sub-h22
- sub-h23
- sub-h24
- sub-h25
- sub-h26
- sub-h27

## dataset_description.json
```
{
  "Name": "fNIRS and SCR data of high- and low-trait-anxiety (HTA/LTA) groups",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "ming, xianchao"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17632/ybk48nnr9z",
    "https://data.mendeley.com/datasets/ybk48nnr9z"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "ef4cd3353d",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17632/ybk48nnr9z",
      "URL": "https://data.mendeley.com/datasets/ybk48nnr9z"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id	group
sub-h1	h
sub-h10	h
sub-h11	h
sub-h12	h
sub-h13	h
sub-h14	h
sub-h15	h
sub-h16	h
sub-h17	h
sub-h18	h
sub-h19	h
sub-h2	h
sub-h20	h
sub-h21	h
sub-h22	h
sub-h23	h
sub-h24	h
sub-h25	h
sub-h26	h
sub-h27	h
sub-h28	h
sub-h29	h
sub-h3	h
sub-h30	h
sub-h31	h
sub-h32	h
sub-h4	h
sub-h5	h
sub-h6	h
sub-h7	h
sub-h8	h
sub-h9	h
sub-l1	l
sub-l10	l
sub-l11	l
sub-l12	l
sub-l13	l
sub-l14	l
sub-l15	l
sub-l16	l
sub-l17	l
sub-l18	l
sub-l19	l
sub-l2	l
sub-l20	l
sub-l21	l
sub-l22	l
sub-l23	l
sub-l24	l
sub-l25	l
sub-l26	l
sub-l27	l
sub-l28	l
sub-l29	l
sub-l3	l
sub-l30	l
sub-l31	l
sub-l32	l
sub-l4	l
sub-l5	l
sub-l6	l
sub-l7	l
sub-l8	l
sub-l9	l

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "group": {
    "Description": "Group as given in the source"
  }
}

```
## README
```
# fNIRS and SCR data of high- and low-trait-anxiety (HTA/LTA) groups

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

h1 represents one participant in high-trait-anxiety

## Source

- Repository: mendeley (mendeley:ybk48nnr9z)
- Dataset DOI: https://doi.org/10.17632/ybk48nnr9z
- URL: https://data.mendeley.com/datasets/ybk48nnr9z
- Creators (repository metadata): ming, xianchao
- Publication year: 2023
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)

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
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 3072 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- trial_type condition_1 to condition_6 is the column index of the Homer s matrix; the source does not name the conditions.

## Known gaps

- no associated paper identified.


```
## sample sub-h1/nirs/sub-h1_task-unknown_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 11.0,
  "NIRSChannelCount": 96,
  "NIRSSourceOptodeCount": 15,
  "NIRSDetectorOptodeCount": 16,
  "RecordingDuration": 1328.55,
  "RecordingType": "continuous"
}

```
## sample sub-h1/nirs/sub-h1_task-unknown_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 730	NIRSCWAMPLITUDE	S1	D1	730.0	n/a	good
S1_D6 730	NIRSCWAMPLITUDE	S1	D6	730.0	n/a	good
S2_D1 730	NIRSCWAMPLITUDE	S2	D1	730.0	n/a	good
S2_D2 730	NIRSCWAMPLITUDE	S2	D2	730.0	n/a	good
S2_D7 730	NIRSCWAMPLITUDE	S2	D7	730.0	n/a	good
S3_D2 730	NIRSCWAMPLITUDE	S3	D2	730.0	n/a	good
S3_D3 730	NIRSCWAMPLITUDE	S3	D3	730.0	n/a	good
S3_D8 730	NIRSCWAMPLITUDE	S3	D8	730.0	n/a	good
S4_D3 730	NIRSCWAMPLITUDE	S4	D3	730.0	n/a	good
S4_D4 730	NIRSCWAMPLITUDE	S4	D4	730.0	n/a	good
S4_D9 730	NIRSCWAMPLITUDE	S4	D9	730.0	n/a	good
S5_D4 730	NIRSCWAMPLITUDE	S5	D4	730.0	n/a	good
S5_D5 730	NIRSCWAMPLITUDE	S5	D5	730.0	n/a	good
S5_D10 730	NIRSCWAMPLITUDE	S5	D10	730.0	n/a	good
S6_D5 730	NIRSCWAMPLITUDE	S6	D5	730.0	n/a	good
S6_D11 730	NIRSCWAMPLITUDE	S6	D11	730.0	n/a	good
S7_D1 730	NIRSCWAMPLITUDE	S7	D1	730.0	n/a	good
S7_D6 730	NIRSCWAMPLITUDE	S7	D6	730.0	n/a	good
S7_D7 730	NIRSCWAMPLITUDE	S7	D7	730.0	n/a	good
S7_D12 730	NIRSCWAMPLITUDE	S7	D12	730.0	n/a	good
S8_D2 730	NIRSCWAMPLITUDE	S8	D2	730.0	n/a	good
S8_D7 730	NIRSCWAMPLITUDE	S8	D7	730.0	n/a	good
S8_D8 730	NIRSCWAMPLITUDE	S8	D8	730.0	n/a	good
S8_D13 730	NIRSCWAMPLITUDE	S8	D13	730.0	n/a	good
S9_D3 730	NIRSCWAMPLITUDE	S9	D3	730.0	n/a	good
S9_D8 730	NIRSCWAMPLITUDE	S9	D8	730.0	n/a	good
S9_D9 730	NIRSCWAMPLITUDE	S9	D9	730.0	n/a	good
S9_D14 730	NIRSCWAMPLITUDE	S9	D14	730.0	n/a	good
S10_D4 730	NIRSCWAMPLITUDE	S10	D4	730.0	n/a	good
S10_D9 730	NIRSCWAMPLITUDE	S10	D9	730.0	n/a	good
S10_D10 730	NIRSCW
```
## sample sub-h1/nirs/sub-h1_task-unknown_events.tsv
```
onset	duration	trial_type	value
65.36363636	n/a	condition_1	1.0
85.54545455	n/a	condition_4	1.0
104.7272727	n/a	condition_4	1.0
125.0909091	n/a	condition_1	1.0
142.2727273	n/a	condition_4	1.0
158.4545455	n/a	condition_1	1.0
177.6363636	n/a	condition_1	1.0
195.8181818	n/a	condition_4	1.0
213.1818182	n/a	condition_1	1.0
234.3636364	n/a	condition_4	1.0
251.4545455	n/a	condition_4	1.0
270.7272727	n/a	condition_1	1.0
286.9090909	n/a	condition_4	1.0
308.1818182	n/a	condition_1	1.0
329.4545455	n/a	condition_1	1.0
348.5454545	n/a	condition_4	1.0
366.7272727	n/a	condition_1	1.0
384.9090909	n/a	condition_1	1.0
406.2727273	n/a	condition_4	1.0
422.4545455	n/a	condition_1	1.0
439.5454545	n/a	condition_4	1.0
457.8181818	n/a	condition_4	1.0
478.0909091	n/a	condition_1	1.0
494.2727273	n/a	condition_4	1.0
845.0909091	n/a	condition_2	1.0
866.1818182	n/a	condition_5	1.0
884.1818182	n/a	condition_5	1.0
905.1818182	n/a	condition_2	1.0
923.2727273	n/a	condition_5	1.0
940.2727273	n/a	condition_2	1.0
959.2727273	n/a	condition_2	1.0
977.3636364	n/a	condition_5	1.0
997.3636364	n/a	condition_2	1.0
1013.363636	n/a	condition_5	1.0
1031.454545	n/a	condition_5	1.0
1052.454545	n/a	condition_2	1.0
1072.454545	n/a	condition_6	1.0
1089.454545	n/a	condition_3	1.0
1105.454545	n/a	condition_3	1.0
1124.545455	n/a	condition_6	1.0
1144.545455	n/a	condition_3	1.0
1160.545455	n/a	condition_3	1.0
1181.636364	n/a	condition_6	1.0
1200.636364	n/a	condition_3	1.0
1217.636364	n/a	condition_6	1.0
1236.727273	n/a	condition_6	
```
## sample sub-h1/nirs/sub-h1_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	5.0	19.2	n/a	n/a	n/a	n/a
S2	source	11.0	19.2	n/a	n/a	n/a	n/a
S3	source	17.0	19.2	n/a	n/a	n/a	n/a
S4	source	23.0	19.2	n/a	n/a	n/a	n/a
S5	source	29.0	19.2	n/a	n/a	n/a	n/a
S6	source	35.0	19.2	n/a	n/a	n/a	n/a
S7	source	8.0	22.2	n/a	n/a	n/a	n/a
S8	source	14.0	22.2	n/a	n/a	n/a	n/a
S9	source	20.0	22.2	n/a	n/a	n/a	n/a
S10	source	26.0	22.2	n/a	n/a	n/a	n/a
S11	source	32.0	22.2	n/a	n/a	n/a	n/a
S12	source	11.0	25.2	n/a	n/a	n/a	n/a
S13	source	17.0	25.2	n/a	n/a	n/a	n/a
S14	source	23.0	25.2	n/a	n/a	n/a	n/a
S15	source	29.0	25.2	n/a	n/a	n/a	n/a
D1	detector	8.0	19.2	n/a	n/a	n/a	n/a
D2	detector	14.0	19.2	n/a	n/a	n/a	n/a
D3	detector	20.0	19.2	n/a	n/a	n/a	n/a
D4	detector	26.0	19.2	n/a	n/a	n/a	n/a
D5	detector	32.0	19.2	n/a	n/a	n/a	n/a
D6	detector	5.0	22.2	n/a	n/a	n/a	n/a
D7	detector	11.0	22.2	n/a	n/a	n/a	n/a
D8	detector	17.0	22.2	n/a	n/a	n/a	n/a
D9	detector	23.0	22.2	n/a	n/a	n/a	n/a
D10	detector	29.0	22.2	n/a	n/a	n/a	n/a
D11	detector	35.0	22.2	n/a	n/a	n/a	n/a
D12	detector	8.0	25.2	n/a	n/a	n/a	n/a
D13	detector	14.0	25.2	n/a	n/a	n/a	n/a
D14	detector	20.0	25.2	n/a	n/a	n/a	n/a
D15	detector	26.0	25.2	n/a	n/a	n/a	n/a
D16	detector	32.0	25.2	n/a	n/a	n/a	n/a

```
## sample sub-h1/nirs/sub-h1_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
