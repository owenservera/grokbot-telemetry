# sandbox_telemetry_parse — 2026-12-31 03:00:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4032212 lines=5740
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2602 |
| `process_role_sample` | 2602 |
| `store_fuse_start` | 524 |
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
| `chromeBrowserPssKb` | {'int': 2602} |
| `chromeGpuPssKb` | {'int': 2602} |
| `chromeOtherPssKb` | {'int': 2602} |
| `chromeProcesses` | {'int': 2602} |
| `chromeProfiles` | {'int': 2602} |
| `chromeRendererMaxPssKb` | {'int': 2602} |
| `chromeRendererPssKb` | {'int': 2602} |
| `chromeRenderers` | {'int': 2602} |
| `chromeTabs` | {'int': 2602} |
| `chromeTabsProbedProfiles` | {'int': 2602} |
| `chromeUtilityPssKb` | {'int': 2602} |
| `desktopPssKb` | {'int': 2602} |
| `hostPssKb` | {'int': 2602} |
| `initMode` | {'str': 2602} |
| `kind` | {'str': 2602} |
| `memAvailableKb` | {'int': 2602} |
| `memTotalKb` | {'int': 2602} |
| `memoryTuning` | {'bool': 2602} |
| `otherPssKb` | {'int': 2602} |
| `processes` | {'int': 2602} |
| `pssFallbackProcesses` | {'int': 2602} |
| `pssShmemKb` | {'int': 2602} |
| `shmemKb` | {'int': 2602} |
| `systemdProcesses` | {'int': 2602} |
| `systemdPssKb` | {'int': 2602} |
| `tmpfsDevShmKb` | {'int': 2602} |
| `tmpfsOtherKb` | {'int': 2602} |
| `tmpfsRunKb` | {'int': 2602} |
| `tmpfsRunUserKb` | {'int': 2602} |
| `tmpfsTailnetKb` | {'int': 2602} |
| `tmpfsTotalUsedKb` | {'int': 2602} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2602} |
| `boundedLogPssKb` | {'int': 2602} |
| `boxNodeOtherPssKb` | {'int': 2602} |
| `boxSystemPssKb` | {'int': 2602} |
| `cookiePersistPssKb` | {'int': 2602} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2602} |
| `desktopOtherPssKb` | {'int': 2602} |
| `egressTunnelPssKb` | {'int': 2602} |
| `execDaemonPrimaryPssKb` | {'int': 2602} |
| `execDaemonWindowProcesses` | {'int': 2602} |
| `execDaemonWindowPssKb` | {'int': 2602} |
| `exitWatchPssKb` | {'int': 2602} |
| `kind` | {'str': 2602} |
| `memoryTuning` | {'bool': 2602} |
| `memoryWatchPssKb` | {'int': 2602} |
| `picomPssKb` | {'int': 2602} |
| `playwrightServerPssKb` | {'int': 2602} |
| `playwrightWorkerPssKb` | {'int': 2602} |
| `sandHostPssKb` | {'int': 2602} |
| `sessionSyncPssKb` | {'int': 2602} |
| `storeFusePssKb` | {'int': 2602} |
| `supervisorPssKb` | {'int': 2602} |
| `systemdJournaldPssKb` | {'int': 2602} |
| `systemdOtherPssKb` | {'int': 2602} |
| `trustAnchorsPssKb` | {'int': 2602} |
| `uaGovernorPssKb` | {'int': 2602} |
| `unrecognizedNodeProcesses` | {'int': 2602} |
| `unrecognizedNodePssKb` | {'int': 2602} |
| `unrecognizedOtherPssKb` | {'int': 2602} |
| `webBotAuthPssKb` | {'int': 2602} |
| `websockifyPssKb` | {'int': 2602} |
| `windowRouterPssKb` | {'int': 2602} |
| `x11vncPssKb` | {'int': 2602} |
| `xfcePanelPssKb` | {'int': 2602} |
| `xfwm4PssKb` | {'int': 2602} |
| `xvfbPssKb` | {'int': 2602} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 524} |
| `kind` | {'str': 524} |
| `source` | {'str': 524} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2602 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
