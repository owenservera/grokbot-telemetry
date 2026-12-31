# sandbox_telemetry_parse — 2026-12-31 19:01:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5057551 lines=7212
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3263 |
| `process_role_sample` | 3263 |
| `store_fuse_start` | 674 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3263} |
| `chromeGpuPssKb` | {'int': 3263} |
| `chromeOtherPssKb` | {'int': 3263} |
| `chromeProcesses` | {'int': 3263} |
| `chromeProfiles` | {'int': 3263} |
| `chromeRendererMaxPssKb` | {'int': 3263} |
| `chromeRendererPssKb` | {'int': 3263} |
| `chromeRenderers` | {'int': 3263} |
| `chromeTabs` | {'int': 3263} |
| `chromeTabsProbedProfiles` | {'int': 3263} |
| `chromeUtilityPssKb` | {'int': 3263} |
| `desktopPssKb` | {'int': 3263} |
| `hostPssKb` | {'int': 3263} |
| `initMode` | {'str': 3263} |
| `kind` | {'str': 3263} |
| `memAvailableKb` | {'int': 3263} |
| `memTotalKb` | {'int': 3263} |
| `memoryTuning` | {'bool': 3263} |
| `otherPssKb` | {'int': 3263} |
| `processes` | {'int': 3263} |
| `pssFallbackProcesses` | {'int': 3263} |
| `pssShmemKb` | {'int': 3263} |
| `shmemKb` | {'int': 3263} |
| `systemdProcesses` | {'int': 3263} |
| `systemdPssKb` | {'int': 3263} |
| `tmpfsDevShmKb` | {'int': 3263} |
| `tmpfsOtherKb` | {'int': 3263} |
| `tmpfsRunKb` | {'int': 3263} |
| `tmpfsRunUserKb` | {'int': 3263} |
| `tmpfsTailnetKb` | {'int': 3263} |
| `tmpfsTotalUsedKb` | {'int': 3263} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3263} |
| `boundedLogPssKb` | {'int': 3263} |
| `boxNodeOtherPssKb` | {'int': 3263} |
| `boxSystemPssKb` | {'int': 3263} |
| `cookiePersistPssKb` | {'int': 3263} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3263} |
| `desktopOtherPssKb` | {'int': 3263} |
| `egressTunnelPssKb` | {'int': 3263} |
| `execDaemonPrimaryPssKb` | {'int': 3263} |
| `execDaemonWindowProcesses` | {'int': 3263} |
| `execDaemonWindowPssKb` | {'int': 3263} |
| `exitWatchPssKb` | {'int': 3263} |
| `kind` | {'str': 3263} |
| `memoryTuning` | {'bool': 3263} |
| `memoryWatchPssKb` | {'int': 3263} |
| `picomPssKb` | {'int': 3263} |
| `playwrightServerPssKb` | {'int': 3263} |
| `playwrightWorkerPssKb` | {'int': 3263} |
| `sandHostPssKb` | {'int': 3263} |
| `sessionSyncPssKb` | {'int': 3263} |
| `storeFusePssKb` | {'int': 3263} |
| `supervisorPssKb` | {'int': 3263} |
| `systemdJournaldPssKb` | {'int': 3263} |
| `systemdOtherPssKb` | {'int': 3263} |
| `trustAnchorsPssKb` | {'int': 3263} |
| `uaGovernorPssKb` | {'int': 3263} |
| `unrecognizedNodeProcesses` | {'int': 3263} |
| `unrecognizedNodePssKb` | {'int': 3263} |
| `unrecognizedOtherPssKb` | {'int': 3263} |
| `webBotAuthPssKb` | {'int': 3263} |
| `websockifyPssKb` | {'int': 3263} |
| `windowRouterPssKb` | {'int': 3263} |
| `x11vncPssKb` | {'int': 3263} |
| `xfcePanelPssKb` | {'int': 3263} |
| `xfwm4PssKb` | {'int': 3263} |
| `xvfbPssKb` | {'int': 3263} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 674} |
| `kind` | {'str': 674} |
| `source` | {'str': 674} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3263 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
