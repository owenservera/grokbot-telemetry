# sandbox_telemetry_parse — 2026-12-29 05:37:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1039008 lines=1485
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 670 |
| `process_role_sample` | 670 |
| `store_fuse_start` | 137 |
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
| `chromeBrowserPssKb` | {'int': 670} |
| `chromeGpuPssKb` | {'int': 670} |
| `chromeOtherPssKb` | {'int': 670} |
| `chromeProcesses` | {'int': 670} |
| `chromeProfiles` | {'int': 670} |
| `chromeRendererMaxPssKb` | {'int': 670} |
| `chromeRendererPssKb` | {'int': 670} |
| `chromeRenderers` | {'int': 670} |
| `chromeTabs` | {'int': 670} |
| `chromeTabsProbedProfiles` | {'int': 670} |
| `chromeUtilityPssKb` | {'int': 670} |
| `desktopPssKb` | {'int': 670} |
| `hostPssKb` | {'int': 670} |
| `initMode` | {'str': 670} |
| `kind` | {'str': 670} |
| `memAvailableKb` | {'int': 670} |
| `memTotalKb` | {'int': 670} |
| `memoryTuning` | {'bool': 670} |
| `otherPssKb` | {'int': 670} |
| `processes` | {'int': 670} |
| `pssFallbackProcesses` | {'int': 670} |
| `pssShmemKb` | {'int': 670} |
| `shmemKb` | {'int': 670} |
| `systemdProcesses` | {'int': 670} |
| `systemdPssKb` | {'int': 670} |
| `tmpfsDevShmKb` | {'int': 670} |
| `tmpfsOtherKb` | {'int': 670} |
| `tmpfsRunKb` | {'int': 670} |
| `tmpfsRunUserKb` | {'int': 670} |
| `tmpfsTailnetKb` | {'int': 670} |
| `tmpfsTotalUsedKb` | {'int': 670} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 670} |
| `boundedLogPssKb` | {'int': 670} |
| `boxNodeOtherPssKb` | {'int': 670} |
| `boxSystemPssKb` | {'int': 670} |
| `cookiePersistPssKb` | {'int': 670} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 670} |
| `desktopOtherPssKb` | {'int': 670} |
| `egressTunnelPssKb` | {'int': 670} |
| `execDaemonPrimaryPssKb` | {'int': 670} |
| `execDaemonWindowProcesses` | {'int': 670} |
| `execDaemonWindowPssKb` | {'int': 670} |
| `exitWatchPssKb` | {'int': 670} |
| `kind` | {'str': 670} |
| `memoryTuning` | {'bool': 670} |
| `memoryWatchPssKb` | {'int': 670} |
| `picomPssKb` | {'int': 670} |
| `playwrightServerPssKb` | {'int': 670} |
| `playwrightWorkerPssKb` | {'int': 670} |
| `sandHostPssKb` | {'int': 670} |
| `sessionSyncPssKb` | {'int': 670} |
| `storeFusePssKb` | {'int': 670} |
| `supervisorPssKb` | {'int': 670} |
| `systemdJournaldPssKb` | {'int': 670} |
| `systemdOtherPssKb` | {'int': 670} |
| `trustAnchorsPssKb` | {'int': 670} |
| `uaGovernorPssKb` | {'int': 670} |
| `unrecognizedNodeProcesses` | {'int': 670} |
| `unrecognizedNodePssKb` | {'int': 670} |
| `unrecognizedOtherPssKb` | {'int': 670} |
| `webBotAuthPssKb` | {'int': 670} |
| `websockifyPssKb` | {'int': 670} |
| `windowRouterPssKb` | {'int': 670} |
| `x11vncPssKb` | {'int': 670} |
| `xfcePanelPssKb` | {'int': 670} |
| `xfwm4PssKb` | {'int': 670} |
| `xvfbPssKb` | {'int': 670} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 137} |
| `kind` | {'str': 137} |
| `source` | {'str': 137} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=670 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
