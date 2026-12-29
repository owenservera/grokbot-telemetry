# sandbox_telemetry_parse — 2026-12-29 07:10:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1147205 lines=1636
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 740 |
| `process_role_sample` | 740 |
| `store_fuse_start` | 148 |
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
| `chromeBrowserPssKb` | {'int': 740} |
| `chromeGpuPssKb` | {'int': 740} |
| `chromeOtherPssKb` | {'int': 740} |
| `chromeProcesses` | {'int': 740} |
| `chromeProfiles` | {'int': 740} |
| `chromeRendererMaxPssKb` | {'int': 740} |
| `chromeRendererPssKb` | {'int': 740} |
| `chromeRenderers` | {'int': 740} |
| `chromeTabs` | {'int': 740} |
| `chromeTabsProbedProfiles` | {'int': 740} |
| `chromeUtilityPssKb` | {'int': 740} |
| `desktopPssKb` | {'int': 740} |
| `hostPssKb` | {'int': 740} |
| `initMode` | {'str': 740} |
| `kind` | {'str': 740} |
| `memAvailableKb` | {'int': 740} |
| `memTotalKb` | {'int': 740} |
| `memoryTuning` | {'bool': 740} |
| `otherPssKb` | {'int': 740} |
| `processes` | {'int': 740} |
| `pssFallbackProcesses` | {'int': 740} |
| `pssShmemKb` | {'int': 740} |
| `shmemKb` | {'int': 740} |
| `systemdProcesses` | {'int': 740} |
| `systemdPssKb` | {'int': 740} |
| `tmpfsDevShmKb` | {'int': 740} |
| `tmpfsOtherKb` | {'int': 740} |
| `tmpfsRunKb` | {'int': 740} |
| `tmpfsRunUserKb` | {'int': 740} |
| `tmpfsTailnetKb` | {'int': 740} |
| `tmpfsTotalUsedKb` | {'int': 740} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 740} |
| `boundedLogPssKb` | {'int': 740} |
| `boxNodeOtherPssKb` | {'int': 740} |
| `boxSystemPssKb` | {'int': 740} |
| `cookiePersistPssKb` | {'int': 740} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 740} |
| `desktopOtherPssKb` | {'int': 740} |
| `egressTunnelPssKb` | {'int': 740} |
| `execDaemonPrimaryPssKb` | {'int': 740} |
| `execDaemonWindowProcesses` | {'int': 740} |
| `execDaemonWindowPssKb` | {'int': 740} |
| `exitWatchPssKb` | {'int': 740} |
| `kind` | {'str': 740} |
| `memoryTuning` | {'bool': 740} |
| `memoryWatchPssKb` | {'int': 740} |
| `picomPssKb` | {'int': 740} |
| `playwrightServerPssKb` | {'int': 740} |
| `playwrightWorkerPssKb` | {'int': 740} |
| `sandHostPssKb` | {'int': 740} |
| `sessionSyncPssKb` | {'int': 740} |
| `storeFusePssKb` | {'int': 740} |
| `supervisorPssKb` | {'int': 740} |
| `systemdJournaldPssKb` | {'int': 740} |
| `systemdOtherPssKb` | {'int': 740} |
| `trustAnchorsPssKb` | {'int': 740} |
| `uaGovernorPssKb` | {'int': 740} |
| `unrecognizedNodeProcesses` | {'int': 740} |
| `unrecognizedNodePssKb` | {'int': 740} |
| `unrecognizedOtherPssKb` | {'int': 740} |
| `webBotAuthPssKb` | {'int': 740} |
| `websockifyPssKb` | {'int': 740} |
| `windowRouterPssKb` | {'int': 740} |
| `x11vncPssKb` | {'int': 740} |
| `xfcePanelPssKb` | {'int': 740} |
| `xfwm4PssKb` | {'int': 740} |
| `xvfbPssKb` | {'int': 740} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 148} |
| `kind` | {'str': 148} |
| `source` | {'str': 148} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=740 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
