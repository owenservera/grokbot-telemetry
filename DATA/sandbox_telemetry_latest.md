# sandbox_telemetry_parse — 2027-01-01 20:37:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6699271 lines=9577
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4321 |
| `process_role_sample` | 4321 |
| `store_fuse_start` | 923 |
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
| `chromeBrowserPssKb` | {'int': 4321} |
| `chromeGpuPssKb` | {'int': 4321} |
| `chromeOtherPssKb` | {'int': 4321} |
| `chromeProcesses` | {'int': 4321} |
| `chromeProfiles` | {'int': 4321} |
| `chromeRendererMaxPssKb` | {'int': 4321} |
| `chromeRendererPssKb` | {'int': 4321} |
| `chromeRenderers` | {'int': 4321} |
| `chromeTabs` | {'int': 4321} |
| `chromeTabsProbedProfiles` | {'int': 4321} |
| `chromeUtilityPssKb` | {'int': 4321} |
| `desktopPssKb` | {'int': 4321} |
| `hostPssKb` | {'int': 4321} |
| `initMode` | {'str': 4321} |
| `kind` | {'str': 4321} |
| `memAvailableKb` | {'int': 4321} |
| `memTotalKb` | {'int': 4321} |
| `memoryTuning` | {'bool': 4321} |
| `otherPssKb` | {'int': 4321} |
| `processes` | {'int': 4321} |
| `pssFallbackProcesses` | {'int': 4321} |
| `pssShmemKb` | {'int': 4321} |
| `shmemKb` | {'int': 4321} |
| `systemdProcesses` | {'int': 4321} |
| `systemdPssKb` | {'int': 4321} |
| `tmpfsDevShmKb` | {'int': 4321} |
| `tmpfsOtherKb` | {'int': 4321} |
| `tmpfsRunKb` | {'int': 4321} |
| `tmpfsRunUserKb` | {'int': 4321} |
| `tmpfsTailnetKb` | {'int': 4321} |
| `tmpfsTotalUsedKb` | {'int': 4321} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4321} |
| `boundedLogPssKb` | {'int': 4321} |
| `boxNodeOtherPssKb` | {'int': 4321} |
| `boxSystemPssKb` | {'int': 4321} |
| `cookiePersistPssKb` | {'int': 4321} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4321} |
| `desktopOtherPssKb` | {'int': 4321} |
| `egressTunnelPssKb` | {'int': 4321} |
| `execDaemonPrimaryPssKb` | {'int': 4321} |
| `execDaemonWindowProcesses` | {'int': 4321} |
| `execDaemonWindowPssKb` | {'int': 4321} |
| `exitWatchPssKb` | {'int': 4321} |
| `kind` | {'str': 4321} |
| `memoryTuning` | {'bool': 4321} |
| `memoryWatchPssKb` | {'int': 4321} |
| `picomPssKb` | {'int': 4321} |
| `playwrightServerPssKb` | {'int': 4321} |
| `playwrightWorkerPssKb` | {'int': 4321} |
| `sandHostPssKb` | {'int': 4321} |
| `sessionSyncPssKb` | {'int': 4321} |
| `storeFusePssKb` | {'int': 4321} |
| `supervisorPssKb` | {'int': 4321} |
| `systemdJournaldPssKb` | {'int': 4321} |
| `systemdOtherPssKb` | {'int': 4321} |
| `trustAnchorsPssKb` | {'int': 4321} |
| `uaGovernorPssKb` | {'int': 4321} |
| `unrecognizedNodeProcesses` | {'int': 4321} |
| `unrecognizedNodePssKb` | {'int': 4321} |
| `unrecognizedOtherPssKb` | {'int': 4321} |
| `webBotAuthPssKb` | {'int': 4321} |
| `websockifyPssKb` | {'int': 4321} |
| `windowRouterPssKb` | {'int': 4321} |
| `x11vncPssKb` | {'int': 4321} |
| `xfcePanelPssKb` | {'int': 4321} |
| `xfwm4PssKb` | {'int': 4321} |
| `xvfbPssKb` | {'int': 4321} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 923} |
| `kind` | {'str': 923} |
| `source` | {'str': 923} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4321 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
