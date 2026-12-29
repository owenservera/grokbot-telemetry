# sandbox_telemetry_parse — 2026-12-29 10:29:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1360913 lines=1939
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 878 |
| `process_role_sample` | 878 |
| `store_fuse_start` | 175 |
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
| `chromeBrowserPssKb` | {'int': 878} |
| `chromeGpuPssKb` | {'int': 878} |
| `chromeOtherPssKb` | {'int': 878} |
| `chromeProcesses` | {'int': 878} |
| `chromeProfiles` | {'int': 878} |
| `chromeRendererMaxPssKb` | {'int': 878} |
| `chromeRendererPssKb` | {'int': 878} |
| `chromeRenderers` | {'int': 878} |
| `chromeTabs` | {'int': 878} |
| `chromeTabsProbedProfiles` | {'int': 878} |
| `chromeUtilityPssKb` | {'int': 878} |
| `desktopPssKb` | {'int': 878} |
| `hostPssKb` | {'int': 878} |
| `initMode` | {'str': 878} |
| `kind` | {'str': 878} |
| `memAvailableKb` | {'int': 878} |
| `memTotalKb` | {'int': 878} |
| `memoryTuning` | {'bool': 878} |
| `otherPssKb` | {'int': 878} |
| `processes` | {'int': 878} |
| `pssFallbackProcesses` | {'int': 878} |
| `pssShmemKb` | {'int': 878} |
| `shmemKb` | {'int': 878} |
| `systemdProcesses` | {'int': 878} |
| `systemdPssKb` | {'int': 878} |
| `tmpfsDevShmKb` | {'int': 878} |
| `tmpfsOtherKb` | {'int': 878} |
| `tmpfsRunKb` | {'int': 878} |
| `tmpfsRunUserKb` | {'int': 878} |
| `tmpfsTailnetKb` | {'int': 878} |
| `tmpfsTotalUsedKb` | {'int': 878} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 878} |
| `boundedLogPssKb` | {'int': 878} |
| `boxNodeOtherPssKb` | {'int': 878} |
| `boxSystemPssKb` | {'int': 878} |
| `cookiePersistPssKb` | {'int': 878} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 878} |
| `desktopOtherPssKb` | {'int': 878} |
| `egressTunnelPssKb` | {'int': 878} |
| `execDaemonPrimaryPssKb` | {'int': 878} |
| `execDaemonWindowProcesses` | {'int': 878} |
| `execDaemonWindowPssKb` | {'int': 878} |
| `exitWatchPssKb` | {'int': 878} |
| `kind` | {'str': 878} |
| `memoryTuning` | {'bool': 878} |
| `memoryWatchPssKb` | {'int': 878} |
| `picomPssKb` | {'int': 878} |
| `playwrightServerPssKb` | {'int': 878} |
| `playwrightWorkerPssKb` | {'int': 878} |
| `sandHostPssKb` | {'int': 878} |
| `sessionSyncPssKb` | {'int': 878} |
| `storeFusePssKb` | {'int': 878} |
| `supervisorPssKb` | {'int': 878} |
| `systemdJournaldPssKb` | {'int': 878} |
| `systemdOtherPssKb` | {'int': 878} |
| `trustAnchorsPssKb` | {'int': 878} |
| `uaGovernorPssKb` | {'int': 878} |
| `unrecognizedNodeProcesses` | {'int': 878} |
| `unrecognizedNodePssKb` | {'int': 878} |
| `unrecognizedOtherPssKb` | {'int': 878} |
| `webBotAuthPssKb` | {'int': 878} |
| `websockifyPssKb` | {'int': 878} |
| `windowRouterPssKb` | {'int': 878} |
| `x11vncPssKb` | {'int': 878} |
| `xfcePanelPssKb` | {'int': 878} |
| `xfwm4PssKb` | {'int': 878} |
| `xvfbPssKb` | {'int': 878} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 175} |
| `kind` | {'str': 175} |
| `source` | {'str': 175} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=878 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
