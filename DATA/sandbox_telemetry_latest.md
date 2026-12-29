# sandbox_telemetry_parse — 2026-12-29 13:02:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1526694 lines=2176
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 985 |
| `process_role_sample` | 985 |
| `store_fuse_start` | 198 |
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
| `chromeBrowserPssKb` | {'int': 985} |
| `chromeGpuPssKb` | {'int': 985} |
| `chromeOtherPssKb` | {'int': 985} |
| `chromeProcesses` | {'int': 985} |
| `chromeProfiles` | {'int': 985} |
| `chromeRendererMaxPssKb` | {'int': 985} |
| `chromeRendererPssKb` | {'int': 985} |
| `chromeRenderers` | {'int': 985} |
| `chromeTabs` | {'int': 985} |
| `chromeTabsProbedProfiles` | {'int': 985} |
| `chromeUtilityPssKb` | {'int': 985} |
| `desktopPssKb` | {'int': 985} |
| `hostPssKb` | {'int': 985} |
| `initMode` | {'str': 985} |
| `kind` | {'str': 985} |
| `memAvailableKb` | {'int': 985} |
| `memTotalKb` | {'int': 985} |
| `memoryTuning` | {'bool': 985} |
| `otherPssKb` | {'int': 985} |
| `processes` | {'int': 985} |
| `pssFallbackProcesses` | {'int': 985} |
| `pssShmemKb` | {'int': 985} |
| `shmemKb` | {'int': 985} |
| `systemdProcesses` | {'int': 985} |
| `systemdPssKb` | {'int': 985} |
| `tmpfsDevShmKb` | {'int': 985} |
| `tmpfsOtherKb` | {'int': 985} |
| `tmpfsRunKb` | {'int': 985} |
| `tmpfsRunUserKb` | {'int': 985} |
| `tmpfsTailnetKb` | {'int': 985} |
| `tmpfsTotalUsedKb` | {'int': 985} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 985} |
| `boundedLogPssKb` | {'int': 985} |
| `boxNodeOtherPssKb` | {'int': 985} |
| `boxSystemPssKb` | {'int': 985} |
| `cookiePersistPssKb` | {'int': 985} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 985} |
| `desktopOtherPssKb` | {'int': 985} |
| `egressTunnelPssKb` | {'int': 985} |
| `execDaemonPrimaryPssKb` | {'int': 985} |
| `execDaemonWindowProcesses` | {'int': 985} |
| `execDaemonWindowPssKb` | {'int': 985} |
| `exitWatchPssKb` | {'int': 985} |
| `kind` | {'str': 985} |
| `memoryTuning` | {'bool': 985} |
| `memoryWatchPssKb` | {'int': 985} |
| `picomPssKb` | {'int': 985} |
| `playwrightServerPssKb` | {'int': 985} |
| `playwrightWorkerPssKb` | {'int': 985} |
| `sandHostPssKb` | {'int': 985} |
| `sessionSyncPssKb` | {'int': 985} |
| `storeFusePssKb` | {'int': 985} |
| `supervisorPssKb` | {'int': 985} |
| `systemdJournaldPssKb` | {'int': 985} |
| `systemdOtherPssKb` | {'int': 985} |
| `trustAnchorsPssKb` | {'int': 985} |
| `uaGovernorPssKb` | {'int': 985} |
| `unrecognizedNodeProcesses` | {'int': 985} |
| `unrecognizedNodePssKb` | {'int': 985} |
| `unrecognizedOtherPssKb` | {'int': 985} |
| `webBotAuthPssKb` | {'int': 985} |
| `websockifyPssKb` | {'int': 985} |
| `windowRouterPssKb` | {'int': 985} |
| `x11vncPssKb` | {'int': 985} |
| `xfcePanelPssKb` | {'int': 985} |
| `xfwm4PssKb` | {'int': 985} |
| `xvfbPssKb` | {'int': 985} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 198} |
| `kind` | {'str': 198} |
| `source` | {'str': 198} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=985 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
