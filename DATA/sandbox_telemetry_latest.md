# sandbox_telemetry_parse — 2027-01-01 06:49:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5817977 lines=8309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3753 |
| `process_role_sample` | 3753 |
| `store_fuse_start` | 791 |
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
| `chromeBrowserPssKb` | {'int': 3753} |
| `chromeGpuPssKb` | {'int': 3753} |
| `chromeOtherPssKb` | {'int': 3753} |
| `chromeProcesses` | {'int': 3753} |
| `chromeProfiles` | {'int': 3753} |
| `chromeRendererMaxPssKb` | {'int': 3753} |
| `chromeRendererPssKb` | {'int': 3753} |
| `chromeRenderers` | {'int': 3753} |
| `chromeTabs` | {'int': 3753} |
| `chromeTabsProbedProfiles` | {'int': 3753} |
| `chromeUtilityPssKb` | {'int': 3753} |
| `desktopPssKb` | {'int': 3753} |
| `hostPssKb` | {'int': 3753} |
| `initMode` | {'str': 3753} |
| `kind` | {'str': 3753} |
| `memAvailableKb` | {'int': 3753} |
| `memTotalKb` | {'int': 3753} |
| `memoryTuning` | {'bool': 3753} |
| `otherPssKb` | {'int': 3753} |
| `processes` | {'int': 3753} |
| `pssFallbackProcesses` | {'int': 3753} |
| `pssShmemKb` | {'int': 3753} |
| `shmemKb` | {'int': 3753} |
| `systemdProcesses` | {'int': 3753} |
| `systemdPssKb` | {'int': 3753} |
| `tmpfsDevShmKb` | {'int': 3753} |
| `tmpfsOtherKb` | {'int': 3753} |
| `tmpfsRunKb` | {'int': 3753} |
| `tmpfsRunUserKb` | {'int': 3753} |
| `tmpfsTailnetKb` | {'int': 3753} |
| `tmpfsTotalUsedKb` | {'int': 3753} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3753} |
| `boundedLogPssKb` | {'int': 3753} |
| `boxNodeOtherPssKb` | {'int': 3753} |
| `boxSystemPssKb` | {'int': 3753} |
| `cookiePersistPssKb` | {'int': 3753} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3753} |
| `desktopOtherPssKb` | {'int': 3753} |
| `egressTunnelPssKb` | {'int': 3753} |
| `execDaemonPrimaryPssKb` | {'int': 3753} |
| `execDaemonWindowProcesses` | {'int': 3753} |
| `execDaemonWindowPssKb` | {'int': 3753} |
| `exitWatchPssKb` | {'int': 3753} |
| `kind` | {'str': 3753} |
| `memoryTuning` | {'bool': 3753} |
| `memoryWatchPssKb` | {'int': 3753} |
| `picomPssKb` | {'int': 3753} |
| `playwrightServerPssKb` | {'int': 3753} |
| `playwrightWorkerPssKb` | {'int': 3753} |
| `sandHostPssKb` | {'int': 3753} |
| `sessionSyncPssKb` | {'int': 3753} |
| `storeFusePssKb` | {'int': 3753} |
| `supervisorPssKb` | {'int': 3753} |
| `systemdJournaldPssKb` | {'int': 3753} |
| `systemdOtherPssKb` | {'int': 3753} |
| `trustAnchorsPssKb` | {'int': 3753} |
| `uaGovernorPssKb` | {'int': 3753} |
| `unrecognizedNodeProcesses` | {'int': 3753} |
| `unrecognizedNodePssKb` | {'int': 3753} |
| `unrecognizedOtherPssKb` | {'int': 3753} |
| `webBotAuthPssKb` | {'int': 3753} |
| `websockifyPssKb` | {'int': 3753} |
| `windowRouterPssKb` | {'int': 3753} |
| `x11vncPssKb` | {'int': 3753} |
| `xfcePanelPssKb` | {'int': 3753} |
| `xfwm4PssKb` | {'int': 3753} |
| `xvfbPssKb` | {'int': 3753} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 791} |
| `kind` | {'str': 791} |
| `source` | {'str': 791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3753 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
