# sandbox_telemetry_parse — 2026-12-29 14:18:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1596648 lines=2279
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1030 |
| `process_role_sample` | 1030 |
| `store_fuse_start` | 211 |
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
| `chromeBrowserPssKb` | {'int': 1030} |
| `chromeGpuPssKb` | {'int': 1030} |
| `chromeOtherPssKb` | {'int': 1030} |
| `chromeProcesses` | {'int': 1030} |
| `chromeProfiles` | {'int': 1030} |
| `chromeRendererMaxPssKb` | {'int': 1030} |
| `chromeRendererPssKb` | {'int': 1030} |
| `chromeRenderers` | {'int': 1030} |
| `chromeTabs` | {'int': 1030} |
| `chromeTabsProbedProfiles` | {'int': 1030} |
| `chromeUtilityPssKb` | {'int': 1030} |
| `desktopPssKb` | {'int': 1030} |
| `hostPssKb` | {'int': 1030} |
| `initMode` | {'str': 1030} |
| `kind` | {'str': 1030} |
| `memAvailableKb` | {'int': 1030} |
| `memTotalKb` | {'int': 1030} |
| `memoryTuning` | {'bool': 1030} |
| `otherPssKb` | {'int': 1030} |
| `processes` | {'int': 1030} |
| `pssFallbackProcesses` | {'int': 1030} |
| `pssShmemKb` | {'int': 1030} |
| `shmemKb` | {'int': 1030} |
| `systemdProcesses` | {'int': 1030} |
| `systemdPssKb` | {'int': 1030} |
| `tmpfsDevShmKb` | {'int': 1030} |
| `tmpfsOtherKb` | {'int': 1030} |
| `tmpfsRunKb` | {'int': 1030} |
| `tmpfsRunUserKb` | {'int': 1030} |
| `tmpfsTailnetKb` | {'int': 1030} |
| `tmpfsTotalUsedKb` | {'int': 1030} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1030} |
| `boundedLogPssKb` | {'int': 1030} |
| `boxNodeOtherPssKb` | {'int': 1030} |
| `boxSystemPssKb` | {'int': 1030} |
| `cookiePersistPssKb` | {'int': 1030} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1030} |
| `desktopOtherPssKb` | {'int': 1030} |
| `egressTunnelPssKb` | {'int': 1030} |
| `execDaemonPrimaryPssKb` | {'int': 1030} |
| `execDaemonWindowProcesses` | {'int': 1030} |
| `execDaemonWindowPssKb` | {'int': 1030} |
| `exitWatchPssKb` | {'int': 1030} |
| `kind` | {'str': 1030} |
| `memoryTuning` | {'bool': 1030} |
| `memoryWatchPssKb` | {'int': 1030} |
| `picomPssKb` | {'int': 1030} |
| `playwrightServerPssKb` | {'int': 1030} |
| `playwrightWorkerPssKb` | {'int': 1030} |
| `sandHostPssKb` | {'int': 1030} |
| `sessionSyncPssKb` | {'int': 1030} |
| `storeFusePssKb` | {'int': 1030} |
| `supervisorPssKb` | {'int': 1030} |
| `systemdJournaldPssKb` | {'int': 1030} |
| `systemdOtherPssKb` | {'int': 1030} |
| `trustAnchorsPssKb` | {'int': 1030} |
| `uaGovernorPssKb` | {'int': 1030} |
| `unrecognizedNodeProcesses` | {'int': 1030} |
| `unrecognizedNodePssKb` | {'int': 1030} |
| `unrecognizedOtherPssKb` | {'int': 1030} |
| `webBotAuthPssKb` | {'int': 1030} |
| `websockifyPssKb` | {'int': 1030} |
| `windowRouterPssKb` | {'int': 1030} |
| `x11vncPssKb` | {'int': 1030} |
| `xfcePanelPssKb` | {'int': 1030} |
| `xfwm4PssKb` | {'int': 1030} |
| `xvfbPssKb` | {'int': 1030} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 211} |
| `kind` | {'str': 211} |
| `source` | {'str': 211} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1030 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
