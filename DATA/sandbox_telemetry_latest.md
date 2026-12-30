# sandbox_telemetry_parse — 2026-12-30 03:21:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2475769 lines=3518
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1598 |
| `process_role_sample` | 1598 |
| `store_fuse_start` | 314 |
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
| `chromeBrowserPssKb` | {'int': 1598} |
| `chromeGpuPssKb` | {'int': 1598} |
| `chromeOtherPssKb` | {'int': 1598} |
| `chromeProcesses` | {'int': 1598} |
| `chromeProfiles` | {'int': 1598} |
| `chromeRendererMaxPssKb` | {'int': 1598} |
| `chromeRendererPssKb` | {'int': 1598} |
| `chromeRenderers` | {'int': 1598} |
| `chromeTabs` | {'int': 1598} |
| `chromeTabsProbedProfiles` | {'int': 1598} |
| `chromeUtilityPssKb` | {'int': 1598} |
| `desktopPssKb` | {'int': 1598} |
| `hostPssKb` | {'int': 1598} |
| `initMode` | {'str': 1598} |
| `kind` | {'str': 1598} |
| `memAvailableKb` | {'int': 1598} |
| `memTotalKb` | {'int': 1598} |
| `memoryTuning` | {'bool': 1598} |
| `otherPssKb` | {'int': 1598} |
| `processes` | {'int': 1598} |
| `pssFallbackProcesses` | {'int': 1598} |
| `pssShmemKb` | {'int': 1598} |
| `shmemKb` | {'int': 1598} |
| `systemdProcesses` | {'int': 1598} |
| `systemdPssKb` | {'int': 1598} |
| `tmpfsDevShmKb` | {'int': 1598} |
| `tmpfsOtherKb` | {'int': 1598} |
| `tmpfsRunKb` | {'int': 1598} |
| `tmpfsRunUserKb` | {'int': 1598} |
| `tmpfsTailnetKb` | {'int': 1598} |
| `tmpfsTotalUsedKb` | {'int': 1598} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1598} |
| `boundedLogPssKb` | {'int': 1598} |
| `boxNodeOtherPssKb` | {'int': 1598} |
| `boxSystemPssKb` | {'int': 1598} |
| `cookiePersistPssKb` | {'int': 1598} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1598} |
| `desktopOtherPssKb` | {'int': 1598} |
| `egressTunnelPssKb` | {'int': 1598} |
| `execDaemonPrimaryPssKb` | {'int': 1598} |
| `execDaemonWindowProcesses` | {'int': 1598} |
| `execDaemonWindowPssKb` | {'int': 1598} |
| `exitWatchPssKb` | {'int': 1598} |
| `kind` | {'str': 1598} |
| `memoryTuning` | {'bool': 1598} |
| `memoryWatchPssKb` | {'int': 1598} |
| `picomPssKb` | {'int': 1598} |
| `playwrightServerPssKb` | {'int': 1598} |
| `playwrightWorkerPssKb` | {'int': 1598} |
| `sandHostPssKb` | {'int': 1598} |
| `sessionSyncPssKb` | {'int': 1598} |
| `storeFusePssKb` | {'int': 1598} |
| `supervisorPssKb` | {'int': 1598} |
| `systemdJournaldPssKb` | {'int': 1598} |
| `systemdOtherPssKb` | {'int': 1598} |
| `trustAnchorsPssKb` | {'int': 1598} |
| `uaGovernorPssKb` | {'int': 1598} |
| `unrecognizedNodeProcesses` | {'int': 1598} |
| `unrecognizedNodePssKb` | {'int': 1598} |
| `unrecognizedOtherPssKb` | {'int': 1598} |
| `webBotAuthPssKb` | {'int': 1598} |
| `websockifyPssKb` | {'int': 1598} |
| `windowRouterPssKb` | {'int': 1598} |
| `x11vncPssKb` | {'int': 1598} |
| `xfcePanelPssKb` | {'int': 1598} |
| `xfwm4PssKb` | {'int': 1598} |
| `xvfbPssKb` | {'int': 1598} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 314} |
| `kind` | {'str': 314} |
| `source` | {'str': 314} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1598 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
