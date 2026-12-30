# sandbox_telemetry_parse — 2026-12-30 01:09:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2333168 lines=3315
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1506 |
| `process_role_sample` | 1506 |
| `store_fuse_start` | 295 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 1506} |
| `chromeGpuPssKb` | {'int': 1506} |
| `chromeOtherPssKb` | {'int': 1506} |
| `chromeProcesses` | {'int': 1506} |
| `chromeProfiles` | {'int': 1506} |
| `chromeRendererMaxPssKb` | {'int': 1506} |
| `chromeRendererPssKb` | {'int': 1506} |
| `chromeRenderers` | {'int': 1506} |
| `chromeTabs` | {'int': 1506} |
| `chromeTabsProbedProfiles` | {'int': 1506} |
| `chromeUtilityPssKb` | {'int': 1506} |
| `desktopPssKb` | {'int': 1506} |
| `hostPssKb` | {'int': 1506} |
| `initMode` | {'str': 1506} |
| `kind` | {'str': 1506} |
| `memAvailableKb` | {'int': 1506} |
| `memTotalKb` | {'int': 1506} |
| `memoryTuning` | {'bool': 1506} |
| `otherPssKb` | {'int': 1506} |
| `processes` | {'int': 1506} |
| `pssFallbackProcesses` | {'int': 1506} |
| `pssShmemKb` | {'int': 1506} |
| `shmemKb` | {'int': 1506} |
| `systemdProcesses` | {'int': 1506} |
| `systemdPssKb` | {'int': 1506} |
| `tmpfsDevShmKb` | {'int': 1506} |
| `tmpfsOtherKb` | {'int': 1506} |
| `tmpfsRunKb` | {'int': 1506} |
| `tmpfsRunUserKb` | {'int': 1506} |
| `tmpfsTailnetKb` | {'int': 1506} |
| `tmpfsTotalUsedKb` | {'int': 1506} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1506} |
| `boundedLogPssKb` | {'int': 1506} |
| `boxNodeOtherPssKb` | {'int': 1506} |
| `boxSystemPssKb` | {'int': 1506} |
| `cookiePersistPssKb` | {'int': 1506} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1506} |
| `desktopOtherPssKb` | {'int': 1506} |
| `egressTunnelPssKb` | {'int': 1506} |
| `execDaemonPrimaryPssKb` | {'int': 1506} |
| `execDaemonWindowProcesses` | {'int': 1506} |
| `execDaemonWindowPssKb` | {'int': 1506} |
| `exitWatchPssKb` | {'int': 1506} |
| `kind` | {'str': 1506} |
| `memoryTuning` | {'bool': 1506} |
| `memoryWatchPssKb` | {'int': 1506} |
| `picomPssKb` | {'int': 1506} |
| `playwrightServerPssKb` | {'int': 1506} |
| `playwrightWorkerPssKb` | {'int': 1506} |
| `sandHostPssKb` | {'int': 1506} |
| `sessionSyncPssKb` | {'int': 1506} |
| `storeFusePssKb` | {'int': 1506} |
| `supervisorPssKb` | {'int': 1506} |
| `systemdJournaldPssKb` | {'int': 1506} |
| `systemdOtherPssKb` | {'int': 1506} |
| `trustAnchorsPssKb` | {'int': 1506} |
| `uaGovernorPssKb` | {'int': 1506} |
| `unrecognizedNodeProcesses` | {'int': 1506} |
| `unrecognizedNodePssKb` | {'int': 1506} |
| `unrecognizedOtherPssKb` | {'int': 1506} |
| `webBotAuthPssKb` | {'int': 1506} |
| `websockifyPssKb` | {'int': 1506} |
| `windowRouterPssKb` | {'int': 1506} |
| `x11vncPssKb` | {'int': 1506} |
| `xfcePanelPssKb` | {'int': 1506} |
| `xfwm4PssKb` | {'int': 1506} |
| `xvfbPssKb` | {'int': 1506} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 295} |
| `kind` | {'str': 295} |
| `source` | {'str': 295} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1506 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
