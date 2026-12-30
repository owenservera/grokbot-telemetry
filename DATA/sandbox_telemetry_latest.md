# sandbox_telemetry_parse — 2026-12-30 21:10:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3653295 lines=5191
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2358 |
| `process_role_sample` | 2358 |
| `store_fuse_start` | 465 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2358} |
| `chromeGpuPssKb` | {'int': 2358} |
| `chromeOtherPssKb` | {'int': 2358} |
| `chromeProcesses` | {'int': 2358} |
| `chromeProfiles` | {'int': 2358} |
| `chromeRendererMaxPssKb` | {'int': 2358} |
| `chromeRendererPssKb` | {'int': 2358} |
| `chromeRenderers` | {'int': 2358} |
| `chromeTabs` | {'int': 2358} |
| `chromeTabsProbedProfiles` | {'int': 2358} |
| `chromeUtilityPssKb` | {'int': 2358} |
| `desktopPssKb` | {'int': 2358} |
| `hostPssKb` | {'int': 2358} |
| `initMode` | {'str': 2358} |
| `kind` | {'str': 2358} |
| `memAvailableKb` | {'int': 2358} |
| `memTotalKb` | {'int': 2358} |
| `memoryTuning` | {'bool': 2358} |
| `otherPssKb` | {'int': 2358} |
| `processes` | {'int': 2358} |
| `pssFallbackProcesses` | {'int': 2358} |
| `pssShmemKb` | {'int': 2358} |
| `shmemKb` | {'int': 2358} |
| `systemdProcesses` | {'int': 2358} |
| `systemdPssKb` | {'int': 2358} |
| `tmpfsDevShmKb` | {'int': 2358} |
| `tmpfsOtherKb` | {'int': 2358} |
| `tmpfsRunKb` | {'int': 2358} |
| `tmpfsRunUserKb` | {'int': 2358} |
| `tmpfsTailnetKb` | {'int': 2358} |
| `tmpfsTotalUsedKb` | {'int': 2358} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2358} |
| `boundedLogPssKb` | {'int': 2358} |
| `boxNodeOtherPssKb` | {'int': 2358} |
| `boxSystemPssKb` | {'int': 2358} |
| `cookiePersistPssKb` | {'int': 2358} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2358} |
| `desktopOtherPssKb` | {'int': 2358} |
| `egressTunnelPssKb` | {'int': 2358} |
| `execDaemonPrimaryPssKb` | {'int': 2358} |
| `execDaemonWindowProcesses` | {'int': 2358} |
| `execDaemonWindowPssKb` | {'int': 2358} |
| `exitWatchPssKb` | {'int': 2358} |
| `kind` | {'str': 2358} |
| `memoryTuning` | {'bool': 2358} |
| `memoryWatchPssKb` | {'int': 2358} |
| `picomPssKb` | {'int': 2358} |
| `playwrightServerPssKb` | {'int': 2358} |
| `playwrightWorkerPssKb` | {'int': 2358} |
| `sandHostPssKb` | {'int': 2358} |
| `sessionSyncPssKb` | {'int': 2358} |
| `storeFusePssKb` | {'int': 2358} |
| `supervisorPssKb` | {'int': 2358} |
| `systemdJournaldPssKb` | {'int': 2358} |
| `systemdOtherPssKb` | {'int': 2358} |
| `trustAnchorsPssKb` | {'int': 2358} |
| `uaGovernorPssKb` | {'int': 2358} |
| `unrecognizedNodeProcesses` | {'int': 2358} |
| `unrecognizedNodePssKb` | {'int': 2358} |
| `unrecognizedOtherPssKb` | {'int': 2358} |
| `webBotAuthPssKb` | {'int': 2358} |
| `websockifyPssKb` | {'int': 2358} |
| `windowRouterPssKb` | {'int': 2358} |
| `x11vncPssKb` | {'int': 2358} |
| `xfcePanelPssKb` | {'int': 2358} |
| `xfwm4PssKb` | {'int': 2358} |
| `xvfbPssKb` | {'int': 2358} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 465} |
| `kind` | {'str': 465} |
| `source` | {'str': 465} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2358 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
