# sandbox_telemetry_parse — 2026-12-30 19:28:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3540109 lines=5028
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2284 |
| `process_role_sample` | 2284 |
| `store_fuse_start` | 452 |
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
| `chromeBrowserPssKb` | {'int': 2284} |
| `chromeGpuPssKb` | {'int': 2284} |
| `chromeOtherPssKb` | {'int': 2284} |
| `chromeProcesses` | {'int': 2284} |
| `chromeProfiles` | {'int': 2284} |
| `chromeRendererMaxPssKb` | {'int': 2284} |
| `chromeRendererPssKb` | {'int': 2284} |
| `chromeRenderers` | {'int': 2284} |
| `chromeTabs` | {'int': 2284} |
| `chromeTabsProbedProfiles` | {'int': 2284} |
| `chromeUtilityPssKb` | {'int': 2284} |
| `desktopPssKb` | {'int': 2284} |
| `hostPssKb` | {'int': 2284} |
| `initMode` | {'str': 2284} |
| `kind` | {'str': 2284} |
| `memAvailableKb` | {'int': 2284} |
| `memTotalKb` | {'int': 2284} |
| `memoryTuning` | {'bool': 2284} |
| `otherPssKb` | {'int': 2284} |
| `processes` | {'int': 2284} |
| `pssFallbackProcesses` | {'int': 2284} |
| `pssShmemKb` | {'int': 2284} |
| `shmemKb` | {'int': 2284} |
| `systemdProcesses` | {'int': 2284} |
| `systemdPssKb` | {'int': 2284} |
| `tmpfsDevShmKb` | {'int': 2284} |
| `tmpfsOtherKb` | {'int': 2284} |
| `tmpfsRunKb` | {'int': 2284} |
| `tmpfsRunUserKb` | {'int': 2284} |
| `tmpfsTailnetKb` | {'int': 2284} |
| `tmpfsTotalUsedKb` | {'int': 2284} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2284} |
| `boundedLogPssKb` | {'int': 2284} |
| `boxNodeOtherPssKb` | {'int': 2284} |
| `boxSystemPssKb` | {'int': 2284} |
| `cookiePersistPssKb` | {'int': 2284} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2284} |
| `desktopOtherPssKb` | {'int': 2284} |
| `egressTunnelPssKb` | {'int': 2284} |
| `execDaemonPrimaryPssKb` | {'int': 2284} |
| `execDaemonWindowProcesses` | {'int': 2284} |
| `execDaemonWindowPssKb` | {'int': 2284} |
| `exitWatchPssKb` | {'int': 2284} |
| `kind` | {'str': 2284} |
| `memoryTuning` | {'bool': 2284} |
| `memoryWatchPssKb` | {'int': 2284} |
| `picomPssKb` | {'int': 2284} |
| `playwrightServerPssKb` | {'int': 2284} |
| `playwrightWorkerPssKb` | {'int': 2284} |
| `sandHostPssKb` | {'int': 2284} |
| `sessionSyncPssKb` | {'int': 2284} |
| `storeFusePssKb` | {'int': 2284} |
| `supervisorPssKb` | {'int': 2284} |
| `systemdJournaldPssKb` | {'int': 2284} |
| `systemdOtherPssKb` | {'int': 2284} |
| `trustAnchorsPssKb` | {'int': 2284} |
| `uaGovernorPssKb` | {'int': 2284} |
| `unrecognizedNodeProcesses` | {'int': 2284} |
| `unrecognizedNodePssKb` | {'int': 2284} |
| `unrecognizedOtherPssKb` | {'int': 2284} |
| `webBotAuthPssKb` | {'int': 2284} |
| `websockifyPssKb` | {'int': 2284} |
| `windowRouterPssKb` | {'int': 2284} |
| `x11vncPssKb` | {'int': 2284} |
| `xfcePanelPssKb` | {'int': 2284} |
| `xfwm4PssKb` | {'int': 2284} |
| `xvfbPssKb` | {'int': 2284} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 452} |
| `kind` | {'str': 452} |
| `source` | {'str': 452} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2284 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
