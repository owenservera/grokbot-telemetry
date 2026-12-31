# sandbox_telemetry_parse — 2026-12-31 23:40:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5359912 lines=7645
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3458 |
| `process_role_sample` | 3458 |
| `store_fuse_start` | 717 |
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
| `chromeBrowserPssKb` | {'int': 3458} |
| `chromeGpuPssKb` | {'int': 3458} |
| `chromeOtherPssKb` | {'int': 3458} |
| `chromeProcesses` | {'int': 3458} |
| `chromeProfiles` | {'int': 3458} |
| `chromeRendererMaxPssKb` | {'int': 3458} |
| `chromeRendererPssKb` | {'int': 3458} |
| `chromeRenderers` | {'int': 3458} |
| `chromeTabs` | {'int': 3458} |
| `chromeTabsProbedProfiles` | {'int': 3458} |
| `chromeUtilityPssKb` | {'int': 3458} |
| `desktopPssKb` | {'int': 3458} |
| `hostPssKb` | {'int': 3458} |
| `initMode` | {'str': 3458} |
| `kind` | {'str': 3458} |
| `memAvailableKb` | {'int': 3458} |
| `memTotalKb` | {'int': 3458} |
| `memoryTuning` | {'bool': 3458} |
| `otherPssKb` | {'int': 3458} |
| `processes` | {'int': 3458} |
| `pssFallbackProcesses` | {'int': 3458} |
| `pssShmemKb` | {'int': 3458} |
| `shmemKb` | {'int': 3458} |
| `systemdProcesses` | {'int': 3458} |
| `systemdPssKb` | {'int': 3458} |
| `tmpfsDevShmKb` | {'int': 3458} |
| `tmpfsOtherKb` | {'int': 3458} |
| `tmpfsRunKb` | {'int': 3458} |
| `tmpfsRunUserKb` | {'int': 3458} |
| `tmpfsTailnetKb` | {'int': 3458} |
| `tmpfsTotalUsedKb` | {'int': 3458} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3458} |
| `boundedLogPssKb` | {'int': 3458} |
| `boxNodeOtherPssKb` | {'int': 3458} |
| `boxSystemPssKb` | {'int': 3458} |
| `cookiePersistPssKb` | {'int': 3458} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3458} |
| `desktopOtherPssKb` | {'int': 3458} |
| `egressTunnelPssKb` | {'int': 3458} |
| `execDaemonPrimaryPssKb` | {'int': 3458} |
| `execDaemonWindowProcesses` | {'int': 3458} |
| `execDaemonWindowPssKb` | {'int': 3458} |
| `exitWatchPssKb` | {'int': 3458} |
| `kind` | {'str': 3458} |
| `memoryTuning` | {'bool': 3458} |
| `memoryWatchPssKb` | {'int': 3458} |
| `picomPssKb` | {'int': 3458} |
| `playwrightServerPssKb` | {'int': 3458} |
| `playwrightWorkerPssKb` | {'int': 3458} |
| `sandHostPssKb` | {'int': 3458} |
| `sessionSyncPssKb` | {'int': 3458} |
| `storeFusePssKb` | {'int': 3458} |
| `supervisorPssKb` | {'int': 3458} |
| `systemdJournaldPssKb` | {'int': 3458} |
| `systemdOtherPssKb` | {'int': 3458} |
| `trustAnchorsPssKb` | {'int': 3458} |
| `uaGovernorPssKb` | {'int': 3458} |
| `unrecognizedNodeProcesses` | {'int': 3458} |
| `unrecognizedNodePssKb` | {'int': 3458} |
| `unrecognizedOtherPssKb` | {'int': 3458} |
| `webBotAuthPssKb` | {'int': 3458} |
| `websockifyPssKb` | {'int': 3458} |
| `windowRouterPssKb` | {'int': 3458} |
| `x11vncPssKb` | {'int': 3458} |
| `xfcePanelPssKb` | {'int': 3458} |
| `xfwm4PssKb` | {'int': 3458} |
| `xvfbPssKb` | {'int': 3458} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 717} |
| `kind` | {'str': 717} |
| `source` | {'str': 717} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3458 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
