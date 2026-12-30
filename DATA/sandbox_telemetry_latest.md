# sandbox_telemetry_parse — 2026-12-30 01:15:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2337923 lines=3323
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1509 |
| `process_role_sample` | 1509 |
| `store_fuse_start` | 297 |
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
| `chromeBrowserPssKb` | {'int': 1509} |
| `chromeGpuPssKb` | {'int': 1509} |
| `chromeOtherPssKb` | {'int': 1509} |
| `chromeProcesses` | {'int': 1509} |
| `chromeProfiles` | {'int': 1509} |
| `chromeRendererMaxPssKb` | {'int': 1509} |
| `chromeRendererPssKb` | {'int': 1509} |
| `chromeRenderers` | {'int': 1509} |
| `chromeTabs` | {'int': 1509} |
| `chromeTabsProbedProfiles` | {'int': 1509} |
| `chromeUtilityPssKb` | {'int': 1509} |
| `desktopPssKb` | {'int': 1509} |
| `hostPssKb` | {'int': 1509} |
| `initMode` | {'str': 1509} |
| `kind` | {'str': 1509} |
| `memAvailableKb` | {'int': 1509} |
| `memTotalKb` | {'int': 1509} |
| `memoryTuning` | {'bool': 1509} |
| `otherPssKb` | {'int': 1509} |
| `processes` | {'int': 1509} |
| `pssFallbackProcesses` | {'int': 1509} |
| `pssShmemKb` | {'int': 1509} |
| `shmemKb` | {'int': 1509} |
| `systemdProcesses` | {'int': 1509} |
| `systemdPssKb` | {'int': 1509} |
| `tmpfsDevShmKb` | {'int': 1509} |
| `tmpfsOtherKb` | {'int': 1509} |
| `tmpfsRunKb` | {'int': 1509} |
| `tmpfsRunUserKb` | {'int': 1509} |
| `tmpfsTailnetKb` | {'int': 1509} |
| `tmpfsTotalUsedKb` | {'int': 1509} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1509} |
| `boundedLogPssKb` | {'int': 1509} |
| `boxNodeOtherPssKb` | {'int': 1509} |
| `boxSystemPssKb` | {'int': 1509} |
| `cookiePersistPssKb` | {'int': 1509} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1509} |
| `desktopOtherPssKb` | {'int': 1509} |
| `egressTunnelPssKb` | {'int': 1509} |
| `execDaemonPrimaryPssKb` | {'int': 1509} |
| `execDaemonWindowProcesses` | {'int': 1509} |
| `execDaemonWindowPssKb` | {'int': 1509} |
| `exitWatchPssKb` | {'int': 1509} |
| `kind` | {'str': 1509} |
| `memoryTuning` | {'bool': 1509} |
| `memoryWatchPssKb` | {'int': 1509} |
| `picomPssKb` | {'int': 1509} |
| `playwrightServerPssKb` | {'int': 1509} |
| `playwrightWorkerPssKb` | {'int': 1509} |
| `sandHostPssKb` | {'int': 1509} |
| `sessionSyncPssKb` | {'int': 1509} |
| `storeFusePssKb` | {'int': 1509} |
| `supervisorPssKb` | {'int': 1509} |
| `systemdJournaldPssKb` | {'int': 1509} |
| `systemdOtherPssKb` | {'int': 1509} |
| `trustAnchorsPssKb` | {'int': 1509} |
| `uaGovernorPssKb` | {'int': 1509} |
| `unrecognizedNodeProcesses` | {'int': 1509} |
| `unrecognizedNodePssKb` | {'int': 1509} |
| `unrecognizedOtherPssKb` | {'int': 1509} |
| `webBotAuthPssKb` | {'int': 1509} |
| `websockifyPssKb` | {'int': 1509} |
| `windowRouterPssKb` | {'int': 1509} |
| `x11vncPssKb` | {'int': 1509} |
| `xfcePanelPssKb` | {'int': 1509} |
| `xfwm4PssKb` | {'int': 1509} |
| `xvfbPssKb` | {'int': 1509} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 297} |
| `kind` | {'str': 297} |
| `source` | {'str': 297} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1509 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
