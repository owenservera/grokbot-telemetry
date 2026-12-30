# sandbox_telemetry_parse — 2026-12-30 19:40:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3552525 lines=5048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2293 |
| `process_role_sample` | 2293 |
| `store_fuse_start` | 454 |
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
| `chromeBrowserPssKb` | {'int': 2293} |
| `chromeGpuPssKb` | {'int': 2293} |
| `chromeOtherPssKb` | {'int': 2293} |
| `chromeProcesses` | {'int': 2293} |
| `chromeProfiles` | {'int': 2293} |
| `chromeRendererMaxPssKb` | {'int': 2293} |
| `chromeRendererPssKb` | {'int': 2293} |
| `chromeRenderers` | {'int': 2293} |
| `chromeTabs` | {'int': 2293} |
| `chromeTabsProbedProfiles` | {'int': 2293} |
| `chromeUtilityPssKb` | {'int': 2293} |
| `desktopPssKb` | {'int': 2293} |
| `hostPssKb` | {'int': 2293} |
| `initMode` | {'str': 2293} |
| `kind` | {'str': 2293} |
| `memAvailableKb` | {'int': 2293} |
| `memTotalKb` | {'int': 2293} |
| `memoryTuning` | {'bool': 2293} |
| `otherPssKb` | {'int': 2293} |
| `processes` | {'int': 2293} |
| `pssFallbackProcesses` | {'int': 2293} |
| `pssShmemKb` | {'int': 2293} |
| `shmemKb` | {'int': 2293} |
| `systemdProcesses` | {'int': 2293} |
| `systemdPssKb` | {'int': 2293} |
| `tmpfsDevShmKb` | {'int': 2293} |
| `tmpfsOtherKb` | {'int': 2293} |
| `tmpfsRunKb` | {'int': 2293} |
| `tmpfsRunUserKb` | {'int': 2293} |
| `tmpfsTailnetKb` | {'int': 2293} |
| `tmpfsTotalUsedKb` | {'int': 2293} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2293} |
| `boundedLogPssKb` | {'int': 2293} |
| `boxNodeOtherPssKb` | {'int': 2293} |
| `boxSystemPssKb` | {'int': 2293} |
| `cookiePersistPssKb` | {'int': 2293} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2293} |
| `desktopOtherPssKb` | {'int': 2293} |
| `egressTunnelPssKb` | {'int': 2293} |
| `execDaemonPrimaryPssKb` | {'int': 2293} |
| `execDaemonWindowProcesses` | {'int': 2293} |
| `execDaemonWindowPssKb` | {'int': 2293} |
| `exitWatchPssKb` | {'int': 2293} |
| `kind` | {'str': 2293} |
| `memoryTuning` | {'bool': 2293} |
| `memoryWatchPssKb` | {'int': 2293} |
| `picomPssKb` | {'int': 2293} |
| `playwrightServerPssKb` | {'int': 2293} |
| `playwrightWorkerPssKb` | {'int': 2293} |
| `sandHostPssKb` | {'int': 2293} |
| `sessionSyncPssKb` | {'int': 2293} |
| `storeFusePssKb` | {'int': 2293} |
| `supervisorPssKb` | {'int': 2293} |
| `systemdJournaldPssKb` | {'int': 2293} |
| `systemdOtherPssKb` | {'int': 2293} |
| `trustAnchorsPssKb` | {'int': 2293} |
| `uaGovernorPssKb` | {'int': 2293} |
| `unrecognizedNodeProcesses` | {'int': 2293} |
| `unrecognizedNodePssKb` | {'int': 2293} |
| `unrecognizedOtherPssKb` | {'int': 2293} |
| `webBotAuthPssKb` | {'int': 2293} |
| `websockifyPssKb` | {'int': 2293} |
| `windowRouterPssKb` | {'int': 2293} |
| `x11vncPssKb` | {'int': 2293} |
| `xfcePanelPssKb` | {'int': 2293} |
| `xfwm4PssKb` | {'int': 2293} |
| `xvfbPssKb` | {'int': 2293} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 454} |
| `kind` | {'str': 454} |
| `source` | {'str': 454} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2293 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
