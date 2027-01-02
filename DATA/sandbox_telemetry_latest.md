# sandbox_telemetry_parse — 2027-01-02 17:13:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8055136 lines=11503
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5196 |
| `process_role_sample` | 5196 |
| `store_fuse_start` | 1097 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5196} |
| `chromeGpuPssKb` | {'int': 5196} |
| `chromeOtherPssKb` | {'int': 5196} |
| `chromeProcesses` | {'int': 5196} |
| `chromeProfiles` | {'int': 5196} |
| `chromeRendererMaxPssKb` | {'int': 5196} |
| `chromeRendererPssKb` | {'int': 5196} |
| `chromeRenderers` | {'int': 5196} |
| `chromeTabs` | {'int': 5196} |
| `chromeTabsProbedProfiles` | {'int': 5196} |
| `chromeUtilityPssKb` | {'int': 5196} |
| `desktopPssKb` | {'int': 5196} |
| `hostPssKb` | {'int': 5196} |
| `initMode` | {'str': 5196} |
| `kind` | {'str': 5196} |
| `memAvailableKb` | {'int': 5196} |
| `memTotalKb` | {'int': 5196} |
| `memoryTuning` | {'bool': 5196} |
| `otherPssKb` | {'int': 5196} |
| `processes` | {'int': 5196} |
| `pssFallbackProcesses` | {'int': 5196} |
| `pssShmemKb` | {'int': 5196} |
| `shmemKb` | {'int': 5196} |
| `systemdProcesses` | {'int': 5196} |
| `systemdPssKb` | {'int': 5196} |
| `tmpfsDevShmKb` | {'int': 5196} |
| `tmpfsOtherKb` | {'int': 5196} |
| `tmpfsRunKb` | {'int': 5196} |
| `tmpfsRunUserKb` | {'int': 5196} |
| `tmpfsTailnetKb` | {'int': 5196} |
| `tmpfsTotalUsedKb` | {'int': 5196} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5196} |
| `boundedLogPssKb` | {'int': 5196} |
| `boxNodeOtherPssKb` | {'int': 5196} |
| `boxSystemPssKb` | {'int': 5196} |
| `cookiePersistPssKb` | {'int': 5196} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5196} |
| `desktopOtherPssKb` | {'int': 5196} |
| `egressTunnelPssKb` | {'int': 5196} |
| `execDaemonPrimaryPssKb` | {'int': 5196} |
| `execDaemonWindowProcesses` | {'int': 5196} |
| `execDaemonWindowPssKb` | {'int': 5196} |
| `exitWatchPssKb` | {'int': 5196} |
| `kind` | {'str': 5196} |
| `memoryTuning` | {'bool': 5196} |
| `memoryWatchPssKb` | {'int': 5196} |
| `picomPssKb` | {'int': 5196} |
| `playwrightServerPssKb` | {'int': 5196} |
| `playwrightWorkerPssKb` | {'int': 5196} |
| `sandHostPssKb` | {'int': 5196} |
| `sessionSyncPssKb` | {'int': 5196} |
| `storeFusePssKb` | {'int': 5196} |
| `supervisorPssKb` | {'int': 5196} |
| `systemdJournaldPssKb` | {'int': 5196} |
| `systemdOtherPssKb` | {'int': 5196} |
| `trustAnchorsPssKb` | {'int': 5196} |
| `uaGovernorPssKb` | {'int': 5196} |
| `unrecognizedNodeProcesses` | {'int': 5196} |
| `unrecognizedNodePssKb` | {'int': 5196} |
| `unrecognizedOtherPssKb` | {'int': 5196} |
| `webBotAuthPssKb` | {'int': 5196} |
| `websockifyPssKb` | {'int': 5196} |
| `windowRouterPssKb` | {'int': 5196} |
| `x11vncPssKb` | {'int': 5196} |
| `xfcePanelPssKb` | {'int': 5196} |
| `xfwm4PssKb` | {'int': 5196} |
| `xvfbPssKb` | {'int': 5196} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1097} |
| `kind` | {'str': 1097} |
| `source` | {'str': 1097} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5196 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
