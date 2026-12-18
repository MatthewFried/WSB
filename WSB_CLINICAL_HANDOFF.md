# HANDOFF: WSB clinical runs (CARDIA and WHI)

Read this whole file before doing anything. It tells another conversation (or person) what this project is, the
rules, the exact commands, what is done, what is pending, and how to change the code without breaking the runs.

## 1. What this is

Matthew Fried's WSB program studies what the convergence of a trained recurrent classifier preserves. A head maps
an input to a state h0, iterates a learned map F (contractive or Hopfield-style), and a readout predicts the label
at depth t* (deployment). Iterating to the fixed points gives an atlas; each input's destination defines a
partition (the basins). The paper (TPAMI target, "What Convergence Preserves") asks:

1. formation: which partitions does training produce;
2. task value: which task distinctions survive the partition (I(Y;B));
3. resolution and time: what finite-depth states keep beyond it (I(Y;H_t | B)) and at what precision;
4. utilization: what the trained readout actually uses.

This repository is the clinical arm: binary outcomes in CARDIA (incident diabetes, CVD) and WHI (diabetes, lab
subset). The vision arm (CIFAR-10/100 on DINOv2 features) is a separate package, `wsb_vision_v3` (see section 9).

Roles: Matthew runs everything on his machines and relays results and outside reviews (often from ChatGPT). The
assistant writes and checks code, and reviews results. The assistant never sees participant data.

## 2. Hard rules (details in DATA_USE.md)

- Only aggregates leave Meir, through `python run.py export` (allowlist exporter). Never ask for, print, upload or
  commit rows, per-participant arrays, cohort files, ids, weights or per-item basin files.
- Counts below 10 masked; percentiles only, never minima or maxima of participant values.
- CARDIA is `hm_study == 5`, WHI `hm_study == 6`; never mix studies. Never use `hm_dep_repeated_binary_national`,
  or timepoint, study, id, year, imputation, fips or outcome columns as predictors. Baseline predictors only;
  imputation and scaling fitted on the training split only.
- Do not discard failed or degenerate runs; keep originals; do not retrain to change statistics; do not edit a live
  cohort directory; do not change the train or measure digests (section 6) unless a retrain or remeasure is the goal
  and Matthew agrees.

## 3. Working conventions (Matthew's preferences)

- Build the code, then re-read and check it carefully. Do not run long tests in the sandbox; Matthew runs them.
  Quick unit tests and small synthetic checks are fine.
- Deliver code as `.zip` archives with incrementing version numbers (`wsb_cardia_whi_bundle_v23.zip`, ...), never
  reusing a name. This repository is the v22 baseline; the next code change is v23.
- Scripts print brief console output (one line per step; details on failure or into files).
- Give exact commands, including the unzip and `cd` into the new version's folder (a missed `cd` once ran commands
  in the old version).
- Writing: plain, direct sentences; no em dashes; no pre-registration apparatus; report measurements with
  intervals and say what is and is not shown.

## 4. Machine and paths (Meir)

- WSL, user `taiku`, venv `~/venv` (`source ~/venv/bin/activate`), 16 cpus; use `--workers 14`.
- Harmonized file: `/mnt/c/Users/taiku/Desktop/CARDIA Reference/all_merged_new2.csv`.
- Cohorts: `~/cop_data/<name>`; frozen CARDIA diabetes cohort in `~/cop_data/cardia` (built once by cop_research,
  `python -m cop.data.cardia extract`; cannot be rebuilt from this repo). Others: `python run.py build-cohorts`.
- Outputs: `~/wsb_clinical_out/<name>`; compute design `~/wsb_clinical_out/<name>_compute`. The CARDIA diabetes main
  run is `~/wsb_clinical_out/cardia_diab_v8` (pass `--out` for it). Weights and per-item files: `OUT/ckpt/` (local).
- Windows downloads: `/mnt/c/Users/taiku/Downloads/` (zips are unzipped with `python -m zipfile -e ZIP .`).

## 5. How to run (from `cardia_wsb/`)

Setup and checks:
```
cd ~/wsb_clinical/cardia_wsb && source ~/venv/bin/activate
python run.py selftest                 # synthetic; unit tests (seconds) + end-to-end (about 20 min); must PASS
bash ../smoke.sh                       # ordered smoke on the real cohorts (aggregates only)
```

Cohorts (aliases: cardia = cardia_diab, whi = whi_diab_lab): cardia_diab, whi_diab_lab, whi_diab_all, whi_mi_all,
whi_stroke_all, cardia_cvd_all, cardia_dep_all. Designs: main (440 heads = 11 configurations x draws 401-408 x
seeds 0-4), sensitivity, checkpoints, all (652 jobs), compute (160 heads: con_natural, con_horizon, con_late,
con_natural_long).

Full pipeline for one cohort (resumable; current records are kept):
```
python run.py run --cohort whi_diab_lab --design all --workers 14
python run.py summarise --cohort whi_diab_lab
python run.py controls --cohort whi_diab_lab
python run.py export --cohort whi_diab_lab --require-controls --zip /mnt/c/Users/taiku/Downloads/whi_diab_lab_v23_wsb_export.zip
```
For CARDIA diabetes add `--out ~/wsb_clinical_out/cardia_diab_v8`. For the compute design add `--design compute`
to run and summarise (outputs go to `<cohort>_compute` automatically). `remeasure --from OLD --out NEW` reloads
verified weights and remeasures without training (after a measurement-code change).

Order matters: summarise, then controls (controls are bound to the summary they were computed from), then export.
`export --require-controls` refuses stale or incomplete controls.

Depth checks (local diagnostics on saved weights; print aggregates; CSVs to `OUT/depthcheck/`):
```
python run.py depthcheck --cohort C [--design compute] --head NAME:DRAW:SEED            # readout, probes, moves by depth
python run.py depthcheck --cohort C [--design compute] --configs NAME ...               # readout at t*, 2t*, 3t*, 4t*, 2048
python run.py depthcheck --cohort C [--design compute] --screen [--configs NAME ...]    # settled / moving / recurrent
python run.py depthcheck --cohort C [--design compute] --head NAME:DRAW:SEED --orbit    # recurrence length, prediction
python run.py depthcheck --cohort C [--design compute] --head NAME:DRAW:SEED --phase    # rotation, positions, decoders
python run.py depthcheck --cohort C [--design compute] --head NAME:DRAW:SEED --frozen   # correction fixed at <= 256
python run.py depthcheck --cohort C [--design compute] --head NAME:DRAW:SEED --lags     # recurrence at fixed lags
```
`--phase` and `--frozen` assume a common rotation in the main two-direction plane (true for WHI 402/4, false for
CARDIA 404/2); use `--orbit` and `--lags` first. Times: 1 to 15 minutes each.

## 6. Digests and how to change code safely

- `cwsb/job.py` computes a training digest over the training files and a measurement digest over the measurement
  files. A head is current only if both match its record. Changing those files makes heads stale (retrain or
  remeasure), so put new analyses in new modules that read saved weights and records (as `controls.py`,
  `depthcheck.py`, `design_compute.py`, `train_compute.py` do). Expected values for this code:
  train `fa78039bfab1e3f2`, measure `4fa3c93ad354419e`, compute training `0aa8838313b4ebaf`.
  Check with `python -c "import sys; sys.path.insert(0,'.'); from cwsb.job import digests; print(digests())"`.
- `controls.py` has its own code digest (`fac47244b2c1083f`); after any change to it, rerun summarise and controls
  before exporting.
- Every pass that reloads weights verifies them (record hash, reproduction of the recorded test scores) and fails
  closed. Keep it that way.
- New configurations go in a separate design module with its own output folder, never into `design.py`.
- After a change: `pyflakes`, the quick unit tests (`python -c "import selftest as S; S.unit()"`), a check that the
  digests are unchanged, and a small synthetic check of the new path. Then ship as the next numbered zip with a
  one-paragraph README note at the top and exact run commands.

## 7. Status (Dec 17 2026)

Done (aggregates in `results/`, summary in FINDINGS.md):
- main runs, all 652 jobs, complete: CARDIA diabetes, WHI diabetes lab, CARDIA CVD; controls v12; exports v12.
- compute control, 160 heads per diabetes cohort; exports.
- depth checks of the two non-settling early-stopped heads (WHI con_late 402/4: planar rotation; CARDIA
  con_horizon 404/2: 47-step period) and the screen of all compute heads.

Pending:
1. v14 summarise, controls and export for the five output folders (adds `controls_paired.csv` with paired
   bootstraps and joint partitions, and `basin_count.csv`). Check `/mnt/c/Users/taiku/Downloads/` for
   `*_v14_wsb_export.zip` or later; if missing, run from this repo:
   ```
   for spec in "cardia_diab ~/wsb_clinical_out/cardia_diab_v8 all" "whi_diab_lab ~/wsb_clinical_out/whi_diab_lab all" \
               "cardia_cvd_all ~/wsb_clinical_out/cardia_cvd_all all" \
               "cardia_diab ~/wsb_clinical_out/cardia_diab_compute compute" \
               "whi_diab_lab ~/wsb_clinical_out/whi_diab_lab_compute compute"; do
     set -- $spec; o=$(eval echo $2)
     python run.py summarise --cohort $1 --out $o --design $3 && \
     python run.py controls --cohort $1 --out $o && \
     python run.py export --cohort $1 --out $o --require-controls \
         --zip /mnt/c/Users/taiku/Downloads/$(basename $o)_v22_wsb_export.zip || break
   done 2>&1 | tee ~/wsb_v22_exports.log
   ```
   (2.5 to 3.5 hours.) Then review: joint gains in both directions, paired intervals for basin vs K-means/tree,
   merge, single vs multi-basin table.
2. A clinical precision pass: probe at step 2048 with the variance cutoff off and states stored at float64,
   float32 and float16, against the basin rule, with item-level agreement (the vision v3 `resolution.py` has the
   logic). An outside review reported that float32 makes single-basin heads exactly 0.500 and two-basin heads match
   their basin rule within 0.002; not yet reproduced by code here.
3. Optional: `depthcheck --screen` on the main-design folders (`--out` each main folder).

Not planned: more clinical datasets; a theory of rotating representations (the two non-settling heads are
case studies).

## 8. Reviewing results

- Start with `summary.md` and `summary.json` (complete True; no missing or failed jobs), then `controls.json`
  (complete True, failures empty) and `dua_check.json`.
- Quote numbers from the tables, with the file they come from. Distinguish cohort-bootstrap intervals (test
  participants, models fixed) from intervals over draws (descriptive; draws overlap).
- Say "sufficient", not "necessary", for what an intervention shows; "similar AUROC", not "same information".

## 9. Related

- Vision arm: `wsb_vision_v3` (separate zip). Train and measure digests `ba3a31403a5b226b` /
  `ead6ce79114d3dff`. Commands: `smoke`, `passes-smoke`, `run`, `summarise`, `controls`, `screen`,
  `resolution`, `persist`, `checkpoints`, `--design scale`. Outputs `~/wsb_vision_out/<bank>/summary/`. Needs
  `DATA_ROOT` with `feature_banks/<bank>.npz`.
- General program code and the paper sources: `real_wsb_program_v39` (not in this repository).
