# sandbox_telemetry_parse — 2026-12-30 09:47:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2915368 lines=4138
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1882 |
| `process_role_sample` | 1882 |
| `store_fuse_start` | 366 |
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
| `chromeBrowserPssKb` | {'int': 1882} |
| `chromeGpuPssKb` | {'int': 1882} |
| `chromeOtherPssKb` | {'int': 1882} |
| `chromeProcesses` | {'int': 1882} |
| `chromeProfiles` | {'int': 1882} |
| `chromeRendererMaxPssKb` | {'int': 1882} |
| `chromeRendererPssKb` | {'int': 1882} |
| `chromeRenderers` | {'int': 1882} |
| `chromeTabs` | {'int': 1882} |
| `chromeTabsProbedProfiles` | {'int': 1882} |
| `chromeUtilityPssKb` | {'int': 1882} |
| `desktopPssKb` | {'int': 1882} |
| `hostPssKb` | {'int': 1882} |
| `initMode` | {'str': 1882} |
| `kind` | {'str': 1882} |
| `memAvailableKb` | {'int': 1882} |
| `memTotalKb` | {'int': 1882} |
| `memoryTuning` | {'bool': 1882} |
| `otherPssKb` | {'int': 1882} |
| `processes` | {'int': 1882} |
| `pssFallbackProcesses` | {'int': 1882} |
| `pssShmemKb` | {'int': 1882} |
| `shmemKb` | {'int': 1882} |
| `systemdProcesses` | {'int': 1882} |
| `systemdPssKb` | {'int': 1882} |
| `tmpfsDevShmKb` | {'int': 1882} |
| `tmpfsOtherKb` | {'int': 1882} |
| `tmpfsRunKb` | {'int': 1882} |
| `tmpfsRunUserKb` | {'int': 1882} |
| `tmpfsTailnetKb` | {'int': 1882} |
| `tmpfsTotalUsedKb` | {'int': 1882} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1882} |
| `boundedLogPssKb` | {'int': 1882} |
| `boxNodeOtherPssKb` | {'int': 1882} |
| `boxSystemPssKb` | {'int': 1882} |
| `cookiePersistPssKb` | {'int': 1882} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1882} |
| `desktopOtherPssKb` | {'int': 1882} |
| `egressTunnelPssKb` | {'int': 1882} |
| `execDaemonPrimaryPssKb` | {'int': 1882} |
| `execDaemonWindowProcesses` | {'int': 1882} |
| `execDaemonWindowPssKb` | {'int': 1882} |
| `exitWatchPssKb` | {'int': 1882} |
| `kind` | {'str': 1882} |
| `memoryTuning` | {'bool': 1882} |
| `memoryWatchPssKb` | {'int': 1882} |
| `picomPssKb` | {'int': 1882} |
| `playwrightServerPssKb` | {'int': 1882} |
| `playwrightWorkerPssKb` | {'int': 1882} |
| `sandHostPssKb` | {'int': 1882} |
| `sessionSyncPssKb` | {'int': 1882} |
| `storeFusePssKb` | {'int': 1882} |
| `supervisorPssKb` | {'int': 1882} |
| `systemdJournaldPssKb` | {'int': 1882} |
| `systemdOtherPssKb` | {'int': 1882} |
| `trustAnchorsPssKb` | {'int': 1882} |
| `uaGovernorPssKb` | {'int': 1882} |
| `unrecognizedNodeProcesses` | {'int': 1882} |
| `unrecognizedNodePssKb` | {'int': 1882} |
| `unrecognizedOtherPssKb` | {'int': 1882} |
| `webBotAuthPssKb` | {'int': 1882} |
| `websockifyPssKb` | {'int': 1882} |
| `windowRouterPssKb` | {'int': 1882} |
| `x11vncPssKb` | {'int': 1882} |
| `xfcePanelPssKb` | {'int': 1882} |
| `xfwm4PssKb` | {'int': 1882} |
| `xvfbPssKb` | {'int': 1882} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 366} |
| `kind` | {'str': 366} |
| `source` | {'str': 366} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1882 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
