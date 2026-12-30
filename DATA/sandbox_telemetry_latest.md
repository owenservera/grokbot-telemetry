# sandbox_telemetry_parse — 2026-12-30 22:07:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3730832 lines=5302
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2408 |
| `process_role_sample` | 2408 |
| `store_fuse_start` | 474 |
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
| `chromeBrowserPssKb` | {'int': 2408} |
| `chromeGpuPssKb` | {'int': 2408} |
| `chromeOtherPssKb` | {'int': 2408} |
| `chromeProcesses` | {'int': 2408} |
| `chromeProfiles` | {'int': 2408} |
| `chromeRendererMaxPssKb` | {'int': 2408} |
| `chromeRendererPssKb` | {'int': 2408} |
| `chromeRenderers` | {'int': 2408} |
| `chromeTabs` | {'int': 2408} |
| `chromeTabsProbedProfiles` | {'int': 2408} |
| `chromeUtilityPssKb` | {'int': 2408} |
| `desktopPssKb` | {'int': 2408} |
| `hostPssKb` | {'int': 2408} |
| `initMode` | {'str': 2408} |
| `kind` | {'str': 2408} |
| `memAvailableKb` | {'int': 2408} |
| `memTotalKb` | {'int': 2408} |
| `memoryTuning` | {'bool': 2408} |
| `otherPssKb` | {'int': 2408} |
| `processes` | {'int': 2408} |
| `pssFallbackProcesses` | {'int': 2408} |
| `pssShmemKb` | {'int': 2408} |
| `shmemKb` | {'int': 2408} |
| `systemdProcesses` | {'int': 2408} |
| `systemdPssKb` | {'int': 2408} |
| `tmpfsDevShmKb` | {'int': 2408} |
| `tmpfsOtherKb` | {'int': 2408} |
| `tmpfsRunKb` | {'int': 2408} |
| `tmpfsRunUserKb` | {'int': 2408} |
| `tmpfsTailnetKb` | {'int': 2408} |
| `tmpfsTotalUsedKb` | {'int': 2408} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2408} |
| `boundedLogPssKb` | {'int': 2408} |
| `boxNodeOtherPssKb` | {'int': 2408} |
| `boxSystemPssKb` | {'int': 2408} |
| `cookiePersistPssKb` | {'int': 2408} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2408} |
| `desktopOtherPssKb` | {'int': 2408} |
| `egressTunnelPssKb` | {'int': 2408} |
| `execDaemonPrimaryPssKb` | {'int': 2408} |
| `execDaemonWindowProcesses` | {'int': 2408} |
| `execDaemonWindowPssKb` | {'int': 2408} |
| `exitWatchPssKb` | {'int': 2408} |
| `kind` | {'str': 2408} |
| `memoryTuning` | {'bool': 2408} |
| `memoryWatchPssKb` | {'int': 2408} |
| `picomPssKb` | {'int': 2408} |
| `playwrightServerPssKb` | {'int': 2408} |
| `playwrightWorkerPssKb` | {'int': 2408} |
| `sandHostPssKb` | {'int': 2408} |
| `sessionSyncPssKb` | {'int': 2408} |
| `storeFusePssKb` | {'int': 2408} |
| `supervisorPssKb` | {'int': 2408} |
| `systemdJournaldPssKb` | {'int': 2408} |
| `systemdOtherPssKb` | {'int': 2408} |
| `trustAnchorsPssKb` | {'int': 2408} |
| `uaGovernorPssKb` | {'int': 2408} |
| `unrecognizedNodeProcesses` | {'int': 2408} |
| `unrecognizedNodePssKb` | {'int': 2408} |
| `unrecognizedOtherPssKb` | {'int': 2408} |
| `webBotAuthPssKb` | {'int': 2408} |
| `websockifyPssKb` | {'int': 2408} |
| `windowRouterPssKb` | {'int': 2408} |
| `x11vncPssKb` | {'int': 2408} |
| `xfcePanelPssKb` | {'int': 2408} |
| `xfwm4PssKb` | {'int': 2408} |
| `xvfbPssKb` | {'int': 2408} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 474} |
| `kind` | {'str': 474} |
| `source` | {'str': 474} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2408 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
