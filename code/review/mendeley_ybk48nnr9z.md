VERDICT: FIX

# QA review: mendeley_ybk48nnr9z (mendeley:ybk48nnr9z, Homer .nirs -> SNIRF), snapshot 4efc8a880f, config none

## Summary
The signal path is correct: 64/64 Homer `.nirs` files are written to SNIRF with exact data, time and channel round
trips (96 ch = 48 pairs x 730/850 nm, raw CW intensity, 11 Hz) and 3072 events (48 per run, from the 6 `s` columns).
The subject structure is wrong. All 64 recordings are filed under one subject, `sub-p001`, named after the archive
folder. The source states that each file is one participant ("h1 represents one participant in high-trait-anxiety"):
32 `h<n>` (high trait anxiety, HTA) and 32 `l<n>` (low, LTA). The fix is config only.

## Findings

### P1
1. **64 participants merged into one subject** (convert.py subject planner, auto:folder; conv/participant_codes.tsv)
   - Evidence: participant_codes.tsv maps the release folder name (Chinese for "fNIRS raw data, renumbered") to p001.
     The census participant count is `unknown`, so the planner keeps `folder`. The census paths are
     `fNIRS原始数据重编号.rar!fNIRS原始数据重编号/{h1..h32,l1..l32}.nirs`. The repository description says each code is
     one participant, and the title names the HTA and LTA groups. As released, one "participant" has 64 runs, which
     makes any per-subject or group analysis wrong.
   - Fix: `subject_regex` `/([hl]\d+)\.nirs$` (tested on the 64 census paths: 0 misses, 64 distinct labels; `h1`
     etc. match SAFE_LABEL and are the depositor's renumbered codes, so they are not identifying), `subjects_expected`
     64 with evidence, and `group_regex` `/([hl])\d+\.nirs$` plus a participants_note that explains h/l.

### P2
2. **SCR recordings left out without saying what they are** (README "Other files ... {'acq': 64}")
   - Evidence: the release has a second archive, `SCR原始数据.rar` ("SCR raw data"), with 64 `.acq` (BIOPAC
     AcqKnowledge) files, one per participant judging by the count. The title says "fNIRS and SCR data". The README
     lists only the extension count.
   - Fix: `not_converted_note` that says the skin-conductance (SCR) recordings (.acq, 64 files, SCR archive) are not
     converted and remain at the source.
3. **Optode unit dropped although the source states it** (dataset_text.py coordsystem(), 2-D branch)
   - Evidence: SD.SpatialUnit is `cm` (h1.nirs checked); the layout spacing is 3.0 units (census median 30 mm). The
     SNIRF LengthUnit should carry this, but coordsystem.json forces `NIRSCoordinateUnits: n/a` for every 2-D layout.
   - Fix: NEEDS_CODE 1 (same converter change as osf_ka4w3).
4. **Task label `unknown`** (gate warning). Neither the source nor the census names the task. It stays `unknown` unless the
   depositor or a paper gives one. Event labels are `condition_1..6` (Homer `s` column index, no CondNames in the
   file). Fix: `events_note` saying the meaning of the six conditions is not given by the source.

### P3
5. Name is lower-case and repeated as in DataCite ("the fNIRS and SCR data of HTA and LTA groups"). Optional `name`:
   "fNIRS and SCR data of high- and low-trait-anxiety (HTA/LTA) groups".
6. `aux` (one column per file) is all zeros in h1.nirs, so dropping it loses nothing. The README note already says
   aux is not converted.
7. Known gap "no associated paper identified" is accurate: there is no paper in the census or the description.

## Checks performed
- Packet, gate_report, conversion_report (64 recs; data_exact, time_equal, channels_equal, events equal, fs 11 Hz),
  participant_codes.tsv, forbidden_tokens.txt (empty; tokens_checked 0, nothing identifying to check), STATE log.
- Census row and measure3 record (64 nirs paths, exts nirs 64 / acq 64), download listing (2 archives).
- loadmat of staged h1.nirs: fields SD/ml/d/t/aux/s (no CondNames), SpatialUnit cm, Lambda 730/850, `s` 6 columns
  with 12/6/6/12/6/6 onsets (= 48 events), t starting at 1/11 s, aux all zeros.
- Sample events.tsv onsets increasing, conditions 1-6, duration n/a (Homer `s` has no durations).
- Regexes tested against the 64 census record paths.

## Not covered
- Per-file comparison of every source with its run number (runs are in lexicographic path order h1, h10, h11, ...;
  after the fix each subject has one file, so no run entity is used).
- MNE load check (coordinator). Contents of the SCR archive (not opened).

## NEEDS_CODE
1. coordsystem(): for 2-D layouts with a stated LengthUnit, write that unit instead of n/a (still `Other`, layout).

## PROPOSED_CONFIG
```json
{
  "formats": ["nirs"],
  "subject_regex": "/([hl]\\d+)\\.nirs$",
  "subjects_expected": 64,
  "subjects_evidence": "repository description: 'h1 represents one participant in high-trait-anxiety'; 64 files h1-h32 and l1-l32, one per participant",
  "group_regex": "/([hl])\\d+\\.nirs$",
  "participants_note": [
    "group: h = high trait anxiety (HTA), l = low trait anxiety (LTA), from the file-name prefix; the repository description states that h<n> is one high-trait-anxiety participant and the title names the HTA and LTA groups."
  ],
  "not_converted_note": "The skin-conductance (SCR) recordings of the release (64 BIOPAC .acq files in the SCR archive) are not converted; they remain available from the source repository.",
  "events_note": "trial_type condition_1 to condition_6 is the column index of the Homer s matrix; the source does not name the conditions.",
  "name": "fNIRS and SCR data of high- and low-trait-anxiety (HTA/LTA) groups"
}
```
