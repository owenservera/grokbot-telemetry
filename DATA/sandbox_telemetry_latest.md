# sandbox_telemetry_parse — 2026-12-29 06:31:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1096417 lines=1568
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 707 |
| `process_role_sample` | 707 |
| `store_fuse_start` | 146 |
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
| `chromeBrowserPssKb` | {'int': 707} |
| `chromeGpuPssKb` | {'int': 707} |
| `chromeOtherPssKb` | {'int': 707} |
| `chromeProcesses` | {'int': 707} |
| `chromeProfiles` | {'int': 707} |
| `chromeRendererMaxPssKb` | {'int': 707} |
| `chromeRendererPssKb` | {'int': 707} |
| `chromeRenderers` | {'int': 707} |
| `chromeTabs` | {'int': 707} |
| `chromeTabsProbedProfiles` | {'int': 707} |
| `chromeUtilityPssKb` | {'int': 707} |
| `desktopPssKb` | {'int': 707} |
| `hostPssKb` | {'int': 707} |
| `initMode` | {'str': 707} |
| `kind` | {'str': 707} |
| `memAvailableKb` | {'int': 707} |
| `memTotalKb` | {'int': 707} |
| `memoryTuning` | {'bool': 707} |
| `otherPssKb` | {'int': 707} |
| `processes` | {'int': 707} |
| `pssFallbackProcesses` | {'int': 707} |
| `pssShmemKb` | {'int': 707} |
| `shmemKb` | {'int': 707} |
| `systemdProcesses` | {'int': 707} |
| `systemdPssKb` | {'int': 707} |
| `tmpfsDevShmKb` | {'int': 707} |
| `tmpfsOtherKb` | {'int': 707} |
| `tmpfsRunKb` | {'int': 707} |
| `tmpfsRunUserKb` | {'int': 707} |
| `tmpfsTailnetKb` | {'int': 707} |
| `tmpfsTotalUsedKb` | {'int': 707} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 707} |
| `boundedLogPssKb` | {'int': 707} |
| `boxNodeOtherPssKb` | {'int': 707} |
| `boxSystemPssKb` | {'int': 707} |
| `cookiePersistPssKb` | {'int': 707} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 707} |
| `desktopOtherPssKb` | {'int': 707} |
| `egressTunnelPssKb` | {'int': 707} |
| `execDaemonPrimaryPssKb` | {'int': 707} |
| `execDaemonWindowProcesses` | {'int': 707} |
| `execDaemonWindowPssKb` | {'int': 707} |
| `exitWatchPssKb` | {'int': 707} |
| `kind` | {'str': 707} |
| `memoryTuning` | {'bool': 707} |
| `memoryWatchPssKb` | {'int': 707} |
| `picomPssKb` | {'int': 707} |
| `playwrightServerPssKb` | {'int': 707} |
| `playwrightWorkerPssKb` | {'int': 707} |
| `sandHostPssKb` | {'int': 707} |
| `sessionSyncPssKb` | {'int': 707} |
| `storeFusePssKb` | {'int': 707} |
| `supervisorPssKb` | {'int': 707} |
| `systemdJournaldPssKb` | {'int': 707} |
| `systemdOtherPssKb` | {'int': 707} |
| `trustAnchorsPssKb` | {'int': 707} |
| `uaGovernorPssKb` | {'int': 707} |
| `unrecognizedNodeProcesses` | {'int': 707} |
| `unrecognizedNodePssKb` | {'int': 707} |
| `unrecognizedOtherPssKb` | {'int': 707} |
| `webBotAuthPssKb` | {'int': 707} |
| `websockifyPssKb` | {'int': 707} |
| `windowRouterPssKb` | {'int': 707} |
| `x11vncPssKb` | {'int': 707} |
| `xfcePanelPssKb` | {'int': 707} |
| `xfwm4PssKb` | {'int': 707} |
| `xvfbPssKb` | {'int': 707} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 146} |
| `kind` | {'str': 146} |
| `source` | {'str': 146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=707 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
