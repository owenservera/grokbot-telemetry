# sandbox_telemetry_parse — 2027-01-01 13:59:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6269648 lines=8961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4044 |
| `process_role_sample` | 4044 |
| `store_fuse_start` | 861 |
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
| `chromeBrowserPssKb` | {'int': 4044} |
| `chromeGpuPssKb` | {'int': 4044} |
| `chromeOtherPssKb` | {'int': 4044} |
| `chromeProcesses` | {'int': 4044} |
| `chromeProfiles` | {'int': 4044} |
| `chromeRendererMaxPssKb` | {'int': 4044} |
| `chromeRendererPssKb` | {'int': 4044} |
| `chromeRenderers` | {'int': 4044} |
| `chromeTabs` | {'int': 4044} |
| `chromeTabsProbedProfiles` | {'int': 4044} |
| `chromeUtilityPssKb` | {'int': 4044} |
| `desktopPssKb` | {'int': 4044} |
| `hostPssKb` | {'int': 4044} |
| `initMode` | {'str': 4044} |
| `kind` | {'str': 4044} |
| `memAvailableKb` | {'int': 4044} |
| `memTotalKb` | {'int': 4044} |
| `memoryTuning` | {'bool': 4044} |
| `otherPssKb` | {'int': 4044} |
| `processes` | {'int': 4044} |
| `pssFallbackProcesses` | {'int': 4044} |
| `pssShmemKb` | {'int': 4044} |
| `shmemKb` | {'int': 4044} |
| `systemdProcesses` | {'int': 4044} |
| `systemdPssKb` | {'int': 4044} |
| `tmpfsDevShmKb` | {'int': 4044} |
| `tmpfsOtherKb` | {'int': 4044} |
| `tmpfsRunKb` | {'int': 4044} |
| `tmpfsRunUserKb` | {'int': 4044} |
| `tmpfsTailnetKb` | {'int': 4044} |
| `tmpfsTotalUsedKb` | {'int': 4044} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4044} |
| `boundedLogPssKb` | {'int': 4044} |
| `boxNodeOtherPssKb` | {'int': 4044} |
| `boxSystemPssKb` | {'int': 4044} |
| `cookiePersistPssKb` | {'int': 4044} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4044} |
| `desktopOtherPssKb` | {'int': 4044} |
| `egressTunnelPssKb` | {'int': 4044} |
| `execDaemonPrimaryPssKb` | {'int': 4044} |
| `execDaemonWindowProcesses` | {'int': 4044} |
| `execDaemonWindowPssKb` | {'int': 4044} |
| `exitWatchPssKb` | {'int': 4044} |
| `kind` | {'str': 4044} |
| `memoryTuning` | {'bool': 4044} |
| `memoryWatchPssKb` | {'int': 4044} |
| `picomPssKb` | {'int': 4044} |
| `playwrightServerPssKb` | {'int': 4044} |
| `playwrightWorkerPssKb` | {'int': 4044} |
| `sandHostPssKb` | {'int': 4044} |
| `sessionSyncPssKb` | {'int': 4044} |
| `storeFusePssKb` | {'int': 4044} |
| `supervisorPssKb` | {'int': 4044} |
| `systemdJournaldPssKb` | {'int': 4044} |
| `systemdOtherPssKb` | {'int': 4044} |
| `trustAnchorsPssKb` | {'int': 4044} |
| `uaGovernorPssKb` | {'int': 4044} |
| `unrecognizedNodeProcesses` | {'int': 4044} |
| `unrecognizedNodePssKb` | {'int': 4044} |
| `unrecognizedOtherPssKb` | {'int': 4044} |
| `webBotAuthPssKb` | {'int': 4044} |
| `websockifyPssKb` | {'int': 4044} |
| `windowRouterPssKb` | {'int': 4044} |
| `x11vncPssKb` | {'int': 4044} |
| `xfcePanelPssKb` | {'int': 4044} |
| `xfwm4PssKb` | {'int': 4044} |
| `xvfbPssKb` | {'int': 4044} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 861} |
| `kind` | {'str': 861} |
| `source` | {'str': 861} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4044 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
