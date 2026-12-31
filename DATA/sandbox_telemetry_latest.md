# sandbox_telemetry_parse — 2026-12-31 21:09:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5194127 lines=7409
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3351 |
| `process_role_sample` | 3351 |
| `store_fuse_start` | 695 |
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
| `chromeBrowserPssKb` | {'int': 3351} |
| `chromeGpuPssKb` | {'int': 3351} |
| `chromeOtherPssKb` | {'int': 3351} |
| `chromeProcesses` | {'int': 3351} |
| `chromeProfiles` | {'int': 3351} |
| `chromeRendererMaxPssKb` | {'int': 3351} |
| `chromeRendererPssKb` | {'int': 3351} |
| `chromeRenderers` | {'int': 3351} |
| `chromeTabs` | {'int': 3351} |
| `chromeTabsProbedProfiles` | {'int': 3351} |
| `chromeUtilityPssKb` | {'int': 3351} |
| `desktopPssKb` | {'int': 3351} |
| `hostPssKb` | {'int': 3351} |
| `initMode` | {'str': 3351} |
| `kind` | {'str': 3351} |
| `memAvailableKb` | {'int': 3351} |
| `memTotalKb` | {'int': 3351} |
| `memoryTuning` | {'bool': 3351} |
| `otherPssKb` | {'int': 3351} |
| `processes` | {'int': 3351} |
| `pssFallbackProcesses` | {'int': 3351} |
| `pssShmemKb` | {'int': 3351} |
| `shmemKb` | {'int': 3351} |
| `systemdProcesses` | {'int': 3351} |
| `systemdPssKb` | {'int': 3351} |
| `tmpfsDevShmKb` | {'int': 3351} |
| `tmpfsOtherKb` | {'int': 3351} |
| `tmpfsRunKb` | {'int': 3351} |
| `tmpfsRunUserKb` | {'int': 3351} |
| `tmpfsTailnetKb` | {'int': 3351} |
| `tmpfsTotalUsedKb` | {'int': 3351} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3351} |
| `boundedLogPssKb` | {'int': 3351} |
| `boxNodeOtherPssKb` | {'int': 3351} |
| `boxSystemPssKb` | {'int': 3351} |
| `cookiePersistPssKb` | {'int': 3351} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3351} |
| `desktopOtherPssKb` | {'int': 3351} |
| `egressTunnelPssKb` | {'int': 3351} |
| `execDaemonPrimaryPssKb` | {'int': 3351} |
| `execDaemonWindowProcesses` | {'int': 3351} |
| `execDaemonWindowPssKb` | {'int': 3351} |
| `exitWatchPssKb` | {'int': 3351} |
| `kind` | {'str': 3351} |
| `memoryTuning` | {'bool': 3351} |
| `memoryWatchPssKb` | {'int': 3351} |
| `picomPssKb` | {'int': 3351} |
| `playwrightServerPssKb` | {'int': 3351} |
| `playwrightWorkerPssKb` | {'int': 3351} |
| `sandHostPssKb` | {'int': 3351} |
| `sessionSyncPssKb` | {'int': 3351} |
| `storeFusePssKb` | {'int': 3351} |
| `supervisorPssKb` | {'int': 3351} |
| `systemdJournaldPssKb` | {'int': 3351} |
| `systemdOtherPssKb` | {'int': 3351} |
| `trustAnchorsPssKb` | {'int': 3351} |
| `uaGovernorPssKb` | {'int': 3351} |
| `unrecognizedNodeProcesses` | {'int': 3351} |
| `unrecognizedNodePssKb` | {'int': 3351} |
| `unrecognizedOtherPssKb` | {'int': 3351} |
| `webBotAuthPssKb` | {'int': 3351} |
| `websockifyPssKb` | {'int': 3351} |
| `windowRouterPssKb` | {'int': 3351} |
| `x11vncPssKb` | {'int': 3351} |
| `xfcePanelPssKb` | {'int': 3351} |
| `xfwm4PssKb` | {'int': 3351} |
| `xvfbPssKb` | {'int': 3351} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 695} |
| `kind` | {'str': 695} |
| `source` | {'str': 695} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3351 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
