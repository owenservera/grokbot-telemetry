# sandbox_telemetry_parse — 2027-01-01 08:59:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5965262 lines=8519
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3848 |
| `process_role_sample` | 3848 |
| `store_fuse_start` | 811 |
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
| `chromeBrowserPssKb` | {'int': 3848} |
| `chromeGpuPssKb` | {'int': 3848} |
| `chromeOtherPssKb` | {'int': 3848} |
| `chromeProcesses` | {'int': 3848} |
| `chromeProfiles` | {'int': 3848} |
| `chromeRendererMaxPssKb` | {'int': 3848} |
| `chromeRendererPssKb` | {'int': 3848} |
| `chromeRenderers` | {'int': 3848} |
| `chromeTabs` | {'int': 3848} |
| `chromeTabsProbedProfiles` | {'int': 3848} |
| `chromeUtilityPssKb` | {'int': 3848} |
| `desktopPssKb` | {'int': 3848} |
| `hostPssKb` | {'int': 3848} |
| `initMode` | {'str': 3848} |
| `kind` | {'str': 3848} |
| `memAvailableKb` | {'int': 3848} |
| `memTotalKb` | {'int': 3848} |
| `memoryTuning` | {'bool': 3848} |
| `otherPssKb` | {'int': 3848} |
| `processes` | {'int': 3848} |
| `pssFallbackProcesses` | {'int': 3848} |
| `pssShmemKb` | {'int': 3848} |
| `shmemKb` | {'int': 3848} |
| `systemdProcesses` | {'int': 3848} |
| `systemdPssKb` | {'int': 3848} |
| `tmpfsDevShmKb` | {'int': 3848} |
| `tmpfsOtherKb` | {'int': 3848} |
| `tmpfsRunKb` | {'int': 3848} |
| `tmpfsRunUserKb` | {'int': 3848} |
| `tmpfsTailnetKb` | {'int': 3848} |
| `tmpfsTotalUsedKb` | {'int': 3848} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3848} |
| `boundedLogPssKb` | {'int': 3848} |
| `boxNodeOtherPssKb` | {'int': 3848} |
| `boxSystemPssKb` | {'int': 3848} |
| `cookiePersistPssKb` | {'int': 3848} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3848} |
| `desktopOtherPssKb` | {'int': 3848} |
| `egressTunnelPssKb` | {'int': 3848} |
| `execDaemonPrimaryPssKb` | {'int': 3848} |
| `execDaemonWindowProcesses` | {'int': 3848} |
| `execDaemonWindowPssKb` | {'int': 3848} |
| `exitWatchPssKb` | {'int': 3848} |
| `kind` | {'str': 3848} |
| `memoryTuning` | {'bool': 3848} |
| `memoryWatchPssKb` | {'int': 3848} |
| `picomPssKb` | {'int': 3848} |
| `playwrightServerPssKb` | {'int': 3848} |
| `playwrightWorkerPssKb` | {'int': 3848} |
| `sandHostPssKb` | {'int': 3848} |
| `sessionSyncPssKb` | {'int': 3848} |
| `storeFusePssKb` | {'int': 3848} |
| `supervisorPssKb` | {'int': 3848} |
| `systemdJournaldPssKb` | {'int': 3848} |
| `systemdOtherPssKb` | {'int': 3848} |
| `trustAnchorsPssKb` | {'int': 3848} |
| `uaGovernorPssKb` | {'int': 3848} |
| `unrecognizedNodeProcesses` | {'int': 3848} |
| `unrecognizedNodePssKb` | {'int': 3848} |
| `unrecognizedOtherPssKb` | {'int': 3848} |
| `webBotAuthPssKb` | {'int': 3848} |
| `websockifyPssKb` | {'int': 3848} |
| `windowRouterPssKb` | {'int': 3848} |
| `x11vncPssKb` | {'int': 3848} |
| `xfcePanelPssKb` | {'int': 3848} |
| `xfwm4PssKb` | {'int': 3848} |
| `xvfbPssKb` | {'int': 3848} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 811} |
| `kind` | {'str': 811} |
| `source` | {'str': 811} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3848 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
