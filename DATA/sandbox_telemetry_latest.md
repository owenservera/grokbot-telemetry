# sandbox_telemetry_parse — 2026-12-31 15:08:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4822777 lines=6868
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3112 |
| `process_role_sample` | 3112 |
| `store_fuse_start` | 632 |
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
| `chromeBrowserPssKb` | {'int': 3112} |
| `chromeGpuPssKb` | {'int': 3112} |
| `chromeOtherPssKb` | {'int': 3112} |
| `chromeProcesses` | {'int': 3112} |
| `chromeProfiles` | {'int': 3112} |
| `chromeRendererMaxPssKb` | {'int': 3112} |
| `chromeRendererPssKb` | {'int': 3112} |
| `chromeRenderers` | {'int': 3112} |
| `chromeTabs` | {'int': 3112} |
| `chromeTabsProbedProfiles` | {'int': 3112} |
| `chromeUtilityPssKb` | {'int': 3112} |
| `desktopPssKb` | {'int': 3112} |
| `hostPssKb` | {'int': 3112} |
| `initMode` | {'str': 3112} |
| `kind` | {'str': 3112} |
| `memAvailableKb` | {'int': 3112} |
| `memTotalKb` | {'int': 3112} |
| `memoryTuning` | {'bool': 3112} |
| `otherPssKb` | {'int': 3112} |
| `processes` | {'int': 3112} |
| `pssFallbackProcesses` | {'int': 3112} |
| `pssShmemKb` | {'int': 3112} |
| `shmemKb` | {'int': 3112} |
| `systemdProcesses` | {'int': 3112} |
| `systemdPssKb` | {'int': 3112} |
| `tmpfsDevShmKb` | {'int': 3112} |
| `tmpfsOtherKb` | {'int': 3112} |
| `tmpfsRunKb` | {'int': 3112} |
| `tmpfsRunUserKb` | {'int': 3112} |
| `tmpfsTailnetKb` | {'int': 3112} |
| `tmpfsTotalUsedKb` | {'int': 3112} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3112} |
| `boundedLogPssKb` | {'int': 3112} |
| `boxNodeOtherPssKb` | {'int': 3112} |
| `boxSystemPssKb` | {'int': 3112} |
| `cookiePersistPssKb` | {'int': 3112} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3112} |
| `desktopOtherPssKb` | {'int': 3112} |
| `egressTunnelPssKb` | {'int': 3112} |
| `execDaemonPrimaryPssKb` | {'int': 3112} |
| `execDaemonWindowProcesses` | {'int': 3112} |
| `execDaemonWindowPssKb` | {'int': 3112} |
| `exitWatchPssKb` | {'int': 3112} |
| `kind` | {'str': 3112} |
| `memoryTuning` | {'bool': 3112} |
| `memoryWatchPssKb` | {'int': 3112} |
| `picomPssKb` | {'int': 3112} |
| `playwrightServerPssKb` | {'int': 3112} |
| `playwrightWorkerPssKb` | {'int': 3112} |
| `sandHostPssKb` | {'int': 3112} |
| `sessionSyncPssKb` | {'int': 3112} |
| `storeFusePssKb` | {'int': 3112} |
| `supervisorPssKb` | {'int': 3112} |
| `systemdJournaldPssKb` | {'int': 3112} |
| `systemdOtherPssKb` | {'int': 3112} |
| `trustAnchorsPssKb` | {'int': 3112} |
| `uaGovernorPssKb` | {'int': 3112} |
| `unrecognizedNodeProcesses` | {'int': 3112} |
| `unrecognizedNodePssKb` | {'int': 3112} |
| `unrecognizedOtherPssKb` | {'int': 3112} |
| `webBotAuthPssKb` | {'int': 3112} |
| `websockifyPssKb` | {'int': 3112} |
| `windowRouterPssKb` | {'int': 3112} |
| `x11vncPssKb` | {'int': 3112} |
| `xfcePanelPssKb` | {'int': 3112} |
| `xfwm4PssKb` | {'int': 3112} |
| `xvfbPssKb` | {'int': 3112} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 632} |
| `kind` | {'str': 632} |
| `source` | {'str': 632} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3112 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
