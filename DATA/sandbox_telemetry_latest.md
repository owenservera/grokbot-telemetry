# sandbox_telemetry_parse — 2026-12-31 06:54:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4295144 lines=6108
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2772 |
| `process_role_sample` | 2772 |
| `store_fuse_start` | 552 |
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
| `chromeBrowserPssKb` | {'int': 2772} |
| `chromeGpuPssKb` | {'int': 2772} |
| `chromeOtherPssKb` | {'int': 2772} |
| `chromeProcesses` | {'int': 2772} |
| `chromeProfiles` | {'int': 2772} |
| `chromeRendererMaxPssKb` | {'int': 2772} |
| `chromeRendererPssKb` | {'int': 2772} |
| `chromeRenderers` | {'int': 2772} |
| `chromeTabs` | {'int': 2772} |
| `chromeTabsProbedProfiles` | {'int': 2772} |
| `chromeUtilityPssKb` | {'int': 2772} |
| `desktopPssKb` | {'int': 2772} |
| `hostPssKb` | {'int': 2772} |
| `initMode` | {'str': 2772} |
| `kind` | {'str': 2772} |
| `memAvailableKb` | {'int': 2772} |
| `memTotalKb` | {'int': 2772} |
| `memoryTuning` | {'bool': 2772} |
| `otherPssKb` | {'int': 2772} |
| `processes` | {'int': 2772} |
| `pssFallbackProcesses` | {'int': 2772} |
| `pssShmemKb` | {'int': 2772} |
| `shmemKb` | {'int': 2772} |
| `systemdProcesses` | {'int': 2772} |
| `systemdPssKb` | {'int': 2772} |
| `tmpfsDevShmKb` | {'int': 2772} |
| `tmpfsOtherKb` | {'int': 2772} |
| `tmpfsRunKb` | {'int': 2772} |
| `tmpfsRunUserKb` | {'int': 2772} |
| `tmpfsTailnetKb` | {'int': 2772} |
| `tmpfsTotalUsedKb` | {'int': 2772} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2772} |
| `boundedLogPssKb` | {'int': 2772} |
| `boxNodeOtherPssKb` | {'int': 2772} |
| `boxSystemPssKb` | {'int': 2772} |
| `cookiePersistPssKb` | {'int': 2772} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2772} |
| `desktopOtherPssKb` | {'int': 2772} |
| `egressTunnelPssKb` | {'int': 2772} |
| `execDaemonPrimaryPssKb` | {'int': 2772} |
| `execDaemonWindowProcesses` | {'int': 2772} |
| `execDaemonWindowPssKb` | {'int': 2772} |
| `exitWatchPssKb` | {'int': 2772} |
| `kind` | {'str': 2772} |
| `memoryTuning` | {'bool': 2772} |
| `memoryWatchPssKb` | {'int': 2772} |
| `picomPssKb` | {'int': 2772} |
| `playwrightServerPssKb` | {'int': 2772} |
| `playwrightWorkerPssKb` | {'int': 2772} |
| `sandHostPssKb` | {'int': 2772} |
| `sessionSyncPssKb` | {'int': 2772} |
| `storeFusePssKb` | {'int': 2772} |
| `supervisorPssKb` | {'int': 2772} |
| `systemdJournaldPssKb` | {'int': 2772} |
| `systemdOtherPssKb` | {'int': 2772} |
| `trustAnchorsPssKb` | {'int': 2772} |
| `uaGovernorPssKb` | {'int': 2772} |
| `unrecognizedNodeProcesses` | {'int': 2772} |
| `unrecognizedNodePssKb` | {'int': 2772} |
| `unrecognizedOtherPssKb` | {'int': 2772} |
| `webBotAuthPssKb` | {'int': 2772} |
| `websockifyPssKb` | {'int': 2772} |
| `windowRouterPssKb` | {'int': 2772} |
| `x11vncPssKb` | {'int': 2772} |
| `xfcePanelPssKb` | {'int': 2772} |
| `xfwm4PssKb` | {'int': 2772} |
| `xvfbPssKb` | {'int': 2772} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 552} |
| `kind` | {'str': 552} |
| `source` | {'str': 552} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2772 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
