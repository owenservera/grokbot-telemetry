# sandbox_telemetry_parse — 2026-12-29 23:24:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2218536 lines=3152
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1432 |
| `process_role_sample` | 1432 |
| `store_fuse_start` | 280 |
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
| `chromeBrowserPssKb` | {'int': 1432} |
| `chromeGpuPssKb` | {'int': 1432} |
| `chromeOtherPssKb` | {'int': 1432} |
| `chromeProcesses` | {'int': 1432} |
| `chromeProfiles` | {'int': 1432} |
| `chromeRendererMaxPssKb` | {'int': 1432} |
| `chromeRendererPssKb` | {'int': 1432} |
| `chromeRenderers` | {'int': 1432} |
| `chromeTabs` | {'int': 1432} |
| `chromeTabsProbedProfiles` | {'int': 1432} |
| `chromeUtilityPssKb` | {'int': 1432} |
| `desktopPssKb` | {'int': 1432} |
| `hostPssKb` | {'int': 1432} |
| `initMode` | {'str': 1432} |
| `kind` | {'str': 1432} |
| `memAvailableKb` | {'int': 1432} |
| `memTotalKb` | {'int': 1432} |
| `memoryTuning` | {'bool': 1432} |
| `otherPssKb` | {'int': 1432} |
| `processes` | {'int': 1432} |
| `pssFallbackProcesses` | {'int': 1432} |
| `pssShmemKb` | {'int': 1432} |
| `shmemKb` | {'int': 1432} |
| `systemdProcesses` | {'int': 1432} |
| `systemdPssKb` | {'int': 1432} |
| `tmpfsDevShmKb` | {'int': 1432} |
| `tmpfsOtherKb` | {'int': 1432} |
| `tmpfsRunKb` | {'int': 1432} |
| `tmpfsRunUserKb` | {'int': 1432} |
| `tmpfsTailnetKb` | {'int': 1432} |
| `tmpfsTotalUsedKb` | {'int': 1432} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1432} |
| `boundedLogPssKb` | {'int': 1432} |
| `boxNodeOtherPssKb` | {'int': 1432} |
| `boxSystemPssKb` | {'int': 1432} |
| `cookiePersistPssKb` | {'int': 1432} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1432} |
| `desktopOtherPssKb` | {'int': 1432} |
| `egressTunnelPssKb` | {'int': 1432} |
| `execDaemonPrimaryPssKb` | {'int': 1432} |
| `execDaemonWindowProcesses` | {'int': 1432} |
| `execDaemonWindowPssKb` | {'int': 1432} |
| `exitWatchPssKb` | {'int': 1432} |
| `kind` | {'str': 1432} |
| `memoryTuning` | {'bool': 1432} |
| `memoryWatchPssKb` | {'int': 1432} |
| `picomPssKb` | {'int': 1432} |
| `playwrightServerPssKb` | {'int': 1432} |
| `playwrightWorkerPssKb` | {'int': 1432} |
| `sandHostPssKb` | {'int': 1432} |
| `sessionSyncPssKb` | {'int': 1432} |
| `storeFusePssKb` | {'int': 1432} |
| `supervisorPssKb` | {'int': 1432} |
| `systemdJournaldPssKb` | {'int': 1432} |
| `systemdOtherPssKb` | {'int': 1432} |
| `trustAnchorsPssKb` | {'int': 1432} |
| `uaGovernorPssKb` | {'int': 1432} |
| `unrecognizedNodeProcesses` | {'int': 1432} |
| `unrecognizedNodePssKb` | {'int': 1432} |
| `unrecognizedOtherPssKb` | {'int': 1432} |
| `webBotAuthPssKb` | {'int': 1432} |
| `websockifyPssKb` | {'int': 1432} |
| `windowRouterPssKb` | {'int': 1432} |
| `x11vncPssKb` | {'int': 1432} |
| `xfcePanelPssKb` | {'int': 1432} |
| `xfwm4PssKb` | {'int': 1432} |
| `xvfbPssKb` | {'int': 1432} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 280} |
| `kind` | {'str': 280} |
| `source` | {'str': 280} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1432 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
