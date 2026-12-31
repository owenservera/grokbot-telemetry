# sandbox_telemetry_parse — 2026-12-31 12:39:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4667411 lines=6642
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3012 |
| `process_role_sample` | 3012 |
| `store_fuse_start` | 606 |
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
| `chromeBrowserPssKb` | {'int': 3012} |
| `chromeGpuPssKb` | {'int': 3012} |
| `chromeOtherPssKb` | {'int': 3012} |
| `chromeProcesses` | {'int': 3012} |
| `chromeProfiles` | {'int': 3012} |
| `chromeRendererMaxPssKb` | {'int': 3012} |
| `chromeRendererPssKb` | {'int': 3012} |
| `chromeRenderers` | {'int': 3012} |
| `chromeTabs` | {'int': 3012} |
| `chromeTabsProbedProfiles` | {'int': 3012} |
| `chromeUtilityPssKb` | {'int': 3012} |
| `desktopPssKb` | {'int': 3012} |
| `hostPssKb` | {'int': 3012} |
| `initMode` | {'str': 3012} |
| `kind` | {'str': 3012} |
| `memAvailableKb` | {'int': 3012} |
| `memTotalKb` | {'int': 3012} |
| `memoryTuning` | {'bool': 3012} |
| `otherPssKb` | {'int': 3012} |
| `processes` | {'int': 3012} |
| `pssFallbackProcesses` | {'int': 3012} |
| `pssShmemKb` | {'int': 3012} |
| `shmemKb` | {'int': 3012} |
| `systemdProcesses` | {'int': 3012} |
| `systemdPssKb` | {'int': 3012} |
| `tmpfsDevShmKb` | {'int': 3012} |
| `tmpfsOtherKb` | {'int': 3012} |
| `tmpfsRunKb` | {'int': 3012} |
| `tmpfsRunUserKb` | {'int': 3012} |
| `tmpfsTailnetKb` | {'int': 3012} |
| `tmpfsTotalUsedKb` | {'int': 3012} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3012} |
| `boundedLogPssKb` | {'int': 3012} |
| `boxNodeOtherPssKb` | {'int': 3012} |
| `boxSystemPssKb` | {'int': 3012} |
| `cookiePersistPssKb` | {'int': 3012} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3012} |
| `desktopOtherPssKb` | {'int': 3012} |
| `egressTunnelPssKb` | {'int': 3012} |
| `execDaemonPrimaryPssKb` | {'int': 3012} |
| `execDaemonWindowProcesses` | {'int': 3012} |
| `execDaemonWindowPssKb` | {'int': 3012} |
| `exitWatchPssKb` | {'int': 3012} |
| `kind` | {'str': 3012} |
| `memoryTuning` | {'bool': 3012} |
| `memoryWatchPssKb` | {'int': 3012} |
| `picomPssKb` | {'int': 3012} |
| `playwrightServerPssKb` | {'int': 3012} |
| `playwrightWorkerPssKb` | {'int': 3012} |
| `sandHostPssKb` | {'int': 3012} |
| `sessionSyncPssKb` | {'int': 3012} |
| `storeFusePssKb` | {'int': 3012} |
| `supervisorPssKb` | {'int': 3012} |
| `systemdJournaldPssKb` | {'int': 3012} |
| `systemdOtherPssKb` | {'int': 3012} |
| `trustAnchorsPssKb` | {'int': 3012} |
| `uaGovernorPssKb` | {'int': 3012} |
| `unrecognizedNodeProcesses` | {'int': 3012} |
| `unrecognizedNodePssKb` | {'int': 3012} |
| `unrecognizedOtherPssKb` | {'int': 3012} |
| `webBotAuthPssKb` | {'int': 3012} |
| `websockifyPssKb` | {'int': 3012} |
| `windowRouterPssKb` | {'int': 3012} |
| `x11vncPssKb` | {'int': 3012} |
| `xfcePanelPssKb` | {'int': 3012} |
| `xfwm4PssKb` | {'int': 3012} |
| `xvfbPssKb` | {'int': 3012} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 606} |
| `kind` | {'str': 606} |
| `source` | {'str': 606} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3012 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
