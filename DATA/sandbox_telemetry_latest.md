# sandbox_telemetry_parse — 2027-01-01 19:50:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6652645 lines=9509
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4291 |
| `process_role_sample` | 4291 |
| `store_fuse_start` | 915 |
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
| `chromeBrowserPssKb` | {'int': 4291} |
| `chromeGpuPssKb` | {'int': 4291} |
| `chromeOtherPssKb` | {'int': 4291} |
| `chromeProcesses` | {'int': 4291} |
| `chromeProfiles` | {'int': 4291} |
| `chromeRendererMaxPssKb` | {'int': 4291} |
| `chromeRendererPssKb` | {'int': 4291} |
| `chromeRenderers` | {'int': 4291} |
| `chromeTabs` | {'int': 4291} |
| `chromeTabsProbedProfiles` | {'int': 4291} |
| `chromeUtilityPssKb` | {'int': 4291} |
| `desktopPssKb` | {'int': 4291} |
| `hostPssKb` | {'int': 4291} |
| `initMode` | {'str': 4291} |
| `kind` | {'str': 4291} |
| `memAvailableKb` | {'int': 4291} |
| `memTotalKb` | {'int': 4291} |
| `memoryTuning` | {'bool': 4291} |
| `otherPssKb` | {'int': 4291} |
| `processes` | {'int': 4291} |
| `pssFallbackProcesses` | {'int': 4291} |
| `pssShmemKb` | {'int': 4291} |
| `shmemKb` | {'int': 4291} |
| `systemdProcesses` | {'int': 4291} |
| `systemdPssKb` | {'int': 4291} |
| `tmpfsDevShmKb` | {'int': 4291} |
| `tmpfsOtherKb` | {'int': 4291} |
| `tmpfsRunKb` | {'int': 4291} |
| `tmpfsRunUserKb` | {'int': 4291} |
| `tmpfsTailnetKb` | {'int': 4291} |
| `tmpfsTotalUsedKb` | {'int': 4291} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4291} |
| `boundedLogPssKb` | {'int': 4291} |
| `boxNodeOtherPssKb` | {'int': 4291} |
| `boxSystemPssKb` | {'int': 4291} |
| `cookiePersistPssKb` | {'int': 4291} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4291} |
| `desktopOtherPssKb` | {'int': 4291} |
| `egressTunnelPssKb` | {'int': 4291} |
| `execDaemonPrimaryPssKb` | {'int': 4291} |
| `execDaemonWindowProcesses` | {'int': 4291} |
| `execDaemonWindowPssKb` | {'int': 4291} |
| `exitWatchPssKb` | {'int': 4291} |
| `kind` | {'str': 4291} |
| `memoryTuning` | {'bool': 4291} |
| `memoryWatchPssKb` | {'int': 4291} |
| `picomPssKb` | {'int': 4291} |
| `playwrightServerPssKb` | {'int': 4291} |
| `playwrightWorkerPssKb` | {'int': 4291} |
| `sandHostPssKb` | {'int': 4291} |
| `sessionSyncPssKb` | {'int': 4291} |
| `storeFusePssKb` | {'int': 4291} |
| `supervisorPssKb` | {'int': 4291} |
| `systemdJournaldPssKb` | {'int': 4291} |
| `systemdOtherPssKb` | {'int': 4291} |
| `trustAnchorsPssKb` | {'int': 4291} |
| `uaGovernorPssKb` | {'int': 4291} |
| `unrecognizedNodeProcesses` | {'int': 4291} |
| `unrecognizedNodePssKb` | {'int': 4291} |
| `unrecognizedOtherPssKb` | {'int': 4291} |
| `webBotAuthPssKb` | {'int': 4291} |
| `websockifyPssKb` | {'int': 4291} |
| `windowRouterPssKb` | {'int': 4291} |
| `x11vncPssKb` | {'int': 4291} |
| `xfcePanelPssKb` | {'int': 4291} |
| `xfwm4PssKb` | {'int': 4291} |
| `xvfbPssKb` | {'int': 4291} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 915} |
| `kind` | {'str': 915} |
| `source` | {'str': 915} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4291 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
