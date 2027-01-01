# sandbox_telemetry_parse — 2027-01-01 12:20:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6168744 lines=8815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3979 |
| `process_role_sample` | 3979 |
| `store_fuse_start` | 845 |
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
| `chromeBrowserPssKb` | {'int': 3979} |
| `chromeGpuPssKb` | {'int': 3979} |
| `chromeOtherPssKb` | {'int': 3979} |
| `chromeProcesses` | {'int': 3979} |
| `chromeProfiles` | {'int': 3979} |
| `chromeRendererMaxPssKb` | {'int': 3979} |
| `chromeRendererPssKb` | {'int': 3979} |
| `chromeRenderers` | {'int': 3979} |
| `chromeTabs` | {'int': 3979} |
| `chromeTabsProbedProfiles` | {'int': 3979} |
| `chromeUtilityPssKb` | {'int': 3979} |
| `desktopPssKb` | {'int': 3979} |
| `hostPssKb` | {'int': 3979} |
| `initMode` | {'str': 3979} |
| `kind` | {'str': 3979} |
| `memAvailableKb` | {'int': 3979} |
| `memTotalKb` | {'int': 3979} |
| `memoryTuning` | {'bool': 3979} |
| `otherPssKb` | {'int': 3979} |
| `processes` | {'int': 3979} |
| `pssFallbackProcesses` | {'int': 3979} |
| `pssShmemKb` | {'int': 3979} |
| `shmemKb` | {'int': 3979} |
| `systemdProcesses` | {'int': 3979} |
| `systemdPssKb` | {'int': 3979} |
| `tmpfsDevShmKb` | {'int': 3979} |
| `tmpfsOtherKb` | {'int': 3979} |
| `tmpfsRunKb` | {'int': 3979} |
| `tmpfsRunUserKb` | {'int': 3979} |
| `tmpfsTailnetKb` | {'int': 3979} |
| `tmpfsTotalUsedKb` | {'int': 3979} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3979} |
| `boundedLogPssKb` | {'int': 3979} |
| `boxNodeOtherPssKb` | {'int': 3979} |
| `boxSystemPssKb` | {'int': 3979} |
| `cookiePersistPssKb` | {'int': 3979} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3979} |
| `desktopOtherPssKb` | {'int': 3979} |
| `egressTunnelPssKb` | {'int': 3979} |
| `execDaemonPrimaryPssKb` | {'int': 3979} |
| `execDaemonWindowProcesses` | {'int': 3979} |
| `execDaemonWindowPssKb` | {'int': 3979} |
| `exitWatchPssKb` | {'int': 3979} |
| `kind` | {'str': 3979} |
| `memoryTuning` | {'bool': 3979} |
| `memoryWatchPssKb` | {'int': 3979} |
| `picomPssKb` | {'int': 3979} |
| `playwrightServerPssKb` | {'int': 3979} |
| `playwrightWorkerPssKb` | {'int': 3979} |
| `sandHostPssKb` | {'int': 3979} |
| `sessionSyncPssKb` | {'int': 3979} |
| `storeFusePssKb` | {'int': 3979} |
| `supervisorPssKb` | {'int': 3979} |
| `systemdJournaldPssKb` | {'int': 3979} |
| `systemdOtherPssKb` | {'int': 3979} |
| `trustAnchorsPssKb` | {'int': 3979} |
| `uaGovernorPssKb` | {'int': 3979} |
| `unrecognizedNodeProcesses` | {'int': 3979} |
| `unrecognizedNodePssKb` | {'int': 3979} |
| `unrecognizedOtherPssKb` | {'int': 3979} |
| `webBotAuthPssKb` | {'int': 3979} |
| `websockifyPssKb` | {'int': 3979} |
| `windowRouterPssKb` | {'int': 3979} |
| `x11vncPssKb` | {'int': 3979} |
| `xfcePanelPssKb` | {'int': 3979} |
| `xfwm4PssKb` | {'int': 3979} |
| `xvfbPssKb` | {'int': 3979} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 845} |
| `kind` | {'str': 845} |
| `source` | {'str': 845} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3979 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
