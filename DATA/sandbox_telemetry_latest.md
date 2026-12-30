# sandbox_telemetry_parse — 2026-12-30 03:38:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2495812 lines=3545
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1611 |
| `process_role_sample` | 1611 |
| `store_fuse_start` | 315 |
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
| `chromeBrowserPssKb` | {'int': 1611} |
| `chromeGpuPssKb` | {'int': 1611} |
| `chromeOtherPssKb` | {'int': 1611} |
| `chromeProcesses` | {'int': 1611} |
| `chromeProfiles` | {'int': 1611} |
| `chromeRendererMaxPssKb` | {'int': 1611} |
| `chromeRendererPssKb` | {'int': 1611} |
| `chromeRenderers` | {'int': 1611} |
| `chromeTabs` | {'int': 1611} |
| `chromeTabsProbedProfiles` | {'int': 1611} |
| `chromeUtilityPssKb` | {'int': 1611} |
| `desktopPssKb` | {'int': 1611} |
| `hostPssKb` | {'int': 1611} |
| `initMode` | {'str': 1611} |
| `kind` | {'str': 1611} |
| `memAvailableKb` | {'int': 1611} |
| `memTotalKb` | {'int': 1611} |
| `memoryTuning` | {'bool': 1611} |
| `otherPssKb` | {'int': 1611} |
| `processes` | {'int': 1611} |
| `pssFallbackProcesses` | {'int': 1611} |
| `pssShmemKb` | {'int': 1611} |
| `shmemKb` | {'int': 1611} |
| `systemdProcesses` | {'int': 1611} |
| `systemdPssKb` | {'int': 1611} |
| `tmpfsDevShmKb` | {'int': 1611} |
| `tmpfsOtherKb` | {'int': 1611} |
| `tmpfsRunKb` | {'int': 1611} |
| `tmpfsRunUserKb` | {'int': 1611} |
| `tmpfsTailnetKb` | {'int': 1611} |
| `tmpfsTotalUsedKb` | {'int': 1611} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1611} |
| `boundedLogPssKb` | {'int': 1611} |
| `boxNodeOtherPssKb` | {'int': 1611} |
| `boxSystemPssKb` | {'int': 1611} |
| `cookiePersistPssKb` | {'int': 1611} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1611} |
| `desktopOtherPssKb` | {'int': 1611} |
| `egressTunnelPssKb` | {'int': 1611} |
| `execDaemonPrimaryPssKb` | {'int': 1611} |
| `execDaemonWindowProcesses` | {'int': 1611} |
| `execDaemonWindowPssKb` | {'int': 1611} |
| `exitWatchPssKb` | {'int': 1611} |
| `kind` | {'str': 1611} |
| `memoryTuning` | {'bool': 1611} |
| `memoryWatchPssKb` | {'int': 1611} |
| `picomPssKb` | {'int': 1611} |
| `playwrightServerPssKb` | {'int': 1611} |
| `playwrightWorkerPssKb` | {'int': 1611} |
| `sandHostPssKb` | {'int': 1611} |
| `sessionSyncPssKb` | {'int': 1611} |
| `storeFusePssKb` | {'int': 1611} |
| `supervisorPssKb` | {'int': 1611} |
| `systemdJournaldPssKb` | {'int': 1611} |
| `systemdOtherPssKb` | {'int': 1611} |
| `trustAnchorsPssKb` | {'int': 1611} |
| `uaGovernorPssKb` | {'int': 1611} |
| `unrecognizedNodeProcesses` | {'int': 1611} |
| `unrecognizedNodePssKb` | {'int': 1611} |
| `unrecognizedOtherPssKb` | {'int': 1611} |
| `webBotAuthPssKb` | {'int': 1611} |
| `websockifyPssKb` | {'int': 1611} |
| `windowRouterPssKb` | {'int': 1611} |
| `x11vncPssKb` | {'int': 1611} |
| `xfcePanelPssKb` | {'int': 1611} |
| `xfwm4PssKb` | {'int': 1611} |
| `xvfbPssKb` | {'int': 1611} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 315} |
| `kind` | {'str': 315} |
| `source` | {'str': 315} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1611 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
