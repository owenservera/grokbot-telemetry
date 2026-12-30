# sandbox_telemetry_parse — 2026-12-30 21:37:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3684504 lines=5238
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2378 |
| `process_role_sample` | 2378 |
| `store_fuse_start` | 472 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2378} |
| `chromeGpuPssKb` | {'int': 2378} |
| `chromeOtherPssKb` | {'int': 2378} |
| `chromeProcesses` | {'int': 2378} |
| `chromeProfiles` | {'int': 2378} |
| `chromeRendererMaxPssKb` | {'int': 2378} |
| `chromeRendererPssKb` | {'int': 2378} |
| `chromeRenderers` | {'int': 2378} |
| `chromeTabs` | {'int': 2378} |
| `chromeTabsProbedProfiles` | {'int': 2378} |
| `chromeUtilityPssKb` | {'int': 2378} |
| `desktopPssKb` | {'int': 2378} |
| `hostPssKb` | {'int': 2378} |
| `initMode` | {'str': 2378} |
| `kind` | {'str': 2378} |
| `memAvailableKb` | {'int': 2378} |
| `memTotalKb` | {'int': 2378} |
| `memoryTuning` | {'bool': 2378} |
| `otherPssKb` | {'int': 2378} |
| `processes` | {'int': 2378} |
| `pssFallbackProcesses` | {'int': 2378} |
| `pssShmemKb` | {'int': 2378} |
| `shmemKb` | {'int': 2378} |
| `systemdProcesses` | {'int': 2378} |
| `systemdPssKb` | {'int': 2378} |
| `tmpfsDevShmKb` | {'int': 2378} |
| `tmpfsOtherKb` | {'int': 2378} |
| `tmpfsRunKb` | {'int': 2378} |
| `tmpfsRunUserKb` | {'int': 2378} |
| `tmpfsTailnetKb` | {'int': 2378} |
| `tmpfsTotalUsedKb` | {'int': 2378} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2378} |
| `boundedLogPssKb` | {'int': 2378} |
| `boxNodeOtherPssKb` | {'int': 2378} |
| `boxSystemPssKb` | {'int': 2378} |
| `cookiePersistPssKb` | {'int': 2378} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2378} |
| `desktopOtherPssKb` | {'int': 2378} |
| `egressTunnelPssKb` | {'int': 2378} |
| `execDaemonPrimaryPssKb` | {'int': 2378} |
| `execDaemonWindowProcesses` | {'int': 2378} |
| `execDaemonWindowPssKb` | {'int': 2378} |
| `exitWatchPssKb` | {'int': 2378} |
| `kind` | {'str': 2378} |
| `memoryTuning` | {'bool': 2378} |
| `memoryWatchPssKb` | {'int': 2378} |
| `picomPssKb` | {'int': 2378} |
| `playwrightServerPssKb` | {'int': 2378} |
| `playwrightWorkerPssKb` | {'int': 2378} |
| `sandHostPssKb` | {'int': 2378} |
| `sessionSyncPssKb` | {'int': 2378} |
| `storeFusePssKb` | {'int': 2378} |
| `supervisorPssKb` | {'int': 2378} |
| `systemdJournaldPssKb` | {'int': 2378} |
| `systemdOtherPssKb` | {'int': 2378} |
| `trustAnchorsPssKb` | {'int': 2378} |
| `uaGovernorPssKb` | {'int': 2378} |
| `unrecognizedNodeProcesses` | {'int': 2378} |
| `unrecognizedNodePssKb` | {'int': 2378} |
| `unrecognizedOtherPssKb` | {'int': 2378} |
| `webBotAuthPssKb` | {'int': 2378} |
| `websockifyPssKb` | {'int': 2378} |
| `windowRouterPssKb` | {'int': 2378} |
| `x11vncPssKb` | {'int': 2378} |
| `xfcePanelPssKb` | {'int': 2378} |
| `xfwm4PssKb` | {'int': 2378} |
| `xvfbPssKb` | {'int': 2378} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2378 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
