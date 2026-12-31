# sandbox_telemetry_parse — 2026-12-31 20:58:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5181792 lines=7392
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3343 |
| `process_role_sample` | 3343 |
| `store_fuse_start` | 694 |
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
| `chromeBrowserPssKb` | {'int': 3343} |
| `chromeGpuPssKb` | {'int': 3343} |
| `chromeOtherPssKb` | {'int': 3343} |
| `chromeProcesses` | {'int': 3343} |
| `chromeProfiles` | {'int': 3343} |
| `chromeRendererMaxPssKb` | {'int': 3343} |
| `chromeRendererPssKb` | {'int': 3343} |
| `chromeRenderers` | {'int': 3343} |
| `chromeTabs` | {'int': 3343} |
| `chromeTabsProbedProfiles` | {'int': 3343} |
| `chromeUtilityPssKb` | {'int': 3343} |
| `desktopPssKb` | {'int': 3343} |
| `hostPssKb` | {'int': 3343} |
| `initMode` | {'str': 3343} |
| `kind` | {'str': 3343} |
| `memAvailableKb` | {'int': 3343} |
| `memTotalKb` | {'int': 3343} |
| `memoryTuning` | {'bool': 3343} |
| `otherPssKb` | {'int': 3343} |
| `processes` | {'int': 3343} |
| `pssFallbackProcesses` | {'int': 3343} |
| `pssShmemKb` | {'int': 3343} |
| `shmemKb` | {'int': 3343} |
| `systemdProcesses` | {'int': 3343} |
| `systemdPssKb` | {'int': 3343} |
| `tmpfsDevShmKb` | {'int': 3343} |
| `tmpfsOtherKb` | {'int': 3343} |
| `tmpfsRunKb` | {'int': 3343} |
| `tmpfsRunUserKb` | {'int': 3343} |
| `tmpfsTailnetKb` | {'int': 3343} |
| `tmpfsTotalUsedKb` | {'int': 3343} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3343} |
| `boundedLogPssKb` | {'int': 3343} |
| `boxNodeOtherPssKb` | {'int': 3343} |
| `boxSystemPssKb` | {'int': 3343} |
| `cookiePersistPssKb` | {'int': 3343} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3343} |
| `desktopOtherPssKb` | {'int': 3343} |
| `egressTunnelPssKb` | {'int': 3343} |
| `execDaemonPrimaryPssKb` | {'int': 3343} |
| `execDaemonWindowProcesses` | {'int': 3343} |
| `execDaemonWindowPssKb` | {'int': 3343} |
| `exitWatchPssKb` | {'int': 3343} |
| `kind` | {'str': 3343} |
| `memoryTuning` | {'bool': 3343} |
| `memoryWatchPssKb` | {'int': 3343} |
| `picomPssKb` | {'int': 3343} |
| `playwrightServerPssKb` | {'int': 3343} |
| `playwrightWorkerPssKb` | {'int': 3343} |
| `sandHostPssKb` | {'int': 3343} |
| `sessionSyncPssKb` | {'int': 3343} |
| `storeFusePssKb` | {'int': 3343} |
| `supervisorPssKb` | {'int': 3343} |
| `systemdJournaldPssKb` | {'int': 3343} |
| `systemdOtherPssKb` | {'int': 3343} |
| `trustAnchorsPssKb` | {'int': 3343} |
| `uaGovernorPssKb` | {'int': 3343} |
| `unrecognizedNodeProcesses` | {'int': 3343} |
| `unrecognizedNodePssKb` | {'int': 3343} |
| `unrecognizedOtherPssKb` | {'int': 3343} |
| `webBotAuthPssKb` | {'int': 3343} |
| `websockifyPssKb` | {'int': 3343} |
| `windowRouterPssKb` | {'int': 3343} |
| `x11vncPssKb` | {'int': 3343} |
| `xfcePanelPssKb` | {'int': 3343} |
| `xfwm4PssKb` | {'int': 3343} |
| `xvfbPssKb` | {'int': 3343} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 694} |
| `kind` | {'str': 694} |
| `source` | {'str': 694} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3343 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
