# sandbox_telemetry_parse — 2026-12-29 06:17:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1077861 lines=1542
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 695 |
| `process_role_sample` | 695 |
| `store_fuse_start` | 144 |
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
| `chromeBrowserPssKb` | {'int': 695} |
| `chromeGpuPssKb` | {'int': 695} |
| `chromeOtherPssKb` | {'int': 695} |
| `chromeProcesses` | {'int': 695} |
| `chromeProfiles` | {'int': 695} |
| `chromeRendererMaxPssKb` | {'int': 695} |
| `chromeRendererPssKb` | {'int': 695} |
| `chromeRenderers` | {'int': 695} |
| `chromeTabs` | {'int': 695} |
| `chromeTabsProbedProfiles` | {'int': 695} |
| `chromeUtilityPssKb` | {'int': 695} |
| `desktopPssKb` | {'int': 695} |
| `hostPssKb` | {'int': 695} |
| `initMode` | {'str': 695} |
| `kind` | {'str': 695} |
| `memAvailableKb` | {'int': 695} |
| `memTotalKb` | {'int': 695} |
| `memoryTuning` | {'bool': 695} |
| `otherPssKb` | {'int': 695} |
| `processes` | {'int': 695} |
| `pssFallbackProcesses` | {'int': 695} |
| `pssShmemKb` | {'int': 695} |
| `shmemKb` | {'int': 695} |
| `systemdProcesses` | {'int': 695} |
| `systemdPssKb` | {'int': 695} |
| `tmpfsDevShmKb` | {'int': 695} |
| `tmpfsOtherKb` | {'int': 695} |
| `tmpfsRunKb` | {'int': 695} |
| `tmpfsRunUserKb` | {'int': 695} |
| `tmpfsTailnetKb` | {'int': 695} |
| `tmpfsTotalUsedKb` | {'int': 695} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 695} |
| `boundedLogPssKb` | {'int': 695} |
| `boxNodeOtherPssKb` | {'int': 695} |
| `boxSystemPssKb` | {'int': 695} |
| `cookiePersistPssKb` | {'int': 695} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 695} |
| `desktopOtherPssKb` | {'int': 695} |
| `egressTunnelPssKb` | {'int': 695} |
| `execDaemonPrimaryPssKb` | {'int': 695} |
| `execDaemonWindowProcesses` | {'int': 695} |
| `execDaemonWindowPssKb` | {'int': 695} |
| `exitWatchPssKb` | {'int': 695} |
| `kind` | {'str': 695} |
| `memoryTuning` | {'bool': 695} |
| `memoryWatchPssKb` | {'int': 695} |
| `picomPssKb` | {'int': 695} |
| `playwrightServerPssKb` | {'int': 695} |
| `playwrightWorkerPssKb` | {'int': 695} |
| `sandHostPssKb` | {'int': 695} |
| `sessionSyncPssKb` | {'int': 695} |
| `storeFusePssKb` | {'int': 695} |
| `supervisorPssKb` | {'int': 695} |
| `systemdJournaldPssKb` | {'int': 695} |
| `systemdOtherPssKb` | {'int': 695} |
| `trustAnchorsPssKb` | {'int': 695} |
| `uaGovernorPssKb` | {'int': 695} |
| `unrecognizedNodeProcesses` | {'int': 695} |
| `unrecognizedNodePssKb` | {'int': 695} |
| `unrecognizedOtherPssKb` | {'int': 695} |
| `webBotAuthPssKb` | {'int': 695} |
| `websockifyPssKb` | {'int': 695} |
| `windowRouterPssKb` | {'int': 695} |
| `x11vncPssKb` | {'int': 695} |
| `xfcePanelPssKb` | {'int': 695} |
| `xfwm4PssKb` | {'int': 695} |
| `xvfbPssKb` | {'int': 695} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 144} |
| `kind` | {'str': 144} |
| `source` | {'str': 144} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=695 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
