# sandbox_telemetry_parse — 2026-12-30 01:55:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2385886 lines=3390
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1540 |
| `process_role_sample` | 1540 |
| `store_fuse_start` | 302 |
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
| `chromeBrowserPssKb` | {'int': 1540} |
| `chromeGpuPssKb` | {'int': 1540} |
| `chromeOtherPssKb` | {'int': 1540} |
| `chromeProcesses` | {'int': 1540} |
| `chromeProfiles` | {'int': 1540} |
| `chromeRendererMaxPssKb` | {'int': 1540} |
| `chromeRendererPssKb` | {'int': 1540} |
| `chromeRenderers` | {'int': 1540} |
| `chromeTabs` | {'int': 1540} |
| `chromeTabsProbedProfiles` | {'int': 1540} |
| `chromeUtilityPssKb` | {'int': 1540} |
| `desktopPssKb` | {'int': 1540} |
| `hostPssKb` | {'int': 1540} |
| `initMode` | {'str': 1540} |
| `kind` | {'str': 1540} |
| `memAvailableKb` | {'int': 1540} |
| `memTotalKb` | {'int': 1540} |
| `memoryTuning` | {'bool': 1540} |
| `otherPssKb` | {'int': 1540} |
| `processes` | {'int': 1540} |
| `pssFallbackProcesses` | {'int': 1540} |
| `pssShmemKb` | {'int': 1540} |
| `shmemKb` | {'int': 1540} |
| `systemdProcesses` | {'int': 1540} |
| `systemdPssKb` | {'int': 1540} |
| `tmpfsDevShmKb` | {'int': 1540} |
| `tmpfsOtherKb` | {'int': 1540} |
| `tmpfsRunKb` | {'int': 1540} |
| `tmpfsRunUserKb` | {'int': 1540} |
| `tmpfsTailnetKb` | {'int': 1540} |
| `tmpfsTotalUsedKb` | {'int': 1540} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1540} |
| `boundedLogPssKb` | {'int': 1540} |
| `boxNodeOtherPssKb` | {'int': 1540} |
| `boxSystemPssKb` | {'int': 1540} |
| `cookiePersistPssKb` | {'int': 1540} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1540} |
| `desktopOtherPssKb` | {'int': 1540} |
| `egressTunnelPssKb` | {'int': 1540} |
| `execDaemonPrimaryPssKb` | {'int': 1540} |
| `execDaemonWindowProcesses` | {'int': 1540} |
| `execDaemonWindowPssKb` | {'int': 1540} |
| `exitWatchPssKb` | {'int': 1540} |
| `kind` | {'str': 1540} |
| `memoryTuning` | {'bool': 1540} |
| `memoryWatchPssKb` | {'int': 1540} |
| `picomPssKb` | {'int': 1540} |
| `playwrightServerPssKb` | {'int': 1540} |
| `playwrightWorkerPssKb` | {'int': 1540} |
| `sandHostPssKb` | {'int': 1540} |
| `sessionSyncPssKb` | {'int': 1540} |
| `storeFusePssKb` | {'int': 1540} |
| `supervisorPssKb` | {'int': 1540} |
| `systemdJournaldPssKb` | {'int': 1540} |
| `systemdOtherPssKb` | {'int': 1540} |
| `trustAnchorsPssKb` | {'int': 1540} |
| `uaGovernorPssKb` | {'int': 1540} |
| `unrecognizedNodeProcesses` | {'int': 1540} |
| `unrecognizedNodePssKb` | {'int': 1540} |
| `unrecognizedOtherPssKb` | {'int': 1540} |
| `webBotAuthPssKb` | {'int': 1540} |
| `websockifyPssKb` | {'int': 1540} |
| `windowRouterPssKb` | {'int': 1540} |
| `x11vncPssKb` | {'int': 1540} |
| `xfcePanelPssKb` | {'int': 1540} |
| `xfwm4PssKb` | {'int': 1540} |
| `xvfbPssKb` | {'int': 1540} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 302} |
| `kind` | {'str': 302} |
| `source` | {'str': 302} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1540 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
