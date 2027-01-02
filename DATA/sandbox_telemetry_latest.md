# sandbox_telemetry_parse — 2027-01-02 17:12:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8053601 lines=11501
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5195 |
| `process_role_sample` | 5195 |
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
| `chromeBrowserPssKb` | {'int': 5195} |
| `chromeGpuPssKb` | {'int': 5195} |
| `chromeOtherPssKb` | {'int': 5195} |
| `chromeProcesses` | {'int': 5195} |
| `chromeProfiles` | {'int': 5195} |
| `chromeRendererMaxPssKb` | {'int': 5195} |
| `chromeRendererPssKb` | {'int': 5195} |
| `chromeRenderers` | {'int': 5195} |
| `chromeTabs` | {'int': 5195} |
| `chromeTabsProbedProfiles` | {'int': 5195} |
| `chromeUtilityPssKb` | {'int': 5195} |
| `desktopPssKb` | {'int': 5195} |
| `hostPssKb` | {'int': 5195} |
| `initMode` | {'str': 5195} |
| `kind` | {'str': 5195} |
| `memAvailableKb` | {'int': 5195} |
| `memTotalKb` | {'int': 5195} |
| `memoryTuning` | {'bool': 5195} |
| `otherPssKb` | {'int': 5195} |
| `processes` | {'int': 5195} |
| `pssFallbackProcesses` | {'int': 5195} |
| `pssShmemKb` | {'int': 5195} |
| `shmemKb` | {'int': 5195} |
| `systemdProcesses` | {'int': 5195} |
| `systemdPssKb` | {'int': 5195} |
| `tmpfsDevShmKb` | {'int': 5195} |
| `tmpfsOtherKb` | {'int': 5195} |
| `tmpfsRunKb` | {'int': 5195} |
| `tmpfsRunUserKb` | {'int': 5195} |
| `tmpfsTailnetKb` | {'int': 5195} |
| `tmpfsTotalUsedKb` | {'int': 5195} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5195} |
| `boundedLogPssKb` | {'int': 5195} |
| `boxNodeOtherPssKb` | {'int': 5195} |
| `boxSystemPssKb` | {'int': 5195} |
| `cookiePersistPssKb` | {'int': 5195} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5195} |
| `desktopOtherPssKb` | {'int': 5195} |
| `egressTunnelPssKb` | {'int': 5195} |
| `execDaemonPrimaryPssKb` | {'int': 5195} |
| `execDaemonWindowProcesses` | {'int': 5195} |
| `execDaemonWindowPssKb` | {'int': 5195} |
| `exitWatchPssKb` | {'int': 5195} |
| `kind` | {'str': 5195} |
| `memoryTuning` | {'bool': 5195} |
| `memoryWatchPssKb` | {'int': 5195} |
| `picomPssKb` | {'int': 5195} |
| `playwrightServerPssKb` | {'int': 5195} |
| `playwrightWorkerPssKb` | {'int': 5195} |
| `sandHostPssKb` | {'int': 5195} |
| `sessionSyncPssKb` | {'int': 5195} |
| `storeFusePssKb` | {'int': 5195} |
| `supervisorPssKb` | {'int': 5195} |
| `systemdJournaldPssKb` | {'int': 5195} |
| `systemdOtherPssKb` | {'int': 5195} |
| `trustAnchorsPssKb` | {'int': 5195} |
| `uaGovernorPssKb` | {'int': 5195} |
| `unrecognizedNodeProcesses` | {'int': 5195} |
| `unrecognizedNodePssKb` | {'int': 5195} |
| `unrecognizedOtherPssKb` | {'int': 5195} |
| `webBotAuthPssKb` | {'int': 5195} |
| `websockifyPssKb` | {'int': 5195} |
| `windowRouterPssKb` | {'int': 5195} |
| `x11vncPssKb` | {'int': 5195} |
| `xfcePanelPssKb` | {'int': 5195} |
| `xfwm4PssKb` | {'int': 5195} |
| `xvfbPssKb` | {'int': 5195} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1097} |
| `kind` | {'str': 1097} |
| `source` | {'str': 1097} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5195 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
