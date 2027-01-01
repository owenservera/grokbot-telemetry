# sandbox_telemetry_parse — 2027-01-01 19:02:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6592282 lines=9424
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4252 |
| `process_role_sample` | 4252 |
| `store_fuse_start` | 908 |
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
| `chromeBrowserPssKb` | {'int': 4252} |
| `chromeGpuPssKb` | {'int': 4252} |
| `chromeOtherPssKb` | {'int': 4252} |
| `chromeProcesses` | {'int': 4252} |
| `chromeProfiles` | {'int': 4252} |
| `chromeRendererMaxPssKb` | {'int': 4252} |
| `chromeRendererPssKb` | {'int': 4252} |
| `chromeRenderers` | {'int': 4252} |
| `chromeTabs` | {'int': 4252} |
| `chromeTabsProbedProfiles` | {'int': 4252} |
| `chromeUtilityPssKb` | {'int': 4252} |
| `desktopPssKb` | {'int': 4252} |
| `hostPssKb` | {'int': 4252} |
| `initMode` | {'str': 4252} |
| `kind` | {'str': 4252} |
| `memAvailableKb` | {'int': 4252} |
| `memTotalKb` | {'int': 4252} |
| `memoryTuning` | {'bool': 4252} |
| `otherPssKb` | {'int': 4252} |
| `processes` | {'int': 4252} |
| `pssFallbackProcesses` | {'int': 4252} |
| `pssShmemKb` | {'int': 4252} |
| `shmemKb` | {'int': 4252} |
| `systemdProcesses` | {'int': 4252} |
| `systemdPssKb` | {'int': 4252} |
| `tmpfsDevShmKb` | {'int': 4252} |
| `tmpfsOtherKb` | {'int': 4252} |
| `tmpfsRunKb` | {'int': 4252} |
| `tmpfsRunUserKb` | {'int': 4252} |
| `tmpfsTailnetKb` | {'int': 4252} |
| `tmpfsTotalUsedKb` | {'int': 4252} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4252} |
| `boundedLogPssKb` | {'int': 4252} |
| `boxNodeOtherPssKb` | {'int': 4252} |
| `boxSystemPssKb` | {'int': 4252} |
| `cookiePersistPssKb` | {'int': 4252} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4252} |
| `desktopOtherPssKb` | {'int': 4252} |
| `egressTunnelPssKb` | {'int': 4252} |
| `execDaemonPrimaryPssKb` | {'int': 4252} |
| `execDaemonWindowProcesses` | {'int': 4252} |
| `execDaemonWindowPssKb` | {'int': 4252} |
| `exitWatchPssKb` | {'int': 4252} |
| `kind` | {'str': 4252} |
| `memoryTuning` | {'bool': 4252} |
| `memoryWatchPssKb` | {'int': 4252} |
| `picomPssKb` | {'int': 4252} |
| `playwrightServerPssKb` | {'int': 4252} |
| `playwrightWorkerPssKb` | {'int': 4252} |
| `sandHostPssKb` | {'int': 4252} |
| `sessionSyncPssKb` | {'int': 4252} |
| `storeFusePssKb` | {'int': 4252} |
| `supervisorPssKb` | {'int': 4252} |
| `systemdJournaldPssKb` | {'int': 4252} |
| `systemdOtherPssKb` | {'int': 4252} |
| `trustAnchorsPssKb` | {'int': 4252} |
| `uaGovernorPssKb` | {'int': 4252} |
| `unrecognizedNodeProcesses` | {'int': 4252} |
| `unrecognizedNodePssKb` | {'int': 4252} |
| `unrecognizedOtherPssKb` | {'int': 4252} |
| `webBotAuthPssKb` | {'int': 4252} |
| `websockifyPssKb` | {'int': 4252} |
| `windowRouterPssKb` | {'int': 4252} |
| `x11vncPssKb` | {'int': 4252} |
| `xfcePanelPssKb` | {'int': 4252} |
| `xfwm4PssKb` | {'int': 4252} |
| `xvfbPssKb` | {'int': 4252} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 908} |
| `kind` | {'str': 908} |
| `source` | {'str': 908} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4252 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
