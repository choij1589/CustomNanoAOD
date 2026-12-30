# Production report: Run3 2024, NanoAODv15 (CMSSW_15_0_22)

- **Period:** 2026-10-16 to 2026-11-05
- **Status:** closed on 2026-11-05. Every data sample is 100% processed and every MC sample is at >= 90% of its jobs. Both hold for the files actually on disk at KNU (audit of 2026-11-06).
- **Final numbers taken:** CRAB status 2026-11-05 23:50 KST; KNU file audit 2026-11-06 00:05–00:20 KST
- **Campaign definition:** [Run3_2024_Nano15.md](Run3_2024_Nano15.md)
- **Cleanup checklist:** [BOARD.md](../BOARD.md)

## Summary

Counted from the `NANOAOD_<job>.root` files present at KNU, not from CRAB's job states (see [File audit](#file-audit-at-knu)):

| | samples | complete | output files on disk / jobs |
|---|---|---|---|
| Data | 40 | 40 | 112,208 / 112,208 (100%) |
| MC | 111 | 99 | 299,299 / 299,568 (99.91%) |

- 95 samples finished in the first submission (Oct 16). Stage-out to KNU then broke (Oct 22), and the other 56 were killed and run again from Oct 30. All 56 met the criteria by Nov 5.
- Twelve MC samples are incomplete, the lowest at 95.7% (WtoTauNu-4Jets). See [MC samples below 100%](#mc-samples-below-100).
- **CRAB's "finished" does not guarantee a file at KNU.** 217 jobs in WtoTauNu-4Jets and QCD PT-1000 bcToE are finished in CRAB, but their output files are not at KNU. See [Incidents](#incidents).
- **Analysts, read [Notes for analysts](#notes-for-analysts):** WZto3LNu-1Jets is split over two output directories, six of its files are duplicates, and three test directories next to production output must be skipped.

## Setup

| | Data | MC |
|---|---|---|
| Input | `*/Run2024*-MINIv6NANOv15*/MINIAOD` | `RunIII2024Summer24MiniAODv6` MINIAODSIM |
| Global tag | `150X_dataRun3_v2` | `150X_mcRun3_2024_realistic_v4` |
| Era | `Run3_2024` | `Run3_2024` |
| CMSSW config | `configs/CustomNano_DATA_2024_cfg.py` | `configs/CustomNano_MC_2024_cfg.py` |
| Sample list | `SampleLists/DATA_2024.txt` | `SampleLists/MC_2024.txt` |

- **Release:** CMSSW_15_0_22, with `choij1589:from-CMSSW_15_0_22` merged.
- **Golden JSON (data):** `Cert_Collisions2024_378981_386951_Golden.json`.
- **MC global tag:** this production uses `realistic_v4`, following the PPD slide, while central production uses `realistic_v2`. The two differ only in JEC; see the cross-check in [Run3_2024_Nano15.md](Run3_2024_Nano15.md).
- **CRAB:** `maxMemoryMB = 2800`, no publication. Output goes to `T3_KR_KNU`.
- **Output layout:** `/store/user/choij/SKNano/<primary dataset>/crab_<requestName>/<task timestamp>/<000N>/NANOAOD_<job>.root`. At KNU, `/store/user/choij/` is `/u/user/choij/SE_UserHome/`.
- **CRAB directories:**
  - `CRAB/20261016_{DATA,MC}_2024/`: first submission, 151 tasks
  - `CRAB/20261026_{DATA,MC}_2024/`: rerun of the 56 unfinished tasks

## Timeline (KST)

| date | event |
|---|---|
| Oct 16–17 | 151 tasks submitted (40 data, 111 MC). |
| Oct 17–23 | 95 tasks finish (20 data with 54,994 jobs, 75 MC with 193,971 jobs). Four MC tasks stay one job short; see below. |
| Oct 22 | Every stage-out to KNU starts failing (exit 60326/60327, FTS `curl error (56)`). See [Incidents](#incidents). |
| Oct 26 | The 56 unfinished tasks are killed. Their partial outputs at KNU (`261016_*`, listed in `CRAB/unfinished_tasks.txt`) are deleted by the user; all 56 return 404 as of Nov 5. New configs are generated in `CRAB/20261026_*`, and the old project dirs are backed up in `CRAB/backup_20261016_unfinished/`. |
| Oct 26–29 | Diagnosis: the KNU WebDAV door is restarted, CERNBox and KNU stage-out are tested, and a GGUS ticket is filed. |
| Oct 30 | 10-file test task to KNU (`MuonEG_Run2024H_knutest`) passes 10/10. Batch 1 (10 data tasks) submitted. |
| Oct 31 – Nov 2 | Batches 2–6 submitted, at most 10 tasks each (10, 10, 10, 10, 6). |
| Nov 3 | TbarBQtoLNu resubmitted on its `-v4` input, after `-v2` was invalidated in DBS. |
| Nov 5 | WZto3LNu-1Jets: the stalled task is killed and its 1005 unprocessed inputs run as a recovery task. |
| Nov 5 16:25 | Completion criteria met. Last resubmission of failed jobs at 16:28; monitoring stopped. |
| Nov 11–12 | Three EGamma0 Run2024I files at KNU found unreadable. Recovery task `261112_010655` reprocesses their inputs, 3/3 finished at 11:44 on Nov 12. |

Failed jobs were resubmitted twice a day, around 04:15 and 16:15. Jobs that failed with 50660 (memory) were resubmitted with `--maxmemory 4000`. WtoTauNu-4Jets was resubmitted with T2_US_Florida blacklisted.

## Final status

- **Data:** all 40 samples complete, every job's file present at KNU. Three EGamma0 Run2024I files turned out unreadable and were reprocessed by a recovery task; see [EGamma0 Run2024I](#egamma0-run2024i-unreadable-files-recovery-task).
- **MC:** 99 of 111 samples complete. The twelve below are all at >= 95.7%.

### MC samples below 100%

Files on disk at KNU, 2026-11-06 00:20 KST. The 16:28 resubmission was still running for WtoTauNu-4Jets, TTto4Q and the single-job tasks, so those rows may still go up.

| sample | files / jobs | % | what is missing |
|---|---|---|---|
| WtoTauNu-4Jets_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 5400 / 5642 | 95.7 | 201 jobs finished in CRAB but have no file (193 ran at Italian sites); 14 failed (12x 60317 stage-out timeout, 2x 60324); the rest were in flight |
| QCD_Bin-PT-1000_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 819 / 835 | 98.1 | 16 jobs finished in CRAB at T2_ES_CIEMAT but have no file (jobs 156, 170, 191, 193, 194, 199, 202, 224, 255, 307, 309, 399, 456, 458, 460, 491) |
| WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 646 + 1003 = 1649 / 1651 | 99.9 | 2 recovery jobs failed with 60324 (jobs 95 and 272 of the recovery task); 6 duplicates not counted |
| QCD_Bin-PT-15to20_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 721 / 722 | 99.9 | 1 job, 8021 (input read error) on every retry |
| TTG-1Jets_TuneCP5_13p6TeV_amcatnloFXFXold-pythia8 | 749 / 750 | 99.9 | 1 job, 8021 on every retry |
| QCD_Bin-PT-30to50_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 2781 / 2782 | 99.96 | 1 job (2672), failed with 50664 (wall-clock limit) in the first submission |
| TTto4Q_TuneCP5_13p6TeV_powheg-pythia8 | 5402 / 5403 | 99.98 | 1 job in flight |
| WtoMuNu-2Jets_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 6500 / 6501 | 99.98 | 1 job (2662), still running in the first-submission task |
| WtoTauNu-2Jets_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 5899 / 5900 | 99.98 | 1 job, 8021 on every retry |
| DYGto2LG-1Jets_Bin-MLL-50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8_ext1 | 7672 / 7673 | 99.99 | 1 job, 8021 on every retry |
| DYto2E-4Jets_Bin-MLL-50_TuneCP5_13p6TeV_madgraphMLM-pythia8_ext1 | 8435 / 8436 | 99.99 | 1 job (4431), failed with 50664 in the first submission |
| TTto4Q_TuneCP5_13p6TeV_powheg-pythia8_ext2 | 7615 / 7616 | 99.99 | 1 job (1521), failed with 8021 in the first submission |

The first-submission rows (QCD PT-30to50 MuEnriched, WtoMuNu-2Jets, DYto2E-4Jets ext1, TTto4Q ext2) are tasks of `CRAB/20261016_MC_2024/`. They were listed as finished because CRAB rounds 99.99% to "100.0%".

The per-task tables are in the [appendix](#appendix-per-task-numbers).

### File audit at KNU

On 2026-11-06, every production task directory at KNU was listed over WebDAV: 95 first-submission tasks plus 56 reruns, with the WZto3LNu-1Jets recovery task standing in for its killed original. The job numbers in the `NANOAOD_<job>.root` names were compared with the task's jobs. Each `<000N>/` subdirectory was read with `PROPFIND` (`Depth: 1`) on `https://cluster142.knu.ac.kr:2880/cms/store/user/choij/SKNano/...`, and every listing returned HTTP 207.

- **139 tasks:** one file for every job.
- **217 finished jobs without a file:** 201 in WtoTauNu-4Jets and 16 in QCD PT-1000 bcToE. CRAB counts them as finished, which needs a completed transfer, yet the file is not at KNU. Spot checks return 404.
- **Files from jobs CRAB doesn't count as finished:** only in the WZto3LNu-1Jets original (6 duplicates) and in WtoTauNu-4Jets (in-flight jobs plus 12 failed jobs whose files were left over).

## Special cases

### TbarBQtoLNu-t-channel-4FS (input dataset invalidated)

The first rerun was refused at submission (Nov 3) because its input `.../RunIII2024Summer24MiniAODv6-150X_mcRun3_2024_realistic_v2-v2/MINIAODSIM` had been set INVALID in DBS on Nov 2. It was resubmitted on the valid `-v4` dataset (task `261103_022513`) and finished 720/720.

- `SampleLists/MC_2024.txt` and the CRAB config now point to `-v4`.
- The output directory doesn't encode the input version, so the files cannot tell `-v2` from `-v4`. Only `-v4` output exists: the `-v2` partial output (`261016_123952`) was deleted on Oct 26.
- A DBS check of all 56 rerun inputs found no other invalid dataset.

### WZto3LNu-1Jets-4FS (original task plus recovery task)

The rerun (`261102_142839`) stalled at 646/1651. Its input is on disk only at RAL and FNAL, and the jobs that CRAB ran at T2_US_Florida failed with 10034 (software environment). A plain resubmission can't change a task's input locality or site whitelist. So on Nov 5:

1. The task was killed. It stopped at 646 finished and 1005 failed.
2. `crab report` listed its input files: `filesToProcess.json` (1651 files) and `processedFiles.json` (646 files). FileBased splitting with one file per job means each job maps to one input file.
3. The recovery input was filesToProcess − processedFiles, 1005 files, saved as `CRAB/20261026_MC_2024/WZto3LNu-1Jets_recovery_files.txt`.
4. A new task, `..._recovery` (`261104_212919`), ran those files through `Data.userInputFiles` with `Data.outputPrimaryDataset` set to the same primary dataset. It used `ignoreLocality = True` and an explicit site whitelist without T2_US_Florida. In CRAB a whitelist takes precedence over a blacklist, so the first recovery attempt, with `T2_*`, was killed before any job ran.

The two input lists are disjoint: no overlap, and together they cover all 1651 files. On disk, though, the original task left **six extra files**. Jobs 245, 257, 258, 260, 290 and 694 wrote complete output to KNU, but CRAB counted them as failed or retrying, so their inputs also went into the recovery list. Five of the six files arrived on Nov 5 between 05:59 and 06:24 KST, while the task was being killed (status KILLED at 06:24). The sixth, `NANOAOD_694.root`, arrived on Nov 4 at 12:47 KST. The recovery task then processed the same six inputs. **Those six inputs are therefore in the sample twice.**

| original task file (`261102_142839/0000/`) | same input in recovery (`261104_212919/0000/`) | size (orig / recovery, bytes) |
|---|---|---|
| `NANOAOD_245.root` | `NANOAOD_6.root` | 75,997,423 / 75,997,387 |
| `NANOAOD_257.root` | `NANOAOD_9.root` | 103,620,601 / 103,620,681 |
| `NANOAOD_258.root` | `NANOAOD_10.root` | 58,130,579 / 58,130,575 |
| `NANOAOD_260.root` | `NANOAOD_11.root` | 55,638,732 / 55,638,768 |
| `NANOAOD_290.root` | `NANOAOD_15.root` | 13,690,345 / 13,690,341 |
| `NANOAOD_694.root` | `NANOAOD_107.root` | 104,201,086 / 104,201,050 |

The sizes match to within a few dozen bytes, so both copies look complete. **Recommendation:** delete the six files in the original task directory. CRAB doesn't count those jobs as finished, whereas the recovery copies are from jobs CRAB counts as finished. After that, the original directory has exactly the 646 files of `processedFiles.json`.

On disk now: original 652 files (646 + 6 duplicates); recovery 1003 files (`0000/` 997, `0001/` 6), matching its 1003 finished jobs.

### EGamma0 Run2024I (unreadable files, recovery task)

On Nov 11, a read check at KNU found three files of `crab_DATA_2024_EGamma0_Run2024I/261016_123800/` that fail to read (`read_error`). Their sizes are normal (written Oct 17), so the cause is either corrupt content or the KNU dCache side; it wasn't determined. CRAB counts the jobs as finished, and the installed client resubmits only failed jobs, so a recovery task was used.

- **Recovery task:** `261112_010655:choij_crab_DATA_2024_EGamma0_Run2024I_recovery`, from `CRAB/20261111_DATA_2024_recovery/`. It uses the same config, with `lumiMask` set to the 24 golden lumis of the three jobs (`EGamma0_Run2024I_recovery_lumis.json`), and FileBased splitting with one file per job.
- **No duplicates:** DAS shows each of the 24 lumis in exactly one input file, so the mask selects only the three original input files. These 24 lumis are exactly the golden lumis of those files.
- **Result:** 3/3 finished (UCSD, UCSD, Purdue). `crab report` shows 164,926 events read, the DAS event count of the three files (50,693 + 70,210 + 44,023). The processed lumis equal the mask.

| original file (`261016_123800/`) | input file (`/store/data/Run2024I/EGamma0/MINIAOD/MINIv6NANOv15-v1/`) | recovery file (`crab_DATA_2024_EGamma0_Run2024I_recovery/261112_010655/0000/`) | size (orig / recovery, bytes) |
|---|---|---|---|
| `0001/NANOAOD_1997.root` | `90001/e6617649-2885-4918-8904-b25286b5480b.root` | `NANOAOD_1.root` | 85,259,990 / 85,260,342 |
| `0002/NANOAOD_2109.root` | `90002/07fd3a48-0a3e-4197-b4a0-031491933d00.root` | `NANOAOD_2.root` | 113,790,547 / 113,790,439 |
| `0002/NANOAOD_2287.root` | `90002/d0830a7a-a80a-48ac-a4de-da59445a8bae.root` | `NANOAOD_3.root` | 75,941,283 / 75,941,999 |

The three original files are to be deleted (see [BOARD.md](../BOARD.md)).

## Incidents

1. **FTS → dCache stage-out failure, Oct 22–29.**
   - **Symptom:** every CRAB transfer involving a dCache endpoint failed with `curl error (56)`. KNU was affected as a destination and DESY as a source.
   - **What didn't help:** re-delegation, `crab createmyproxy`, and a restart of the KNU WebDAV door. The restart did fix hand-made 2-level-proxy PROPFINDs.
   - **Recovery:** a GGUS ticket was filed on Oct 29. Stage-out worked again in the Oct 30 test, but the cause was never confirmed and the ticket has no reply.
2. **T2_US_Florida, exit 10034** (software environment could not be set up). About 600 WtoTauNu-4Jets and WZto3LNu-1Jets jobs failed there and retried there repeatedly. This was handled with the site blacklist on resubmission and the recovery task; it wasn't reported.
3. **KNU, exit 60324** ("Copy failed (3rd pull) … Post-processing failed: No such file or directory", from Italian sites). About 100 WtoTauNu-4Jets jobs failed this way, plus a few elsewhere. Not reported.
4. **KNU, exit 60327 `DESTINATION … curl error (35): SSL connect error`, Nov 5 about 12:07–14:35 KST.** Failures were intermittent while most transfers succeeded: 19 WtoTauNu-4Jets, 43 TTto4Q and 6 recovery jobs failed this way. Not the October error, and not reported.
5. **Finished jobs whose output is not at KNU**, found in the file audit on Nov 6. CRAB counts these jobs as finished, which requires a completed transfer, but the files return 404. Not reported.
   - WtoTauNu-4Jets: 201 jobs. 193 of them ran at Italian sites (T2_IT_Pisa 105, T2_IT_Bari 44, T1_IT_CNAF 19, T2_IT_Legnaro 18, T2_IT_Rome 7), the same sites as the 60324 "Post-processing failed: No such file" errors.
   - QCD PT-1000 bcToE: 16 jobs, all at T2_ES_CIEMAT, from the first submission.
   - CRAB can't resubmit finished jobs, so getting these inputs back takes a recovery task over their input files, as for WZto3LNu-1Jets. None has been run.
6. **Status-query timeouts** from Nov 3. `crab status` became slow enough that 115 s timeouts left empty results. This was a monitoring problem only, solved by longer timeouts and re-queries.

## Notes for analysts

- **WZto3LNu-1Jets-4FS:** use both directories and skip the six duplicates listed above, unless they have been deleted by then.
  - `/store/user/choij/SKNano/WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8/crab_MC_2024_WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8/261102_142839/`
  - `/store/user/choij/SKNano/WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8/crab_MC_2024_WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8_recovery/261104_212919/`
- **EGamma0 Run2024I:** use the recovery directory `EGamma0/crab_DATA_2024_EGamma0_Run2024I_recovery/261112_010655/` together with the original `261016_123800/`. Skip the original `NANOAOD_1997/2109/2287.root` (unreadable) unless they have been deleted by then.
- **Missing inputs:** the MC samples below 100% lack a few input files. Normalize to the events or generator weights actually read, not to the dataset total from DAS.
- **One timestamp per task directory:** every other sample has a single `<task timestamp>` directory per `crab_<requestName>`, because the killed `261016_*` outputs and the test outputs were removed. Exceptions: three 10-file test directories sit next to the production output and duplicate part of it, so skip them until they are deleted:
  - `MuonEG/crab_DATA_2024_MuonEG_Run2024H_knutest/`
  - `EGamma0/crab_DATA_2024_EGamma0_Run2024G_pilot/`
  - `TTtoLNu2Q_TuneCP5_13p6TeV_powheg-pythia8/crab_MC_2024_TTtoLNu2Q_TuneCP5_13p6TeV_powheg-pythia8_pilot/`
- **Don't rely on CRAB job counts:** for the samples above, count the files at KNU. CRAB's finished counts are higher than what is on disk for WtoTauNu-4Jets and QCD PT-1000 bcToE.
- **WtoTauNu-4Jets leftover files:** the directory holds files from 12 jobs that CRAB lists as failed. No other copy of those inputs exists, so they are not duplicates. CRAB never validated them, though, so check that they open before using them.

## Cleanup

What is left to remove is tracked in [BOARD.md](../BOARD.md): test files at KNU, the knutest and two pilot directories, the six WZto3LNu-1Jets duplicates, the three unreadable EGamma0 Run2024I files, a CERNBox test area, and local test and backup directories under `CRAB/`.

## Appendix: per-task numbers

CRAB job states. For the samples where files on disk differ, see [MC samples below 100%](#mc-samples-below-100).

### Rerun tasks (`CRAB/20261026_*`), 2026-11-05 23:50 KST

WZto3LNu-1Jets-4FS is shown combined (original 646 + recovery 1003).

| task | finished / total | % |
|---|---|---|
| DATA_2024_EGamma0_Run2024E | 3867 / 3867 | 100 |
| DATA_2024_EGamma0_Run2024G | 6875 / 6875 | 100 |
| DATA_2024_EGamma1_Run2024D | 2658 / 2658 | 100 |
| DATA_2024_EGamma1_Run2024E | 3992 / 3992 | 100 |
| DATA_2024_EGamma1_Run2024F | 5045 / 5045 | 100 |
| DATA_2024_EGamma1_Run2024I | 2187 / 2187 | 100 |
| DATA_2024_Muon0_Run2024D | 1960 / 1960 | 100 |
| DATA_2024_Muon0_Run2024F | 7453 / 7453 | 100 |
| DATA_2024_Muon0_Run2024I_v2 | 1778 / 1778 | 100 |
| DATA_2024_Muon1_Run2024C | 1618 / 1618 | 100 |
| DATA_2024_Muon1_Run2024D | 1954 / 1954 | 100 |
| DATA_2024_Muon1_Run2024E | 2747 / 2747 | 100 |
| DATA_2024_Muon1_Run2024G | 9587 / 9587 | 100 |
| DATA_2024_Muon1_Run2024H | 1380 / 1380 | 100 |
| DATA_2024_MuonEG_Run2024C | 330 / 330 | 100 |
| DATA_2024_MuonEG_Run2024D | 341 / 341 | 100 |
| DATA_2024_MuonEG_Run2024F | 1209 / 1209 | 100 |
| DATA_2024_MuonEG_Run2024G | 1714 / 1714 | 100 |
| DATA_2024_MuonEG_Run2024H | 257 / 257 | 100 |
| DATA_2024_MuonEG_Run2024I_v2 | 262 / 262 | 100 |
| MC_2024_DYGto2LG-1Jets_Bin-MLL-50-PTG-100_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 1112 / 1112 | 100 |
| MC_2024_DYGto2LG-1Jets_Bin-MLL-50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 7529 / 7529 | 100 |
| MC_2024_DYGto2LG-1Jets_Bin-MLL-50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8_ext1 | 7672 / 7673 | 99.99 |
| MC_2024_DYto2E-2Jets_Bin-MLL-50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 6621 / 6621 | 100 |
| MC_2024_DYto2E-4Jets_Bin-MLL-10to50_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 5358 / 5358 | 100 |
| MC_2024_DYto2Mu-2Jets_Bin-MLL-50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 6732 / 6732 | 100 |
| MC_2024_DYto2Mu-4Jets_Bin-MLL-10to50_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 6612 / 6612 | 100 |
| MC_2024_DYto2Tau-4Jets_Bin-MLL-50_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 7167 / 7167 | 100 |
| MC_2024_QCD_Bin-PT-1000_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 879 / 879 | 100 |
| MC_2024_QCD_Bin-PT-120to170_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 3120 / 3120 | 100 |
| MC_2024_QCD_Bin-PT-15to20_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 721 / 722 | 99.86 |
| MC_2024_QCD_Bin-PT-170to300_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 971 / 971 | 100 |
| MC_2024_QCD_Bin-PT-20to30_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 711 / 711 | 100 |
| MC_2024_QCD_Bin-PT-20to30_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 2627 / 2627 | 100 |
| MC_2024_QCD_Bin-PT-300to470_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 967 / 967 | 100 |
| MC_2024_QCD_Bin-PT-30to50_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 745 / 745 | 100 |
| MC_2024_QCD_Bin-PT-470to600_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 1078 / 1078 | 100 |
| MC_2024_QCD_Bin-PT-50to80_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 847 / 847 | 100 |
| MC_2024_QCD_Bin-PT-600to800_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 1307 / 1307 | 100 |
| MC_2024_QCD_Bin-PT-600to800_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 3745 / 3745 | 100 |
| MC_2024_TbarBQtoLNu-t-channel-4FS_TuneCP5_13p6TeV_powheg-madspin-pythia8 | 720 / 720 | 100 |
| MC_2024_TbarBtoLminusNuB-s-channel-4FS_TuneCP5_13p6TeV_amcatnlo-pythia8 | 281 / 281 | 100 |
| MC_2024_TBbarQto2Q-t-channel-4FS_TuneCP5_13p6TeV_powheg-madspin-pythia8 | 2864 / 2864 | 100 |
| MC_2024_TBbarQtoLNu-t-channel-4FS_TuneCP5_13p6TeV_powheg-madspin-pythia8 | 1565 / 1565 | 100 |
| MC_2024_TBbartoLplusNuBbar-s-channel-4FS_TuneCP5_13p6TeV_amcatnlo-pythia8 | 425 / 425 | 100 |
| MC_2024_THW-5FS-ctcvcp_Par-M-125_TuneCP5_13p6TeV_madgraph-pythia8 | 846 / 846 | 100 |
| MC_2024_TTG-1Jets_Bin-PTG-200_TuneCP5_13p6TeV_amcatnloFXFXold-pythia8 | 457 / 457 | 100 |
| MC_2024_TTG-1Jets_TuneCP5_13p6TeV_amcatnloFXFXold-pythia8 | 749 / 750 | 99.87 |
| MC_2024_TTto4Q_TuneCP5_13p6TeV_powheg-pythia8 | 5397 / 5403 | 99.89 |
| MC_2024_TWZ-Tto2Q-WtoLNu-Zto2L-DR1_TuneCP5_13p6TeV_amcatnlo-pythia8 | 484 / 484 | 100 |
| MC_2024_WtoTauNu-2Jets_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 5899 / 5900 | 99.98 |
| MC_2024_WtoTauNu-4Jets_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 5497 / 5642 | 97.43 |
| MC_2024_WZto3LNu-1Jets-4FS_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 1649 / 1651 | 99.88 |
| MC_2024_WZto3LNu_TuneCP5_13p6TeV_powheg-pythia8 | 5667 / 5667 | 100 |
| MC_2024_WZ_TuneCP5_13p6TeV_pythia8 | 937 / 937 | 100 |
| MC_2024_ZZto4L_TuneCP5_13p6TeV_powheg-pythia8 | 5482 / 5482 | 100 |

### First-submission tasks (`CRAB/20261016_*`)

| task | jobs |
|---|---|
| DATA_2024_EGamma0_Run2024C | 2580 |
| DATA_2024_EGamma0_Run2024D | 2524 |
| DATA_2024_EGamma0_Run2024F | 5035 |
| DATA_2024_EGamma0_Run2024H | 2010 |
| DATA_2024_EGamma0_Run2024I | 2325 |
| DATA_2024_EGamma0_Run2024I_v2 | 2189 |
| DATA_2024_EGamma1_Run2024C | 2666 |
| DATA_2024_EGamma1_Run2024G | 6891 |
| DATA_2024_EGamma1_Run2024H | 2163 |
| DATA_2024_EGamma1_Run2024I_v2 | 2146 |
| DATA_2024_Muon0_Run2024C | 1624 |
| DATA_2024_Muon0_Run2024E | 2735 |
| DATA_2024_Muon0_Run2024G | 5250 |
| DATA_2024_Muon0_Run2024H | 1629 |
| DATA_2024_Muon0_Run2024I | 1763 |
| DATA_2024_Muon1_Run2024F | 7261 |
| DATA_2024_Muon1_Run2024I | 1716 |
| DATA_2024_Muon1_Run2024I_v2 | 1746 |
| DATA_2024_MuonEG_Run2024E | 476 |
| DATA_2024_MuonEG_Run2024I | 265 |
| MC_2024_DYGto2LG-1Jets_Bin-MLL-4to50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 6793 |
| MC_2024_DYGto2LG-1Jets_Bin-MLL-50-PTG-200_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 832 |
| MC_2024_DYGto2LG-1Jets_Bin-MLL-50-PTG-400_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 811 |
| MC_2024_DYGto2LG-1Jets_Bin-MLL-50-PTG-600_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 944 |
| MC_2024_DYto2E-2Jets_Bin-MLL-10to50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 3211 |
| MC_2024_DYto2E-4Jets_Bin-MLL-50_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 6306 |
| MC_2024_DYto2E-4Jets_Bin-MLL-50_TuneCP5_13p6TeV_madgraphMLM-pythia8_ext1 | 8436 |
| MC_2024_DYto2Mu-2Jets_Bin-MLL-10to50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 3927 |
| MC_2024_DYto2Mu-4Jets_Bin-MLL-50_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 6970 |
| MC_2024_DYto2Mu-4Jets_Bin-MLL-50_TuneCP5_13p6TeV_madgraphMLM-pythia8_ext1 | 6565 |
| MC_2024_DYto2Tau-2Jets_Bin-MLL-10to50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 3133 |
| MC_2024_DYto2Tau-2Jets_Bin-MLL-50_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 8334 |
| MC_2024_DYto2Tau-4Jets_Bin-MLL-10to50_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 6325 |
| MC_2024_DYto2Tau-4Jets_Bin-MLL-50_TuneCP5_13p6TeV_madgraphMLM-pythia8_ext1 | 6593 |
| MC_2024_GluGluH-Hto2Zto4L_Par-M-125_TuneCP5_13p6TeV_powheg-jhugen-pythia8 | 46 |
| MC_2024_QCD_Bin-PT-1000_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 3801 |
| MC_2024_QCD_Bin-PT-1000_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 835 |
| MC_2024_QCD_Bin-PT-120to170_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 848 |
| MC_2024_QCD_Bin-PT-120to170_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 963 |
| MC_2024_QCD_Bin-PT-15to20_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 765 |
| MC_2024_QCD_Bin-PT-15to20_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 3621 |
| MC_2024_QCD_Bin-PT-170to300_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 980 |
| MC_2024_QCD_Bin-PT-170to300_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 3362 |
| MC_2024_QCD_Bin-PT-20to30_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 682 |
| MC_2024_QCD_Bin-PT-300to470_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 965 |
| MC_2024_QCD_Bin-PT-300to470_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 2989 |
| MC_2024_QCD_Bin-PT-30to50_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 720 |
| MC_2024_QCD_Bin-PT-30to50_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 2782 |
| MC_2024_QCD_Bin-PT-470to600_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 1140 |
| MC_2024_QCD_Bin-PT-470to600_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 2901 |
| MC_2024_QCD_Bin-PT-50to80_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 3079 |
| MC_2024_QCD_Bin-PT-50to80_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 784 |
| MC_2024_QCD_Bin-PT-600to800_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 1236 |
| MC_2024_QCD_Bin-PT-800to1000_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 1176 |
| MC_2024_QCD_Bin-PT-800to1000_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 3599 |
| MC_2024_QCD_Bin-PT-800to1000_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 1247 |
| MC_2024_QCD_Bin-PT-80to120_Fil-EMEnriched_TuneCP5_13p6TeV_pythia8 | 806 |
| MC_2024_QCD_Bin-PT-80to120_Fil-MuEnriched_TuneCP5_13p6TeV_pythia8 | 2947 |
| MC_2024_QCD_Bin-PT-80to120_Fil-bcToE_TuneCP5_13p6TeV_pythia8 | 781 |
| MC_2024_THQ-4FS-ctcvcp_Par-M-125_TuneCP5_13p6TeV_madgraph-pythia8 | 979 |
| MC_2024_TTG-1Jets_Bin-PTG-100_TuneCP5_13p6TeV_amcatnloFXFXold-pythia8 | 484 |
| MC_2024_TTH-HtoNon2B_Par-M-125_TuneCP5_13p6TeV_powheg-pythia8 | 2432 |
| MC_2024_TTLL-AtLeastOneTtoL-CPV_TuneCP5_13p6TeV_madgraph-pythia8 | 2619 |
| MC_2024_TTLL_Bin-MLL-4to50_TuneCP5_13p6TeV_amcatnlo-pythia8 | 140 |
| MC_2024_TTLL_Bin-MLL-50_TuneCP5_13p6TeV_amcatnlo-pythia8 | 197 |
| MC_2024_TTLNu-1Jets_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 810 |
| MC_2024_TTTT_TuneCP5_13p6TeV_amcatnlo-pythia8 | 526 |
| MC_2024_TTto2L2Nu_TuneCP5_13p6TeV_powheg-pythia8 | 5463 |
| MC_2024_TTto2L2Nu_TuneCP5_13p6TeV_powheg-pythia8_ext1 | 6976 |
| MC_2024_TTto4Q_TuneCP5_13p6TeV_powheg-pythia8_ext1 | 6317 |
| MC_2024_TTto4Q_TuneCP5_13p6TeV_powheg-pythia8_ext2 | 7616 |
| MC_2024_TTtoLNu2Q_TuneCP5_13p6TeV_powheg-pythia8 | 5507 |
| MC_2024_TTtoLNu2Q_TuneCP5_13p6TeV_powheg-pythia8_ext1 | 6221 |
| MC_2024_TWZ-TtoLNu-Wto2Q-Zto2L-DR1_TuneCP5_13p6TeV_amcatnlo-pythia8 | 488 |
| MC_2024_TWZ-TtoLNu-WtoLNu-Zto2L-DR1_TuneCP5_13p6TeV_amcatnlo-pythia8 | 477 |
| MC_2024_TWminusto2L2Nu_TuneCP5_13p6TeV_powheg-pythia8 | 563 |
| MC_2024_TWminustoLNu2Q_TuneCP5_13p6TeV_powheg-pythia8 | 1049 |
| MC_2024_TZQB-Zto2L-4FS_Bin-MLL-30_TuneCP5_13p6TeV_amcatnlo-pythia8 | 357 |
| MC_2024_TbarBQto2Q-t-channel-4FS_TuneCP5_13p6TeV_powheg-madspin-pythia8 | 1942 |
| MC_2024_TbarWplusto2L2Nu_TuneCP5_13p6TeV_powheg-pythia8 | 414 |
| MC_2024_TbarWplustoLNu2Q_TuneCP5_13p6TeV_powheg-pythia8 | 1054 |
| MC_2024_VBFHto2Zto4L_Par-M-125_TuneCP5_13p6TeV_powheg-jhugen-pythia8 | 65 |
| MC_2024_WWW-4F_TuneCP5_13p6TeV_amcatnlo-pythia8 | 169 |
| MC_2024_WWZ-4F_TuneCP5_13p6TeV_amcatnlo-pythia8 | 691 |
| MC_2024_WW_TuneCP5_13p6TeV_pythia8 | 1729 |
| MC_2024_WZZ-5F_TuneCP5_13p6TeV_amcatnlo-pythia8 | 588 |
| MC_2024_WminusH-HtoNon2B_Par-M-125_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 165 |
| MC_2024_WplusH-HtoNon2B_Par-M-125_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 160 |
| MC_2024_WtoENu-2Jets_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 6809 |
| MC_2024_WtoENu-4Jets_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 6198 |
| MC_2024_WtoMuNu-2Jets_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 6501 |
| MC_2024_WtoMuNu-4Jets_TuneCP5_13p6TeV_madgraphMLM-pythia8 | 5040 |
| MC_2024_ZH-HtoNon2B_Par-M-125_TuneCP5_13p6TeV_amcatnloFXFX-pythia8 | 169 |
| MC_2024_ZZZ-5F_TuneCP5_13p6TeV_amcatnlo-pythia8 | 638 |
| MC_2024_ZZ_TuneCP5_13p6TeV_pythia8 | 183 |
