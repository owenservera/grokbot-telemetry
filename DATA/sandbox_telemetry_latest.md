# sandbox_telemetry_parse — 2027-01-01 08:08:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5907836 lines=8436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3811 |
| `process_role_sample` | 3811 |
| `store_fuse_start` | 802 |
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
| `chromeBrowserPssKb` | {'int': 3811} |
| `chromeGpuPssKb` | {'int': 3811} |
| `chromeOtherPssKb` | {'int': 3811} |
| `chromeProcesses` | {'int': 3811} |
| `chromeProfiles` | {'int': 3811} |
| `chromeRendererMaxPssKb` | {'int': 3811} |
| `chromeRendererPssKb` | {'int': 3811} |
| `chromeRenderers` | {'int': 3811} |
| `chromeTabs` | {'int': 3811} |
| `chromeTabsProbedProfiles` | {'int': 3811} |
| `chromeUtilityPssKb` | {'int': 3811} |
| `desktopPssKb` | {'int': 3811} |
| `hostPssKb` | {'int': 3811} |
| `initMode` | {'str': 3811} |
| `kind` | {'str': 3811} |
| `memAvailableKb` | {'int': 3811} |
| `memTotalKb` | {'int': 3811} |
| `memoryTuning` | {'bool': 3811} |
| `otherPssKb` | {'int': 3811} |
| `processes` | {'int': 3811} |
| `pssFallbackProcesses` | {'int': 3811} |
| `pssShmemKb` | {'int': 3811} |
| `shmemKb` | {'int': 3811} |
| `systemdProcesses` | {'int': 3811} |
| `systemdPssKb` | {'int': 3811} |
| `tmpfsDevShmKb` | {'int': 3811} |
| `tmpfsOtherKb` | {'int': 3811} |
| `tmpfsRunKb` | {'int': 3811} |
| `tmpfsRunUserKb` | {'int': 3811} |
| `tmpfsTailnetKb` | {'int': 3811} |
| `tmpfsTotalUsedKb` | {'int': 3811} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3811} |
| `boundedLogPssKb` | {'int': 3811} |
| `boxNodeOtherPssKb` | {'int': 3811} |
| `boxSystemPssKb` | {'int': 3811} |
| `cookiePersistPssKb` | {'int': 3811} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3811} |
| `desktopOtherPssKb` | {'int': 3811} |
| `egressTunnelPssKb` | {'int': 3811} |
| `execDaemonPrimaryPssKb` | {'int': 3811} |
| `execDaemonWindowProcesses` | {'int': 3811} |
| `execDaemonWindowPssKb` | {'int': 3811} |
| `exitWatchPssKb` | {'int': 3811} |
| `kind` | {'str': 3811} |
| `memoryTuning` | {'bool': 3811} |
| `memoryWatchPssKb` | {'int': 3811} |
| `picomPssKb` | {'int': 3811} |
| `playwrightServerPssKb` | {'int': 3811} |
| `playwrightWorkerPssKb` | {'int': 3811} |
| `sandHostPssKb` | {'int': 3811} |
| `sessionSyncPssKb` | {'int': 3811} |
| `storeFusePssKb` | {'int': 3811} |
| `supervisorPssKb` | {'int': 3811} |
| `systemdJournaldPssKb` | {'int': 3811} |
| `systemdOtherPssKb` | {'int': 3811} |
| `trustAnchorsPssKb` | {'int': 3811} |
| `uaGovernorPssKb` | {'int': 3811} |
| `unrecognizedNodeProcesses` | {'int': 3811} |
| `unrecognizedNodePssKb` | {'int': 3811} |
| `unrecognizedOtherPssKb` | {'int': 3811} |
| `webBotAuthPssKb` | {'int': 3811} |
| `websockifyPssKb` | {'int': 3811} |
| `windowRouterPssKb` | {'int': 3811} |
| `x11vncPssKb` | {'int': 3811} |
| `xfcePanelPssKb` | {'int': 3811} |
| `xfwm4PssKb` | {'int': 3811} |
| `xvfbPssKb` | {'int': 3811} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 802} |
| `kind` | {'str': 802} |
| `source` | {'str': 802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3811 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
