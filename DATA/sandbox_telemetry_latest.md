# sandbox_telemetry_parse — 2026-12-30 23:18:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3802256 lines=5405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2454 |
| `process_role_sample` | 2454 |
| `store_fuse_start` | 485 |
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
| `chromeBrowserPssKb` | {'int': 2454} |
| `chromeGpuPssKb` | {'int': 2454} |
| `chromeOtherPssKb` | {'int': 2454} |
| `chromeProcesses` | {'int': 2454} |
| `chromeProfiles` | {'int': 2454} |
| `chromeRendererMaxPssKb` | {'int': 2454} |
| `chromeRendererPssKb` | {'int': 2454} |
| `chromeRenderers` | {'int': 2454} |
| `chromeTabs` | {'int': 2454} |
| `chromeTabsProbedProfiles` | {'int': 2454} |
| `chromeUtilityPssKb` | {'int': 2454} |
| `desktopPssKb` | {'int': 2454} |
| `hostPssKb` | {'int': 2454} |
| `initMode` | {'str': 2454} |
| `kind` | {'str': 2454} |
| `memAvailableKb` | {'int': 2454} |
| `memTotalKb` | {'int': 2454} |
| `memoryTuning` | {'bool': 2454} |
| `otherPssKb` | {'int': 2454} |
| `processes` | {'int': 2454} |
| `pssFallbackProcesses` | {'int': 2454} |
| `pssShmemKb` | {'int': 2454} |
| `shmemKb` | {'int': 2454} |
| `systemdProcesses` | {'int': 2454} |
| `systemdPssKb` | {'int': 2454} |
| `tmpfsDevShmKb` | {'int': 2454} |
| `tmpfsOtherKb` | {'int': 2454} |
| `tmpfsRunKb` | {'int': 2454} |
| `tmpfsRunUserKb` | {'int': 2454} |
| `tmpfsTailnetKb` | {'int': 2454} |
| `tmpfsTotalUsedKb` | {'int': 2454} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2454} |
| `boundedLogPssKb` | {'int': 2454} |
| `boxNodeOtherPssKb` | {'int': 2454} |
| `boxSystemPssKb` | {'int': 2454} |
| `cookiePersistPssKb` | {'int': 2454} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2454} |
| `desktopOtherPssKb` | {'int': 2454} |
| `egressTunnelPssKb` | {'int': 2454} |
| `execDaemonPrimaryPssKb` | {'int': 2454} |
| `execDaemonWindowProcesses` | {'int': 2454} |
| `execDaemonWindowPssKb` | {'int': 2454} |
| `exitWatchPssKb` | {'int': 2454} |
| `kind` | {'str': 2454} |
| `memoryTuning` | {'bool': 2454} |
| `memoryWatchPssKb` | {'int': 2454} |
| `picomPssKb` | {'int': 2454} |
| `playwrightServerPssKb` | {'int': 2454} |
| `playwrightWorkerPssKb` | {'int': 2454} |
| `sandHostPssKb` | {'int': 2454} |
| `sessionSyncPssKb` | {'int': 2454} |
| `storeFusePssKb` | {'int': 2454} |
| `supervisorPssKb` | {'int': 2454} |
| `systemdJournaldPssKb` | {'int': 2454} |
| `systemdOtherPssKb` | {'int': 2454} |
| `trustAnchorsPssKb` | {'int': 2454} |
| `uaGovernorPssKb` | {'int': 2454} |
| `unrecognizedNodeProcesses` | {'int': 2454} |
| `unrecognizedNodePssKb` | {'int': 2454} |
| `unrecognizedOtherPssKb` | {'int': 2454} |
| `webBotAuthPssKb` | {'int': 2454} |
| `websockifyPssKb` | {'int': 2454} |
| `windowRouterPssKb` | {'int': 2454} |
| `x11vncPssKb` | {'int': 2454} |
| `xfcePanelPssKb` | {'int': 2454} |
| `xfwm4PssKb` | {'int': 2454} |
| `xvfbPssKb` | {'int': 2454} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 485} |
| `kind` | {'str': 485} |
| `source` | {'str': 485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2454 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
