# sandbox_telemetry_parse — 2026-12-30 23:36:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3827057 lines=5440
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2470 |
| `process_role_sample` | 2470 |
| `store_fuse_start` | 488 |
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
| `chromeBrowserPssKb` | {'int': 2470} |
| `chromeGpuPssKb` | {'int': 2470} |
| `chromeOtherPssKb` | {'int': 2470} |
| `chromeProcesses` | {'int': 2470} |
| `chromeProfiles` | {'int': 2470} |
| `chromeRendererMaxPssKb` | {'int': 2470} |
| `chromeRendererPssKb` | {'int': 2470} |
| `chromeRenderers` | {'int': 2470} |
| `chromeTabs` | {'int': 2470} |
| `chromeTabsProbedProfiles` | {'int': 2470} |
| `chromeUtilityPssKb` | {'int': 2470} |
| `desktopPssKb` | {'int': 2470} |
| `hostPssKb` | {'int': 2470} |
| `initMode` | {'str': 2470} |
| `kind` | {'str': 2470} |
| `memAvailableKb` | {'int': 2470} |
| `memTotalKb` | {'int': 2470} |
| `memoryTuning` | {'bool': 2470} |
| `otherPssKb` | {'int': 2470} |
| `processes` | {'int': 2470} |
| `pssFallbackProcesses` | {'int': 2470} |
| `pssShmemKb` | {'int': 2470} |
| `shmemKb` | {'int': 2470} |
| `systemdProcesses` | {'int': 2470} |
| `systemdPssKb` | {'int': 2470} |
| `tmpfsDevShmKb` | {'int': 2470} |
| `tmpfsOtherKb` | {'int': 2470} |
| `tmpfsRunKb` | {'int': 2470} |
| `tmpfsRunUserKb` | {'int': 2470} |
| `tmpfsTailnetKb` | {'int': 2470} |
| `tmpfsTotalUsedKb` | {'int': 2470} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2470} |
| `boundedLogPssKb` | {'int': 2470} |
| `boxNodeOtherPssKb` | {'int': 2470} |
| `boxSystemPssKb` | {'int': 2470} |
| `cookiePersistPssKb` | {'int': 2470} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2470} |
| `desktopOtherPssKb` | {'int': 2470} |
| `egressTunnelPssKb` | {'int': 2470} |
| `execDaemonPrimaryPssKb` | {'int': 2470} |
| `execDaemonWindowProcesses` | {'int': 2470} |
| `execDaemonWindowPssKb` | {'int': 2470} |
| `exitWatchPssKb` | {'int': 2470} |
| `kind` | {'str': 2470} |
| `memoryTuning` | {'bool': 2470} |
| `memoryWatchPssKb` | {'int': 2470} |
| `picomPssKb` | {'int': 2470} |
| `playwrightServerPssKb` | {'int': 2470} |
| `playwrightWorkerPssKb` | {'int': 2470} |
| `sandHostPssKb` | {'int': 2470} |
| `sessionSyncPssKb` | {'int': 2470} |
| `storeFusePssKb` | {'int': 2470} |
| `supervisorPssKb` | {'int': 2470} |
| `systemdJournaldPssKb` | {'int': 2470} |
| `systemdOtherPssKb` | {'int': 2470} |
| `trustAnchorsPssKb` | {'int': 2470} |
| `uaGovernorPssKb` | {'int': 2470} |
| `unrecognizedNodeProcesses` | {'int': 2470} |
| `unrecognizedNodePssKb` | {'int': 2470} |
| `unrecognizedOtherPssKb` | {'int': 2470} |
| `webBotAuthPssKb` | {'int': 2470} |
| `websockifyPssKb` | {'int': 2470} |
| `windowRouterPssKb` | {'int': 2470} |
| `x11vncPssKb` | {'int': 2470} |
| `xfcePanelPssKb` | {'int': 2470} |
| `xfwm4PssKb` | {'int': 2470} |
| `xvfbPssKb` | {'int': 2470} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 488} |
| `kind` | {'str': 488} |
| `source` | {'str': 488} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2470 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
