# sandbox_telemetry_parse — 2026-12-28 20:58:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=440959 lines=638
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 284 |
| `process_role_sample` | 284 |
| `store_fuse_start` | 62 |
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
| `chromeBrowserPssKb` | {'int': 284} |
| `chromeGpuPssKb` | {'int': 284} |
| `chromeOtherPssKb` | {'int': 284} |
| `chromeProcesses` | {'int': 284} |
| `chromeProfiles` | {'int': 284} |
| `chromeRendererMaxPssKb` | {'int': 284} |
| `chromeRendererPssKb` | {'int': 284} |
| `chromeRenderers` | {'int': 284} |
| `chromeTabs` | {'int': 284} |
| `chromeTabsProbedProfiles` | {'int': 284} |
| `chromeUtilityPssKb` | {'int': 284} |
| `desktopPssKb` | {'int': 284} |
| `hostPssKb` | {'int': 284} |
| `initMode` | {'str': 284} |
| `kind` | {'str': 284} |
| `memAvailableKb` | {'int': 284} |
| `memTotalKb` | {'int': 284} |
| `memoryTuning` | {'bool': 284} |
| `otherPssKb` | {'int': 284} |
| `processes` | {'int': 284} |
| `pssFallbackProcesses` | {'int': 284} |
| `pssShmemKb` | {'int': 284} |
| `shmemKb` | {'int': 284} |
| `systemdProcesses` | {'int': 284} |
| `systemdPssKb` | {'int': 284} |
| `tmpfsDevShmKb` | {'int': 284} |
| `tmpfsOtherKb` | {'int': 284} |
| `tmpfsRunKb` | {'int': 284} |
| `tmpfsRunUserKb` | {'int': 284} |
| `tmpfsTailnetKb` | {'int': 284} |
| `tmpfsTotalUsedKb` | {'int': 284} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 284} |
| `boundedLogPssKb` | {'int': 284} |
| `boxNodeOtherPssKb` | {'int': 284} |
| `boxSystemPssKb` | {'int': 284} |
| `cookiePersistPssKb` | {'int': 284} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 284} |
| `desktopOtherPssKb` | {'int': 284} |
| `egressTunnelPssKb` | {'int': 284} |
| `execDaemonPrimaryPssKb` | {'int': 284} |
| `execDaemonWindowProcesses` | {'int': 284} |
| `execDaemonWindowPssKb` | {'int': 284} |
| `exitWatchPssKb` | {'int': 284} |
| `kind` | {'str': 284} |
| `memoryTuning` | {'bool': 284} |
| `memoryWatchPssKb` | {'int': 284} |
| `picomPssKb` | {'int': 284} |
| `playwrightServerPssKb` | {'int': 284} |
| `playwrightWorkerPssKb` | {'int': 284} |
| `sandHostPssKb` | {'int': 284} |
| `sessionSyncPssKb` | {'int': 284} |
| `storeFusePssKb` | {'int': 284} |
| `supervisorPssKb` | {'int': 284} |
| `systemdJournaldPssKb` | {'int': 284} |
| `systemdOtherPssKb` | {'int': 284} |
| `trustAnchorsPssKb` | {'int': 284} |
| `uaGovernorPssKb` | {'int': 284} |
| `unrecognizedNodeProcesses` | {'int': 284} |
| `unrecognizedNodePssKb` | {'int': 284} |
| `unrecognizedOtherPssKb` | {'int': 284} |
| `webBotAuthPssKb` | {'int': 284} |
| `websockifyPssKb` | {'int': 284} |
| `windowRouterPssKb` | {'int': 284} |
| `x11vncPssKb` | {'int': 284} |
| `xfcePanelPssKb` | {'int': 284} |
| `xfwm4PssKb` | {'int': 284} |
| `xvfbPssKb` | {'int': 284} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 62} |
| `kind` | {'str': 62} |
| `source` | {'str': 62} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=284 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
