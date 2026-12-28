# sandbox_telemetry_parse — 2026-12-28 20:24:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=408291 lines=590
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 263 |
| `process_role_sample` | 263 |
| `store_fuse_start` | 56 |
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
| `chromeBrowserPssKb` | {'int': 263} |
| `chromeGpuPssKb` | {'int': 263} |
| `chromeOtherPssKb` | {'int': 263} |
| `chromeProcesses` | {'int': 263} |
| `chromeProfiles` | {'int': 263} |
| `chromeRendererMaxPssKb` | {'int': 263} |
| `chromeRendererPssKb` | {'int': 263} |
| `chromeRenderers` | {'int': 263} |
| `chromeTabs` | {'int': 263} |
| `chromeTabsProbedProfiles` | {'int': 263} |
| `chromeUtilityPssKb` | {'int': 263} |
| `desktopPssKb` | {'int': 263} |
| `hostPssKb` | {'int': 263} |
| `initMode` | {'str': 263} |
| `kind` | {'str': 263} |
| `memAvailableKb` | {'int': 263} |
| `memTotalKb` | {'int': 263} |
| `memoryTuning` | {'bool': 263} |
| `otherPssKb` | {'int': 263} |
| `processes` | {'int': 263} |
| `pssFallbackProcesses` | {'int': 263} |
| `pssShmemKb` | {'int': 263} |
| `shmemKb` | {'int': 263} |
| `systemdProcesses` | {'int': 263} |
| `systemdPssKb` | {'int': 263} |
| `tmpfsDevShmKb` | {'int': 263} |
| `tmpfsOtherKb` | {'int': 263} |
| `tmpfsRunKb` | {'int': 263} |
| `tmpfsRunUserKb` | {'int': 263} |
| `tmpfsTailnetKb` | {'int': 263} |
| `tmpfsTotalUsedKb` | {'int': 263} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 263} |
| `boundedLogPssKb` | {'int': 263} |
| `boxNodeOtherPssKb` | {'int': 263} |
| `boxSystemPssKb` | {'int': 263} |
| `cookiePersistPssKb` | {'int': 263} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 263} |
| `desktopOtherPssKb` | {'int': 263} |
| `egressTunnelPssKb` | {'int': 263} |
| `execDaemonPrimaryPssKb` | {'int': 263} |
| `execDaemonWindowProcesses` | {'int': 263} |
| `execDaemonWindowPssKb` | {'int': 263} |
| `exitWatchPssKb` | {'int': 263} |
| `kind` | {'str': 263} |
| `memoryTuning` | {'bool': 263} |
| `memoryWatchPssKb` | {'int': 263} |
| `picomPssKb` | {'int': 263} |
| `playwrightServerPssKb` | {'int': 263} |
| `playwrightWorkerPssKb` | {'int': 263} |
| `sandHostPssKb` | {'int': 263} |
| `sessionSyncPssKb` | {'int': 263} |
| `storeFusePssKb` | {'int': 263} |
| `supervisorPssKb` | {'int': 263} |
| `systemdJournaldPssKb` | {'int': 263} |
| `systemdOtherPssKb` | {'int': 263} |
| `trustAnchorsPssKb` | {'int': 263} |
| `uaGovernorPssKb` | {'int': 263} |
| `unrecognizedNodeProcesses` | {'int': 263} |
| `unrecognizedNodePssKb` | {'int': 263} |
| `unrecognizedOtherPssKb` | {'int': 263} |
| `webBotAuthPssKb` | {'int': 263} |
| `websockifyPssKb` | {'int': 263} |
| `windowRouterPssKb` | {'int': 263} |
| `x11vncPssKb` | {'int': 263} |
| `xfcePanelPssKb` | {'int': 263} |
| `xfwm4PssKb` | {'int': 263} |
| `xvfbPssKb` | {'int': 263} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 56} |
| `kind` | {'str': 56} |
| `source` | {'str': 56} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=263 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
