# sandbox_telemetry_parse — 2026-12-30 20:05:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3581889 lines=5089
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2312 |
| `process_role_sample` | 2312 |
| `store_fuse_start` | 457 |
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
| `chromeBrowserPssKb` | {'int': 2312} |
| `chromeGpuPssKb` | {'int': 2312} |
| `chromeOtherPssKb` | {'int': 2312} |
| `chromeProcesses` | {'int': 2312} |
| `chromeProfiles` | {'int': 2312} |
| `chromeRendererMaxPssKb` | {'int': 2312} |
| `chromeRendererPssKb` | {'int': 2312} |
| `chromeRenderers` | {'int': 2312} |
| `chromeTabs` | {'int': 2312} |
| `chromeTabsProbedProfiles` | {'int': 2312} |
| `chromeUtilityPssKb` | {'int': 2312} |
| `desktopPssKb` | {'int': 2312} |
| `hostPssKb` | {'int': 2312} |
| `initMode` | {'str': 2312} |
| `kind` | {'str': 2312} |
| `memAvailableKb` | {'int': 2312} |
| `memTotalKb` | {'int': 2312} |
| `memoryTuning` | {'bool': 2312} |
| `otherPssKb` | {'int': 2312} |
| `processes` | {'int': 2312} |
| `pssFallbackProcesses` | {'int': 2312} |
| `pssShmemKb` | {'int': 2312} |
| `shmemKb` | {'int': 2312} |
| `systemdProcesses` | {'int': 2312} |
| `systemdPssKb` | {'int': 2312} |
| `tmpfsDevShmKb` | {'int': 2312} |
| `tmpfsOtherKb` | {'int': 2312} |
| `tmpfsRunKb` | {'int': 2312} |
| `tmpfsRunUserKb` | {'int': 2312} |
| `tmpfsTailnetKb` | {'int': 2312} |
| `tmpfsTotalUsedKb` | {'int': 2312} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2312} |
| `boundedLogPssKb` | {'int': 2312} |
| `boxNodeOtherPssKb` | {'int': 2312} |
| `boxSystemPssKb` | {'int': 2312} |
| `cookiePersistPssKb` | {'int': 2312} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2312} |
| `desktopOtherPssKb` | {'int': 2312} |
| `egressTunnelPssKb` | {'int': 2312} |
| `execDaemonPrimaryPssKb` | {'int': 2312} |
| `execDaemonWindowProcesses` | {'int': 2312} |
| `execDaemonWindowPssKb` | {'int': 2312} |
| `exitWatchPssKb` | {'int': 2312} |
| `kind` | {'str': 2312} |
| `memoryTuning` | {'bool': 2312} |
| `memoryWatchPssKb` | {'int': 2312} |
| `picomPssKb` | {'int': 2312} |
| `playwrightServerPssKb` | {'int': 2312} |
| `playwrightWorkerPssKb` | {'int': 2312} |
| `sandHostPssKb` | {'int': 2312} |
| `sessionSyncPssKb` | {'int': 2312} |
| `storeFusePssKb` | {'int': 2312} |
| `supervisorPssKb` | {'int': 2312} |
| `systemdJournaldPssKb` | {'int': 2312} |
| `systemdOtherPssKb` | {'int': 2312} |
| `trustAnchorsPssKb` | {'int': 2312} |
| `uaGovernorPssKb` | {'int': 2312} |
| `unrecognizedNodeProcesses` | {'int': 2312} |
| `unrecognizedNodePssKb` | {'int': 2312} |
| `unrecognizedOtherPssKb` | {'int': 2312} |
| `webBotAuthPssKb` | {'int': 2312} |
| `websockifyPssKb` | {'int': 2312} |
| `windowRouterPssKb` | {'int': 2312} |
| `x11vncPssKb` | {'int': 2312} |
| `xfcePanelPssKb` | {'int': 2312} |
| `xfwm4PssKb` | {'int': 2312} |
| `xvfbPssKb` | {'int': 2312} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 457} |
| `kind` | {'str': 457} |
| `source` | {'str': 457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2312 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
