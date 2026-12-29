# sandbox_telemetry_parse — 2026-12-29 03:57:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=919978 lines=1319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 593 |
| `process_role_sample` | 593 |
| `store_fuse_start` | 125 |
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
| `chromeBrowserPssKb` | {'int': 593} |
| `chromeGpuPssKb` | {'int': 593} |
| `chromeOtherPssKb` | {'int': 593} |
| `chromeProcesses` | {'int': 593} |
| `chromeProfiles` | {'int': 593} |
| `chromeRendererMaxPssKb` | {'int': 593} |
| `chromeRendererPssKb` | {'int': 593} |
| `chromeRenderers` | {'int': 593} |
| `chromeTabs` | {'int': 593} |
| `chromeTabsProbedProfiles` | {'int': 593} |
| `chromeUtilityPssKb` | {'int': 593} |
| `desktopPssKb` | {'int': 593} |
| `hostPssKb` | {'int': 593} |
| `initMode` | {'str': 593} |
| `kind` | {'str': 593} |
| `memAvailableKb` | {'int': 593} |
| `memTotalKb` | {'int': 593} |
| `memoryTuning` | {'bool': 593} |
| `otherPssKb` | {'int': 593} |
| `processes` | {'int': 593} |
| `pssFallbackProcesses` | {'int': 593} |
| `pssShmemKb` | {'int': 593} |
| `shmemKb` | {'int': 593} |
| `systemdProcesses` | {'int': 593} |
| `systemdPssKb` | {'int': 593} |
| `tmpfsDevShmKb` | {'int': 593} |
| `tmpfsOtherKb` | {'int': 593} |
| `tmpfsRunKb` | {'int': 593} |
| `tmpfsRunUserKb` | {'int': 593} |
| `tmpfsTailnetKb` | {'int': 593} |
| `tmpfsTotalUsedKb` | {'int': 593} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 593} |
| `boundedLogPssKb` | {'int': 593} |
| `boxNodeOtherPssKb` | {'int': 593} |
| `boxSystemPssKb` | {'int': 593} |
| `cookiePersistPssKb` | {'int': 593} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 593} |
| `desktopOtherPssKb` | {'int': 593} |
| `egressTunnelPssKb` | {'int': 593} |
| `execDaemonPrimaryPssKb` | {'int': 593} |
| `execDaemonWindowProcesses` | {'int': 593} |
| `execDaemonWindowPssKb` | {'int': 593} |
| `exitWatchPssKb` | {'int': 593} |
| `kind` | {'str': 593} |
| `memoryTuning` | {'bool': 593} |
| `memoryWatchPssKb` | {'int': 593} |
| `picomPssKb` | {'int': 593} |
| `playwrightServerPssKb` | {'int': 593} |
| `playwrightWorkerPssKb` | {'int': 593} |
| `sandHostPssKb` | {'int': 593} |
| `sessionSyncPssKb` | {'int': 593} |
| `storeFusePssKb` | {'int': 593} |
| `supervisorPssKb` | {'int': 593} |
| `systemdJournaldPssKb` | {'int': 593} |
| `systemdOtherPssKb` | {'int': 593} |
| `trustAnchorsPssKb` | {'int': 593} |
| `uaGovernorPssKb` | {'int': 593} |
| `unrecognizedNodeProcesses` | {'int': 593} |
| `unrecognizedNodePssKb` | {'int': 593} |
| `unrecognizedOtherPssKb` | {'int': 593} |
| `webBotAuthPssKb` | {'int': 593} |
| `websockifyPssKb` | {'int': 593} |
| `windowRouterPssKb` | {'int': 593} |
| `x11vncPssKb` | {'int': 593} |
| `xfcePanelPssKb` | {'int': 593} |
| `xfwm4PssKb` | {'int': 593} |
| `xvfbPssKb` | {'int': 593} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 125} |
| `kind` | {'str': 125} |
| `source` | {'str': 125} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=593 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
