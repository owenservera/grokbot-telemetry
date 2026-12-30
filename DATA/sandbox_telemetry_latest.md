# sandbox_telemetry_parse — 2026-12-30 03:27:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2484985 lines=3530
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1604 |
| `process_role_sample` | 1604 |
| `store_fuse_start` | 314 |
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
| `chromeBrowserPssKb` | {'int': 1604} |
| `chromeGpuPssKb` | {'int': 1604} |
| `chromeOtherPssKb` | {'int': 1604} |
| `chromeProcesses` | {'int': 1604} |
| `chromeProfiles` | {'int': 1604} |
| `chromeRendererMaxPssKb` | {'int': 1604} |
| `chromeRendererPssKb` | {'int': 1604} |
| `chromeRenderers` | {'int': 1604} |
| `chromeTabs` | {'int': 1604} |
| `chromeTabsProbedProfiles` | {'int': 1604} |
| `chromeUtilityPssKb` | {'int': 1604} |
| `desktopPssKb` | {'int': 1604} |
| `hostPssKb` | {'int': 1604} |
| `initMode` | {'str': 1604} |
| `kind` | {'str': 1604} |
| `memAvailableKb` | {'int': 1604} |
| `memTotalKb` | {'int': 1604} |
| `memoryTuning` | {'bool': 1604} |
| `otherPssKb` | {'int': 1604} |
| `processes` | {'int': 1604} |
| `pssFallbackProcesses` | {'int': 1604} |
| `pssShmemKb` | {'int': 1604} |
| `shmemKb` | {'int': 1604} |
| `systemdProcesses` | {'int': 1604} |
| `systemdPssKb` | {'int': 1604} |
| `tmpfsDevShmKb` | {'int': 1604} |
| `tmpfsOtherKb` | {'int': 1604} |
| `tmpfsRunKb` | {'int': 1604} |
| `tmpfsRunUserKb` | {'int': 1604} |
| `tmpfsTailnetKb` | {'int': 1604} |
| `tmpfsTotalUsedKb` | {'int': 1604} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1604} |
| `boundedLogPssKb` | {'int': 1604} |
| `boxNodeOtherPssKb` | {'int': 1604} |
| `boxSystemPssKb` | {'int': 1604} |
| `cookiePersistPssKb` | {'int': 1604} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1604} |
| `desktopOtherPssKb` | {'int': 1604} |
| `egressTunnelPssKb` | {'int': 1604} |
| `execDaemonPrimaryPssKb` | {'int': 1604} |
| `execDaemonWindowProcesses` | {'int': 1604} |
| `execDaemonWindowPssKb` | {'int': 1604} |
| `exitWatchPssKb` | {'int': 1604} |
| `kind` | {'str': 1604} |
| `memoryTuning` | {'bool': 1604} |
| `memoryWatchPssKb` | {'int': 1604} |
| `picomPssKb` | {'int': 1604} |
| `playwrightServerPssKb` | {'int': 1604} |
| `playwrightWorkerPssKb` | {'int': 1604} |
| `sandHostPssKb` | {'int': 1604} |
| `sessionSyncPssKb` | {'int': 1604} |
| `storeFusePssKb` | {'int': 1604} |
| `supervisorPssKb` | {'int': 1604} |
| `systemdJournaldPssKb` | {'int': 1604} |
| `systemdOtherPssKb` | {'int': 1604} |
| `trustAnchorsPssKb` | {'int': 1604} |
| `uaGovernorPssKb` | {'int': 1604} |
| `unrecognizedNodeProcesses` | {'int': 1604} |
| `unrecognizedNodePssKb` | {'int': 1604} |
| `unrecognizedOtherPssKb` | {'int': 1604} |
| `webBotAuthPssKb` | {'int': 1604} |
| `websockifyPssKb` | {'int': 1604} |
| `windowRouterPssKb` | {'int': 1604} |
| `x11vncPssKb` | {'int': 1604} |
| `xfcePanelPssKb` | {'int': 1604} |
| `xfwm4PssKb` | {'int': 1604} |
| `xvfbPssKb` | {'int': 1604} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 314} |
| `kind` | {'str': 314} |
| `source` | {'str': 314} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1604 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
