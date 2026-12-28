# sandbox_telemetry_parse — 2026-12-28 15:30:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=79654 lines=119
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 51 |
| `process_role_sample` | 51 |
| `store_fuse_start` | 9 |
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
| `chromeBrowserPssKb` | {'int': 51} |
| `chromeGpuPssKb` | {'int': 51} |
| `chromeOtherPssKb` | {'int': 51} |
| `chromeProcesses` | {'int': 51} |
| `chromeProfiles` | {'int': 51} |
| `chromeRendererMaxPssKb` | {'int': 51} |
| `chromeRendererPssKb` | {'int': 51} |
| `chromeRenderers` | {'int': 51} |
| `chromeTabs` | {'int': 51} |
| `chromeTabsProbedProfiles` | {'int': 51} |
| `chromeUtilityPssKb` | {'int': 51} |
| `desktopPssKb` | {'int': 51} |
| `hostPssKb` | {'int': 51} |
| `initMode` | {'str': 51} |
| `kind` | {'str': 51} |
| `memAvailableKb` | {'int': 51} |
| `memTotalKb` | {'int': 51} |
| `memoryTuning` | {'bool': 51} |
| `otherPssKb` | {'int': 51} |
| `processes` | {'int': 51} |
| `pssFallbackProcesses` | {'int': 51} |
| `pssShmemKb` | {'int': 51} |
| `shmemKb` | {'int': 51} |
| `systemdProcesses` | {'int': 51} |
| `systemdPssKb` | {'int': 51} |
| `tmpfsDevShmKb` | {'int': 51} |
| `tmpfsOtherKb` | {'int': 51} |
| `tmpfsRunKb` | {'int': 51} |
| `tmpfsRunUserKb` | {'int': 51} |
| `tmpfsTailnetKb` | {'int': 51} |
| `tmpfsTotalUsedKb` | {'int': 51} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 51} |
| `boundedLogPssKb` | {'int': 51} |
| `boxNodeOtherPssKb` | {'int': 51} |
| `boxSystemPssKb` | {'int': 51} |
| `cookiePersistPssKb` | {'int': 51} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 51} |
| `desktopOtherPssKb` | {'int': 51} |
| `egressTunnelPssKb` | {'int': 51} |
| `execDaemonPrimaryPssKb` | {'int': 51} |
| `execDaemonWindowProcesses` | {'int': 51} |
| `execDaemonWindowPssKb` | {'int': 51} |
| `exitWatchPssKb` | {'int': 51} |
| `kind` | {'str': 51} |
| `memoryTuning` | {'bool': 51} |
| `memoryWatchPssKb` | {'int': 51} |
| `picomPssKb` | {'int': 51} |
| `playwrightServerPssKb` | {'int': 51} |
| `playwrightWorkerPssKb` | {'int': 51} |
| `sandHostPssKb` | {'int': 51} |
| `sessionSyncPssKb` | {'int': 51} |
| `storeFusePssKb` | {'int': 51} |
| `supervisorPssKb` | {'int': 51} |
| `systemdJournaldPssKb` | {'int': 51} |
| `systemdOtherPssKb` | {'int': 51} |
| `trustAnchorsPssKb` | {'int': 51} |
| `uaGovernorPssKb` | {'int': 51} |
| `unrecognizedNodeProcesses` | {'int': 51} |
| `unrecognizedNodePssKb` | {'int': 51} |
| `unrecognizedOtherPssKb` | {'int': 51} |
| `webBotAuthPssKb` | {'int': 51} |
| `websockifyPssKb` | {'int': 51} |
| `windowRouterPssKb` | {'int': 51} |
| `x11vncPssKb` | {'int': 51} |
| `xfcePanelPssKb` | {'int': 51} |
| `xfwm4PssKb` | {'int': 51} |
| `xvfbPssKb` | {'int': 51} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 9} |
| `kind` | {'str': 9} |
| `source` | {'str': 9} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=51 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
