# sandbox_telemetry_parse — 2026-12-30 01:25:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2345671 lines=3334
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1514 |
| `process_role_sample` | 1514 |
| `store_fuse_start` | 298 |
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
| `chromeBrowserPssKb` | {'int': 1514} |
| `chromeGpuPssKb` | {'int': 1514} |
| `chromeOtherPssKb` | {'int': 1514} |
| `chromeProcesses` | {'int': 1514} |
| `chromeProfiles` | {'int': 1514} |
| `chromeRendererMaxPssKb` | {'int': 1514} |
| `chromeRendererPssKb` | {'int': 1514} |
| `chromeRenderers` | {'int': 1514} |
| `chromeTabs` | {'int': 1514} |
| `chromeTabsProbedProfiles` | {'int': 1514} |
| `chromeUtilityPssKb` | {'int': 1514} |
| `desktopPssKb` | {'int': 1514} |
| `hostPssKb` | {'int': 1514} |
| `initMode` | {'str': 1514} |
| `kind` | {'str': 1514} |
| `memAvailableKb` | {'int': 1514} |
| `memTotalKb` | {'int': 1514} |
| `memoryTuning` | {'bool': 1514} |
| `otherPssKb` | {'int': 1514} |
| `processes` | {'int': 1514} |
| `pssFallbackProcesses` | {'int': 1514} |
| `pssShmemKb` | {'int': 1514} |
| `shmemKb` | {'int': 1514} |
| `systemdProcesses` | {'int': 1514} |
| `systemdPssKb` | {'int': 1514} |
| `tmpfsDevShmKb` | {'int': 1514} |
| `tmpfsOtherKb` | {'int': 1514} |
| `tmpfsRunKb` | {'int': 1514} |
| `tmpfsRunUserKb` | {'int': 1514} |
| `tmpfsTailnetKb` | {'int': 1514} |
| `tmpfsTotalUsedKb` | {'int': 1514} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1514} |
| `boundedLogPssKb` | {'int': 1514} |
| `boxNodeOtherPssKb` | {'int': 1514} |
| `boxSystemPssKb` | {'int': 1514} |
| `cookiePersistPssKb` | {'int': 1514} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1514} |
| `desktopOtherPssKb` | {'int': 1514} |
| `egressTunnelPssKb` | {'int': 1514} |
| `execDaemonPrimaryPssKb` | {'int': 1514} |
| `execDaemonWindowProcesses` | {'int': 1514} |
| `execDaemonWindowPssKb` | {'int': 1514} |
| `exitWatchPssKb` | {'int': 1514} |
| `kind` | {'str': 1514} |
| `memoryTuning` | {'bool': 1514} |
| `memoryWatchPssKb` | {'int': 1514} |
| `picomPssKb` | {'int': 1514} |
| `playwrightServerPssKb` | {'int': 1514} |
| `playwrightWorkerPssKb` | {'int': 1514} |
| `sandHostPssKb` | {'int': 1514} |
| `sessionSyncPssKb` | {'int': 1514} |
| `storeFusePssKb` | {'int': 1514} |
| `supervisorPssKb` | {'int': 1514} |
| `systemdJournaldPssKb` | {'int': 1514} |
| `systemdOtherPssKb` | {'int': 1514} |
| `trustAnchorsPssKb` | {'int': 1514} |
| `uaGovernorPssKb` | {'int': 1514} |
| `unrecognizedNodeProcesses` | {'int': 1514} |
| `unrecognizedNodePssKb` | {'int': 1514} |
| `unrecognizedOtherPssKb` | {'int': 1514} |
| `webBotAuthPssKb` | {'int': 1514} |
| `websockifyPssKb` | {'int': 1514} |
| `windowRouterPssKb` | {'int': 1514} |
| `x11vncPssKb` | {'int': 1514} |
| `xfcePanelPssKb` | {'int': 1514} |
| `xfwm4PssKb` | {'int': 1514} |
| `xvfbPssKb` | {'int': 1514} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 298} |
| `kind` | {'str': 298} |
| `source` | {'str': 298} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1514 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
