# sandbox_telemetry_parse — 2026-12-30 02:25:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2419915 lines=3438
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1562 |
| `process_role_sample` | 1562 |
| `store_fuse_start` | 306 |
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
| `chromeBrowserPssKb` | {'int': 1562} |
| `chromeGpuPssKb` | {'int': 1562} |
| `chromeOtherPssKb` | {'int': 1562} |
| `chromeProcesses` | {'int': 1562} |
| `chromeProfiles` | {'int': 1562} |
| `chromeRendererMaxPssKb` | {'int': 1562} |
| `chromeRendererPssKb` | {'int': 1562} |
| `chromeRenderers` | {'int': 1562} |
| `chromeTabs` | {'int': 1562} |
| `chromeTabsProbedProfiles` | {'int': 1562} |
| `chromeUtilityPssKb` | {'int': 1562} |
| `desktopPssKb` | {'int': 1562} |
| `hostPssKb` | {'int': 1562} |
| `initMode` | {'str': 1562} |
| `kind` | {'str': 1562} |
| `memAvailableKb` | {'int': 1562} |
| `memTotalKb` | {'int': 1562} |
| `memoryTuning` | {'bool': 1562} |
| `otherPssKb` | {'int': 1562} |
| `processes` | {'int': 1562} |
| `pssFallbackProcesses` | {'int': 1562} |
| `pssShmemKb` | {'int': 1562} |
| `shmemKb` | {'int': 1562} |
| `systemdProcesses` | {'int': 1562} |
| `systemdPssKb` | {'int': 1562} |
| `tmpfsDevShmKb` | {'int': 1562} |
| `tmpfsOtherKb` | {'int': 1562} |
| `tmpfsRunKb` | {'int': 1562} |
| `tmpfsRunUserKb` | {'int': 1562} |
| `tmpfsTailnetKb` | {'int': 1562} |
| `tmpfsTotalUsedKb` | {'int': 1562} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1562} |
| `boundedLogPssKb` | {'int': 1562} |
| `boxNodeOtherPssKb` | {'int': 1562} |
| `boxSystemPssKb` | {'int': 1562} |
| `cookiePersistPssKb` | {'int': 1562} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1562} |
| `desktopOtherPssKb` | {'int': 1562} |
| `egressTunnelPssKb` | {'int': 1562} |
| `execDaemonPrimaryPssKb` | {'int': 1562} |
| `execDaemonWindowProcesses` | {'int': 1562} |
| `execDaemonWindowPssKb` | {'int': 1562} |
| `exitWatchPssKb` | {'int': 1562} |
| `kind` | {'str': 1562} |
| `memoryTuning` | {'bool': 1562} |
| `memoryWatchPssKb` | {'int': 1562} |
| `picomPssKb` | {'int': 1562} |
| `playwrightServerPssKb` | {'int': 1562} |
| `playwrightWorkerPssKb` | {'int': 1562} |
| `sandHostPssKb` | {'int': 1562} |
| `sessionSyncPssKb` | {'int': 1562} |
| `storeFusePssKb` | {'int': 1562} |
| `supervisorPssKb` | {'int': 1562} |
| `systemdJournaldPssKb` | {'int': 1562} |
| `systemdOtherPssKb` | {'int': 1562} |
| `trustAnchorsPssKb` | {'int': 1562} |
| `uaGovernorPssKb` | {'int': 1562} |
| `unrecognizedNodeProcesses` | {'int': 1562} |
| `unrecognizedNodePssKb` | {'int': 1562} |
| `unrecognizedOtherPssKb` | {'int': 1562} |
| `webBotAuthPssKb` | {'int': 1562} |
| `websockifyPssKb` | {'int': 1562} |
| `windowRouterPssKb` | {'int': 1562} |
| `x11vncPssKb` | {'int': 1562} |
| `xfcePanelPssKb` | {'int': 1562} |
| `xfwm4PssKb` | {'int': 1562} |
| `xvfbPssKb` | {'int': 1562} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 306} |
| `kind` | {'str': 306} |
| `source` | {'str': 306} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1562 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
