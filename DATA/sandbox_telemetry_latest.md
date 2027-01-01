# sandbox_telemetry_parse — 2027-01-01 23:19:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6868213 lines=9818
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4430 |
| `process_role_sample` | 4430 |
| `store_fuse_start` | 946 |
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
| `chromeBrowserPssKb` | {'int': 4430} |
| `chromeGpuPssKb` | {'int': 4430} |
| `chromeOtherPssKb` | {'int': 4430} |
| `chromeProcesses` | {'int': 4430} |
| `chromeProfiles` | {'int': 4430} |
| `chromeRendererMaxPssKb` | {'int': 4430} |
| `chromeRendererPssKb` | {'int': 4430} |
| `chromeRenderers` | {'int': 4430} |
| `chromeTabs` | {'int': 4430} |
| `chromeTabsProbedProfiles` | {'int': 4430} |
| `chromeUtilityPssKb` | {'int': 4430} |
| `desktopPssKb` | {'int': 4430} |
| `hostPssKb` | {'int': 4430} |
| `initMode` | {'str': 4430} |
| `kind` | {'str': 4430} |
| `memAvailableKb` | {'int': 4430} |
| `memTotalKb` | {'int': 4430} |
| `memoryTuning` | {'bool': 4430} |
| `otherPssKb` | {'int': 4430} |
| `processes` | {'int': 4430} |
| `pssFallbackProcesses` | {'int': 4430} |
| `pssShmemKb` | {'int': 4430} |
| `shmemKb` | {'int': 4430} |
| `systemdProcesses` | {'int': 4430} |
| `systemdPssKb` | {'int': 4430} |
| `tmpfsDevShmKb` | {'int': 4430} |
| `tmpfsOtherKb` | {'int': 4430} |
| `tmpfsRunKb` | {'int': 4430} |
| `tmpfsRunUserKb` | {'int': 4430} |
| `tmpfsTailnetKb` | {'int': 4430} |
| `tmpfsTotalUsedKb` | {'int': 4430} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4430} |
| `boundedLogPssKb` | {'int': 4430} |
| `boxNodeOtherPssKb` | {'int': 4430} |
| `boxSystemPssKb` | {'int': 4430} |
| `cookiePersistPssKb` | {'int': 4430} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4430} |
| `desktopOtherPssKb` | {'int': 4430} |
| `egressTunnelPssKb` | {'int': 4430} |
| `execDaemonPrimaryPssKb` | {'int': 4430} |
| `execDaemonWindowProcesses` | {'int': 4430} |
| `execDaemonWindowPssKb` | {'int': 4430} |
| `exitWatchPssKb` | {'int': 4430} |
| `kind` | {'str': 4430} |
| `memoryTuning` | {'bool': 4430} |
| `memoryWatchPssKb` | {'int': 4430} |
| `picomPssKb` | {'int': 4430} |
| `playwrightServerPssKb` | {'int': 4430} |
| `playwrightWorkerPssKb` | {'int': 4430} |
| `sandHostPssKb` | {'int': 4430} |
| `sessionSyncPssKb` | {'int': 4430} |
| `storeFusePssKb` | {'int': 4430} |
| `supervisorPssKb` | {'int': 4430} |
| `systemdJournaldPssKb` | {'int': 4430} |
| `systemdOtherPssKb` | {'int': 4430} |
| `trustAnchorsPssKb` | {'int': 4430} |
| `uaGovernorPssKb` | {'int': 4430} |
| `unrecognizedNodeProcesses` | {'int': 4430} |
| `unrecognizedNodePssKb` | {'int': 4430} |
| `unrecognizedOtherPssKb` | {'int': 4430} |
| `webBotAuthPssKb` | {'int': 4430} |
| `websockifyPssKb` | {'int': 4430} |
| `windowRouterPssKb` | {'int': 4430} |
| `x11vncPssKb` | {'int': 4430} |
| `xfcePanelPssKb` | {'int': 4430} |
| `xfwm4PssKb` | {'int': 4430} |
| `xvfbPssKb` | {'int': 4430} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 946} |
| `kind` | {'str': 946} |
| `source` | {'str': 946} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4430 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
