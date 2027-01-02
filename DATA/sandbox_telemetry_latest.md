# sandbox_telemetry_parse — 2027-01-02 02:28:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7089403 lines=10128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4573 |
| `process_role_sample` | 4573 |
| `store_fuse_start` | 970 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4573} |
| `chromeGpuPssKb` | {'int': 4573} |
| `chromeOtherPssKb` | {'int': 4573} |
| `chromeProcesses` | {'int': 4573} |
| `chromeProfiles` | {'int': 4573} |
| `chromeRendererMaxPssKb` | {'int': 4573} |
| `chromeRendererPssKb` | {'int': 4573} |
| `chromeRenderers` | {'int': 4573} |
| `chromeTabs` | {'int': 4573} |
| `chromeTabsProbedProfiles` | {'int': 4573} |
| `chromeUtilityPssKb` | {'int': 4573} |
| `desktopPssKb` | {'int': 4573} |
| `hostPssKb` | {'int': 4573} |
| `initMode` | {'str': 4573} |
| `kind` | {'str': 4573} |
| `memAvailableKb` | {'int': 4573} |
| `memTotalKb` | {'int': 4573} |
| `memoryTuning` | {'bool': 4573} |
| `otherPssKb` | {'int': 4573} |
| `processes` | {'int': 4573} |
| `pssFallbackProcesses` | {'int': 4573} |
| `pssShmemKb` | {'int': 4573} |
| `shmemKb` | {'int': 4573} |
| `systemdProcesses` | {'int': 4573} |
| `systemdPssKb` | {'int': 4573} |
| `tmpfsDevShmKb` | {'int': 4573} |
| `tmpfsOtherKb` | {'int': 4573} |
| `tmpfsRunKb` | {'int': 4573} |
| `tmpfsRunUserKb` | {'int': 4573} |
| `tmpfsTailnetKb` | {'int': 4573} |
| `tmpfsTotalUsedKb` | {'int': 4573} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4573} |
| `boundedLogPssKb` | {'int': 4573} |
| `boxNodeOtherPssKb` | {'int': 4573} |
| `boxSystemPssKb` | {'int': 4573} |
| `cookiePersistPssKb` | {'int': 4573} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4573} |
| `desktopOtherPssKb` | {'int': 4573} |
| `egressTunnelPssKb` | {'int': 4573} |
| `execDaemonPrimaryPssKb` | {'int': 4573} |
| `execDaemonWindowProcesses` | {'int': 4573} |
| `execDaemonWindowPssKb` | {'int': 4573} |
| `exitWatchPssKb` | {'int': 4573} |
| `kind` | {'str': 4573} |
| `memoryTuning` | {'bool': 4573} |
| `memoryWatchPssKb` | {'int': 4573} |
| `picomPssKb` | {'int': 4573} |
| `playwrightServerPssKb` | {'int': 4573} |
| `playwrightWorkerPssKb` | {'int': 4573} |
| `sandHostPssKb` | {'int': 4573} |
| `sessionSyncPssKb` | {'int': 4573} |
| `storeFusePssKb` | {'int': 4573} |
| `supervisorPssKb` | {'int': 4573} |
| `systemdJournaldPssKb` | {'int': 4573} |
| `systemdOtherPssKb` | {'int': 4573} |
| `trustAnchorsPssKb` | {'int': 4573} |
| `uaGovernorPssKb` | {'int': 4573} |
| `unrecognizedNodeProcesses` | {'int': 4573} |
| `unrecognizedNodePssKb` | {'int': 4573} |
| `unrecognizedOtherPssKb` | {'int': 4573} |
| `webBotAuthPssKb` | {'int': 4573} |
| `websockifyPssKb` | {'int': 4573} |
| `windowRouterPssKb` | {'int': 4573} |
| `x11vncPssKb` | {'int': 4573} |
| `xfcePanelPssKb` | {'int': 4573} |
| `xfwm4PssKb` | {'int': 4573} |
| `xvfbPssKb` | {'int': 4573} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 970} |
| `kind` | {'str': 970} |
| `source` | {'str': 970} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4573 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
