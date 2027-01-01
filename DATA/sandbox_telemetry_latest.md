# sandbox_telemetry_parse — 2027-01-01 04:24:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5657957 lines=8076
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3650 |
| `process_role_sample` | 3650 |
| `store_fuse_start` | 764 |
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
| `chromeBrowserPssKb` | {'int': 3650} |
| `chromeGpuPssKb` | {'int': 3650} |
| `chromeOtherPssKb` | {'int': 3650} |
| `chromeProcesses` | {'int': 3650} |
| `chromeProfiles` | {'int': 3650} |
| `chromeRendererMaxPssKb` | {'int': 3650} |
| `chromeRendererPssKb` | {'int': 3650} |
| `chromeRenderers` | {'int': 3650} |
| `chromeTabs` | {'int': 3650} |
| `chromeTabsProbedProfiles` | {'int': 3650} |
| `chromeUtilityPssKb` | {'int': 3650} |
| `desktopPssKb` | {'int': 3650} |
| `hostPssKb` | {'int': 3650} |
| `initMode` | {'str': 3650} |
| `kind` | {'str': 3650} |
| `memAvailableKb` | {'int': 3650} |
| `memTotalKb` | {'int': 3650} |
| `memoryTuning` | {'bool': 3650} |
| `otherPssKb` | {'int': 3650} |
| `processes` | {'int': 3650} |
| `pssFallbackProcesses` | {'int': 3650} |
| `pssShmemKb` | {'int': 3650} |
| `shmemKb` | {'int': 3650} |
| `systemdProcesses` | {'int': 3650} |
| `systemdPssKb` | {'int': 3650} |
| `tmpfsDevShmKb` | {'int': 3650} |
| `tmpfsOtherKb` | {'int': 3650} |
| `tmpfsRunKb` | {'int': 3650} |
| `tmpfsRunUserKb` | {'int': 3650} |
| `tmpfsTailnetKb` | {'int': 3650} |
| `tmpfsTotalUsedKb` | {'int': 3650} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3650} |
| `boundedLogPssKb` | {'int': 3650} |
| `boxNodeOtherPssKb` | {'int': 3650} |
| `boxSystemPssKb` | {'int': 3650} |
| `cookiePersistPssKb` | {'int': 3650} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3650} |
| `desktopOtherPssKb` | {'int': 3650} |
| `egressTunnelPssKb` | {'int': 3650} |
| `execDaemonPrimaryPssKb` | {'int': 3650} |
| `execDaemonWindowProcesses` | {'int': 3650} |
| `execDaemonWindowPssKb` | {'int': 3650} |
| `exitWatchPssKb` | {'int': 3650} |
| `kind` | {'str': 3650} |
| `memoryTuning` | {'bool': 3650} |
| `memoryWatchPssKb` | {'int': 3650} |
| `picomPssKb` | {'int': 3650} |
| `playwrightServerPssKb` | {'int': 3650} |
| `playwrightWorkerPssKb` | {'int': 3650} |
| `sandHostPssKb` | {'int': 3650} |
| `sessionSyncPssKb` | {'int': 3650} |
| `storeFusePssKb` | {'int': 3650} |
| `supervisorPssKb` | {'int': 3650} |
| `systemdJournaldPssKb` | {'int': 3650} |
| `systemdOtherPssKb` | {'int': 3650} |
| `trustAnchorsPssKb` | {'int': 3650} |
| `uaGovernorPssKb` | {'int': 3650} |
| `unrecognizedNodeProcesses` | {'int': 3650} |
| `unrecognizedNodePssKb` | {'int': 3650} |
| `unrecognizedOtherPssKb` | {'int': 3650} |
| `webBotAuthPssKb` | {'int': 3650} |
| `websockifyPssKb` | {'int': 3650} |
| `windowRouterPssKb` | {'int': 3650} |
| `x11vncPssKb` | {'int': 3650} |
| `xfcePanelPssKb` | {'int': 3650} |
| `xfwm4PssKb` | {'int': 3650} |
| `xvfbPssKb` | {'int': 3650} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 764} |
| `kind` | {'str': 764} |
| `source` | {'str': 764} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3650 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
