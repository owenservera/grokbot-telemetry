# sandbox_telemetry_parse — 2026-12-30 00:34:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2294539 lines=3261
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1481 |
| `process_role_sample` | 1481 |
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
| `chromeBrowserPssKb` | {'int': 1481} |
| `chromeGpuPssKb` | {'int': 1481} |
| `chromeOtherPssKb` | {'int': 1481} |
| `chromeProcesses` | {'int': 1481} |
| `chromeProfiles` | {'int': 1481} |
| `chromeRendererMaxPssKb` | {'int': 1481} |
| `chromeRendererPssKb` | {'int': 1481} |
| `chromeRenderers` | {'int': 1481} |
| `chromeTabs` | {'int': 1481} |
| `chromeTabsProbedProfiles` | {'int': 1481} |
| `chromeUtilityPssKb` | {'int': 1481} |
| `desktopPssKb` | {'int': 1481} |
| `hostPssKb` | {'int': 1481} |
| `initMode` | {'str': 1481} |
| `kind` | {'str': 1481} |
| `memAvailableKb` | {'int': 1481} |
| `memTotalKb` | {'int': 1481} |
| `memoryTuning` | {'bool': 1481} |
| `otherPssKb` | {'int': 1481} |
| `processes` | {'int': 1481} |
| `pssFallbackProcesses` | {'int': 1481} |
| `pssShmemKb` | {'int': 1481} |
| `shmemKb` | {'int': 1481} |
| `systemdProcesses` | {'int': 1481} |
| `systemdPssKb` | {'int': 1481} |
| `tmpfsDevShmKb` | {'int': 1481} |
| `tmpfsOtherKb` | {'int': 1481} |
| `tmpfsRunKb` | {'int': 1481} |
| `tmpfsRunUserKb` | {'int': 1481} |
| `tmpfsTailnetKb` | {'int': 1481} |
| `tmpfsTotalUsedKb` | {'int': 1481} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1481} |
| `boundedLogPssKb` | {'int': 1481} |
| `boxNodeOtherPssKb` | {'int': 1481} |
| `boxSystemPssKb` | {'int': 1481} |
| `cookiePersistPssKb` | {'int': 1481} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1481} |
| `desktopOtherPssKb` | {'int': 1481} |
| `egressTunnelPssKb` | {'int': 1481} |
| `execDaemonPrimaryPssKb` | {'int': 1481} |
| `execDaemonWindowProcesses` | {'int': 1481} |
| `execDaemonWindowPssKb` | {'int': 1481} |
| `exitWatchPssKb` | {'int': 1481} |
| `kind` | {'str': 1481} |
| `memoryTuning` | {'bool': 1481} |
| `memoryWatchPssKb` | {'int': 1481} |
| `picomPssKb` | {'int': 1481} |
| `playwrightServerPssKb` | {'int': 1481} |
| `playwrightWorkerPssKb` | {'int': 1481} |
| `sandHostPssKb` | {'int': 1481} |
| `sessionSyncPssKb` | {'int': 1481} |
| `storeFusePssKb` | {'int': 1481} |
| `supervisorPssKb` | {'int': 1481} |
| `systemdJournaldPssKb` | {'int': 1481} |
| `systemdOtherPssKb` | {'int': 1481} |
| `trustAnchorsPssKb` | {'int': 1481} |
| `uaGovernorPssKb` | {'int': 1481} |
| `unrecognizedNodeProcesses` | {'int': 1481} |
| `unrecognizedNodePssKb` | {'int': 1481} |
| `unrecognizedOtherPssKb` | {'int': 1481} |
| `webBotAuthPssKb` | {'int': 1481} |
| `websockifyPssKb` | {'int': 1481} |
| `windowRouterPssKb` | {'int': 1481} |
| `x11vncPssKb` | {'int': 1481} |
| `xfcePanelPssKb` | {'int': 1481} |
| `xfwm4PssKb` | {'int': 1481} |
| `xvfbPssKb` | {'int': 1481} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 291} |
| `kind` | {'str': 291} |
| `source` | {'str': 291} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1481 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
