# sandbox_telemetry_parse — 2026-12-31 19:31:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5090169 lines=7259
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3284 |
| `process_role_sample` | 3284 |
| `store_fuse_start` | 679 |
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
| `chromeBrowserPssKb` | {'int': 3284} |
| `chromeGpuPssKb` | {'int': 3284} |
| `chromeOtherPssKb` | {'int': 3284} |
| `chromeProcesses` | {'int': 3284} |
| `chromeProfiles` | {'int': 3284} |
| `chromeRendererMaxPssKb` | {'int': 3284} |
| `chromeRendererPssKb` | {'int': 3284} |
| `chromeRenderers` | {'int': 3284} |
| `chromeTabs` | {'int': 3284} |
| `chromeTabsProbedProfiles` | {'int': 3284} |
| `chromeUtilityPssKb` | {'int': 3284} |
| `desktopPssKb` | {'int': 3284} |
| `hostPssKb` | {'int': 3284} |
| `initMode` | {'str': 3284} |
| `kind` | {'str': 3284} |
| `memAvailableKb` | {'int': 3284} |
| `memTotalKb` | {'int': 3284} |
| `memoryTuning` | {'bool': 3284} |
| `otherPssKb` | {'int': 3284} |
| `processes` | {'int': 3284} |
| `pssFallbackProcesses` | {'int': 3284} |
| `pssShmemKb` | {'int': 3284} |
| `shmemKb` | {'int': 3284} |
| `systemdProcesses` | {'int': 3284} |
| `systemdPssKb` | {'int': 3284} |
| `tmpfsDevShmKb` | {'int': 3284} |
| `tmpfsOtherKb` | {'int': 3284} |
| `tmpfsRunKb` | {'int': 3284} |
| `tmpfsRunUserKb` | {'int': 3284} |
| `tmpfsTailnetKb` | {'int': 3284} |
| `tmpfsTotalUsedKb` | {'int': 3284} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3284} |
| `boundedLogPssKb` | {'int': 3284} |
| `boxNodeOtherPssKb` | {'int': 3284} |
| `boxSystemPssKb` | {'int': 3284} |
| `cookiePersistPssKb` | {'int': 3284} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3284} |
| `desktopOtherPssKb` | {'int': 3284} |
| `egressTunnelPssKb` | {'int': 3284} |
| `execDaemonPrimaryPssKb` | {'int': 3284} |
| `execDaemonWindowProcesses` | {'int': 3284} |
| `execDaemonWindowPssKb` | {'int': 3284} |
| `exitWatchPssKb` | {'int': 3284} |
| `kind` | {'str': 3284} |
| `memoryTuning` | {'bool': 3284} |
| `memoryWatchPssKb` | {'int': 3284} |
| `picomPssKb` | {'int': 3284} |
| `playwrightServerPssKb` | {'int': 3284} |
| `playwrightWorkerPssKb` | {'int': 3284} |
| `sandHostPssKb` | {'int': 3284} |
| `sessionSyncPssKb` | {'int': 3284} |
| `storeFusePssKb` | {'int': 3284} |
| `supervisorPssKb` | {'int': 3284} |
| `systemdJournaldPssKb` | {'int': 3284} |
| `systemdOtherPssKb` | {'int': 3284} |
| `trustAnchorsPssKb` | {'int': 3284} |
| `uaGovernorPssKb` | {'int': 3284} |
| `unrecognizedNodeProcesses` | {'int': 3284} |
| `unrecognizedNodePssKb` | {'int': 3284} |
| `unrecognizedOtherPssKb` | {'int': 3284} |
| `webBotAuthPssKb` | {'int': 3284} |
| `websockifyPssKb` | {'int': 3284} |
| `windowRouterPssKb` | {'int': 3284} |
| `x11vncPssKb` | {'int': 3284} |
| `xfcePanelPssKb` | {'int': 3284} |
| `xfwm4PssKb` | {'int': 3284} |
| `xvfbPssKb` | {'int': 3284} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 679} |
| `kind` | {'str': 679} |
| `source` | {'str': 679} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3284 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
