# sandbox_telemetry_parse — 2026-12-29 16:51:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1776075 lines=2532
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1146 |
| `process_role_sample` | 1146 |
| `store_fuse_start` | 232 |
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
| `chromeBrowserPssKb` | {'int': 1146} |
| `chromeGpuPssKb` | {'int': 1146} |
| `chromeOtherPssKb` | {'int': 1146} |
| `chromeProcesses` | {'int': 1146} |
| `chromeProfiles` | {'int': 1146} |
| `chromeRendererMaxPssKb` | {'int': 1146} |
| `chromeRendererPssKb` | {'int': 1146} |
| `chromeRenderers` | {'int': 1146} |
| `chromeTabs` | {'int': 1146} |
| `chromeTabsProbedProfiles` | {'int': 1146} |
| `chromeUtilityPssKb` | {'int': 1146} |
| `desktopPssKb` | {'int': 1146} |
| `hostPssKb` | {'int': 1146} |
| `initMode` | {'str': 1146} |
| `kind` | {'str': 1146} |
| `memAvailableKb` | {'int': 1146} |
| `memTotalKb` | {'int': 1146} |
| `memoryTuning` | {'bool': 1146} |
| `otherPssKb` | {'int': 1146} |
| `processes` | {'int': 1146} |
| `pssFallbackProcesses` | {'int': 1146} |
| `pssShmemKb` | {'int': 1146} |
| `shmemKb` | {'int': 1146} |
| `systemdProcesses` | {'int': 1146} |
| `systemdPssKb` | {'int': 1146} |
| `tmpfsDevShmKb` | {'int': 1146} |
| `tmpfsOtherKb` | {'int': 1146} |
| `tmpfsRunKb` | {'int': 1146} |
| `tmpfsRunUserKb` | {'int': 1146} |
| `tmpfsTailnetKb` | {'int': 1146} |
| `tmpfsTotalUsedKb` | {'int': 1146} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1146} |
| `boundedLogPssKb` | {'int': 1146} |
| `boxNodeOtherPssKb` | {'int': 1146} |
| `boxSystemPssKb` | {'int': 1146} |
| `cookiePersistPssKb` | {'int': 1146} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1146} |
| `desktopOtherPssKb` | {'int': 1146} |
| `egressTunnelPssKb` | {'int': 1146} |
| `execDaemonPrimaryPssKb` | {'int': 1146} |
| `execDaemonWindowProcesses` | {'int': 1146} |
| `execDaemonWindowPssKb` | {'int': 1146} |
| `exitWatchPssKb` | {'int': 1146} |
| `kind` | {'str': 1146} |
| `memoryTuning` | {'bool': 1146} |
| `memoryWatchPssKb` | {'int': 1146} |
| `picomPssKb` | {'int': 1146} |
| `playwrightServerPssKb` | {'int': 1146} |
| `playwrightWorkerPssKb` | {'int': 1146} |
| `sandHostPssKb` | {'int': 1146} |
| `sessionSyncPssKb` | {'int': 1146} |
| `storeFusePssKb` | {'int': 1146} |
| `supervisorPssKb` | {'int': 1146} |
| `systemdJournaldPssKb` | {'int': 1146} |
| `systemdOtherPssKb` | {'int': 1146} |
| `trustAnchorsPssKb` | {'int': 1146} |
| `uaGovernorPssKb` | {'int': 1146} |
| `unrecognizedNodeProcesses` | {'int': 1146} |
| `unrecognizedNodePssKb` | {'int': 1146} |
| `unrecognizedOtherPssKb` | {'int': 1146} |
| `webBotAuthPssKb` | {'int': 1146} |
| `websockifyPssKb` | {'int': 1146} |
| `windowRouterPssKb` | {'int': 1146} |
| `x11vncPssKb` | {'int': 1146} |
| `xfcePanelPssKb` | {'int': 1146} |
| `xfwm4PssKb` | {'int': 1146} |
| `xvfbPssKb` | {'int': 1146} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 232} |
| `kind` | {'str': 232} |
| `source` | {'str': 232} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1146 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
