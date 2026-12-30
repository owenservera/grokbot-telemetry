# sandbox_telemetry_parse — 2026-12-30 16:09:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3330735 lines=4729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2150 |
| `process_role_sample` | 2150 |
| `store_fuse_start` | 421 |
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
| `chromeBrowserPssKb` | {'int': 2150} |
| `chromeGpuPssKb` | {'int': 2150} |
| `chromeOtherPssKb` | {'int': 2150} |
| `chromeProcesses` | {'int': 2150} |
| `chromeProfiles` | {'int': 2150} |
| `chromeRendererMaxPssKb` | {'int': 2150} |
| `chromeRendererPssKb` | {'int': 2150} |
| `chromeRenderers` | {'int': 2150} |
| `chromeTabs` | {'int': 2150} |
| `chromeTabsProbedProfiles` | {'int': 2150} |
| `chromeUtilityPssKb` | {'int': 2150} |
| `desktopPssKb` | {'int': 2150} |
| `hostPssKb` | {'int': 2150} |
| `initMode` | {'str': 2150} |
| `kind` | {'str': 2150} |
| `memAvailableKb` | {'int': 2150} |
| `memTotalKb` | {'int': 2150} |
| `memoryTuning` | {'bool': 2150} |
| `otherPssKb` | {'int': 2150} |
| `processes` | {'int': 2150} |
| `pssFallbackProcesses` | {'int': 2150} |
| `pssShmemKb` | {'int': 2150} |
| `shmemKb` | {'int': 2150} |
| `systemdProcesses` | {'int': 2150} |
| `systemdPssKb` | {'int': 2150} |
| `tmpfsDevShmKb` | {'int': 2150} |
| `tmpfsOtherKb` | {'int': 2150} |
| `tmpfsRunKb` | {'int': 2150} |
| `tmpfsRunUserKb` | {'int': 2150} |
| `tmpfsTailnetKb` | {'int': 2150} |
| `tmpfsTotalUsedKb` | {'int': 2150} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2150} |
| `boundedLogPssKb` | {'int': 2150} |
| `boxNodeOtherPssKb` | {'int': 2150} |
| `boxSystemPssKb` | {'int': 2150} |
| `cookiePersistPssKb` | {'int': 2150} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2150} |
| `desktopOtherPssKb` | {'int': 2150} |
| `egressTunnelPssKb` | {'int': 2150} |
| `execDaemonPrimaryPssKb` | {'int': 2150} |
| `execDaemonWindowProcesses` | {'int': 2150} |
| `execDaemonWindowPssKb` | {'int': 2150} |
| `exitWatchPssKb` | {'int': 2150} |
| `kind` | {'str': 2150} |
| `memoryTuning` | {'bool': 2150} |
| `memoryWatchPssKb` | {'int': 2150} |
| `picomPssKb` | {'int': 2150} |
| `playwrightServerPssKb` | {'int': 2150} |
| `playwrightWorkerPssKb` | {'int': 2150} |
| `sandHostPssKb` | {'int': 2150} |
| `sessionSyncPssKb` | {'int': 2150} |
| `storeFusePssKb` | {'int': 2150} |
| `supervisorPssKb` | {'int': 2150} |
| `systemdJournaldPssKb` | {'int': 2150} |
| `systemdOtherPssKb` | {'int': 2150} |
| `trustAnchorsPssKb` | {'int': 2150} |
| `uaGovernorPssKb` | {'int': 2150} |
| `unrecognizedNodeProcesses` | {'int': 2150} |
| `unrecognizedNodePssKb` | {'int': 2150} |
| `unrecognizedOtherPssKb` | {'int': 2150} |
| `webBotAuthPssKb` | {'int': 2150} |
| `websockifyPssKb` | {'int': 2150} |
| `windowRouterPssKb` | {'int': 2150} |
| `x11vncPssKb` | {'int': 2150} |
| `xfcePanelPssKb` | {'int': 2150} |
| `xfwm4PssKb` | {'int': 2150} |
| `xvfbPssKb` | {'int': 2150} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 421} |
| `kind` | {'str': 421} |
| `source` | {'str': 421} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2150 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
