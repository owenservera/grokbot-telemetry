# sandbox_telemetry_parse — 2026-12-29 21:03:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2060804 lines=2931
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1330 |
| `process_role_sample` | 1330 |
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
| `chromeBrowserPssKb` | {'int': 1330} |
| `chromeGpuPssKb` | {'int': 1330} |
| `chromeOtherPssKb` | {'int': 1330} |
| `chromeProcesses` | {'int': 1330} |
| `chromeProfiles` | {'int': 1330} |
| `chromeRendererMaxPssKb` | {'int': 1330} |
| `chromeRendererPssKb` | {'int': 1330} |
| `chromeRenderers` | {'int': 1330} |
| `chromeTabs` | {'int': 1330} |
| `chromeTabsProbedProfiles` | {'int': 1330} |
| `chromeUtilityPssKb` | {'int': 1330} |
| `desktopPssKb` | {'int': 1330} |
| `hostPssKb` | {'int': 1330} |
| `initMode` | {'str': 1330} |
| `kind` | {'str': 1330} |
| `memAvailableKb` | {'int': 1330} |
| `memTotalKb` | {'int': 1330} |
| `memoryTuning` | {'bool': 1330} |
| `otherPssKb` | {'int': 1330} |
| `processes` | {'int': 1330} |
| `pssFallbackProcesses` | {'int': 1330} |
| `pssShmemKb` | {'int': 1330} |
| `shmemKb` | {'int': 1330} |
| `systemdProcesses` | {'int': 1330} |
| `systemdPssKb` | {'int': 1330} |
| `tmpfsDevShmKb` | {'int': 1330} |
| `tmpfsOtherKb` | {'int': 1330} |
| `tmpfsRunKb` | {'int': 1330} |
| `tmpfsRunUserKb` | {'int': 1330} |
| `tmpfsTailnetKb` | {'int': 1330} |
| `tmpfsTotalUsedKb` | {'int': 1330} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1330} |
| `boundedLogPssKb` | {'int': 1330} |
| `boxNodeOtherPssKb` | {'int': 1330} |
| `boxSystemPssKb` | {'int': 1330} |
| `cookiePersistPssKb` | {'int': 1330} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1330} |
| `desktopOtherPssKb` | {'int': 1330} |
| `egressTunnelPssKb` | {'int': 1330} |
| `execDaemonPrimaryPssKb` | {'int': 1330} |
| `execDaemonWindowProcesses` | {'int': 1330} |
| `execDaemonWindowPssKb` | {'int': 1330} |
| `exitWatchPssKb` | {'int': 1330} |
| `kind` | {'str': 1330} |
| `memoryTuning` | {'bool': 1330} |
| `memoryWatchPssKb` | {'int': 1330} |
| `picomPssKb` | {'int': 1330} |
| `playwrightServerPssKb` | {'int': 1330} |
| `playwrightWorkerPssKb` | {'int': 1330} |
| `sandHostPssKb` | {'int': 1330} |
| `sessionSyncPssKb` | {'int': 1330} |
| `storeFusePssKb` | {'int': 1330} |
| `supervisorPssKb` | {'int': 1330} |
| `systemdJournaldPssKb` | {'int': 1330} |
| `systemdOtherPssKb` | {'int': 1330} |
| `trustAnchorsPssKb` | {'int': 1330} |
| `uaGovernorPssKb` | {'int': 1330} |
| `unrecognizedNodeProcesses` | {'int': 1330} |
| `unrecognizedNodePssKb` | {'int': 1330} |
| `unrecognizedOtherPssKb` | {'int': 1330} |
| `webBotAuthPssKb` | {'int': 1330} |
| `websockifyPssKb` | {'int': 1330} |
| `windowRouterPssKb` | {'int': 1330} |
| `x11vncPssKb` | {'int': 1330} |
| `xfcePanelPssKb` | {'int': 1330} |
| `xfwm4PssKb` | {'int': 1330} |
| `xvfbPssKb` | {'int': 1330} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 263} |
| `kind` | {'str': 263} |
| `source` | {'str': 263} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1330 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
