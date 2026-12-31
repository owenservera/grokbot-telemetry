# sandbox_telemetry_parse — 2026-12-31 05:10:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4171538 lines=5937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2692 |
| `process_role_sample` | 2692 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2692} |
| `chromeGpuPssKb` | {'int': 2692} |
| `chromeOtherPssKb` | {'int': 2692} |
| `chromeProcesses` | {'int': 2692} |
| `chromeProfiles` | {'int': 2692} |
| `chromeRendererMaxPssKb` | {'int': 2692} |
| `chromeRendererPssKb` | {'int': 2692} |
| `chromeRenderers` | {'int': 2692} |
| `chromeTabs` | {'int': 2692} |
| `chromeTabsProbedProfiles` | {'int': 2692} |
| `chromeUtilityPssKb` | {'int': 2692} |
| `desktopPssKb` | {'int': 2692} |
| `hostPssKb` | {'int': 2692} |
| `initMode` | {'str': 2692} |
| `kind` | {'str': 2692} |
| `memAvailableKb` | {'int': 2692} |
| `memTotalKb` | {'int': 2692} |
| `memoryTuning` | {'bool': 2692} |
| `otherPssKb` | {'int': 2692} |
| `processes` | {'int': 2692} |
| `pssFallbackProcesses` | {'int': 2692} |
| `pssShmemKb` | {'int': 2692} |
| `shmemKb` | {'int': 2692} |
| `systemdProcesses` | {'int': 2692} |
| `systemdPssKb` | {'int': 2692} |
| `tmpfsDevShmKb` | {'int': 2692} |
| `tmpfsOtherKb` | {'int': 2692} |
| `tmpfsRunKb` | {'int': 2692} |
| `tmpfsRunUserKb` | {'int': 2692} |
| `tmpfsTailnetKb` | {'int': 2692} |
| `tmpfsTotalUsedKb` | {'int': 2692} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2692} |
| `boundedLogPssKb` | {'int': 2692} |
| `boxNodeOtherPssKb` | {'int': 2692} |
| `boxSystemPssKb` | {'int': 2692} |
| `cookiePersistPssKb` | {'int': 2692} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2692} |
| `desktopOtherPssKb` | {'int': 2692} |
| `egressTunnelPssKb` | {'int': 2692} |
| `execDaemonPrimaryPssKb` | {'int': 2692} |
| `execDaemonWindowProcesses` | {'int': 2692} |
| `execDaemonWindowPssKb` | {'int': 2692} |
| `exitWatchPssKb` | {'int': 2692} |
| `kind` | {'str': 2692} |
| `memoryTuning` | {'bool': 2692} |
| `memoryWatchPssKb` | {'int': 2692} |
| `picomPssKb` | {'int': 2692} |
| `playwrightServerPssKb` | {'int': 2692} |
| `playwrightWorkerPssKb` | {'int': 2692} |
| `sandHostPssKb` | {'int': 2692} |
| `sessionSyncPssKb` | {'int': 2692} |
| `storeFusePssKb` | {'int': 2692} |
| `supervisorPssKb` | {'int': 2692} |
| `systemdJournaldPssKb` | {'int': 2692} |
| `systemdOtherPssKb` | {'int': 2692} |
| `trustAnchorsPssKb` | {'int': 2692} |
| `uaGovernorPssKb` | {'int': 2692} |
| `unrecognizedNodeProcesses` | {'int': 2692} |
| `unrecognizedNodePssKb` | {'int': 2692} |
| `unrecognizedOtherPssKb` | {'int': 2692} |
| `webBotAuthPssKb` | {'int': 2692} |
| `websockifyPssKb` | {'int': 2692} |
| `windowRouterPssKb` | {'int': 2692} |
| `x11vncPssKb` | {'int': 2692} |
| `xfcePanelPssKb` | {'int': 2692} |
| `xfwm4PssKb` | {'int': 2692} |
| `xvfbPssKb` | {'int': 2692} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2692 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
