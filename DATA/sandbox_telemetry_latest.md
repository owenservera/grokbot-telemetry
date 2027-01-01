# sandbox_telemetry_parse — 2027-01-01 05:54:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5755886 lines=8219
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3713 |
| `process_role_sample` | 3713 |
| `store_fuse_start` | 781 |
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
| `chromeBrowserPssKb` | {'int': 3713} |
| `chromeGpuPssKb` | {'int': 3713} |
| `chromeOtherPssKb` | {'int': 3713} |
| `chromeProcesses` | {'int': 3713} |
| `chromeProfiles` | {'int': 3713} |
| `chromeRendererMaxPssKb` | {'int': 3713} |
| `chromeRendererPssKb` | {'int': 3713} |
| `chromeRenderers` | {'int': 3713} |
| `chromeTabs` | {'int': 3713} |
| `chromeTabsProbedProfiles` | {'int': 3713} |
| `chromeUtilityPssKb` | {'int': 3713} |
| `desktopPssKb` | {'int': 3713} |
| `hostPssKb` | {'int': 3713} |
| `initMode` | {'str': 3713} |
| `kind` | {'str': 3713} |
| `memAvailableKb` | {'int': 3713} |
| `memTotalKb` | {'int': 3713} |
| `memoryTuning` | {'bool': 3713} |
| `otherPssKb` | {'int': 3713} |
| `processes` | {'int': 3713} |
| `pssFallbackProcesses` | {'int': 3713} |
| `pssShmemKb` | {'int': 3713} |
| `shmemKb` | {'int': 3713} |
| `systemdProcesses` | {'int': 3713} |
| `systemdPssKb` | {'int': 3713} |
| `tmpfsDevShmKb` | {'int': 3713} |
| `tmpfsOtherKb` | {'int': 3713} |
| `tmpfsRunKb` | {'int': 3713} |
| `tmpfsRunUserKb` | {'int': 3713} |
| `tmpfsTailnetKb` | {'int': 3713} |
| `tmpfsTotalUsedKb` | {'int': 3713} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3713} |
| `boundedLogPssKb` | {'int': 3713} |
| `boxNodeOtherPssKb` | {'int': 3713} |
| `boxSystemPssKb` | {'int': 3713} |
| `cookiePersistPssKb` | {'int': 3713} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3713} |
| `desktopOtherPssKb` | {'int': 3713} |
| `egressTunnelPssKb` | {'int': 3713} |
| `execDaemonPrimaryPssKb` | {'int': 3713} |
| `execDaemonWindowProcesses` | {'int': 3713} |
| `execDaemonWindowPssKb` | {'int': 3713} |
| `exitWatchPssKb` | {'int': 3713} |
| `kind` | {'str': 3713} |
| `memoryTuning` | {'bool': 3713} |
| `memoryWatchPssKb` | {'int': 3713} |
| `picomPssKb` | {'int': 3713} |
| `playwrightServerPssKb` | {'int': 3713} |
| `playwrightWorkerPssKb` | {'int': 3713} |
| `sandHostPssKb` | {'int': 3713} |
| `sessionSyncPssKb` | {'int': 3713} |
| `storeFusePssKb` | {'int': 3713} |
| `supervisorPssKb` | {'int': 3713} |
| `systemdJournaldPssKb` | {'int': 3713} |
| `systemdOtherPssKb` | {'int': 3713} |
| `trustAnchorsPssKb` | {'int': 3713} |
| `uaGovernorPssKb` | {'int': 3713} |
| `unrecognizedNodeProcesses` | {'int': 3713} |
| `unrecognizedNodePssKb` | {'int': 3713} |
| `unrecognizedOtherPssKb` | {'int': 3713} |
| `webBotAuthPssKb` | {'int': 3713} |
| `websockifyPssKb` | {'int': 3713} |
| `windowRouterPssKb` | {'int': 3713} |
| `x11vncPssKb` | {'int': 3713} |
| `xfcePanelPssKb` | {'int': 3713} |
| `xfwm4PssKb` | {'int': 3713} |
| `xvfbPssKb` | {'int': 3713} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 781} |
| `kind` | {'str': 781} |
| `source` | {'str': 781} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3713 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
