# sandbox_telemetry_parse — 2026-12-31 00:48:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3895293 lines=5538
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2514 |
| `process_role_sample` | 2514 |
| `store_fuse_start` | 498 |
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
| `chromeBrowserPssKb` | {'int': 2514} |
| `chromeGpuPssKb` | {'int': 2514} |
| `chromeOtherPssKb` | {'int': 2514} |
| `chromeProcesses` | {'int': 2514} |
| `chromeProfiles` | {'int': 2514} |
| `chromeRendererMaxPssKb` | {'int': 2514} |
| `chromeRendererPssKb` | {'int': 2514} |
| `chromeRenderers` | {'int': 2514} |
| `chromeTabs` | {'int': 2514} |
| `chromeTabsProbedProfiles` | {'int': 2514} |
| `chromeUtilityPssKb` | {'int': 2514} |
| `desktopPssKb` | {'int': 2514} |
| `hostPssKb` | {'int': 2514} |
| `initMode` | {'str': 2514} |
| `kind` | {'str': 2514} |
| `memAvailableKb` | {'int': 2514} |
| `memTotalKb` | {'int': 2514} |
| `memoryTuning` | {'bool': 2514} |
| `otherPssKb` | {'int': 2514} |
| `processes` | {'int': 2514} |
| `pssFallbackProcesses` | {'int': 2514} |
| `pssShmemKb` | {'int': 2514} |
| `shmemKb` | {'int': 2514} |
| `systemdProcesses` | {'int': 2514} |
| `systemdPssKb` | {'int': 2514} |
| `tmpfsDevShmKb` | {'int': 2514} |
| `tmpfsOtherKb` | {'int': 2514} |
| `tmpfsRunKb` | {'int': 2514} |
| `tmpfsRunUserKb` | {'int': 2514} |
| `tmpfsTailnetKb` | {'int': 2514} |
| `tmpfsTotalUsedKb` | {'int': 2514} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2514} |
| `boundedLogPssKb` | {'int': 2514} |
| `boxNodeOtherPssKb` | {'int': 2514} |
| `boxSystemPssKb` | {'int': 2514} |
| `cookiePersistPssKb` | {'int': 2514} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2514} |
| `desktopOtherPssKb` | {'int': 2514} |
| `egressTunnelPssKb` | {'int': 2514} |
| `execDaemonPrimaryPssKb` | {'int': 2514} |
| `execDaemonWindowProcesses` | {'int': 2514} |
| `execDaemonWindowPssKb` | {'int': 2514} |
| `exitWatchPssKb` | {'int': 2514} |
| `kind` | {'str': 2514} |
| `memoryTuning` | {'bool': 2514} |
| `memoryWatchPssKb` | {'int': 2514} |
| `picomPssKb` | {'int': 2514} |
| `playwrightServerPssKb` | {'int': 2514} |
| `playwrightWorkerPssKb` | {'int': 2514} |
| `sandHostPssKb` | {'int': 2514} |
| `sessionSyncPssKb` | {'int': 2514} |
| `storeFusePssKb` | {'int': 2514} |
| `supervisorPssKb` | {'int': 2514} |
| `systemdJournaldPssKb` | {'int': 2514} |
| `systemdOtherPssKb` | {'int': 2514} |
| `trustAnchorsPssKb` | {'int': 2514} |
| `uaGovernorPssKb` | {'int': 2514} |
| `unrecognizedNodeProcesses` | {'int': 2514} |
| `unrecognizedNodePssKb` | {'int': 2514} |
| `unrecognizedOtherPssKb` | {'int': 2514} |
| `webBotAuthPssKb` | {'int': 2514} |
| `websockifyPssKb` | {'int': 2514} |
| `windowRouterPssKb` | {'int': 2514} |
| `x11vncPssKb` | {'int': 2514} |
| `xfcePanelPssKb` | {'int': 2514} |
| `xfwm4PssKb` | {'int': 2514} |
| `xvfbPssKb` | {'int': 2514} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 498} |
| `kind` | {'str': 498} |
| `source` | {'str': 498} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2514 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
