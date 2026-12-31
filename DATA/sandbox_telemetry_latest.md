# sandbox_telemetry_parse — 2026-12-31 14:34:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4791650 lines=6822
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3092 |
| `process_role_sample` | 3092 |
| `store_fuse_start` | 626 |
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
| `chromeBrowserPssKb` | {'int': 3092} |
| `chromeGpuPssKb` | {'int': 3092} |
| `chromeOtherPssKb` | {'int': 3092} |
| `chromeProcesses` | {'int': 3092} |
| `chromeProfiles` | {'int': 3092} |
| `chromeRendererMaxPssKb` | {'int': 3092} |
| `chromeRendererPssKb` | {'int': 3092} |
| `chromeRenderers` | {'int': 3092} |
| `chromeTabs` | {'int': 3092} |
| `chromeTabsProbedProfiles` | {'int': 3092} |
| `chromeUtilityPssKb` | {'int': 3092} |
| `desktopPssKb` | {'int': 3092} |
| `hostPssKb` | {'int': 3092} |
| `initMode` | {'str': 3092} |
| `kind` | {'str': 3092} |
| `memAvailableKb` | {'int': 3092} |
| `memTotalKb` | {'int': 3092} |
| `memoryTuning` | {'bool': 3092} |
| `otherPssKb` | {'int': 3092} |
| `processes` | {'int': 3092} |
| `pssFallbackProcesses` | {'int': 3092} |
| `pssShmemKb` | {'int': 3092} |
| `shmemKb` | {'int': 3092} |
| `systemdProcesses` | {'int': 3092} |
| `systemdPssKb` | {'int': 3092} |
| `tmpfsDevShmKb` | {'int': 3092} |
| `tmpfsOtherKb` | {'int': 3092} |
| `tmpfsRunKb` | {'int': 3092} |
| `tmpfsRunUserKb` | {'int': 3092} |
| `tmpfsTailnetKb` | {'int': 3092} |
| `tmpfsTotalUsedKb` | {'int': 3092} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3092} |
| `boundedLogPssKb` | {'int': 3092} |
| `boxNodeOtherPssKb` | {'int': 3092} |
| `boxSystemPssKb` | {'int': 3092} |
| `cookiePersistPssKb` | {'int': 3092} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3092} |
| `desktopOtherPssKb` | {'int': 3092} |
| `egressTunnelPssKb` | {'int': 3092} |
| `execDaemonPrimaryPssKb` | {'int': 3092} |
| `execDaemonWindowProcesses` | {'int': 3092} |
| `execDaemonWindowPssKb` | {'int': 3092} |
| `exitWatchPssKb` | {'int': 3092} |
| `kind` | {'str': 3092} |
| `memoryTuning` | {'bool': 3092} |
| `memoryWatchPssKb` | {'int': 3092} |
| `picomPssKb` | {'int': 3092} |
| `playwrightServerPssKb` | {'int': 3092} |
| `playwrightWorkerPssKb` | {'int': 3092} |
| `sandHostPssKb` | {'int': 3092} |
| `sessionSyncPssKb` | {'int': 3092} |
| `storeFusePssKb` | {'int': 3092} |
| `supervisorPssKb` | {'int': 3092} |
| `systemdJournaldPssKb` | {'int': 3092} |
| `systemdOtherPssKb` | {'int': 3092} |
| `trustAnchorsPssKb` | {'int': 3092} |
| `uaGovernorPssKb` | {'int': 3092} |
| `unrecognizedNodeProcesses` | {'int': 3092} |
| `unrecognizedNodePssKb` | {'int': 3092} |
| `unrecognizedOtherPssKb` | {'int': 3092} |
| `webBotAuthPssKb` | {'int': 3092} |
| `websockifyPssKb` | {'int': 3092} |
| `windowRouterPssKb` | {'int': 3092} |
| `x11vncPssKb` | {'int': 3092} |
| `xfcePanelPssKb` | {'int': 3092} |
| `xfwm4PssKb` | {'int': 3092} |
| `xvfbPssKb` | {'int': 3092} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 626} |
| `kind` | {'str': 626} |
| `source` | {'str': 626} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3092 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
