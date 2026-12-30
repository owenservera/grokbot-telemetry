# sandbox_telemetry_parse — 2026-12-30 23:56:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3848741 lines=5471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2484 |
| `process_role_sample` | 2484 |
| `store_fuse_start` | 491 |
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
| `chromeBrowserPssKb` | {'int': 2484} |
| `chromeGpuPssKb` | {'int': 2484} |
| `chromeOtherPssKb` | {'int': 2484} |
| `chromeProcesses` | {'int': 2484} |
| `chromeProfiles` | {'int': 2484} |
| `chromeRendererMaxPssKb` | {'int': 2484} |
| `chromeRendererPssKb` | {'int': 2484} |
| `chromeRenderers` | {'int': 2484} |
| `chromeTabs` | {'int': 2484} |
| `chromeTabsProbedProfiles` | {'int': 2484} |
| `chromeUtilityPssKb` | {'int': 2484} |
| `desktopPssKb` | {'int': 2484} |
| `hostPssKb` | {'int': 2484} |
| `initMode` | {'str': 2484} |
| `kind` | {'str': 2484} |
| `memAvailableKb` | {'int': 2484} |
| `memTotalKb` | {'int': 2484} |
| `memoryTuning` | {'bool': 2484} |
| `otherPssKb` | {'int': 2484} |
| `processes` | {'int': 2484} |
| `pssFallbackProcesses` | {'int': 2484} |
| `pssShmemKb` | {'int': 2484} |
| `shmemKb` | {'int': 2484} |
| `systemdProcesses` | {'int': 2484} |
| `systemdPssKb` | {'int': 2484} |
| `tmpfsDevShmKb` | {'int': 2484} |
| `tmpfsOtherKb` | {'int': 2484} |
| `tmpfsRunKb` | {'int': 2484} |
| `tmpfsRunUserKb` | {'int': 2484} |
| `tmpfsTailnetKb` | {'int': 2484} |
| `tmpfsTotalUsedKb` | {'int': 2484} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2484} |
| `boundedLogPssKb` | {'int': 2484} |
| `boxNodeOtherPssKb` | {'int': 2484} |
| `boxSystemPssKb` | {'int': 2484} |
| `cookiePersistPssKb` | {'int': 2484} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2484} |
| `desktopOtherPssKb` | {'int': 2484} |
| `egressTunnelPssKb` | {'int': 2484} |
| `execDaemonPrimaryPssKb` | {'int': 2484} |
| `execDaemonWindowProcesses` | {'int': 2484} |
| `execDaemonWindowPssKb` | {'int': 2484} |
| `exitWatchPssKb` | {'int': 2484} |
| `kind` | {'str': 2484} |
| `memoryTuning` | {'bool': 2484} |
| `memoryWatchPssKb` | {'int': 2484} |
| `picomPssKb` | {'int': 2484} |
| `playwrightServerPssKb` | {'int': 2484} |
| `playwrightWorkerPssKb` | {'int': 2484} |
| `sandHostPssKb` | {'int': 2484} |
| `sessionSyncPssKb` | {'int': 2484} |
| `storeFusePssKb` | {'int': 2484} |
| `supervisorPssKb` | {'int': 2484} |
| `systemdJournaldPssKb` | {'int': 2484} |
| `systemdOtherPssKb` | {'int': 2484} |
| `trustAnchorsPssKb` | {'int': 2484} |
| `uaGovernorPssKb` | {'int': 2484} |
| `unrecognizedNodeProcesses` | {'int': 2484} |
| `unrecognizedNodePssKb` | {'int': 2484} |
| `unrecognizedOtherPssKb` | {'int': 2484} |
| `webBotAuthPssKb` | {'int': 2484} |
| `websockifyPssKb` | {'int': 2484} |
| `windowRouterPssKb` | {'int': 2484} |
| `x11vncPssKb` | {'int': 2484} |
| `xfcePanelPssKb` | {'int': 2484} |
| `xfwm4PssKb` | {'int': 2484} |
| `xvfbPssKb` | {'int': 2484} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 491} |
| `kind` | {'str': 491} |
| `source` | {'str': 491} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2484 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
