# sandbox_telemetry_parse — 2027-01-01 00:15:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5400155 lines=7702
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3484 |
| `process_role_sample` | 3484 |
| `store_fuse_start` | 722 |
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
| `chromeBrowserPssKb` | {'int': 3484} |
| `chromeGpuPssKb` | {'int': 3484} |
| `chromeOtherPssKb` | {'int': 3484} |
| `chromeProcesses` | {'int': 3484} |
| `chromeProfiles` | {'int': 3484} |
| `chromeRendererMaxPssKb` | {'int': 3484} |
| `chromeRendererPssKb` | {'int': 3484} |
| `chromeRenderers` | {'int': 3484} |
| `chromeTabs` | {'int': 3484} |
| `chromeTabsProbedProfiles` | {'int': 3484} |
| `chromeUtilityPssKb` | {'int': 3484} |
| `desktopPssKb` | {'int': 3484} |
| `hostPssKb` | {'int': 3484} |
| `initMode` | {'str': 3484} |
| `kind` | {'str': 3484} |
| `memAvailableKb` | {'int': 3484} |
| `memTotalKb` | {'int': 3484} |
| `memoryTuning` | {'bool': 3484} |
| `otherPssKb` | {'int': 3484} |
| `processes` | {'int': 3484} |
| `pssFallbackProcesses` | {'int': 3484} |
| `pssShmemKb` | {'int': 3484} |
| `shmemKb` | {'int': 3484} |
| `systemdProcesses` | {'int': 3484} |
| `systemdPssKb` | {'int': 3484} |
| `tmpfsDevShmKb` | {'int': 3484} |
| `tmpfsOtherKb` | {'int': 3484} |
| `tmpfsRunKb` | {'int': 3484} |
| `tmpfsRunUserKb` | {'int': 3484} |
| `tmpfsTailnetKb` | {'int': 3484} |
| `tmpfsTotalUsedKb` | {'int': 3484} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3484} |
| `boundedLogPssKb` | {'int': 3484} |
| `boxNodeOtherPssKb` | {'int': 3484} |
| `boxSystemPssKb` | {'int': 3484} |
| `cookiePersistPssKb` | {'int': 3484} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3484} |
| `desktopOtherPssKb` | {'int': 3484} |
| `egressTunnelPssKb` | {'int': 3484} |
| `execDaemonPrimaryPssKb` | {'int': 3484} |
| `execDaemonWindowProcesses` | {'int': 3484} |
| `execDaemonWindowPssKb` | {'int': 3484} |
| `exitWatchPssKb` | {'int': 3484} |
| `kind` | {'str': 3484} |
| `memoryTuning` | {'bool': 3484} |
| `memoryWatchPssKb` | {'int': 3484} |
| `picomPssKb` | {'int': 3484} |
| `playwrightServerPssKb` | {'int': 3484} |
| `playwrightWorkerPssKb` | {'int': 3484} |
| `sandHostPssKb` | {'int': 3484} |
| `sessionSyncPssKb` | {'int': 3484} |
| `storeFusePssKb` | {'int': 3484} |
| `supervisorPssKb` | {'int': 3484} |
| `systemdJournaldPssKb` | {'int': 3484} |
| `systemdOtherPssKb` | {'int': 3484} |
| `trustAnchorsPssKb` | {'int': 3484} |
| `uaGovernorPssKb` | {'int': 3484} |
| `unrecognizedNodeProcesses` | {'int': 3484} |
| `unrecognizedNodePssKb` | {'int': 3484} |
| `unrecognizedOtherPssKb` | {'int': 3484} |
| `webBotAuthPssKb` | {'int': 3484} |
| `websockifyPssKb` | {'int': 3484} |
| `windowRouterPssKb` | {'int': 3484} |
| `x11vncPssKb` | {'int': 3484} |
| `xfcePanelPssKb` | {'int': 3484} |
| `xfwm4PssKb` | {'int': 3484} |
| `xvfbPssKb` | {'int': 3484} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 722} |
| `kind` | {'str': 722} |
| `source` | {'str': 722} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3484 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
