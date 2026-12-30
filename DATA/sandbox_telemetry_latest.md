# sandbox_telemetry_parse — 2026-12-30 20:27:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3609844 lines=5129
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2330 |
| `process_role_sample` | 2330 |
| `store_fuse_start` | 459 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2330} |
| `chromeGpuPssKb` | {'int': 2330} |
| `chromeOtherPssKb` | {'int': 2330} |
| `chromeProcesses` | {'int': 2330} |
| `chromeProfiles` | {'int': 2330} |
| `chromeRendererMaxPssKb` | {'int': 2330} |
| `chromeRendererPssKb` | {'int': 2330} |
| `chromeRenderers` | {'int': 2330} |
| `chromeTabs` | {'int': 2330} |
| `chromeTabsProbedProfiles` | {'int': 2330} |
| `chromeUtilityPssKb` | {'int': 2330} |
| `desktopPssKb` | {'int': 2330} |
| `hostPssKb` | {'int': 2330} |
| `initMode` | {'str': 2330} |
| `kind` | {'str': 2330} |
| `memAvailableKb` | {'int': 2330} |
| `memTotalKb` | {'int': 2330} |
| `memoryTuning` | {'bool': 2330} |
| `otherPssKb` | {'int': 2330} |
| `processes` | {'int': 2330} |
| `pssFallbackProcesses` | {'int': 2330} |
| `pssShmemKb` | {'int': 2330} |
| `shmemKb` | {'int': 2330} |
| `systemdProcesses` | {'int': 2330} |
| `systemdPssKb` | {'int': 2330} |
| `tmpfsDevShmKb` | {'int': 2330} |
| `tmpfsOtherKb` | {'int': 2330} |
| `tmpfsRunKb` | {'int': 2330} |
| `tmpfsRunUserKb` | {'int': 2330} |
| `tmpfsTailnetKb` | {'int': 2330} |
| `tmpfsTotalUsedKb` | {'int': 2330} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2330} |
| `boundedLogPssKb` | {'int': 2330} |
| `boxNodeOtherPssKb` | {'int': 2330} |
| `boxSystemPssKb` | {'int': 2330} |
| `cookiePersistPssKb` | {'int': 2330} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2330} |
| `desktopOtherPssKb` | {'int': 2330} |
| `egressTunnelPssKb` | {'int': 2330} |
| `execDaemonPrimaryPssKb` | {'int': 2330} |
| `execDaemonWindowProcesses` | {'int': 2330} |
| `execDaemonWindowPssKb` | {'int': 2330} |
| `exitWatchPssKb` | {'int': 2330} |
| `kind` | {'str': 2330} |
| `memoryTuning` | {'bool': 2330} |
| `memoryWatchPssKb` | {'int': 2330} |
| `picomPssKb` | {'int': 2330} |
| `playwrightServerPssKb` | {'int': 2330} |
| `playwrightWorkerPssKb` | {'int': 2330} |
| `sandHostPssKb` | {'int': 2330} |
| `sessionSyncPssKb` | {'int': 2330} |
| `storeFusePssKb` | {'int': 2330} |
| `supervisorPssKb` | {'int': 2330} |
| `systemdJournaldPssKb` | {'int': 2330} |
| `systemdOtherPssKb` | {'int': 2330} |
| `trustAnchorsPssKb` | {'int': 2330} |
| `uaGovernorPssKb` | {'int': 2330} |
| `unrecognizedNodeProcesses` | {'int': 2330} |
| `unrecognizedNodePssKb` | {'int': 2330} |
| `unrecognizedOtherPssKb` | {'int': 2330} |
| `webBotAuthPssKb` | {'int': 2330} |
| `websockifyPssKb` | {'int': 2330} |
| `windowRouterPssKb` | {'int': 2330} |
| `x11vncPssKb` | {'int': 2330} |
| `xfcePanelPssKb` | {'int': 2330} |
| `xfwm4PssKb` | {'int': 2330} |
| `xvfbPssKb` | {'int': 2330} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 459} |
| `kind` | {'str': 459} |
| `source` | {'str': 459} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2330 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
