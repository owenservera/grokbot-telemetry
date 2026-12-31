# sandbox_telemetry_parse — 2026-12-31 02:54:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4027536 lines=5733
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2599 |
| `process_role_sample` | 2599 |
| `store_fuse_start` | 523 |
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
| `chromeBrowserPssKb` | {'int': 2599} |
| `chromeGpuPssKb` | {'int': 2599} |
| `chromeOtherPssKb` | {'int': 2599} |
| `chromeProcesses` | {'int': 2599} |
| `chromeProfiles` | {'int': 2599} |
| `chromeRendererMaxPssKb` | {'int': 2599} |
| `chromeRendererPssKb` | {'int': 2599} |
| `chromeRenderers` | {'int': 2599} |
| `chromeTabs` | {'int': 2599} |
| `chromeTabsProbedProfiles` | {'int': 2599} |
| `chromeUtilityPssKb` | {'int': 2599} |
| `desktopPssKb` | {'int': 2599} |
| `hostPssKb` | {'int': 2599} |
| `initMode` | {'str': 2599} |
| `kind` | {'str': 2599} |
| `memAvailableKb` | {'int': 2599} |
| `memTotalKb` | {'int': 2599} |
| `memoryTuning` | {'bool': 2599} |
| `otherPssKb` | {'int': 2599} |
| `processes` | {'int': 2599} |
| `pssFallbackProcesses` | {'int': 2599} |
| `pssShmemKb` | {'int': 2599} |
| `shmemKb` | {'int': 2599} |
| `systemdProcesses` | {'int': 2599} |
| `systemdPssKb` | {'int': 2599} |
| `tmpfsDevShmKb` | {'int': 2599} |
| `tmpfsOtherKb` | {'int': 2599} |
| `tmpfsRunKb` | {'int': 2599} |
| `tmpfsRunUserKb` | {'int': 2599} |
| `tmpfsTailnetKb` | {'int': 2599} |
| `tmpfsTotalUsedKb` | {'int': 2599} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2599} |
| `boundedLogPssKb` | {'int': 2599} |
| `boxNodeOtherPssKb` | {'int': 2599} |
| `boxSystemPssKb` | {'int': 2599} |
| `cookiePersistPssKb` | {'int': 2599} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2599} |
| `desktopOtherPssKb` | {'int': 2599} |
| `egressTunnelPssKb` | {'int': 2599} |
| `execDaemonPrimaryPssKb` | {'int': 2599} |
| `execDaemonWindowProcesses` | {'int': 2599} |
| `execDaemonWindowPssKb` | {'int': 2599} |
| `exitWatchPssKb` | {'int': 2599} |
| `kind` | {'str': 2599} |
| `memoryTuning` | {'bool': 2599} |
| `memoryWatchPssKb` | {'int': 2599} |
| `picomPssKb` | {'int': 2599} |
| `playwrightServerPssKb` | {'int': 2599} |
| `playwrightWorkerPssKb` | {'int': 2599} |
| `sandHostPssKb` | {'int': 2599} |
| `sessionSyncPssKb` | {'int': 2599} |
| `storeFusePssKb` | {'int': 2599} |
| `supervisorPssKb` | {'int': 2599} |
| `systemdJournaldPssKb` | {'int': 2599} |
| `systemdOtherPssKb` | {'int': 2599} |
| `trustAnchorsPssKb` | {'int': 2599} |
| `uaGovernorPssKb` | {'int': 2599} |
| `unrecognizedNodeProcesses` | {'int': 2599} |
| `unrecognizedNodePssKb` | {'int': 2599} |
| `unrecognizedOtherPssKb` | {'int': 2599} |
| `webBotAuthPssKb` | {'int': 2599} |
| `websockifyPssKb` | {'int': 2599} |
| `windowRouterPssKb` | {'int': 2599} |
| `x11vncPssKb` | {'int': 2599} |
| `xfcePanelPssKb` | {'int': 2599} |
| `xfwm4PssKb` | {'int': 2599} |
| `xvfbPssKb` | {'int': 2599} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 523} |
| `kind` | {'str': 523} |
| `source` | {'str': 523} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2599 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
