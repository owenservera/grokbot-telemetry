# sandbox_telemetry_parse — 2026-12-30 04:21:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2537914 lines=3608
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1638 |
| `process_role_sample` | 1638 |
| `store_fuse_start` | 324 |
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
| `chromeBrowserPssKb` | {'int': 1638} |
| `chromeGpuPssKb` | {'int': 1638} |
| `chromeOtherPssKb` | {'int': 1638} |
| `chromeProcesses` | {'int': 1638} |
| `chromeProfiles` | {'int': 1638} |
| `chromeRendererMaxPssKb` | {'int': 1638} |
| `chromeRendererPssKb` | {'int': 1638} |
| `chromeRenderers` | {'int': 1638} |
| `chromeTabs` | {'int': 1638} |
| `chromeTabsProbedProfiles` | {'int': 1638} |
| `chromeUtilityPssKb` | {'int': 1638} |
| `desktopPssKb` | {'int': 1638} |
| `hostPssKb` | {'int': 1638} |
| `initMode` | {'str': 1638} |
| `kind` | {'str': 1638} |
| `memAvailableKb` | {'int': 1638} |
| `memTotalKb` | {'int': 1638} |
| `memoryTuning` | {'bool': 1638} |
| `otherPssKb` | {'int': 1638} |
| `processes` | {'int': 1638} |
| `pssFallbackProcesses` | {'int': 1638} |
| `pssShmemKb` | {'int': 1638} |
| `shmemKb` | {'int': 1638} |
| `systemdProcesses` | {'int': 1638} |
| `systemdPssKb` | {'int': 1638} |
| `tmpfsDevShmKb` | {'int': 1638} |
| `tmpfsOtherKb` | {'int': 1638} |
| `tmpfsRunKb` | {'int': 1638} |
| `tmpfsRunUserKb` | {'int': 1638} |
| `tmpfsTailnetKb` | {'int': 1638} |
| `tmpfsTotalUsedKb` | {'int': 1638} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1638} |
| `boundedLogPssKb` | {'int': 1638} |
| `boxNodeOtherPssKb` | {'int': 1638} |
| `boxSystemPssKb` | {'int': 1638} |
| `cookiePersistPssKb` | {'int': 1638} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1638} |
| `desktopOtherPssKb` | {'int': 1638} |
| `egressTunnelPssKb` | {'int': 1638} |
| `execDaemonPrimaryPssKb` | {'int': 1638} |
| `execDaemonWindowProcesses` | {'int': 1638} |
| `execDaemonWindowPssKb` | {'int': 1638} |
| `exitWatchPssKb` | {'int': 1638} |
| `kind` | {'str': 1638} |
| `memoryTuning` | {'bool': 1638} |
| `memoryWatchPssKb` | {'int': 1638} |
| `picomPssKb` | {'int': 1638} |
| `playwrightServerPssKb` | {'int': 1638} |
| `playwrightWorkerPssKb` | {'int': 1638} |
| `sandHostPssKb` | {'int': 1638} |
| `sessionSyncPssKb` | {'int': 1638} |
| `storeFusePssKb` | {'int': 1638} |
| `supervisorPssKb` | {'int': 1638} |
| `systemdJournaldPssKb` | {'int': 1638} |
| `systemdOtherPssKb` | {'int': 1638} |
| `trustAnchorsPssKb` | {'int': 1638} |
| `uaGovernorPssKb` | {'int': 1638} |
| `unrecognizedNodeProcesses` | {'int': 1638} |
| `unrecognizedNodePssKb` | {'int': 1638} |
| `unrecognizedOtherPssKb` | {'int': 1638} |
| `webBotAuthPssKb` | {'int': 1638} |
| `websockifyPssKb` | {'int': 1638} |
| `windowRouterPssKb` | {'int': 1638} |
| `x11vncPssKb` | {'int': 1638} |
| `xfcePanelPssKb` | {'int': 1638} |
| `xfwm4PssKb` | {'int': 1638} |
| `xvfbPssKb` | {'int': 1638} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 324} |
| `kind` | {'str': 324} |
| `source` | {'str': 324} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1638 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
