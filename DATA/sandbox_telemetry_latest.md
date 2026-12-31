# sandbox_telemetry_parse — 2026-12-31 20:23:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5144437 lines=7337
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3319 |
| `process_role_sample` | 3319 |
| `store_fuse_start` | 687 |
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
| `chromeBrowserPssKb` | {'int': 3319} |
| `chromeGpuPssKb` | {'int': 3319} |
| `chromeOtherPssKb` | {'int': 3319} |
| `chromeProcesses` | {'int': 3319} |
| `chromeProfiles` | {'int': 3319} |
| `chromeRendererMaxPssKb` | {'int': 3319} |
| `chromeRendererPssKb` | {'int': 3319} |
| `chromeRenderers` | {'int': 3319} |
| `chromeTabs` | {'int': 3319} |
| `chromeTabsProbedProfiles` | {'int': 3319} |
| `chromeUtilityPssKb` | {'int': 3319} |
| `desktopPssKb` | {'int': 3319} |
| `hostPssKb` | {'int': 3319} |
| `initMode` | {'str': 3319} |
| `kind` | {'str': 3319} |
| `memAvailableKb` | {'int': 3319} |
| `memTotalKb` | {'int': 3319} |
| `memoryTuning` | {'bool': 3319} |
| `otherPssKb` | {'int': 3319} |
| `processes` | {'int': 3319} |
| `pssFallbackProcesses` | {'int': 3319} |
| `pssShmemKb` | {'int': 3319} |
| `shmemKb` | {'int': 3319} |
| `systemdProcesses` | {'int': 3319} |
| `systemdPssKb` | {'int': 3319} |
| `tmpfsDevShmKb` | {'int': 3319} |
| `tmpfsOtherKb` | {'int': 3319} |
| `tmpfsRunKb` | {'int': 3319} |
| `tmpfsRunUserKb` | {'int': 3319} |
| `tmpfsTailnetKb` | {'int': 3319} |
| `tmpfsTotalUsedKb` | {'int': 3319} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3319} |
| `boundedLogPssKb` | {'int': 3319} |
| `boxNodeOtherPssKb` | {'int': 3319} |
| `boxSystemPssKb` | {'int': 3319} |
| `cookiePersistPssKb` | {'int': 3319} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3319} |
| `desktopOtherPssKb` | {'int': 3319} |
| `egressTunnelPssKb` | {'int': 3319} |
| `execDaemonPrimaryPssKb` | {'int': 3319} |
| `execDaemonWindowProcesses` | {'int': 3319} |
| `execDaemonWindowPssKb` | {'int': 3319} |
| `exitWatchPssKb` | {'int': 3319} |
| `kind` | {'str': 3319} |
| `memoryTuning` | {'bool': 3319} |
| `memoryWatchPssKb` | {'int': 3319} |
| `picomPssKb` | {'int': 3319} |
| `playwrightServerPssKb` | {'int': 3319} |
| `playwrightWorkerPssKb` | {'int': 3319} |
| `sandHostPssKb` | {'int': 3319} |
| `sessionSyncPssKb` | {'int': 3319} |
| `storeFusePssKb` | {'int': 3319} |
| `supervisorPssKb` | {'int': 3319} |
| `systemdJournaldPssKb` | {'int': 3319} |
| `systemdOtherPssKb` | {'int': 3319} |
| `trustAnchorsPssKb` | {'int': 3319} |
| `uaGovernorPssKb` | {'int': 3319} |
| `unrecognizedNodeProcesses` | {'int': 3319} |
| `unrecognizedNodePssKb` | {'int': 3319} |
| `unrecognizedOtherPssKb` | {'int': 3319} |
| `webBotAuthPssKb` | {'int': 3319} |
| `websockifyPssKb` | {'int': 3319} |
| `windowRouterPssKb` | {'int': 3319} |
| `x11vncPssKb` | {'int': 3319} |
| `xfcePanelPssKb` | {'int': 3319} |
| `xfwm4PssKb` | {'int': 3319} |
| `xvfbPssKb` | {'int': 3319} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 687} |
| `kind` | {'str': 687} |
| `source` | {'str': 687} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3319 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
