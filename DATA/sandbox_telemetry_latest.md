# sandbox_telemetry_parse — 2026-12-29 21:02:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2059268 lines=2929
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1329 |
| `process_role_sample` | 1329 |
| `store_fuse_start` | 263 |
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
| `chromeBrowserPssKb` | {'int': 1329} |
| `chromeGpuPssKb` | {'int': 1329} |
| `chromeOtherPssKb` | {'int': 1329} |
| `chromeProcesses` | {'int': 1329} |
| `chromeProfiles` | {'int': 1329} |
| `chromeRendererMaxPssKb` | {'int': 1329} |
| `chromeRendererPssKb` | {'int': 1329} |
| `chromeRenderers` | {'int': 1329} |
| `chromeTabs` | {'int': 1329} |
| `chromeTabsProbedProfiles` | {'int': 1329} |
| `chromeUtilityPssKb` | {'int': 1329} |
| `desktopPssKb` | {'int': 1329} |
| `hostPssKb` | {'int': 1329} |
| `initMode` | {'str': 1329} |
| `kind` | {'str': 1329} |
| `memAvailableKb` | {'int': 1329} |
| `memTotalKb` | {'int': 1329} |
| `memoryTuning` | {'bool': 1329} |
| `otherPssKb` | {'int': 1329} |
| `processes` | {'int': 1329} |
| `pssFallbackProcesses` | {'int': 1329} |
| `pssShmemKb` | {'int': 1329} |
| `shmemKb` | {'int': 1329} |
| `systemdProcesses` | {'int': 1329} |
| `systemdPssKb` | {'int': 1329} |
| `tmpfsDevShmKb` | {'int': 1329} |
| `tmpfsOtherKb` | {'int': 1329} |
| `tmpfsRunKb` | {'int': 1329} |
| `tmpfsRunUserKb` | {'int': 1329} |
| `tmpfsTailnetKb` | {'int': 1329} |
| `tmpfsTotalUsedKb` | {'int': 1329} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1329} |
| `boundedLogPssKb` | {'int': 1329} |
| `boxNodeOtherPssKb` | {'int': 1329} |
| `boxSystemPssKb` | {'int': 1329} |
| `cookiePersistPssKb` | {'int': 1329} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1329} |
| `desktopOtherPssKb` | {'int': 1329} |
| `egressTunnelPssKb` | {'int': 1329} |
| `execDaemonPrimaryPssKb` | {'int': 1329} |
| `execDaemonWindowProcesses` | {'int': 1329} |
| `execDaemonWindowPssKb` | {'int': 1329} |
| `exitWatchPssKb` | {'int': 1329} |
| `kind` | {'str': 1329} |
| `memoryTuning` | {'bool': 1329} |
| `memoryWatchPssKb` | {'int': 1329} |
| `picomPssKb` | {'int': 1329} |
| `playwrightServerPssKb` | {'int': 1329} |
| `playwrightWorkerPssKb` | {'int': 1329} |
| `sandHostPssKb` | {'int': 1329} |
| `sessionSyncPssKb` | {'int': 1329} |
| `storeFusePssKb` | {'int': 1329} |
| `supervisorPssKb` | {'int': 1329} |
| `systemdJournaldPssKb` | {'int': 1329} |
| `systemdOtherPssKb` | {'int': 1329} |
| `trustAnchorsPssKb` | {'int': 1329} |
| `uaGovernorPssKb` | {'int': 1329} |
| `unrecognizedNodeProcesses` | {'int': 1329} |
| `unrecognizedNodePssKb` | {'int': 1329} |
| `unrecognizedOtherPssKb` | {'int': 1329} |
| `webBotAuthPssKb` | {'int': 1329} |
| `websockifyPssKb` | {'int': 1329} |
| `windowRouterPssKb` | {'int': 1329} |
| `x11vncPssKb` | {'int': 1329} |
| `xfcePanelPssKb` | {'int': 1329} |
| `xfwm4PssKb` | {'int': 1329} |
| `xvfbPssKb` | {'int': 1329} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 263} |
| `kind` | {'str': 263} |
| `source` | {'str': 263} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1329 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
