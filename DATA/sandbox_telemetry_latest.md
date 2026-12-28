# sandbox_telemetry_parse — 2026-12-28 16:12:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=129109 lines=188
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 83 |
| `process_role_sample` | 83 |
| `store_fuse_start` | 14 |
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
| `chromeBrowserPssKb` | {'int': 83} |
| `chromeGpuPssKb` | {'int': 83} |
| `chromeOtherPssKb` | {'int': 83} |
| `chromeProcesses` | {'int': 83} |
| `chromeProfiles` | {'int': 83} |
| `chromeRendererMaxPssKb` | {'int': 83} |
| `chromeRendererPssKb` | {'int': 83} |
| `chromeRenderers` | {'int': 83} |
| `chromeTabs` | {'int': 83} |
| `chromeTabsProbedProfiles` | {'int': 83} |
| `chromeUtilityPssKb` | {'int': 83} |
| `desktopPssKb` | {'int': 83} |
| `hostPssKb` | {'int': 83} |
| `initMode` | {'str': 83} |
| `kind` | {'str': 83} |
| `memAvailableKb` | {'int': 83} |
| `memTotalKb` | {'int': 83} |
| `memoryTuning` | {'bool': 83} |
| `otherPssKb` | {'int': 83} |
| `processes` | {'int': 83} |
| `pssFallbackProcesses` | {'int': 83} |
| `pssShmemKb` | {'int': 83} |
| `shmemKb` | {'int': 83} |
| `systemdProcesses` | {'int': 83} |
| `systemdPssKb` | {'int': 83} |
| `tmpfsDevShmKb` | {'int': 83} |
| `tmpfsOtherKb` | {'int': 83} |
| `tmpfsRunKb` | {'int': 83} |
| `tmpfsRunUserKb` | {'int': 83} |
| `tmpfsTailnetKb` | {'int': 83} |
| `tmpfsTotalUsedKb` | {'int': 83} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 83} |
| `boundedLogPssKb` | {'int': 83} |
| `boxNodeOtherPssKb` | {'int': 83} |
| `boxSystemPssKb` | {'int': 83} |
| `cookiePersistPssKb` | {'int': 83} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 83} |
| `desktopOtherPssKb` | {'int': 83} |
| `egressTunnelPssKb` | {'int': 83} |
| `execDaemonPrimaryPssKb` | {'int': 83} |
| `execDaemonWindowProcesses` | {'int': 83} |
| `execDaemonWindowPssKb` | {'int': 83} |
| `exitWatchPssKb` | {'int': 83} |
| `kind` | {'str': 83} |
| `memoryTuning` | {'bool': 83} |
| `memoryWatchPssKb` | {'int': 83} |
| `picomPssKb` | {'int': 83} |
| `playwrightServerPssKb` | {'int': 83} |
| `playwrightWorkerPssKb` | {'int': 83} |
| `sandHostPssKb` | {'int': 83} |
| `sessionSyncPssKb` | {'int': 83} |
| `storeFusePssKb` | {'int': 83} |
| `supervisorPssKb` | {'int': 83} |
| `systemdJournaldPssKb` | {'int': 83} |
| `systemdOtherPssKb` | {'int': 83} |
| `trustAnchorsPssKb` | {'int': 83} |
| `uaGovernorPssKb` | {'int': 83} |
| `unrecognizedNodeProcesses` | {'int': 83} |
| `unrecognizedNodePssKb` | {'int': 83} |
| `unrecognizedOtherPssKb` | {'int': 83} |
| `webBotAuthPssKb` | {'int': 83} |
| `websockifyPssKb` | {'int': 83} |
| `windowRouterPssKb` | {'int': 83} |
| `x11vncPssKb` | {'int': 83} |
| `xfcePanelPssKb` | {'int': 83} |
| `xfwm4PssKb` | {'int': 83} |
| `xvfbPssKb` | {'int': 83} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 14} |
| `kind` | {'str': 14} |
| `source` | {'str': 14} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=83 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
