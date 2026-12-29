# sandbox_telemetry_parse — 2026-12-29 23:45:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2243397 lines=3188
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1448 |
| `process_role_sample` | 1448 |
| `store_fuse_start` | 284 |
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
| `chromeBrowserPssKb` | {'int': 1448} |
| `chromeGpuPssKb` | {'int': 1448} |
| `chromeOtherPssKb` | {'int': 1448} |
| `chromeProcesses` | {'int': 1448} |
| `chromeProfiles` | {'int': 1448} |
| `chromeRendererMaxPssKb` | {'int': 1448} |
| `chromeRendererPssKb` | {'int': 1448} |
| `chromeRenderers` | {'int': 1448} |
| `chromeTabs` | {'int': 1448} |
| `chromeTabsProbedProfiles` | {'int': 1448} |
| `chromeUtilityPssKb` | {'int': 1448} |
| `desktopPssKb` | {'int': 1448} |
| `hostPssKb` | {'int': 1448} |
| `initMode` | {'str': 1448} |
| `kind` | {'str': 1448} |
| `memAvailableKb` | {'int': 1448} |
| `memTotalKb` | {'int': 1448} |
| `memoryTuning` | {'bool': 1448} |
| `otherPssKb` | {'int': 1448} |
| `processes` | {'int': 1448} |
| `pssFallbackProcesses` | {'int': 1448} |
| `pssShmemKb` | {'int': 1448} |
| `shmemKb` | {'int': 1448} |
| `systemdProcesses` | {'int': 1448} |
| `systemdPssKb` | {'int': 1448} |
| `tmpfsDevShmKb` | {'int': 1448} |
| `tmpfsOtherKb` | {'int': 1448} |
| `tmpfsRunKb` | {'int': 1448} |
| `tmpfsRunUserKb` | {'int': 1448} |
| `tmpfsTailnetKb` | {'int': 1448} |
| `tmpfsTotalUsedKb` | {'int': 1448} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1448} |
| `boundedLogPssKb` | {'int': 1448} |
| `boxNodeOtherPssKb` | {'int': 1448} |
| `boxSystemPssKb` | {'int': 1448} |
| `cookiePersistPssKb` | {'int': 1448} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1448} |
| `desktopOtherPssKb` | {'int': 1448} |
| `egressTunnelPssKb` | {'int': 1448} |
| `execDaemonPrimaryPssKb` | {'int': 1448} |
| `execDaemonWindowProcesses` | {'int': 1448} |
| `execDaemonWindowPssKb` | {'int': 1448} |
| `exitWatchPssKb` | {'int': 1448} |
| `kind` | {'str': 1448} |
| `memoryTuning` | {'bool': 1448} |
| `memoryWatchPssKb` | {'int': 1448} |
| `picomPssKb` | {'int': 1448} |
| `playwrightServerPssKb` | {'int': 1448} |
| `playwrightWorkerPssKb` | {'int': 1448} |
| `sandHostPssKb` | {'int': 1448} |
| `sessionSyncPssKb` | {'int': 1448} |
| `storeFusePssKb` | {'int': 1448} |
| `supervisorPssKb` | {'int': 1448} |
| `systemdJournaldPssKb` | {'int': 1448} |
| `systemdOtherPssKb` | {'int': 1448} |
| `trustAnchorsPssKb` | {'int': 1448} |
| `uaGovernorPssKb` | {'int': 1448} |
| `unrecognizedNodeProcesses` | {'int': 1448} |
| `unrecognizedNodePssKb` | {'int': 1448} |
| `unrecognizedOtherPssKb` | {'int': 1448} |
| `webBotAuthPssKb` | {'int': 1448} |
| `websockifyPssKb` | {'int': 1448} |
| `windowRouterPssKb` | {'int': 1448} |
| `x11vncPssKb` | {'int': 1448} |
| `xfcePanelPssKb` | {'int': 1448} |
| `xfwm4PssKb` | {'int': 1448} |
| `xvfbPssKb` | {'int': 1448} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 284} |
| `kind` | {'str': 284} |
| `source` | {'str': 284} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1448 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
