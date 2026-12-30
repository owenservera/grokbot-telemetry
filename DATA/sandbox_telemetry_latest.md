# sandbox_telemetry_parse — 2026-12-30 11:15:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3003717 lines=4264
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1939 |
| `process_role_sample` | 1939 |
| `store_fuse_start` | 378 |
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
| `chromeBrowserPssKb` | {'int': 1939} |
| `chromeGpuPssKb` | {'int': 1939} |
| `chromeOtherPssKb` | {'int': 1939} |
| `chromeProcesses` | {'int': 1939} |
| `chromeProfiles` | {'int': 1939} |
| `chromeRendererMaxPssKb` | {'int': 1939} |
| `chromeRendererPssKb` | {'int': 1939} |
| `chromeRenderers` | {'int': 1939} |
| `chromeTabs` | {'int': 1939} |
| `chromeTabsProbedProfiles` | {'int': 1939} |
| `chromeUtilityPssKb` | {'int': 1939} |
| `desktopPssKb` | {'int': 1939} |
| `hostPssKb` | {'int': 1939} |
| `initMode` | {'str': 1939} |
| `kind` | {'str': 1939} |
| `memAvailableKb` | {'int': 1939} |
| `memTotalKb` | {'int': 1939} |
| `memoryTuning` | {'bool': 1939} |
| `otherPssKb` | {'int': 1939} |
| `processes` | {'int': 1939} |
| `pssFallbackProcesses` | {'int': 1939} |
| `pssShmemKb` | {'int': 1939} |
| `shmemKb` | {'int': 1939} |
| `systemdProcesses` | {'int': 1939} |
| `systemdPssKb` | {'int': 1939} |
| `tmpfsDevShmKb` | {'int': 1939} |
| `tmpfsOtherKb` | {'int': 1939} |
| `tmpfsRunKb` | {'int': 1939} |
| `tmpfsRunUserKb` | {'int': 1939} |
| `tmpfsTailnetKb` | {'int': 1939} |
| `tmpfsTotalUsedKb` | {'int': 1939} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1939} |
| `boundedLogPssKb` | {'int': 1939} |
| `boxNodeOtherPssKb` | {'int': 1939} |
| `boxSystemPssKb` | {'int': 1939} |
| `cookiePersistPssKb` | {'int': 1939} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1939} |
| `desktopOtherPssKb` | {'int': 1939} |
| `egressTunnelPssKb` | {'int': 1939} |
| `execDaemonPrimaryPssKb` | {'int': 1939} |
| `execDaemonWindowProcesses` | {'int': 1939} |
| `execDaemonWindowPssKb` | {'int': 1939} |
| `exitWatchPssKb` | {'int': 1939} |
| `kind` | {'str': 1939} |
| `memoryTuning` | {'bool': 1939} |
| `memoryWatchPssKb` | {'int': 1939} |
| `picomPssKb` | {'int': 1939} |
| `playwrightServerPssKb` | {'int': 1939} |
| `playwrightWorkerPssKb` | {'int': 1939} |
| `sandHostPssKb` | {'int': 1939} |
| `sessionSyncPssKb` | {'int': 1939} |
| `storeFusePssKb` | {'int': 1939} |
| `supervisorPssKb` | {'int': 1939} |
| `systemdJournaldPssKb` | {'int': 1939} |
| `systemdOtherPssKb` | {'int': 1939} |
| `trustAnchorsPssKb` | {'int': 1939} |
| `uaGovernorPssKb` | {'int': 1939} |
| `unrecognizedNodeProcesses` | {'int': 1939} |
| `unrecognizedNodePssKb` | {'int': 1939} |
| `unrecognizedOtherPssKb` | {'int': 1939} |
| `webBotAuthPssKb` | {'int': 1939} |
| `websockifyPssKb` | {'int': 1939} |
| `windowRouterPssKb` | {'int': 1939} |
| `x11vncPssKb` | {'int': 1939} |
| `xfcePanelPssKb` | {'int': 1939} |
| `xfwm4PssKb` | {'int': 1939} |
| `xvfbPssKb` | {'int': 1939} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 378} |
| `kind` | {'str': 378} |
| `source` | {'str': 378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1939 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
