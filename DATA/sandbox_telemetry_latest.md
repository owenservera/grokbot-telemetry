# sandbox_telemetry_parse — 2026-12-29 19:26:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1953833 lines=2779
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1261 |
| `process_role_sample` | 1261 |
| `store_fuse_start` | 249 |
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
| `chromeBrowserPssKb` | {'int': 1261} |
| `chromeGpuPssKb` | {'int': 1261} |
| `chromeOtherPssKb` | {'int': 1261} |
| `chromeProcesses` | {'int': 1261} |
| `chromeProfiles` | {'int': 1261} |
| `chromeRendererMaxPssKb` | {'int': 1261} |
| `chromeRendererPssKb` | {'int': 1261} |
| `chromeRenderers` | {'int': 1261} |
| `chromeTabs` | {'int': 1261} |
| `chromeTabsProbedProfiles` | {'int': 1261} |
| `chromeUtilityPssKb` | {'int': 1261} |
| `desktopPssKb` | {'int': 1261} |
| `hostPssKb` | {'int': 1261} |
| `initMode` | {'str': 1261} |
| `kind` | {'str': 1261} |
| `memAvailableKb` | {'int': 1261} |
| `memTotalKb` | {'int': 1261} |
| `memoryTuning` | {'bool': 1261} |
| `otherPssKb` | {'int': 1261} |
| `processes` | {'int': 1261} |
| `pssFallbackProcesses` | {'int': 1261} |
| `pssShmemKb` | {'int': 1261} |
| `shmemKb` | {'int': 1261} |
| `systemdProcesses` | {'int': 1261} |
| `systemdPssKb` | {'int': 1261} |
| `tmpfsDevShmKb` | {'int': 1261} |
| `tmpfsOtherKb` | {'int': 1261} |
| `tmpfsRunKb` | {'int': 1261} |
| `tmpfsRunUserKb` | {'int': 1261} |
| `tmpfsTailnetKb` | {'int': 1261} |
| `tmpfsTotalUsedKb` | {'int': 1261} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1261} |
| `boundedLogPssKb` | {'int': 1261} |
| `boxNodeOtherPssKb` | {'int': 1261} |
| `boxSystemPssKb` | {'int': 1261} |
| `cookiePersistPssKb` | {'int': 1261} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1261} |
| `desktopOtherPssKb` | {'int': 1261} |
| `egressTunnelPssKb` | {'int': 1261} |
| `execDaemonPrimaryPssKb` | {'int': 1261} |
| `execDaemonWindowProcesses` | {'int': 1261} |
| `execDaemonWindowPssKb` | {'int': 1261} |
| `exitWatchPssKb` | {'int': 1261} |
| `kind` | {'str': 1261} |
| `memoryTuning` | {'bool': 1261} |
| `memoryWatchPssKb` | {'int': 1261} |
| `picomPssKb` | {'int': 1261} |
| `playwrightServerPssKb` | {'int': 1261} |
| `playwrightWorkerPssKb` | {'int': 1261} |
| `sandHostPssKb` | {'int': 1261} |
| `sessionSyncPssKb` | {'int': 1261} |
| `storeFusePssKb` | {'int': 1261} |
| `supervisorPssKb` | {'int': 1261} |
| `systemdJournaldPssKb` | {'int': 1261} |
| `systemdOtherPssKb` | {'int': 1261} |
| `trustAnchorsPssKb` | {'int': 1261} |
| `uaGovernorPssKb` | {'int': 1261} |
| `unrecognizedNodeProcesses` | {'int': 1261} |
| `unrecognizedNodePssKb` | {'int': 1261} |
| `unrecognizedOtherPssKb` | {'int': 1261} |
| `webBotAuthPssKb` | {'int': 1261} |
| `websockifyPssKb` | {'int': 1261} |
| `windowRouterPssKb` | {'int': 1261} |
| `x11vncPssKb` | {'int': 1261} |
| `xfcePanelPssKb` | {'int': 1261} |
| `xfwm4PssKb` | {'int': 1261} |
| `xvfbPssKb` | {'int': 1261} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 249} |
| `kind` | {'str': 249} |
| `source` | {'str': 249} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1261 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
