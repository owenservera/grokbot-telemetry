# sandbox_telemetry_parse — 2026-12-30 04:55:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2578210 lines=3665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1664 |
| `process_role_sample` | 1664 |
| `store_fuse_start` | 329 |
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
| `chromeBrowserPssKb` | {'int': 1664} |
| `chromeGpuPssKb` | {'int': 1664} |
| `chromeOtherPssKb` | {'int': 1664} |
| `chromeProcesses` | {'int': 1664} |
| `chromeProfiles` | {'int': 1664} |
| `chromeRendererMaxPssKb` | {'int': 1664} |
| `chromeRendererPssKb` | {'int': 1664} |
| `chromeRenderers` | {'int': 1664} |
| `chromeTabs` | {'int': 1664} |
| `chromeTabsProbedProfiles` | {'int': 1664} |
| `chromeUtilityPssKb` | {'int': 1664} |
| `desktopPssKb` | {'int': 1664} |
| `hostPssKb` | {'int': 1664} |
| `initMode` | {'str': 1664} |
| `kind` | {'str': 1664} |
| `memAvailableKb` | {'int': 1664} |
| `memTotalKb` | {'int': 1664} |
| `memoryTuning` | {'bool': 1664} |
| `otherPssKb` | {'int': 1664} |
| `processes` | {'int': 1664} |
| `pssFallbackProcesses` | {'int': 1664} |
| `pssShmemKb` | {'int': 1664} |
| `shmemKb` | {'int': 1664} |
| `systemdProcesses` | {'int': 1664} |
| `systemdPssKb` | {'int': 1664} |
| `tmpfsDevShmKb` | {'int': 1664} |
| `tmpfsOtherKb` | {'int': 1664} |
| `tmpfsRunKb` | {'int': 1664} |
| `tmpfsRunUserKb` | {'int': 1664} |
| `tmpfsTailnetKb` | {'int': 1664} |
| `tmpfsTotalUsedKb` | {'int': 1664} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1664} |
| `boundedLogPssKb` | {'int': 1664} |
| `boxNodeOtherPssKb` | {'int': 1664} |
| `boxSystemPssKb` | {'int': 1664} |
| `cookiePersistPssKb` | {'int': 1664} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1664} |
| `desktopOtherPssKb` | {'int': 1664} |
| `egressTunnelPssKb` | {'int': 1664} |
| `execDaemonPrimaryPssKb` | {'int': 1664} |
| `execDaemonWindowProcesses` | {'int': 1664} |
| `execDaemonWindowPssKb` | {'int': 1664} |
| `exitWatchPssKb` | {'int': 1664} |
| `kind` | {'str': 1664} |
| `memoryTuning` | {'bool': 1664} |
| `memoryWatchPssKb` | {'int': 1664} |
| `picomPssKb` | {'int': 1664} |
| `playwrightServerPssKb` | {'int': 1664} |
| `playwrightWorkerPssKb` | {'int': 1664} |
| `sandHostPssKb` | {'int': 1664} |
| `sessionSyncPssKb` | {'int': 1664} |
| `storeFusePssKb` | {'int': 1664} |
| `supervisorPssKb` | {'int': 1664} |
| `systemdJournaldPssKb` | {'int': 1664} |
| `systemdOtherPssKb` | {'int': 1664} |
| `trustAnchorsPssKb` | {'int': 1664} |
| `uaGovernorPssKb` | {'int': 1664} |
| `unrecognizedNodeProcesses` | {'int': 1664} |
| `unrecognizedNodePssKb` | {'int': 1664} |
| `unrecognizedOtherPssKb` | {'int': 1664} |
| `webBotAuthPssKb` | {'int': 1664} |
| `websockifyPssKb` | {'int': 1664} |
| `windowRouterPssKb` | {'int': 1664} |
| `x11vncPssKb` | {'int': 1664} |
| `xfcePanelPssKb` | {'int': 1664} |
| `xfwm4PssKb` | {'int': 1664} |
| `xvfbPssKb` | {'int': 1664} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 329} |
| `kind` | {'str': 329} |
| `source` | {'str': 329} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1664 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
