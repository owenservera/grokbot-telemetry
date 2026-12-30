# sandbox_telemetry_parse — 2026-12-30 14:14:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3206833 lines=4554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2070 |
| `process_role_sample` | 2070 |
| `store_fuse_start` | 406 |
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
| `chromeBrowserPssKb` | {'int': 2070} |
| `chromeGpuPssKb` | {'int': 2070} |
| `chromeOtherPssKb` | {'int': 2070} |
| `chromeProcesses` | {'int': 2070} |
| `chromeProfiles` | {'int': 2070} |
| `chromeRendererMaxPssKb` | {'int': 2070} |
| `chromeRendererPssKb` | {'int': 2070} |
| `chromeRenderers` | {'int': 2070} |
| `chromeTabs` | {'int': 2070} |
| `chromeTabsProbedProfiles` | {'int': 2070} |
| `chromeUtilityPssKb` | {'int': 2070} |
| `desktopPssKb` | {'int': 2070} |
| `hostPssKb` | {'int': 2070} |
| `initMode` | {'str': 2070} |
| `kind` | {'str': 2070} |
| `memAvailableKb` | {'int': 2070} |
| `memTotalKb` | {'int': 2070} |
| `memoryTuning` | {'bool': 2070} |
| `otherPssKb` | {'int': 2070} |
| `processes` | {'int': 2070} |
| `pssFallbackProcesses` | {'int': 2070} |
| `pssShmemKb` | {'int': 2070} |
| `shmemKb` | {'int': 2070} |
| `systemdProcesses` | {'int': 2070} |
| `systemdPssKb` | {'int': 2070} |
| `tmpfsDevShmKb` | {'int': 2070} |
| `tmpfsOtherKb` | {'int': 2070} |
| `tmpfsRunKb` | {'int': 2070} |
| `tmpfsRunUserKb` | {'int': 2070} |
| `tmpfsTailnetKb` | {'int': 2070} |
| `tmpfsTotalUsedKb` | {'int': 2070} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2070} |
| `boundedLogPssKb` | {'int': 2070} |
| `boxNodeOtherPssKb` | {'int': 2070} |
| `boxSystemPssKb` | {'int': 2070} |
| `cookiePersistPssKb` | {'int': 2070} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2070} |
| `desktopOtherPssKb` | {'int': 2070} |
| `egressTunnelPssKb` | {'int': 2070} |
| `execDaemonPrimaryPssKb` | {'int': 2070} |
| `execDaemonWindowProcesses` | {'int': 2070} |
| `execDaemonWindowPssKb` | {'int': 2070} |
| `exitWatchPssKb` | {'int': 2070} |
| `kind` | {'str': 2070} |
| `memoryTuning` | {'bool': 2070} |
| `memoryWatchPssKb` | {'int': 2070} |
| `picomPssKb` | {'int': 2070} |
| `playwrightServerPssKb` | {'int': 2070} |
| `playwrightWorkerPssKb` | {'int': 2070} |
| `sandHostPssKb` | {'int': 2070} |
| `sessionSyncPssKb` | {'int': 2070} |
| `storeFusePssKb` | {'int': 2070} |
| `supervisorPssKb` | {'int': 2070} |
| `systemdJournaldPssKb` | {'int': 2070} |
| `systemdOtherPssKb` | {'int': 2070} |
| `trustAnchorsPssKb` | {'int': 2070} |
| `uaGovernorPssKb` | {'int': 2070} |
| `unrecognizedNodeProcesses` | {'int': 2070} |
| `unrecognizedNodePssKb` | {'int': 2070} |
| `unrecognizedOtherPssKb` | {'int': 2070} |
| `webBotAuthPssKb` | {'int': 2070} |
| `websockifyPssKb` | {'int': 2070} |
| `windowRouterPssKb` | {'int': 2070} |
| `x11vncPssKb` | {'int': 2070} |
| `xfcePanelPssKb` | {'int': 2070} |
| `xfwm4PssKb` | {'int': 2070} |
| `xvfbPssKb` | {'int': 2070} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 406} |
| `kind` | {'str': 406} |
| `source` | {'str': 406} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2070 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
