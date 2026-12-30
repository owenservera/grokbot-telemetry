# sandbox_telemetry_parse — 2026-12-30 23:19:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3803791 lines=5407
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2455 |
| `process_role_sample` | 2455 |
| `store_fuse_start` | 485 |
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
| `chromeBrowserPssKb` | {'int': 2455} |
| `chromeGpuPssKb` | {'int': 2455} |
| `chromeOtherPssKb` | {'int': 2455} |
| `chromeProcesses` | {'int': 2455} |
| `chromeProfiles` | {'int': 2455} |
| `chromeRendererMaxPssKb` | {'int': 2455} |
| `chromeRendererPssKb` | {'int': 2455} |
| `chromeRenderers` | {'int': 2455} |
| `chromeTabs` | {'int': 2455} |
| `chromeTabsProbedProfiles` | {'int': 2455} |
| `chromeUtilityPssKb` | {'int': 2455} |
| `desktopPssKb` | {'int': 2455} |
| `hostPssKb` | {'int': 2455} |
| `initMode` | {'str': 2455} |
| `kind` | {'str': 2455} |
| `memAvailableKb` | {'int': 2455} |
| `memTotalKb` | {'int': 2455} |
| `memoryTuning` | {'bool': 2455} |
| `otherPssKb` | {'int': 2455} |
| `processes` | {'int': 2455} |
| `pssFallbackProcesses` | {'int': 2455} |
| `pssShmemKb` | {'int': 2455} |
| `shmemKb` | {'int': 2455} |
| `systemdProcesses` | {'int': 2455} |
| `systemdPssKb` | {'int': 2455} |
| `tmpfsDevShmKb` | {'int': 2455} |
| `tmpfsOtherKb` | {'int': 2455} |
| `tmpfsRunKb` | {'int': 2455} |
| `tmpfsRunUserKb` | {'int': 2455} |
| `tmpfsTailnetKb` | {'int': 2455} |
| `tmpfsTotalUsedKb` | {'int': 2455} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2455} |
| `boundedLogPssKb` | {'int': 2455} |
| `boxNodeOtherPssKb` | {'int': 2455} |
| `boxSystemPssKb` | {'int': 2455} |
| `cookiePersistPssKb` | {'int': 2455} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2455} |
| `desktopOtherPssKb` | {'int': 2455} |
| `egressTunnelPssKb` | {'int': 2455} |
| `execDaemonPrimaryPssKb` | {'int': 2455} |
| `execDaemonWindowProcesses` | {'int': 2455} |
| `execDaemonWindowPssKb` | {'int': 2455} |
| `exitWatchPssKb` | {'int': 2455} |
| `kind` | {'str': 2455} |
| `memoryTuning` | {'bool': 2455} |
| `memoryWatchPssKb` | {'int': 2455} |
| `picomPssKb` | {'int': 2455} |
| `playwrightServerPssKb` | {'int': 2455} |
| `playwrightWorkerPssKb` | {'int': 2455} |
| `sandHostPssKb` | {'int': 2455} |
| `sessionSyncPssKb` | {'int': 2455} |
| `storeFusePssKb` | {'int': 2455} |
| `supervisorPssKb` | {'int': 2455} |
| `systemdJournaldPssKb` | {'int': 2455} |
| `systemdOtherPssKb` | {'int': 2455} |
| `trustAnchorsPssKb` | {'int': 2455} |
| `uaGovernorPssKb` | {'int': 2455} |
| `unrecognizedNodeProcesses` | {'int': 2455} |
| `unrecognizedNodePssKb` | {'int': 2455} |
| `unrecognizedOtherPssKb` | {'int': 2455} |
| `webBotAuthPssKb` | {'int': 2455} |
| `websockifyPssKb` | {'int': 2455} |
| `windowRouterPssKb` | {'int': 2455} |
| `x11vncPssKb` | {'int': 2455} |
| `xfcePanelPssKb` | {'int': 2455} |
| `xfwm4PssKb` | {'int': 2455} |
| `xvfbPssKb` | {'int': 2455} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 485} |
| `kind` | {'str': 485} |
| `source` | {'str': 485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2455 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
