# sandbox_telemetry_parse — 2026-12-31 21:08:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5192594 lines=7407
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3350 |
| `process_role_sample` | 3350 |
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
| `chromeBrowserPssKb` | {'int': 3350} |
| `chromeGpuPssKb` | {'int': 3350} |
| `chromeOtherPssKb` | {'int': 3350} |
| `chromeProcesses` | {'int': 3350} |
| `chromeProfiles` | {'int': 3350} |
| `chromeRendererMaxPssKb` | {'int': 3350} |
| `chromeRendererPssKb` | {'int': 3350} |
| `chromeRenderers` | {'int': 3350} |
| `chromeTabs` | {'int': 3350} |
| `chromeTabsProbedProfiles` | {'int': 3350} |
| `chromeUtilityPssKb` | {'int': 3350} |
| `desktopPssKb` | {'int': 3350} |
| `hostPssKb` | {'int': 3350} |
| `initMode` | {'str': 3350} |
| `kind` | {'str': 3350} |
| `memAvailableKb` | {'int': 3350} |
| `memTotalKb` | {'int': 3350} |
| `memoryTuning` | {'bool': 3350} |
| `otherPssKb` | {'int': 3350} |
| `processes` | {'int': 3350} |
| `pssFallbackProcesses` | {'int': 3350} |
| `pssShmemKb` | {'int': 3350} |
| `shmemKb` | {'int': 3350} |
| `systemdProcesses` | {'int': 3350} |
| `systemdPssKb` | {'int': 3350} |
| `tmpfsDevShmKb` | {'int': 3350} |
| `tmpfsOtherKb` | {'int': 3350} |
| `tmpfsRunKb` | {'int': 3350} |
| `tmpfsRunUserKb` | {'int': 3350} |
| `tmpfsTailnetKb` | {'int': 3350} |
| `tmpfsTotalUsedKb` | {'int': 3350} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3350} |
| `boundedLogPssKb` | {'int': 3350} |
| `boxNodeOtherPssKb` | {'int': 3350} |
| `boxSystemPssKb` | {'int': 3350} |
| `cookiePersistPssKb` | {'int': 3350} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3350} |
| `desktopOtherPssKb` | {'int': 3350} |
| `egressTunnelPssKb` | {'int': 3350} |
| `execDaemonPrimaryPssKb` | {'int': 3350} |
| `execDaemonWindowProcesses` | {'int': 3350} |
| `execDaemonWindowPssKb` | {'int': 3350} |
| `exitWatchPssKb` | {'int': 3350} |
| `kind` | {'str': 3350} |
| `memoryTuning` | {'bool': 3350} |
| `memoryWatchPssKb` | {'int': 3350} |
| `picomPssKb` | {'int': 3350} |
| `playwrightServerPssKb` | {'int': 3350} |
| `playwrightWorkerPssKb` | {'int': 3350} |
| `sandHostPssKb` | {'int': 3350} |
| `sessionSyncPssKb` | {'int': 3350} |
| `storeFusePssKb` | {'int': 3350} |
| `supervisorPssKb` | {'int': 3350} |
| `systemdJournaldPssKb` | {'int': 3350} |
| `systemdOtherPssKb` | {'int': 3350} |
| `trustAnchorsPssKb` | {'int': 3350} |
| `uaGovernorPssKb` | {'int': 3350} |
| `unrecognizedNodeProcesses` | {'int': 3350} |
| `unrecognizedNodePssKb` | {'int': 3350} |
| `unrecognizedOtherPssKb` | {'int': 3350} |
| `webBotAuthPssKb` | {'int': 3350} |
| `websockifyPssKb` | {'int': 3350} |
| `windowRouterPssKb` | {'int': 3350} |
| `x11vncPssKb` | {'int': 3350} |
| `xfcePanelPssKb` | {'int': 3350} |
| `xfwm4PssKb` | {'int': 3350} |
| `xvfbPssKb` | {'int': 3350} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 695} |
| `kind` | {'str': 695} |
| `source` | {'str': 695} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3350 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
