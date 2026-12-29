# sandbox_telemetry_parse — 2026-12-29 15:20:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1661766 lines=2373
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1072 |
| `process_role_sample` | 1072 |
| `store_fuse_start` | 221 |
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
| `chromeBrowserPssKb` | {'int': 1072} |
| `chromeGpuPssKb` | {'int': 1072} |
| `chromeOtherPssKb` | {'int': 1072} |
| `chromeProcesses` | {'int': 1072} |
| `chromeProfiles` | {'int': 1072} |
| `chromeRendererMaxPssKb` | {'int': 1072} |
| `chromeRendererPssKb` | {'int': 1072} |
| `chromeRenderers` | {'int': 1072} |
| `chromeTabs` | {'int': 1072} |
| `chromeTabsProbedProfiles` | {'int': 1072} |
| `chromeUtilityPssKb` | {'int': 1072} |
| `desktopPssKb` | {'int': 1072} |
| `hostPssKb` | {'int': 1072} |
| `initMode` | {'str': 1072} |
| `kind` | {'str': 1072} |
| `memAvailableKb` | {'int': 1072} |
| `memTotalKb` | {'int': 1072} |
| `memoryTuning` | {'bool': 1072} |
| `otherPssKb` | {'int': 1072} |
| `processes` | {'int': 1072} |
| `pssFallbackProcesses` | {'int': 1072} |
| `pssShmemKb` | {'int': 1072} |
| `shmemKb` | {'int': 1072} |
| `systemdProcesses` | {'int': 1072} |
| `systemdPssKb` | {'int': 1072} |
| `tmpfsDevShmKb` | {'int': 1072} |
| `tmpfsOtherKb` | {'int': 1072} |
| `tmpfsRunKb` | {'int': 1072} |
| `tmpfsRunUserKb` | {'int': 1072} |
| `tmpfsTailnetKb` | {'int': 1072} |
| `tmpfsTotalUsedKb` | {'int': 1072} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1072} |
| `boundedLogPssKb` | {'int': 1072} |
| `boxNodeOtherPssKb` | {'int': 1072} |
| `boxSystemPssKb` | {'int': 1072} |
| `cookiePersistPssKb` | {'int': 1072} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1072} |
| `desktopOtherPssKb` | {'int': 1072} |
| `egressTunnelPssKb` | {'int': 1072} |
| `execDaemonPrimaryPssKb` | {'int': 1072} |
| `execDaemonWindowProcesses` | {'int': 1072} |
| `execDaemonWindowPssKb` | {'int': 1072} |
| `exitWatchPssKb` | {'int': 1072} |
| `kind` | {'str': 1072} |
| `memoryTuning` | {'bool': 1072} |
| `memoryWatchPssKb` | {'int': 1072} |
| `picomPssKb` | {'int': 1072} |
| `playwrightServerPssKb` | {'int': 1072} |
| `playwrightWorkerPssKb` | {'int': 1072} |
| `sandHostPssKb` | {'int': 1072} |
| `sessionSyncPssKb` | {'int': 1072} |
| `storeFusePssKb` | {'int': 1072} |
| `supervisorPssKb` | {'int': 1072} |
| `systemdJournaldPssKb` | {'int': 1072} |
| `systemdOtherPssKb` | {'int': 1072} |
| `trustAnchorsPssKb` | {'int': 1072} |
| `uaGovernorPssKb` | {'int': 1072} |
| `unrecognizedNodeProcesses` | {'int': 1072} |
| `unrecognizedNodePssKb` | {'int': 1072} |
| `unrecognizedOtherPssKb` | {'int': 1072} |
| `webBotAuthPssKb` | {'int': 1072} |
| `websockifyPssKb` | {'int': 1072} |
| `windowRouterPssKb` | {'int': 1072} |
| `x11vncPssKb` | {'int': 1072} |
| `xfcePanelPssKb` | {'int': 1072} |
| `xfwm4PssKb` | {'int': 1072} |
| `xvfbPssKb` | {'int': 1072} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 221} |
| `kind` | {'str': 221} |
| `source` | {'str': 221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1072 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
