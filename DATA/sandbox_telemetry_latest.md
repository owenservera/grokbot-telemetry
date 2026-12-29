# sandbox_telemetry_parse — 2026-12-29 03:14:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=873351 lines=1251
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 563 |
| `process_role_sample` | 563 |
| `store_fuse_start` | 117 |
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
| `chromeBrowserPssKb` | {'int': 563} |
| `chromeGpuPssKb` | {'int': 563} |
| `chromeOtherPssKb` | {'int': 563} |
| `chromeProcesses` | {'int': 563} |
| `chromeProfiles` | {'int': 563} |
| `chromeRendererMaxPssKb` | {'int': 563} |
| `chromeRendererPssKb` | {'int': 563} |
| `chromeRenderers` | {'int': 563} |
| `chromeTabs` | {'int': 563} |
| `chromeTabsProbedProfiles` | {'int': 563} |
| `chromeUtilityPssKb` | {'int': 563} |
| `desktopPssKb` | {'int': 563} |
| `hostPssKb` | {'int': 563} |
| `initMode` | {'str': 563} |
| `kind` | {'str': 563} |
| `memAvailableKb` | {'int': 563} |
| `memTotalKb` | {'int': 563} |
| `memoryTuning` | {'bool': 563} |
| `otherPssKb` | {'int': 563} |
| `processes` | {'int': 563} |
| `pssFallbackProcesses` | {'int': 563} |
| `pssShmemKb` | {'int': 563} |
| `shmemKb` | {'int': 563} |
| `systemdProcesses` | {'int': 563} |
| `systemdPssKb` | {'int': 563} |
| `tmpfsDevShmKb` | {'int': 563} |
| `tmpfsOtherKb` | {'int': 563} |
| `tmpfsRunKb` | {'int': 563} |
| `tmpfsRunUserKb` | {'int': 563} |
| `tmpfsTailnetKb` | {'int': 563} |
| `tmpfsTotalUsedKb` | {'int': 563} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 563} |
| `boundedLogPssKb` | {'int': 563} |
| `boxNodeOtherPssKb` | {'int': 563} |
| `boxSystemPssKb` | {'int': 563} |
| `cookiePersistPssKb` | {'int': 563} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 563} |
| `desktopOtherPssKb` | {'int': 563} |
| `egressTunnelPssKb` | {'int': 563} |
| `execDaemonPrimaryPssKb` | {'int': 563} |
| `execDaemonWindowProcesses` | {'int': 563} |
| `execDaemonWindowPssKb` | {'int': 563} |
| `exitWatchPssKb` | {'int': 563} |
| `kind` | {'str': 563} |
| `memoryTuning` | {'bool': 563} |
| `memoryWatchPssKb` | {'int': 563} |
| `picomPssKb` | {'int': 563} |
| `playwrightServerPssKb` | {'int': 563} |
| `playwrightWorkerPssKb` | {'int': 563} |
| `sandHostPssKb` | {'int': 563} |
| `sessionSyncPssKb` | {'int': 563} |
| `storeFusePssKb` | {'int': 563} |
| `supervisorPssKb` | {'int': 563} |
| `systemdJournaldPssKb` | {'int': 563} |
| `systemdOtherPssKb` | {'int': 563} |
| `trustAnchorsPssKb` | {'int': 563} |
| `uaGovernorPssKb` | {'int': 563} |
| `unrecognizedNodeProcesses` | {'int': 563} |
| `unrecognizedNodePssKb` | {'int': 563} |
| `unrecognizedOtherPssKb` | {'int': 563} |
| `webBotAuthPssKb` | {'int': 563} |
| `websockifyPssKb` | {'int': 563} |
| `windowRouterPssKb` | {'int': 563} |
| `x11vncPssKb` | {'int': 563} |
| `xfcePanelPssKb` | {'int': 563} |
| `xfwm4PssKb` | {'int': 563} |
| `xvfbPssKb` | {'int': 563} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 117} |
| `kind` | {'str': 117} |
| `source` | {'str': 117} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=563 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
