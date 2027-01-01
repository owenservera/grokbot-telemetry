# sandbox_telemetry_parse — 2027-01-01 15:14:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6351775 lines=9078
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4097 |
| `process_role_sample` | 4097 |
| `store_fuse_start` | 872 |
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
| `chromeBrowserPssKb` | {'int': 4097} |
| `chromeGpuPssKb` | {'int': 4097} |
| `chromeOtherPssKb` | {'int': 4097} |
| `chromeProcesses` | {'int': 4097} |
| `chromeProfiles` | {'int': 4097} |
| `chromeRendererMaxPssKb` | {'int': 4097} |
| `chromeRendererPssKb` | {'int': 4097} |
| `chromeRenderers` | {'int': 4097} |
| `chromeTabs` | {'int': 4097} |
| `chromeTabsProbedProfiles` | {'int': 4097} |
| `chromeUtilityPssKb` | {'int': 4097} |
| `desktopPssKb` | {'int': 4097} |
| `hostPssKb` | {'int': 4097} |
| `initMode` | {'str': 4097} |
| `kind` | {'str': 4097} |
| `memAvailableKb` | {'int': 4097} |
| `memTotalKb` | {'int': 4097} |
| `memoryTuning` | {'bool': 4097} |
| `otherPssKb` | {'int': 4097} |
| `processes` | {'int': 4097} |
| `pssFallbackProcesses` | {'int': 4097} |
| `pssShmemKb` | {'int': 4097} |
| `shmemKb` | {'int': 4097} |
| `systemdProcesses` | {'int': 4097} |
| `systemdPssKb` | {'int': 4097} |
| `tmpfsDevShmKb` | {'int': 4097} |
| `tmpfsOtherKb` | {'int': 4097} |
| `tmpfsRunKb` | {'int': 4097} |
| `tmpfsRunUserKb` | {'int': 4097} |
| `tmpfsTailnetKb` | {'int': 4097} |
| `tmpfsTotalUsedKb` | {'int': 4097} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4097} |
| `boundedLogPssKb` | {'int': 4097} |
| `boxNodeOtherPssKb` | {'int': 4097} |
| `boxSystemPssKb` | {'int': 4097} |
| `cookiePersistPssKb` | {'int': 4097} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4097} |
| `desktopOtherPssKb` | {'int': 4097} |
| `egressTunnelPssKb` | {'int': 4097} |
| `execDaemonPrimaryPssKb` | {'int': 4097} |
| `execDaemonWindowProcesses` | {'int': 4097} |
| `execDaemonWindowPssKb` | {'int': 4097} |
| `exitWatchPssKb` | {'int': 4097} |
| `kind` | {'str': 4097} |
| `memoryTuning` | {'bool': 4097} |
| `memoryWatchPssKb` | {'int': 4097} |
| `picomPssKb` | {'int': 4097} |
| `playwrightServerPssKb` | {'int': 4097} |
| `playwrightWorkerPssKb` | {'int': 4097} |
| `sandHostPssKb` | {'int': 4097} |
| `sessionSyncPssKb` | {'int': 4097} |
| `storeFusePssKb` | {'int': 4097} |
| `supervisorPssKb` | {'int': 4097} |
| `systemdJournaldPssKb` | {'int': 4097} |
| `systemdOtherPssKb` | {'int': 4097} |
| `trustAnchorsPssKb` | {'int': 4097} |
| `uaGovernorPssKb` | {'int': 4097} |
| `unrecognizedNodeProcesses` | {'int': 4097} |
| `unrecognizedNodePssKb` | {'int': 4097} |
| `unrecognizedOtherPssKb` | {'int': 4097} |
| `webBotAuthPssKb` | {'int': 4097} |
| `websockifyPssKb` | {'int': 4097} |
| `windowRouterPssKb` | {'int': 4097} |
| `x11vncPssKb` | {'int': 4097} |
| `xfcePanelPssKb` | {'int': 4097} |
| `xfwm4PssKb` | {'int': 4097} |
| `xvfbPssKb` | {'int': 4097} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 872} |
| `kind` | {'str': 872} |
| `source` | {'str': 872} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4097 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
