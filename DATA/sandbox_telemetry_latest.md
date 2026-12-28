# sandbox_telemetry_parse — 2026-12-29 00:40:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=702725 lines=1008
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 453 |
| `process_role_sample` | 453 |
| `store_fuse_start` | 94 |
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
| `chromeBrowserPssKb` | {'int': 453} |
| `chromeGpuPssKb` | {'int': 453} |
| `chromeOtherPssKb` | {'int': 453} |
| `chromeProcesses` | {'int': 453} |
| `chromeProfiles` | {'int': 453} |
| `chromeRendererMaxPssKb` | {'int': 453} |
| `chromeRendererPssKb` | {'int': 453} |
| `chromeRenderers` | {'int': 453} |
| `chromeTabs` | {'int': 453} |
| `chromeTabsProbedProfiles` | {'int': 453} |
| `chromeUtilityPssKb` | {'int': 453} |
| `desktopPssKb` | {'int': 453} |
| `hostPssKb` | {'int': 453} |
| `initMode` | {'str': 453} |
| `kind` | {'str': 453} |
| `memAvailableKb` | {'int': 453} |
| `memTotalKb` | {'int': 453} |
| `memoryTuning` | {'bool': 453} |
| `otherPssKb` | {'int': 453} |
| `processes` | {'int': 453} |
| `pssFallbackProcesses` | {'int': 453} |
| `pssShmemKb` | {'int': 453} |
| `shmemKb` | {'int': 453} |
| `systemdProcesses` | {'int': 453} |
| `systemdPssKb` | {'int': 453} |
| `tmpfsDevShmKb` | {'int': 453} |
| `tmpfsOtherKb` | {'int': 453} |
| `tmpfsRunKb` | {'int': 453} |
| `tmpfsRunUserKb` | {'int': 453} |
| `tmpfsTailnetKb` | {'int': 453} |
| `tmpfsTotalUsedKb` | {'int': 453} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 453} |
| `boundedLogPssKb` | {'int': 453} |
| `boxNodeOtherPssKb` | {'int': 453} |
| `boxSystemPssKb` | {'int': 453} |
| `cookiePersistPssKb` | {'int': 453} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 453} |
| `desktopOtherPssKb` | {'int': 453} |
| `egressTunnelPssKb` | {'int': 453} |
| `execDaemonPrimaryPssKb` | {'int': 453} |
| `execDaemonWindowProcesses` | {'int': 453} |
| `execDaemonWindowPssKb` | {'int': 453} |
| `exitWatchPssKb` | {'int': 453} |
| `kind` | {'str': 453} |
| `memoryTuning` | {'bool': 453} |
| `memoryWatchPssKb` | {'int': 453} |
| `picomPssKb` | {'int': 453} |
| `playwrightServerPssKb` | {'int': 453} |
| `playwrightWorkerPssKb` | {'int': 453} |
| `sandHostPssKb` | {'int': 453} |
| `sessionSyncPssKb` | {'int': 453} |
| `storeFusePssKb` | {'int': 453} |
| `supervisorPssKb` | {'int': 453} |
| `systemdJournaldPssKb` | {'int': 453} |
| `systemdOtherPssKb` | {'int': 453} |
| `trustAnchorsPssKb` | {'int': 453} |
| `uaGovernorPssKb` | {'int': 453} |
| `unrecognizedNodeProcesses` | {'int': 453} |
| `unrecognizedNodePssKb` | {'int': 453} |
| `unrecognizedOtherPssKb` | {'int': 453} |
| `webBotAuthPssKb` | {'int': 453} |
| `websockifyPssKb` | {'int': 453} |
| `windowRouterPssKb` | {'int': 453} |
| `x11vncPssKb` | {'int': 453} |
| `xfcePanelPssKb` | {'int': 453} |
| `xfwm4PssKb` | {'int': 453} |
| `xvfbPssKb` | {'int': 453} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 94} |
| `kind` | {'str': 94} |
| `source` | {'str': 94} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=453 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
