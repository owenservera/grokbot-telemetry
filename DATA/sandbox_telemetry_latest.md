# sandbox_telemetry_parse — 2027-01-01 16:04:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6414975 lines=9164
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4138 |
| `process_role_sample` | 4138 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 4138} |
| `chromeGpuPssKb` | {'int': 4138} |
| `chromeOtherPssKb` | {'int': 4138} |
| `chromeProcesses` | {'int': 4138} |
| `chromeProfiles` | {'int': 4138} |
| `chromeRendererMaxPssKb` | {'int': 4138} |
| `chromeRendererPssKb` | {'int': 4138} |
| `chromeRenderers` | {'int': 4138} |
| `chromeTabs` | {'int': 4138} |
| `chromeTabsProbedProfiles` | {'int': 4138} |
| `chromeUtilityPssKb` | {'int': 4138} |
| `desktopPssKb` | {'int': 4138} |
| `hostPssKb` | {'int': 4138} |
| `initMode` | {'str': 4138} |
| `kind` | {'str': 4138} |
| `memAvailableKb` | {'int': 4138} |
| `memTotalKb` | {'int': 4138} |
| `memoryTuning` | {'bool': 4138} |
| `otherPssKb` | {'int': 4138} |
| `processes` | {'int': 4138} |
| `pssFallbackProcesses` | {'int': 4138} |
| `pssShmemKb` | {'int': 4138} |
| `shmemKb` | {'int': 4138} |
| `systemdProcesses` | {'int': 4138} |
| `systemdPssKb` | {'int': 4138} |
| `tmpfsDevShmKb` | {'int': 4138} |
| `tmpfsOtherKb` | {'int': 4138} |
| `tmpfsRunKb` | {'int': 4138} |
| `tmpfsRunUserKb` | {'int': 4138} |
| `tmpfsTailnetKb` | {'int': 4138} |
| `tmpfsTotalUsedKb` | {'int': 4138} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4138} |
| `boundedLogPssKb` | {'int': 4138} |
| `boxNodeOtherPssKb` | {'int': 4138} |
| `boxSystemPssKb` | {'int': 4138} |
| `cookiePersistPssKb` | {'int': 4138} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4138} |
| `desktopOtherPssKb` | {'int': 4138} |
| `egressTunnelPssKb` | {'int': 4138} |
| `execDaemonPrimaryPssKb` | {'int': 4138} |
| `execDaemonWindowProcesses` | {'int': 4138} |
| `execDaemonWindowPssKb` | {'int': 4138} |
| `exitWatchPssKb` | {'int': 4138} |
| `kind` | {'str': 4138} |
| `memoryTuning` | {'bool': 4138} |
| `memoryWatchPssKb` | {'int': 4138} |
| `picomPssKb` | {'int': 4138} |
| `playwrightServerPssKb` | {'int': 4138} |
| `playwrightWorkerPssKb` | {'int': 4138} |
| `sandHostPssKb` | {'int': 4138} |
| `sessionSyncPssKb` | {'int': 4138} |
| `storeFusePssKb` | {'int': 4138} |
| `supervisorPssKb` | {'int': 4138} |
| `systemdJournaldPssKb` | {'int': 4138} |
| `systemdOtherPssKb` | {'int': 4138} |
| `trustAnchorsPssKb` | {'int': 4138} |
| `uaGovernorPssKb` | {'int': 4138} |
| `unrecognizedNodeProcesses` | {'int': 4138} |
| `unrecognizedNodePssKb` | {'int': 4138} |
| `unrecognizedOtherPssKb` | {'int': 4138} |
| `webBotAuthPssKb` | {'int': 4138} |
| `websockifyPssKb` | {'int': 4138} |
| `windowRouterPssKb` | {'int': 4138} |
| `x11vncPssKb` | {'int': 4138} |
| `xfcePanelPssKb` | {'int': 4138} |
| `xfwm4PssKb` | {'int': 4138} |
| `xvfbPssKb` | {'int': 4138} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4138 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
