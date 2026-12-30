# BOARD — 2024 NanoAODv15 production (CMSSW_15_0_22)

Last updated: 2026-11-05 16:30 KST

**Completion criteria met on 2026-11-05 16:25 KST** (DATA 20/20 at 100%, MC 36/36 at >= 90%). Monitoring cron removed;
the last resubmission (16:28) is not watched by anyone.

## Status

Completion criteria: every DATA task 100% finished; every MC task >= 90% of jobs finished.

- Oct 16 submission: 151 tasks, 95 finished (`CRAB/20261016_DATA_2024`, `CRAB/20261016_MC_2024`).
- The other 56 were killed on Oct 26 after the FTS/dCache stage-out outage and resubmitted from
  `CRAB/20261026_DATA_2024` (20) and `CRAB/20261026_MC_2024` (36) in batches of <= 10 since Oct 30.
- All 56 are submitted. No batches left.

| | done | open |
|---|---|---|
| DATA (20) | 20/20 at 100% | — |
| MC (36) | 36/36 at >= 90% | — |

MC tasks below 100% (2026-11-05 16:25; failed jobs of all of them resubmitted at 16:28):

| task | finished/total | % | note |
|---|---|---|---|
| WtoTauNu-4Jets_madgraphMLM | 5244/5642 | 92.9 | 195 failed, mostly 60324 from Italian sites ("Post-processing failed: No such file", KNU dCache side); resubmitted with Florida blacklisted |
| WZto3LNu-1Jets-4FS_amcatnloFXFX | 646 + 966 = 1612/1651 | 97.6 | original + recovery task, see below |
| TTto4Q_powheg | 5307/5403 | 98.2 | 69 failed (43x 60327, 24x 8028, 2x 60328); resubmitted with `--maxmemory 4000` |
| DYGto2LG-1Jets ext1 | 7672/7673 | 99.99 | the one job fails with 8021 (input file read error) on every retry |
| QCD PT-15to20 bcToE | 721/722 | 99.9 | same, 8021 |
| TTG-1Jets | 749/750 | 99.9 | same, 8021 |
| WtoTauNu-2Jets | 5899/5900 | 99.98 | same, 8021 |

Stage-out errors 2026-11-05 ~12:07-14:35 KST: intermittent 60327 `DESTINATION ... curl error (35): SSL connect
error` (SSL handshake to KNU failed; not the October delegation error). 19 W4J, 43 TTto4Q and 6 WZ1J-recovery jobs
failed this way while most transfers in the same period succeeded (TTto4Q +245, recovery +359 finished).

### Special cases

- **TbarBQtoLNu-t-channel-4FS**: input `-v2` was invalidated in DBS on 2026-11-02, so it was resubmitted on
  `-v4` (`261103_022513`, 100% done). `SampleLists/MC_2024.txt` line 48 and the CRAB config were changed
  to `-v4` (sample list change not committed).
- **WZto3LNu-1Jets-4FS**: stalled because T2_US_Florida fails jobs with exit 10034 (software environment
  setup). Killed on 2026-11-05 after 646/1651 jobs; the 1005 unprocessed files run in a recovery task
  `261104_212919:choij_crab_MC_2024_WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8_recovery`
  (`Data.userInputFiles` from `CRAB/20261026_MC_2024/WZto3LNu-1Jets_recovery_files.txt`, `ignoreLocality`,
  explicit whitelist without Florida).
  **The sample is split over two KNU output dirs, both needed:**
  - `/store/user/choij/SKNano/WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8/crab_MC_2024_WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8/261102_142839/` (646 files)
  - `/store/user/choij/SKNano/WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8/crab_MC_2024_WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8_recovery/261104_212919/` (1005 files)

### Deadlines and open items

- Grid proxy expires ~2026-11-07 17:00 KST. Running jobs don't need it, but any local `crab status` / `crab resubmit`
  after that does: renew with `voms-proxy-init -voms cms -valid 192:00`.
- Monitoring cron `4f65e452` deleted on 2026-11-05 16:30 KST.
- KNU file audit (2026-11-06): all 40 data samples complete on disk. 217 jobs that CRAB counts as finished have no
  file at KNU (WtoTauNu-4Jets 201, QCD PT-1000 bcToE 16). Both samples are still >= 90% (95.7%, 98.1%). A recovery
  task for those inputs is optional and not decided. Details in `docs/report_Run3_2024_Nano15.md`.
- **EGamma0 Run2024I read errors (reported 2026-11-11):** `NANOAOD_1997.root` (0001/), `NANOAOD_2109.root` and
  `NANOAOD_2287.root` (0002/) of `261016_123800` fail to read at KNU (normal sizes, written Oct 17). CRAB counts the jobs
  as finished, so `crab resubmit` refuses them. Recovery task `261112_010655:choij_crab_DATA_2024_EGamma0_Run2024I_recovery`
  (`CRAB/20261111_DATA_2024_recovery/`): lumiMask = the 24 golden lumis of those three jobs' input files
  (`90001/e6617649…`, `90002/07fd3a48…`, `90002/d0830a7a…`); DAS confirms each lumi is in only one file, so there are no duplicate
  events. **3/3 finished on 2026-11-12 11:44 KST**: 164,926 events read (= the three input files), processed lumis =
  mask. Output `/store/user/choij/SKNano/EGamma0/crab_DATA_2024_EGamma0_Run2024I_recovery/261112_010655/0000/`:
  `NANOAOD_1.root` = job 1997, `NANOAOD_2.root` = 2109, `NANOAOD_3.root` = 2287. Open: the user deletes the three bad files, and
  either keeps the recovery dir or copies its files into the original dir under the old names.
- GGUS ticket on the FTS/dCache delegation problem: no reply yet.
- T2_US_Florida exit 10034, the KNU 60324 "Post-processing failed" errors and the KNU 60327 "SSL connect error"
  burst on 2026-11-05 have not been reported to anyone.

## Artifacts to remove

Nothing below has been deleted. Check each path before removing; KNU deletions cannot be undone.
**Do not remove** any `/store/user/choij/SKNano/<sample>/crab_*` production output, including the killed
WZto3LNu-1Jets task `261102_142839` (its 646 files are part of the sample). The only exception is the six
duplicate files of that task listed below.

### KNU storage (`/store/user/choij/` = `/u/user/choij/SE_UserHome/`)

- [x] `/store/user/choij/qtest_small_202610241739.txt` — transfer test (5 B); already gone (404 on 2026-11-05)
- [x] `/store/user/choij/qtest_100M_202610241741.root` — transfer test (100 MB); already gone (404 on 2026-11-05)
- [ ] `/store/user/choij/qtest_tpc_NANOAOD_493.root` — TPC test
- [ ] `/store/user/choij/qtest_tpc_fnal_L1.root`, `qtest_tpc_fnal_L2.root`, `qtest_tpc_fnal_L3.root`, `qtest_tpc_fnal_Lfts.root` — TPC tests from FNAL (4.4 MB each)
- [ ] `/store/user/choij/SKNano/MuonEG/crab_DATA_2024_MuonEG_Run2024H_knutest/` — 10-file KNU stage-out test (`261030_051519`), duplicates part of MuonEG Run2024H
- [ ] `/store/user/choij/SKNano/EGamma0/crab_DATA_2024_EGamma0_Run2024G_pilot/` — 10-job pilot (`261016_095158`), duplicates part of EGamma0 Run2024G
- [ ] `/store/user/choij/SKNano/TTtoLNu2Q_TuneCP5_13p6TeV_powheg-pythia8/crab_MC_2024_TTtoLNu2Q_TuneCP5_13p6TeV_powheg-pythia8_pilot/` — 10-job pilot (`261016_095220`), duplicates part of TTtoLNu2Q
- [ ] Six WZto3LNu-1Jets duplicates in `/store/user/choij/SKNano/WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8/crab_MC_2024_WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8/261102_142839/0000/`:
  `NANOAOD_245.root`, `NANOAOD_257.root`, `NANOAOD_258.root`, `NANOAOD_260.root`, `NANOAOD_290.root`, `NANOAOD_694.root`.
  Their jobs are not "finished" in CRAB, and the same inputs were processed again by the recovery task
  (`NANOAOD_6/9/10/11/15/107.root`), so keep the recovery copies. See `docs/report_Run3_2024_Nano15.md`.
- [ ] Three unreadable EGamma0 Run2024I files in `/store/user/choij/SKNano/EGamma0/crab_DATA_2024_EGamma0_Run2024I/261016_123800/`:
  `0001/NANOAOD_1997.root`, `0002/NANOAOD_2109.root`, `0002/NANOAOD_2287.root`. The recovery task `261112_010655` has all
  3 replacements at KNU (checked 2026-11-12), so these can go.

### CERNBox

- [ ] `/eos/user/c/choij/SKNano_ftstest/` — output of the two CERNBox FTS test tasks (cernboxA/B)

### Local, `CRAB/` (gitignored)

- [ ] `CRAB/rucio_test/` — Rucio stage-out test (refused, 0 quota)
- [ ] `CRAB/cernbox_test/` — CERNBox FTS test tasks
- [ ] `CRAB/knu_test/` — KNU 10-file test task
- [ ] `CRAB/20261026_DATA_2024/crab_projects/submitfailed_261030_crab_DATA_2024_EGamma1_Run2024I/` — transient SUBMITFAILED, resubmitted OK
- [ ] `CRAB/20261026_MC_2024/crab_projects/submitfailed_261103_crab_MC_2024_TbarBQtoLNu-t-channel-4FS_TuneCP5_13p6TeV_powheg-madspin-pythia8/` — refused task on invalid `-v2` input
- [ ] `CRAB/20261026_MC_2024/crab_projects/killed_261105_crab_MC_2024_WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8_recovery/` — first recovery attempt, killed before any job ran (wrong whitelist)
- [ ] `CRAB/backup_20261016_unfinished/` — project dirs of the 56 tasks killed on Oct 26; remove after the production is closed
- [ ] `CRAB/unfinished_tasks.txt` — list of those 56 tasks' KNU output dirs (`261016_*`), which the user deleted on Oct 26
- [ ] `CRAB/20261016_pilot/` — pilot task project dirs from Oct 16 (their KNU output is listed above)

### Monitoring

- [x] Cron `4f65e452` — deleted 2026-11-05 16:30 KST
