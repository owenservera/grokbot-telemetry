# sandbox_telemetry_parse — 2026-12-29 05:17:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1020300 lines=1457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 658 |
| `process_role_sample` | 658 |
| `store_fuse_start` | 133 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 658} |
| `chromeGpuPssKb` | {'int': 658} |
| `chromeOtherPssKb` | {'int': 658} |
| `chromeProcesses` | {'int': 658} |
| `chromeProfiles` | {'int': 658} |
| `chromeRendererMaxPssKb` | {'int': 658} |
| `chromeRendererPssKb` | {'int': 658} |
| `chromeRenderers` | {'int': 658} |
| `chromeTabs` | {'int': 658} |
| `chromeTabsProbedProfiles` | {'int': 658} |
| `chromeUtilityPssKb` | {'int': 658} |
| `desktopPssKb` | {'int': 658} |
| `hostPssKb` | {'int': 658} |
| `initMode` | {'str': 658} |
| `kind` | {'str': 658} |
| `memAvailableKb` | {'int': 658} |
| `memTotalKb` | {'int': 658} |
| `memoryTuning` | {'bool': 658} |
| `otherPssKb` | {'int': 658} |
| `processes` | {'int': 658} |
| `pssFallbackProcesses` | {'int': 658} |
| `pssShmemKb` | {'int': 658} |
| `shmemKb` | {'int': 658} |
| `systemdProcesses` | {'int': 658} |
| `systemdPssKb` | {'int': 658} |
| `tmpfsDevShmKb` | {'int': 658} |
| `tmpfsOtherKb` | {'int': 658} |
| `tmpfsRunKb` | {'int': 658} |
| `tmpfsRunUserKb` | {'int': 658} |
| `tmpfsTailnetKb` | {'int': 658} |
| `tmpfsTotalUsedKb` | {'int': 658} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 658} |
| `boundedLogPssKb` | {'int': 658} |
| `boxNodeOtherPssKb` | {'int': 658} |
| `boxSystemPssKb` | {'int': 658} |
| `cookiePersistPssKb` | {'int': 658} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 658} |
| `desktopOtherPssKb` | {'int': 658} |
| `egressTunnelPssKb` | {'int': 658} |
| `execDaemonPrimaryPssKb` | {'int': 658} |
| `execDaemonWindowProcesses` | {'int': 658} |
| `execDaemonWindowPssKb` | {'int': 658} |
| `exitWatchPssKb` | {'int': 658} |
| `kind` | {'str': 658} |
| `memoryTuning` | {'bool': 658} |
| `memoryWatchPssKb` | {'int': 658} |
| `picomPssKb` | {'int': 658} |
| `playwrightServerPssKb` | {'int': 658} |
| `playwrightWorkerPssKb` | {'int': 658} |
| `sandHostPssKb` | {'int': 658} |
| `sessionSyncPssKb` | {'int': 658} |
| `storeFusePssKb` | {'int': 658} |
| `supervisorPssKb` | {'int': 658} |
| `systemdJournaldPssKb` | {'int': 658} |
| `systemdOtherPssKb` | {'int': 658} |
| `trustAnchorsPssKb` | {'int': 658} |
| `uaGovernorPssKb` | {'int': 658} |
| `unrecognizedNodeProcesses` | {'int': 658} |
| `unrecognizedNodePssKb` | {'int': 658} |
| `unrecognizedOtherPssKb` | {'int': 658} |
| `webBotAuthPssKb` | {'int': 658} |
| `websockifyPssKb` | {'int': 658} |
| `windowRouterPssKb` | {'int': 658} |
| `x11vncPssKb` | {'int': 658} |
| `xfcePanelPssKb` | {'int': 658} |
| `xfwm4PssKb` | {'int': 658} |
| `xvfbPssKb` | {'int': 658} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 133} |
| `kind` | {'str': 133} |
| `source` | {'str': 133} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=658 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
