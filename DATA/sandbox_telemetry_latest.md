# sandbox_telemetry_parse — 2026-12-31 11:59:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4623860 lines=6578
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2984 |
| `process_role_sample` | 2984 |
| `store_fuse_start` | 598 |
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
| `chromeBrowserPssKb` | {'int': 2984} |
| `chromeGpuPssKb` | {'int': 2984} |
| `chromeOtherPssKb` | {'int': 2984} |
| `chromeProcesses` | {'int': 2984} |
| `chromeProfiles` | {'int': 2984} |
| `chromeRendererMaxPssKb` | {'int': 2984} |
| `chromeRendererPssKb` | {'int': 2984} |
| `chromeRenderers` | {'int': 2984} |
| `chromeTabs` | {'int': 2984} |
| `chromeTabsProbedProfiles` | {'int': 2984} |
| `chromeUtilityPssKb` | {'int': 2984} |
| `desktopPssKb` | {'int': 2984} |
| `hostPssKb` | {'int': 2984} |
| `initMode` | {'str': 2984} |
| `kind` | {'str': 2984} |
| `memAvailableKb` | {'int': 2984} |
| `memTotalKb` | {'int': 2984} |
| `memoryTuning` | {'bool': 2984} |
| `otherPssKb` | {'int': 2984} |
| `processes` | {'int': 2984} |
| `pssFallbackProcesses` | {'int': 2984} |
| `pssShmemKb` | {'int': 2984} |
| `shmemKb` | {'int': 2984} |
| `systemdProcesses` | {'int': 2984} |
| `systemdPssKb` | {'int': 2984} |
| `tmpfsDevShmKb` | {'int': 2984} |
| `tmpfsOtherKb` | {'int': 2984} |
| `tmpfsRunKb` | {'int': 2984} |
| `tmpfsRunUserKb` | {'int': 2984} |
| `tmpfsTailnetKb` | {'int': 2984} |
| `tmpfsTotalUsedKb` | {'int': 2984} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2984} |
| `boundedLogPssKb` | {'int': 2984} |
| `boxNodeOtherPssKb` | {'int': 2984} |
| `boxSystemPssKb` | {'int': 2984} |
| `cookiePersistPssKb` | {'int': 2984} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2984} |
| `desktopOtherPssKb` | {'int': 2984} |
| `egressTunnelPssKb` | {'int': 2984} |
| `execDaemonPrimaryPssKb` | {'int': 2984} |
| `execDaemonWindowProcesses` | {'int': 2984} |
| `execDaemonWindowPssKb` | {'int': 2984} |
| `exitWatchPssKb` | {'int': 2984} |
| `kind` | {'str': 2984} |
| `memoryTuning` | {'bool': 2984} |
| `memoryWatchPssKb` | {'int': 2984} |
| `picomPssKb` | {'int': 2984} |
| `playwrightServerPssKb` | {'int': 2984} |
| `playwrightWorkerPssKb` | {'int': 2984} |
| `sandHostPssKb` | {'int': 2984} |
| `sessionSyncPssKb` | {'int': 2984} |
| `storeFusePssKb` | {'int': 2984} |
| `supervisorPssKb` | {'int': 2984} |
| `systemdJournaldPssKb` | {'int': 2984} |
| `systemdOtherPssKb` | {'int': 2984} |
| `trustAnchorsPssKb` | {'int': 2984} |
| `uaGovernorPssKb` | {'int': 2984} |
| `unrecognizedNodeProcesses` | {'int': 2984} |
| `unrecognizedNodePssKb` | {'int': 2984} |
| `unrecognizedOtherPssKb` | {'int': 2984} |
| `webBotAuthPssKb` | {'int': 2984} |
| `websockifyPssKb` | {'int': 2984} |
| `windowRouterPssKb` | {'int': 2984} |
| `x11vncPssKb` | {'int': 2984} |
| `xfcePanelPssKb` | {'int': 2984} |
| `xfwm4PssKb` | {'int': 2984} |
| `xvfbPssKb` | {'int': 2984} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 598} |
| `kind` | {'str': 598} |
| `source` | {'str': 598} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2984 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
