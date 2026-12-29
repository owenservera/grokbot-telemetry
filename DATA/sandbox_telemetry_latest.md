# sandbox_telemetry_parse — 2026-12-29 19:23:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1949147 lines=2772
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1258 |
| `process_role_sample` | 1258 |
| `store_fuse_start` | 248 |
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
| `chromeBrowserPssKb` | {'int': 1258} |
| `chromeGpuPssKb` | {'int': 1258} |
| `chromeOtherPssKb` | {'int': 1258} |
| `chromeProcesses` | {'int': 1258} |
| `chromeProfiles` | {'int': 1258} |
| `chromeRendererMaxPssKb` | {'int': 1258} |
| `chromeRendererPssKb` | {'int': 1258} |
| `chromeRenderers` | {'int': 1258} |
| `chromeTabs` | {'int': 1258} |
| `chromeTabsProbedProfiles` | {'int': 1258} |
| `chromeUtilityPssKb` | {'int': 1258} |
| `desktopPssKb` | {'int': 1258} |
| `hostPssKb` | {'int': 1258} |
| `initMode` | {'str': 1258} |
| `kind` | {'str': 1258} |
| `memAvailableKb` | {'int': 1258} |
| `memTotalKb` | {'int': 1258} |
| `memoryTuning` | {'bool': 1258} |
| `otherPssKb` | {'int': 1258} |
| `processes` | {'int': 1258} |
| `pssFallbackProcesses` | {'int': 1258} |
| `pssShmemKb` | {'int': 1258} |
| `shmemKb` | {'int': 1258} |
| `systemdProcesses` | {'int': 1258} |
| `systemdPssKb` | {'int': 1258} |
| `tmpfsDevShmKb` | {'int': 1258} |
| `tmpfsOtherKb` | {'int': 1258} |
| `tmpfsRunKb` | {'int': 1258} |
| `tmpfsRunUserKb` | {'int': 1258} |
| `tmpfsTailnetKb` | {'int': 1258} |
| `tmpfsTotalUsedKb` | {'int': 1258} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1258} |
| `boundedLogPssKb` | {'int': 1258} |
| `boxNodeOtherPssKb` | {'int': 1258} |
| `boxSystemPssKb` | {'int': 1258} |
| `cookiePersistPssKb` | {'int': 1258} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1258} |
| `desktopOtherPssKb` | {'int': 1258} |
| `egressTunnelPssKb` | {'int': 1258} |
| `execDaemonPrimaryPssKb` | {'int': 1258} |
| `execDaemonWindowProcesses` | {'int': 1258} |
| `execDaemonWindowPssKb` | {'int': 1258} |
| `exitWatchPssKb` | {'int': 1258} |
| `kind` | {'str': 1258} |
| `memoryTuning` | {'bool': 1258} |
| `memoryWatchPssKb` | {'int': 1258} |
| `picomPssKb` | {'int': 1258} |
| `playwrightServerPssKb` | {'int': 1258} |
| `playwrightWorkerPssKb` | {'int': 1258} |
| `sandHostPssKb` | {'int': 1258} |
| `sessionSyncPssKb` | {'int': 1258} |
| `storeFusePssKb` | {'int': 1258} |
| `supervisorPssKb` | {'int': 1258} |
| `systemdJournaldPssKb` | {'int': 1258} |
| `systemdOtherPssKb` | {'int': 1258} |
| `trustAnchorsPssKb` | {'int': 1258} |
| `uaGovernorPssKb` | {'int': 1258} |
| `unrecognizedNodeProcesses` | {'int': 1258} |
| `unrecognizedNodePssKb` | {'int': 1258} |
| `unrecognizedOtherPssKb` | {'int': 1258} |
| `webBotAuthPssKb` | {'int': 1258} |
| `websockifyPssKb` | {'int': 1258} |
| `windowRouterPssKb` | {'int': 1258} |
| `x11vncPssKb` | {'int': 1258} |
| `xfcePanelPssKb` | {'int': 1258} |
| `xfwm4PssKb` | {'int': 1258} |
| `xvfbPssKb` | {'int': 1258} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 248} |
| `kind` | {'str': 248} |
| `source` | {'str': 248} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1258 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
