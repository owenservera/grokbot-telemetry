# sandbox_telemetry_parse — 2026-12-30 15:42:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3304293 lines=4690
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2133 |
| `process_role_sample` | 2133 |
| `store_fuse_start` | 416 |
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
| `chromeBrowserPssKb` | {'int': 2133} |
| `chromeGpuPssKb` | {'int': 2133} |
| `chromeOtherPssKb` | {'int': 2133} |
| `chromeProcesses` | {'int': 2133} |
| `chromeProfiles` | {'int': 2133} |
| `chromeRendererMaxPssKb` | {'int': 2133} |
| `chromeRendererPssKb` | {'int': 2133} |
| `chromeRenderers` | {'int': 2133} |
| `chromeTabs` | {'int': 2133} |
| `chromeTabsProbedProfiles` | {'int': 2133} |
| `chromeUtilityPssKb` | {'int': 2133} |
| `desktopPssKb` | {'int': 2133} |
| `hostPssKb` | {'int': 2133} |
| `initMode` | {'str': 2133} |
| `kind` | {'str': 2133} |
| `memAvailableKb` | {'int': 2133} |
| `memTotalKb` | {'int': 2133} |
| `memoryTuning` | {'bool': 2133} |
| `otherPssKb` | {'int': 2133} |
| `processes` | {'int': 2133} |
| `pssFallbackProcesses` | {'int': 2133} |
| `pssShmemKb` | {'int': 2133} |
| `shmemKb` | {'int': 2133} |
| `systemdProcesses` | {'int': 2133} |
| `systemdPssKb` | {'int': 2133} |
| `tmpfsDevShmKb` | {'int': 2133} |
| `tmpfsOtherKb` | {'int': 2133} |
| `tmpfsRunKb` | {'int': 2133} |
| `tmpfsRunUserKb` | {'int': 2133} |
| `tmpfsTailnetKb` | {'int': 2133} |
| `tmpfsTotalUsedKb` | {'int': 2133} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2133} |
| `boundedLogPssKb` | {'int': 2133} |
| `boxNodeOtherPssKb` | {'int': 2133} |
| `boxSystemPssKb` | {'int': 2133} |
| `cookiePersistPssKb` | {'int': 2133} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2133} |
| `desktopOtherPssKb` | {'int': 2133} |
| `egressTunnelPssKb` | {'int': 2133} |
| `execDaemonPrimaryPssKb` | {'int': 2133} |
| `execDaemonWindowProcesses` | {'int': 2133} |
| `execDaemonWindowPssKb` | {'int': 2133} |
| `exitWatchPssKb` | {'int': 2133} |
| `kind` | {'str': 2133} |
| `memoryTuning` | {'bool': 2133} |
| `memoryWatchPssKb` | {'int': 2133} |
| `picomPssKb` | {'int': 2133} |
| `playwrightServerPssKb` | {'int': 2133} |
| `playwrightWorkerPssKb` | {'int': 2133} |
| `sandHostPssKb` | {'int': 2133} |
| `sessionSyncPssKb` | {'int': 2133} |
| `storeFusePssKb` | {'int': 2133} |
| `supervisorPssKb` | {'int': 2133} |
| `systemdJournaldPssKb` | {'int': 2133} |
| `systemdOtherPssKb` | {'int': 2133} |
| `trustAnchorsPssKb` | {'int': 2133} |
| `uaGovernorPssKb` | {'int': 2133} |
| `unrecognizedNodeProcesses` | {'int': 2133} |
| `unrecognizedNodePssKb` | {'int': 2133} |
| `unrecognizedOtherPssKb` | {'int': 2133} |
| `webBotAuthPssKb` | {'int': 2133} |
| `websockifyPssKb` | {'int': 2133} |
| `windowRouterPssKb` | {'int': 2133} |
| `x11vncPssKb` | {'int': 2133} |
| `xfcePanelPssKb` | {'int': 2133} |
| `xfwm4PssKb` | {'int': 2133} |
| `xvfbPssKb` | {'int': 2133} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 416} |
| `kind` | {'str': 416} |
| `source` | {'str': 416} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2133 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
