# sandbox_telemetry_parse — 2027-01-01 06:26:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5797663 lines=8278
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3740 |
| `process_role_sample` | 3740 |
| `store_fuse_start` | 786 |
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
| `chromeBrowserPssKb` | {'int': 3740} |
| `chromeGpuPssKb` | {'int': 3740} |
| `chromeOtherPssKb` | {'int': 3740} |
| `chromeProcesses` | {'int': 3740} |
| `chromeProfiles` | {'int': 3740} |
| `chromeRendererMaxPssKb` | {'int': 3740} |
| `chromeRendererPssKb` | {'int': 3740} |
| `chromeRenderers` | {'int': 3740} |
| `chromeTabs` | {'int': 3740} |
| `chromeTabsProbedProfiles` | {'int': 3740} |
| `chromeUtilityPssKb` | {'int': 3740} |
| `desktopPssKb` | {'int': 3740} |
| `hostPssKb` | {'int': 3740} |
| `initMode` | {'str': 3740} |
| `kind` | {'str': 3740} |
| `memAvailableKb` | {'int': 3740} |
| `memTotalKb` | {'int': 3740} |
| `memoryTuning` | {'bool': 3740} |
| `otherPssKb` | {'int': 3740} |
| `processes` | {'int': 3740} |
| `pssFallbackProcesses` | {'int': 3740} |
| `pssShmemKb` | {'int': 3740} |
| `shmemKb` | {'int': 3740} |
| `systemdProcesses` | {'int': 3740} |
| `systemdPssKb` | {'int': 3740} |
| `tmpfsDevShmKb` | {'int': 3740} |
| `tmpfsOtherKb` | {'int': 3740} |
| `tmpfsRunKb` | {'int': 3740} |
| `tmpfsRunUserKb` | {'int': 3740} |
| `tmpfsTailnetKb` | {'int': 3740} |
| `tmpfsTotalUsedKb` | {'int': 3740} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3740} |
| `boundedLogPssKb` | {'int': 3740} |
| `boxNodeOtherPssKb` | {'int': 3740} |
| `boxSystemPssKb` | {'int': 3740} |
| `cookiePersistPssKb` | {'int': 3740} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3740} |
| `desktopOtherPssKb` | {'int': 3740} |
| `egressTunnelPssKb` | {'int': 3740} |
| `execDaemonPrimaryPssKb` | {'int': 3740} |
| `execDaemonWindowProcesses` | {'int': 3740} |
| `execDaemonWindowPssKb` | {'int': 3740} |
| `exitWatchPssKb` | {'int': 3740} |
| `kind` | {'str': 3740} |
| `memoryTuning` | {'bool': 3740} |
| `memoryWatchPssKb` | {'int': 3740} |
| `picomPssKb` | {'int': 3740} |
| `playwrightServerPssKb` | {'int': 3740} |
| `playwrightWorkerPssKb` | {'int': 3740} |
| `sandHostPssKb` | {'int': 3740} |
| `sessionSyncPssKb` | {'int': 3740} |
| `storeFusePssKb` | {'int': 3740} |
| `supervisorPssKb` | {'int': 3740} |
| `systemdJournaldPssKb` | {'int': 3740} |
| `systemdOtherPssKb` | {'int': 3740} |
| `trustAnchorsPssKb` | {'int': 3740} |
| `uaGovernorPssKb` | {'int': 3740} |
| `unrecognizedNodeProcesses` | {'int': 3740} |
| `unrecognizedNodePssKb` | {'int': 3740} |
| `unrecognizedOtherPssKb` | {'int': 3740} |
| `webBotAuthPssKb` | {'int': 3740} |
| `websockifyPssKb` | {'int': 3740} |
| `windowRouterPssKb` | {'int': 3740} |
| `x11vncPssKb` | {'int': 3740} |
| `xfcePanelPssKb` | {'int': 3740} |
| `xfwm4PssKb` | {'int': 3740} |
| `xvfbPssKb` | {'int': 3740} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 786} |
| `kind` | {'str': 786} |
| `source` | {'str': 786} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3740 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
