# sandbox_telemetry_parse — 2026-12-31 12:06:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4634671 lines=6593
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2991 |
| `process_role_sample` | 2991 |
| `store_fuse_start` | 599 |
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
| `chromeBrowserPssKb` | {'int': 2991} |
| `chromeGpuPssKb` | {'int': 2991} |
| `chromeOtherPssKb` | {'int': 2991} |
| `chromeProcesses` | {'int': 2991} |
| `chromeProfiles` | {'int': 2991} |
| `chromeRendererMaxPssKb` | {'int': 2991} |
| `chromeRendererPssKb` | {'int': 2991} |
| `chromeRenderers` | {'int': 2991} |
| `chromeTabs` | {'int': 2991} |
| `chromeTabsProbedProfiles` | {'int': 2991} |
| `chromeUtilityPssKb` | {'int': 2991} |
| `desktopPssKb` | {'int': 2991} |
| `hostPssKb` | {'int': 2991} |
| `initMode` | {'str': 2991} |
| `kind` | {'str': 2991} |
| `memAvailableKb` | {'int': 2991} |
| `memTotalKb` | {'int': 2991} |
| `memoryTuning` | {'bool': 2991} |
| `otherPssKb` | {'int': 2991} |
| `processes` | {'int': 2991} |
| `pssFallbackProcesses` | {'int': 2991} |
| `pssShmemKb` | {'int': 2991} |
| `shmemKb` | {'int': 2991} |
| `systemdProcesses` | {'int': 2991} |
| `systemdPssKb` | {'int': 2991} |
| `tmpfsDevShmKb` | {'int': 2991} |
| `tmpfsOtherKb` | {'int': 2991} |
| `tmpfsRunKb` | {'int': 2991} |
| `tmpfsRunUserKb` | {'int': 2991} |
| `tmpfsTailnetKb` | {'int': 2991} |
| `tmpfsTotalUsedKb` | {'int': 2991} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2991} |
| `boundedLogPssKb` | {'int': 2991} |
| `boxNodeOtherPssKb` | {'int': 2991} |
| `boxSystemPssKb` | {'int': 2991} |
| `cookiePersistPssKb` | {'int': 2991} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2991} |
| `desktopOtherPssKb` | {'int': 2991} |
| `egressTunnelPssKb` | {'int': 2991} |
| `execDaemonPrimaryPssKb` | {'int': 2991} |
| `execDaemonWindowProcesses` | {'int': 2991} |
| `execDaemonWindowPssKb` | {'int': 2991} |
| `exitWatchPssKb` | {'int': 2991} |
| `kind` | {'str': 2991} |
| `memoryTuning` | {'bool': 2991} |
| `memoryWatchPssKb` | {'int': 2991} |
| `picomPssKb` | {'int': 2991} |
| `playwrightServerPssKb` | {'int': 2991} |
| `playwrightWorkerPssKb` | {'int': 2991} |
| `sandHostPssKb` | {'int': 2991} |
| `sessionSyncPssKb` | {'int': 2991} |
| `storeFusePssKb` | {'int': 2991} |
| `supervisorPssKb` | {'int': 2991} |
| `systemdJournaldPssKb` | {'int': 2991} |
| `systemdOtherPssKb` | {'int': 2991} |
| `trustAnchorsPssKb` | {'int': 2991} |
| `uaGovernorPssKb` | {'int': 2991} |
| `unrecognizedNodeProcesses` | {'int': 2991} |
| `unrecognizedNodePssKb` | {'int': 2991} |
| `unrecognizedOtherPssKb` | {'int': 2991} |
| `webBotAuthPssKb` | {'int': 2991} |
| `websockifyPssKb` | {'int': 2991} |
| `windowRouterPssKb` | {'int': 2991} |
| `x11vncPssKb` | {'int': 2991} |
| `xfcePanelPssKb` | {'int': 2991} |
| `xfwm4PssKb` | {'int': 2991} |
| `xvfbPssKb` | {'int': 2991} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 599} |
| `kind` | {'str': 599} |
| `source` | {'str': 599} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2991 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
