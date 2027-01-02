# sandbox_telemetry_parse — 2027-01-02 02:26:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7086331 lines=10124
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4571 |
| `process_role_sample` | 4571 |
| `store_fuse_start` | 970 |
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
| `chromeBrowserPssKb` | {'int': 4571} |
| `chromeGpuPssKb` | {'int': 4571} |
| `chromeOtherPssKb` | {'int': 4571} |
| `chromeProcesses` | {'int': 4571} |
| `chromeProfiles` | {'int': 4571} |
| `chromeRendererMaxPssKb` | {'int': 4571} |
| `chromeRendererPssKb` | {'int': 4571} |
| `chromeRenderers` | {'int': 4571} |
| `chromeTabs` | {'int': 4571} |
| `chromeTabsProbedProfiles` | {'int': 4571} |
| `chromeUtilityPssKb` | {'int': 4571} |
| `desktopPssKb` | {'int': 4571} |
| `hostPssKb` | {'int': 4571} |
| `initMode` | {'str': 4571} |
| `kind` | {'str': 4571} |
| `memAvailableKb` | {'int': 4571} |
| `memTotalKb` | {'int': 4571} |
| `memoryTuning` | {'bool': 4571} |
| `otherPssKb` | {'int': 4571} |
| `processes` | {'int': 4571} |
| `pssFallbackProcesses` | {'int': 4571} |
| `pssShmemKb` | {'int': 4571} |
| `shmemKb` | {'int': 4571} |
| `systemdProcesses` | {'int': 4571} |
| `systemdPssKb` | {'int': 4571} |
| `tmpfsDevShmKb` | {'int': 4571} |
| `tmpfsOtherKb` | {'int': 4571} |
| `tmpfsRunKb` | {'int': 4571} |
| `tmpfsRunUserKb` | {'int': 4571} |
| `tmpfsTailnetKb` | {'int': 4571} |
| `tmpfsTotalUsedKb` | {'int': 4571} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4571} |
| `boundedLogPssKb` | {'int': 4571} |
| `boxNodeOtherPssKb` | {'int': 4571} |
| `boxSystemPssKb` | {'int': 4571} |
| `cookiePersistPssKb` | {'int': 4571} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4571} |
| `desktopOtherPssKb` | {'int': 4571} |
| `egressTunnelPssKb` | {'int': 4571} |
| `execDaemonPrimaryPssKb` | {'int': 4571} |
| `execDaemonWindowProcesses` | {'int': 4571} |
| `execDaemonWindowPssKb` | {'int': 4571} |
| `exitWatchPssKb` | {'int': 4571} |
| `kind` | {'str': 4571} |
| `memoryTuning` | {'bool': 4571} |
| `memoryWatchPssKb` | {'int': 4571} |
| `picomPssKb` | {'int': 4571} |
| `playwrightServerPssKb` | {'int': 4571} |
| `playwrightWorkerPssKb` | {'int': 4571} |
| `sandHostPssKb` | {'int': 4571} |
| `sessionSyncPssKb` | {'int': 4571} |
| `storeFusePssKb` | {'int': 4571} |
| `supervisorPssKb` | {'int': 4571} |
| `systemdJournaldPssKb` | {'int': 4571} |
| `systemdOtherPssKb` | {'int': 4571} |
| `trustAnchorsPssKb` | {'int': 4571} |
| `uaGovernorPssKb` | {'int': 4571} |
| `unrecognizedNodeProcesses` | {'int': 4571} |
| `unrecognizedNodePssKb` | {'int': 4571} |
| `unrecognizedOtherPssKb` | {'int': 4571} |
| `webBotAuthPssKb` | {'int': 4571} |
| `websockifyPssKb` | {'int': 4571} |
| `windowRouterPssKb` | {'int': 4571} |
| `x11vncPssKb` | {'int': 4571} |
| `xfcePanelPssKb` | {'int': 4571} |
| `xfwm4PssKb` | {'int': 4571} |
| `xvfbPssKb` | {'int': 4571} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 970} |
| `kind` | {'str': 970} |
| `source` | {'str': 970} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4571 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
