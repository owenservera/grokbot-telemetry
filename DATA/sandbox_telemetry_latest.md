# sandbox_telemetry_parse — 2026-12-30 02:12:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2399911 lines=3411
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1549 |
| `process_role_sample` | 1549 |
| `store_fuse_start` | 305 |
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
| `chromeBrowserPssKb` | {'int': 1549} |
| `chromeGpuPssKb` | {'int': 1549} |
| `chromeOtherPssKb` | {'int': 1549} |
| `chromeProcesses` | {'int': 1549} |
| `chromeProfiles` | {'int': 1549} |
| `chromeRendererMaxPssKb` | {'int': 1549} |
| `chromeRendererPssKb` | {'int': 1549} |
| `chromeRenderers` | {'int': 1549} |
| `chromeTabs` | {'int': 1549} |
| `chromeTabsProbedProfiles` | {'int': 1549} |
| `chromeUtilityPssKb` | {'int': 1549} |
| `desktopPssKb` | {'int': 1549} |
| `hostPssKb` | {'int': 1549} |
| `initMode` | {'str': 1549} |
| `kind` | {'str': 1549} |
| `memAvailableKb` | {'int': 1549} |
| `memTotalKb` | {'int': 1549} |
| `memoryTuning` | {'bool': 1549} |
| `otherPssKb` | {'int': 1549} |
| `processes` | {'int': 1549} |
| `pssFallbackProcesses` | {'int': 1549} |
| `pssShmemKb` | {'int': 1549} |
| `shmemKb` | {'int': 1549} |
| `systemdProcesses` | {'int': 1549} |
| `systemdPssKb` | {'int': 1549} |
| `tmpfsDevShmKb` | {'int': 1549} |
| `tmpfsOtherKb` | {'int': 1549} |
| `tmpfsRunKb` | {'int': 1549} |
| `tmpfsRunUserKb` | {'int': 1549} |
| `tmpfsTailnetKb` | {'int': 1549} |
| `tmpfsTotalUsedKb` | {'int': 1549} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1549} |
| `boundedLogPssKb` | {'int': 1549} |
| `boxNodeOtherPssKb` | {'int': 1549} |
| `boxSystemPssKb` | {'int': 1549} |
| `cookiePersistPssKb` | {'int': 1549} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1549} |
| `desktopOtherPssKb` | {'int': 1549} |
| `egressTunnelPssKb` | {'int': 1549} |
| `execDaemonPrimaryPssKb` | {'int': 1549} |
| `execDaemonWindowProcesses` | {'int': 1549} |
| `execDaemonWindowPssKb` | {'int': 1549} |
| `exitWatchPssKb` | {'int': 1549} |
| `kind` | {'str': 1549} |
| `memoryTuning` | {'bool': 1549} |
| `memoryWatchPssKb` | {'int': 1549} |
| `picomPssKb` | {'int': 1549} |
| `playwrightServerPssKb` | {'int': 1549} |
| `playwrightWorkerPssKb` | {'int': 1549} |
| `sandHostPssKb` | {'int': 1549} |
| `sessionSyncPssKb` | {'int': 1549} |
| `storeFusePssKb` | {'int': 1549} |
| `supervisorPssKb` | {'int': 1549} |
| `systemdJournaldPssKb` | {'int': 1549} |
| `systemdOtherPssKb` | {'int': 1549} |
| `trustAnchorsPssKb` | {'int': 1549} |
| `uaGovernorPssKb` | {'int': 1549} |
| `unrecognizedNodeProcesses` | {'int': 1549} |
| `unrecognizedNodePssKb` | {'int': 1549} |
| `unrecognizedOtherPssKb` | {'int': 1549} |
| `webBotAuthPssKb` | {'int': 1549} |
| `websockifyPssKb` | {'int': 1549} |
| `windowRouterPssKb` | {'int': 1549} |
| `x11vncPssKb` | {'int': 1549} |
| `xfcePanelPssKb` | {'int': 1549} |
| `xfwm4PssKb` | {'int': 1549} |
| `xvfbPssKb` | {'int': 1549} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 305} |
| `kind` | {'str': 305} |
| `source` | {'str': 305} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1549 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
