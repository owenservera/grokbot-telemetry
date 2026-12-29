# sandbox_telemetry_parse — 2026-12-30 00:43:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2309869 lines=3281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1491 |
| `process_role_sample` | 1491 |
| `store_fuse_start` | 291 |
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
| `chromeBrowserPssKb` | {'int': 1491} |
| `chromeGpuPssKb` | {'int': 1491} |
| `chromeOtherPssKb` | {'int': 1491} |
| `chromeProcesses` | {'int': 1491} |
| `chromeProfiles` | {'int': 1491} |
| `chromeRendererMaxPssKb` | {'int': 1491} |
| `chromeRendererPssKb` | {'int': 1491} |
| `chromeRenderers` | {'int': 1491} |
| `chromeTabs` | {'int': 1491} |
| `chromeTabsProbedProfiles` | {'int': 1491} |
| `chromeUtilityPssKb` | {'int': 1491} |
| `desktopPssKb` | {'int': 1491} |
| `hostPssKb` | {'int': 1491} |
| `initMode` | {'str': 1491} |
| `kind` | {'str': 1491} |
| `memAvailableKb` | {'int': 1491} |
| `memTotalKb` | {'int': 1491} |
| `memoryTuning` | {'bool': 1491} |
| `otherPssKb` | {'int': 1491} |
| `processes` | {'int': 1491} |
| `pssFallbackProcesses` | {'int': 1491} |
| `pssShmemKb` | {'int': 1491} |
| `shmemKb` | {'int': 1491} |
| `systemdProcesses` | {'int': 1491} |
| `systemdPssKb` | {'int': 1491} |
| `tmpfsDevShmKb` | {'int': 1491} |
| `tmpfsOtherKb` | {'int': 1491} |
| `tmpfsRunKb` | {'int': 1491} |
| `tmpfsRunUserKb` | {'int': 1491} |
| `tmpfsTailnetKb` | {'int': 1491} |
| `tmpfsTotalUsedKb` | {'int': 1491} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1491} |
| `boundedLogPssKb` | {'int': 1491} |
| `boxNodeOtherPssKb` | {'int': 1491} |
| `boxSystemPssKb` | {'int': 1491} |
| `cookiePersistPssKb` | {'int': 1491} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1491} |
| `desktopOtherPssKb` | {'int': 1491} |
| `egressTunnelPssKb` | {'int': 1491} |
| `execDaemonPrimaryPssKb` | {'int': 1491} |
| `execDaemonWindowProcesses` | {'int': 1491} |
| `execDaemonWindowPssKb` | {'int': 1491} |
| `exitWatchPssKb` | {'int': 1491} |
| `kind` | {'str': 1491} |
| `memoryTuning` | {'bool': 1491} |
| `memoryWatchPssKb` | {'int': 1491} |
| `picomPssKb` | {'int': 1491} |
| `playwrightServerPssKb` | {'int': 1491} |
| `playwrightWorkerPssKb` | {'int': 1491} |
| `sandHostPssKb` | {'int': 1491} |
| `sessionSyncPssKb` | {'int': 1491} |
| `storeFusePssKb` | {'int': 1491} |
| `supervisorPssKb` | {'int': 1491} |
| `systemdJournaldPssKb` | {'int': 1491} |
| `systemdOtherPssKb` | {'int': 1491} |
| `trustAnchorsPssKb` | {'int': 1491} |
| `uaGovernorPssKb` | {'int': 1491} |
| `unrecognizedNodeProcesses` | {'int': 1491} |
| `unrecognizedNodePssKb` | {'int': 1491} |
| `unrecognizedOtherPssKb` | {'int': 1491} |
| `webBotAuthPssKb` | {'int': 1491} |
| `websockifyPssKb` | {'int': 1491} |
| `windowRouterPssKb` | {'int': 1491} |
| `x11vncPssKb` | {'int': 1491} |
| `xfcePanelPssKb` | {'int': 1491} |
| `xfwm4PssKb` | {'int': 1491} |
| `xvfbPssKb` | {'int': 1491} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 291} |
| `kind` | {'str': 291} |
| `source` | {'str': 291} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1491 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
