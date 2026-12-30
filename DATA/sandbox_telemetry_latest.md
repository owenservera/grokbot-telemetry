# sandbox_telemetry_parse — 2026-12-30 12:29:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3094963 lines=4391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1998 |
| `process_role_sample` | 1998 |
| `store_fuse_start` | 387 |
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
| `chromeBrowserPssKb` | {'int': 1998} |
| `chromeGpuPssKb` | {'int': 1998} |
| `chromeOtherPssKb` | {'int': 1998} |
| `chromeProcesses` | {'int': 1998} |
| `chromeProfiles` | {'int': 1998} |
| `chromeRendererMaxPssKb` | {'int': 1998} |
| `chromeRendererPssKb` | {'int': 1998} |
| `chromeRenderers` | {'int': 1998} |
| `chromeTabs` | {'int': 1998} |
| `chromeTabsProbedProfiles` | {'int': 1998} |
| `chromeUtilityPssKb` | {'int': 1998} |
| `desktopPssKb` | {'int': 1998} |
| `hostPssKb` | {'int': 1998} |
| `initMode` | {'str': 1998} |
| `kind` | {'str': 1998} |
| `memAvailableKb` | {'int': 1998} |
| `memTotalKb` | {'int': 1998} |
| `memoryTuning` | {'bool': 1998} |
| `otherPssKb` | {'int': 1998} |
| `processes` | {'int': 1998} |
| `pssFallbackProcesses` | {'int': 1998} |
| `pssShmemKb` | {'int': 1998} |
| `shmemKb` | {'int': 1998} |
| `systemdProcesses` | {'int': 1998} |
| `systemdPssKb` | {'int': 1998} |
| `tmpfsDevShmKb` | {'int': 1998} |
| `tmpfsOtherKb` | {'int': 1998} |
| `tmpfsRunKb` | {'int': 1998} |
| `tmpfsRunUserKb` | {'int': 1998} |
| `tmpfsTailnetKb` | {'int': 1998} |
| `tmpfsTotalUsedKb` | {'int': 1998} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1998} |
| `boundedLogPssKb` | {'int': 1998} |
| `boxNodeOtherPssKb` | {'int': 1998} |
| `boxSystemPssKb` | {'int': 1998} |
| `cookiePersistPssKb` | {'int': 1998} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1998} |
| `desktopOtherPssKb` | {'int': 1998} |
| `egressTunnelPssKb` | {'int': 1998} |
| `execDaemonPrimaryPssKb` | {'int': 1998} |
| `execDaemonWindowProcesses` | {'int': 1998} |
| `execDaemonWindowPssKb` | {'int': 1998} |
| `exitWatchPssKb` | {'int': 1998} |
| `kind` | {'str': 1998} |
| `memoryTuning` | {'bool': 1998} |
| `memoryWatchPssKb` | {'int': 1998} |
| `picomPssKb` | {'int': 1998} |
| `playwrightServerPssKb` | {'int': 1998} |
| `playwrightWorkerPssKb` | {'int': 1998} |
| `sandHostPssKb` | {'int': 1998} |
| `sessionSyncPssKb` | {'int': 1998} |
| `storeFusePssKb` | {'int': 1998} |
| `supervisorPssKb` | {'int': 1998} |
| `systemdJournaldPssKb` | {'int': 1998} |
| `systemdOtherPssKb` | {'int': 1998} |
| `trustAnchorsPssKb` | {'int': 1998} |
| `uaGovernorPssKb` | {'int': 1998} |
| `unrecognizedNodeProcesses` | {'int': 1998} |
| `unrecognizedNodePssKb` | {'int': 1998} |
| `unrecognizedOtherPssKb` | {'int': 1998} |
| `webBotAuthPssKb` | {'int': 1998} |
| `websockifyPssKb` | {'int': 1998} |
| `windowRouterPssKb` | {'int': 1998} |
| `x11vncPssKb` | {'int': 1998} |
| `xfcePanelPssKb` | {'int': 1998} |
| `xfwm4PssKb` | {'int': 1998} |
| `xvfbPssKb` | {'int': 1998} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 387} |
| `kind` | {'str': 387} |
| `source` | {'str': 387} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1998 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
