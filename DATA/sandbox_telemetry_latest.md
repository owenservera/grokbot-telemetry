# sandbox_telemetry_parse — 2026-12-30 03:05:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2455603 lines=3489
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1585 |
| `process_role_sample` | 1585 |
| `store_fuse_start` | 311 |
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
| `chromeBrowserPssKb` | {'int': 1585} |
| `chromeGpuPssKb` | {'int': 1585} |
| `chromeOtherPssKb` | {'int': 1585} |
| `chromeProcesses` | {'int': 1585} |
| `chromeProfiles` | {'int': 1585} |
| `chromeRendererMaxPssKb` | {'int': 1585} |
| `chromeRendererPssKb` | {'int': 1585} |
| `chromeRenderers` | {'int': 1585} |
| `chromeTabs` | {'int': 1585} |
| `chromeTabsProbedProfiles` | {'int': 1585} |
| `chromeUtilityPssKb` | {'int': 1585} |
| `desktopPssKb` | {'int': 1585} |
| `hostPssKb` | {'int': 1585} |
| `initMode` | {'str': 1585} |
| `kind` | {'str': 1585} |
| `memAvailableKb` | {'int': 1585} |
| `memTotalKb` | {'int': 1585} |
| `memoryTuning` | {'bool': 1585} |
| `otherPssKb` | {'int': 1585} |
| `processes` | {'int': 1585} |
| `pssFallbackProcesses` | {'int': 1585} |
| `pssShmemKb` | {'int': 1585} |
| `shmemKb` | {'int': 1585} |
| `systemdProcesses` | {'int': 1585} |
| `systemdPssKb` | {'int': 1585} |
| `tmpfsDevShmKb` | {'int': 1585} |
| `tmpfsOtherKb` | {'int': 1585} |
| `tmpfsRunKb` | {'int': 1585} |
| `tmpfsRunUserKb` | {'int': 1585} |
| `tmpfsTailnetKb` | {'int': 1585} |
| `tmpfsTotalUsedKb` | {'int': 1585} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1585} |
| `boundedLogPssKb` | {'int': 1585} |
| `boxNodeOtherPssKb` | {'int': 1585} |
| `boxSystemPssKb` | {'int': 1585} |
| `cookiePersistPssKb` | {'int': 1585} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1585} |
| `desktopOtherPssKb` | {'int': 1585} |
| `egressTunnelPssKb` | {'int': 1585} |
| `execDaemonPrimaryPssKb` | {'int': 1585} |
| `execDaemonWindowProcesses` | {'int': 1585} |
| `execDaemonWindowPssKb` | {'int': 1585} |
| `exitWatchPssKb` | {'int': 1585} |
| `kind` | {'str': 1585} |
| `memoryTuning` | {'bool': 1585} |
| `memoryWatchPssKb` | {'int': 1585} |
| `picomPssKb` | {'int': 1585} |
| `playwrightServerPssKb` | {'int': 1585} |
| `playwrightWorkerPssKb` | {'int': 1585} |
| `sandHostPssKb` | {'int': 1585} |
| `sessionSyncPssKb` | {'int': 1585} |
| `storeFusePssKb` | {'int': 1585} |
| `supervisorPssKb` | {'int': 1585} |
| `systemdJournaldPssKb` | {'int': 1585} |
| `systemdOtherPssKb` | {'int': 1585} |
| `trustAnchorsPssKb` | {'int': 1585} |
| `uaGovernorPssKb` | {'int': 1585} |
| `unrecognizedNodeProcesses` | {'int': 1585} |
| `unrecognizedNodePssKb` | {'int': 1585} |
| `unrecognizedOtherPssKb` | {'int': 1585} |
| `webBotAuthPssKb` | {'int': 1585} |
| `websockifyPssKb` | {'int': 1585} |
| `windowRouterPssKb` | {'int': 1585} |
| `x11vncPssKb` | {'int': 1585} |
| `xfcePanelPssKb` | {'int': 1585} |
| `xfwm4PssKb` | {'int': 1585} |
| `xvfbPssKb` | {'int': 1585} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 311} |
| `kind` | {'str': 311} |
| `source` | {'str': 311} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1585 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
