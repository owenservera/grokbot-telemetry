# sandbox_telemetry_parse — 2026-12-30 03:10:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2463268 lines=3499
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1590 |
| `process_role_sample` | 1590 |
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
| `chromeBrowserPssKb` | {'int': 1590} |
| `chromeGpuPssKb` | {'int': 1590} |
| `chromeOtherPssKb` | {'int': 1590} |
| `chromeProcesses` | {'int': 1590} |
| `chromeProfiles` | {'int': 1590} |
| `chromeRendererMaxPssKb` | {'int': 1590} |
| `chromeRendererPssKb` | {'int': 1590} |
| `chromeRenderers` | {'int': 1590} |
| `chromeTabs` | {'int': 1590} |
| `chromeTabsProbedProfiles` | {'int': 1590} |
| `chromeUtilityPssKb` | {'int': 1590} |
| `desktopPssKb` | {'int': 1590} |
| `hostPssKb` | {'int': 1590} |
| `initMode` | {'str': 1590} |
| `kind` | {'str': 1590} |
| `memAvailableKb` | {'int': 1590} |
| `memTotalKb` | {'int': 1590} |
| `memoryTuning` | {'bool': 1590} |
| `otherPssKb` | {'int': 1590} |
| `processes` | {'int': 1590} |
| `pssFallbackProcesses` | {'int': 1590} |
| `pssShmemKb` | {'int': 1590} |
| `shmemKb` | {'int': 1590} |
| `systemdProcesses` | {'int': 1590} |
| `systemdPssKb` | {'int': 1590} |
| `tmpfsDevShmKb` | {'int': 1590} |
| `tmpfsOtherKb` | {'int': 1590} |
| `tmpfsRunKb` | {'int': 1590} |
| `tmpfsRunUserKb` | {'int': 1590} |
| `tmpfsTailnetKb` | {'int': 1590} |
| `tmpfsTotalUsedKb` | {'int': 1590} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1590} |
| `boundedLogPssKb` | {'int': 1590} |
| `boxNodeOtherPssKb` | {'int': 1590} |
| `boxSystemPssKb` | {'int': 1590} |
| `cookiePersistPssKb` | {'int': 1590} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1590} |
| `desktopOtherPssKb` | {'int': 1590} |
| `egressTunnelPssKb` | {'int': 1590} |
| `execDaemonPrimaryPssKb` | {'int': 1590} |
| `execDaemonWindowProcesses` | {'int': 1590} |
| `execDaemonWindowPssKb` | {'int': 1590} |
| `exitWatchPssKb` | {'int': 1590} |
| `kind` | {'str': 1590} |
| `memoryTuning` | {'bool': 1590} |
| `memoryWatchPssKb` | {'int': 1590} |
| `picomPssKb` | {'int': 1590} |
| `playwrightServerPssKb` | {'int': 1590} |
| `playwrightWorkerPssKb` | {'int': 1590} |
| `sandHostPssKb` | {'int': 1590} |
| `sessionSyncPssKb` | {'int': 1590} |
| `storeFusePssKb` | {'int': 1590} |
| `supervisorPssKb` | {'int': 1590} |
| `systemdJournaldPssKb` | {'int': 1590} |
| `systemdOtherPssKb` | {'int': 1590} |
| `trustAnchorsPssKb` | {'int': 1590} |
| `uaGovernorPssKb` | {'int': 1590} |
| `unrecognizedNodeProcesses` | {'int': 1590} |
| `unrecognizedNodePssKb` | {'int': 1590} |
| `unrecognizedOtherPssKb` | {'int': 1590} |
| `webBotAuthPssKb` | {'int': 1590} |
| `websockifyPssKb` | {'int': 1590} |
| `windowRouterPssKb` | {'int': 1590} |
| `x11vncPssKb` | {'int': 1590} |
| `xfcePanelPssKb` | {'int': 1590} |
| `xfwm4PssKb` | {'int': 1590} |
| `xvfbPssKb` | {'int': 1590} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 311} |
| `kind` | {'str': 311} |
| `source` | {'str': 311} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1590 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
