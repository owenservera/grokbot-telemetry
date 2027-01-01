# sandbox_telemetry_parse — 2027-01-01 03:18:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5592671 lines=7981
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3608 |
| `process_role_sample` | 3608 |
| `store_fuse_start` | 753 |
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
| `chromeBrowserPssKb` | {'int': 3608} |
| `chromeGpuPssKb` | {'int': 3608} |
| `chromeOtherPssKb` | {'int': 3608} |
| `chromeProcesses` | {'int': 3608} |
| `chromeProfiles` | {'int': 3608} |
| `chromeRendererMaxPssKb` | {'int': 3608} |
| `chromeRendererPssKb` | {'int': 3608} |
| `chromeRenderers` | {'int': 3608} |
| `chromeTabs` | {'int': 3608} |
| `chromeTabsProbedProfiles` | {'int': 3608} |
| `chromeUtilityPssKb` | {'int': 3608} |
| `desktopPssKb` | {'int': 3608} |
| `hostPssKb` | {'int': 3608} |
| `initMode` | {'str': 3608} |
| `kind` | {'str': 3608} |
| `memAvailableKb` | {'int': 3608} |
| `memTotalKb` | {'int': 3608} |
| `memoryTuning` | {'bool': 3608} |
| `otherPssKb` | {'int': 3608} |
| `processes` | {'int': 3608} |
| `pssFallbackProcesses` | {'int': 3608} |
| `pssShmemKb` | {'int': 3608} |
| `shmemKb` | {'int': 3608} |
| `systemdProcesses` | {'int': 3608} |
| `systemdPssKb` | {'int': 3608} |
| `tmpfsDevShmKb` | {'int': 3608} |
| `tmpfsOtherKb` | {'int': 3608} |
| `tmpfsRunKb` | {'int': 3608} |
| `tmpfsRunUserKb` | {'int': 3608} |
| `tmpfsTailnetKb` | {'int': 3608} |
| `tmpfsTotalUsedKb` | {'int': 3608} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3608} |
| `boundedLogPssKb` | {'int': 3608} |
| `boxNodeOtherPssKb` | {'int': 3608} |
| `boxSystemPssKb` | {'int': 3608} |
| `cookiePersistPssKb` | {'int': 3608} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3608} |
| `desktopOtherPssKb` | {'int': 3608} |
| `egressTunnelPssKb` | {'int': 3608} |
| `execDaemonPrimaryPssKb` | {'int': 3608} |
| `execDaemonWindowProcesses` | {'int': 3608} |
| `execDaemonWindowPssKb` | {'int': 3608} |
| `exitWatchPssKb` | {'int': 3608} |
| `kind` | {'str': 3608} |
| `memoryTuning` | {'bool': 3608} |
| `memoryWatchPssKb` | {'int': 3608} |
| `picomPssKb` | {'int': 3608} |
| `playwrightServerPssKb` | {'int': 3608} |
| `playwrightWorkerPssKb` | {'int': 3608} |
| `sandHostPssKb` | {'int': 3608} |
| `sessionSyncPssKb` | {'int': 3608} |
| `storeFusePssKb` | {'int': 3608} |
| `supervisorPssKb` | {'int': 3608} |
| `systemdJournaldPssKb` | {'int': 3608} |
| `systemdOtherPssKb` | {'int': 3608} |
| `trustAnchorsPssKb` | {'int': 3608} |
| `uaGovernorPssKb` | {'int': 3608} |
| `unrecognizedNodeProcesses` | {'int': 3608} |
| `unrecognizedNodePssKb` | {'int': 3608} |
| `unrecognizedOtherPssKb` | {'int': 3608} |
| `webBotAuthPssKb` | {'int': 3608} |
| `websockifyPssKb` | {'int': 3608} |
| `windowRouterPssKb` | {'int': 3608} |
| `x11vncPssKb` | {'int': 3608} |
| `xfcePanelPssKb` | {'int': 3608} |
| `xfwm4PssKb` | {'int': 3608} |
| `xvfbPssKb` | {'int': 3608} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 753} |
| `kind` | {'str': 753} |
| `source` | {'str': 753} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3608 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
