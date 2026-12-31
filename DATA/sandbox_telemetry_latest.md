# sandbox_telemetry_parse — 2026-12-31 19:49:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5107261 lines=7284
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3295 |
| `process_role_sample` | 3295 |
| `store_fuse_start` | 682 |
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
| `chromeBrowserPssKb` | {'int': 3295} |
| `chromeGpuPssKb` | {'int': 3295} |
| `chromeOtherPssKb` | {'int': 3295} |
| `chromeProcesses` | {'int': 3295} |
| `chromeProfiles` | {'int': 3295} |
| `chromeRendererMaxPssKb` | {'int': 3295} |
| `chromeRendererPssKb` | {'int': 3295} |
| `chromeRenderers` | {'int': 3295} |
| `chromeTabs` | {'int': 3295} |
| `chromeTabsProbedProfiles` | {'int': 3295} |
| `chromeUtilityPssKb` | {'int': 3295} |
| `desktopPssKb` | {'int': 3295} |
| `hostPssKb` | {'int': 3295} |
| `initMode` | {'str': 3295} |
| `kind` | {'str': 3295} |
| `memAvailableKb` | {'int': 3295} |
| `memTotalKb` | {'int': 3295} |
| `memoryTuning` | {'bool': 3295} |
| `otherPssKb` | {'int': 3295} |
| `processes` | {'int': 3295} |
| `pssFallbackProcesses` | {'int': 3295} |
| `pssShmemKb` | {'int': 3295} |
| `shmemKb` | {'int': 3295} |
| `systemdProcesses` | {'int': 3295} |
| `systemdPssKb` | {'int': 3295} |
| `tmpfsDevShmKb` | {'int': 3295} |
| `tmpfsOtherKb` | {'int': 3295} |
| `tmpfsRunKb` | {'int': 3295} |
| `tmpfsRunUserKb` | {'int': 3295} |
| `tmpfsTailnetKb` | {'int': 3295} |
| `tmpfsTotalUsedKb` | {'int': 3295} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3295} |
| `boundedLogPssKb` | {'int': 3295} |
| `boxNodeOtherPssKb` | {'int': 3295} |
| `boxSystemPssKb` | {'int': 3295} |
| `cookiePersistPssKb` | {'int': 3295} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3295} |
| `desktopOtherPssKb` | {'int': 3295} |
| `egressTunnelPssKb` | {'int': 3295} |
| `execDaemonPrimaryPssKb` | {'int': 3295} |
| `execDaemonWindowProcesses` | {'int': 3295} |
| `execDaemonWindowPssKb` | {'int': 3295} |
| `exitWatchPssKb` | {'int': 3295} |
| `kind` | {'str': 3295} |
| `memoryTuning` | {'bool': 3295} |
| `memoryWatchPssKb` | {'int': 3295} |
| `picomPssKb` | {'int': 3295} |
| `playwrightServerPssKb` | {'int': 3295} |
| `playwrightWorkerPssKb` | {'int': 3295} |
| `sandHostPssKb` | {'int': 3295} |
| `sessionSyncPssKb` | {'int': 3295} |
| `storeFusePssKb` | {'int': 3295} |
| `supervisorPssKb` | {'int': 3295} |
| `systemdJournaldPssKb` | {'int': 3295} |
| `systemdOtherPssKb` | {'int': 3295} |
| `trustAnchorsPssKb` | {'int': 3295} |
| `uaGovernorPssKb` | {'int': 3295} |
| `unrecognizedNodeProcesses` | {'int': 3295} |
| `unrecognizedNodePssKb` | {'int': 3295} |
| `unrecognizedOtherPssKb` | {'int': 3295} |
| `webBotAuthPssKb` | {'int': 3295} |
| `websockifyPssKb` | {'int': 3295} |
| `windowRouterPssKb` | {'int': 3295} |
| `x11vncPssKb` | {'int': 3295} |
| `xfcePanelPssKb` | {'int': 3295} |
| `xfwm4PssKb` | {'int': 3295} |
| `xvfbPssKb` | {'int': 3295} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 682} |
| `kind` | {'str': 682} |
| `source` | {'str': 682} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3295 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
