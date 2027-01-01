# sandbox_telemetry_parse — 2027-01-01 19:05:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6596881 lines=9430
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4255 |
| `process_role_sample` | 4255 |
| `store_fuse_start` | 908 |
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
| `chromeBrowserPssKb` | {'int': 4255} |
| `chromeGpuPssKb` | {'int': 4255} |
| `chromeOtherPssKb` | {'int': 4255} |
| `chromeProcesses` | {'int': 4255} |
| `chromeProfiles` | {'int': 4255} |
| `chromeRendererMaxPssKb` | {'int': 4255} |
| `chromeRendererPssKb` | {'int': 4255} |
| `chromeRenderers` | {'int': 4255} |
| `chromeTabs` | {'int': 4255} |
| `chromeTabsProbedProfiles` | {'int': 4255} |
| `chromeUtilityPssKb` | {'int': 4255} |
| `desktopPssKb` | {'int': 4255} |
| `hostPssKb` | {'int': 4255} |
| `initMode` | {'str': 4255} |
| `kind` | {'str': 4255} |
| `memAvailableKb` | {'int': 4255} |
| `memTotalKb` | {'int': 4255} |
| `memoryTuning` | {'bool': 4255} |
| `otherPssKb` | {'int': 4255} |
| `processes` | {'int': 4255} |
| `pssFallbackProcesses` | {'int': 4255} |
| `pssShmemKb` | {'int': 4255} |
| `shmemKb` | {'int': 4255} |
| `systemdProcesses` | {'int': 4255} |
| `systemdPssKb` | {'int': 4255} |
| `tmpfsDevShmKb` | {'int': 4255} |
| `tmpfsOtherKb` | {'int': 4255} |
| `tmpfsRunKb` | {'int': 4255} |
| `tmpfsRunUserKb` | {'int': 4255} |
| `tmpfsTailnetKb` | {'int': 4255} |
| `tmpfsTotalUsedKb` | {'int': 4255} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4255} |
| `boundedLogPssKb` | {'int': 4255} |
| `boxNodeOtherPssKb` | {'int': 4255} |
| `boxSystemPssKb` | {'int': 4255} |
| `cookiePersistPssKb` | {'int': 4255} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4255} |
| `desktopOtherPssKb` | {'int': 4255} |
| `egressTunnelPssKb` | {'int': 4255} |
| `execDaemonPrimaryPssKb` | {'int': 4255} |
| `execDaemonWindowProcesses` | {'int': 4255} |
| `execDaemonWindowPssKb` | {'int': 4255} |
| `exitWatchPssKb` | {'int': 4255} |
| `kind` | {'str': 4255} |
| `memoryTuning` | {'bool': 4255} |
| `memoryWatchPssKb` | {'int': 4255} |
| `picomPssKb` | {'int': 4255} |
| `playwrightServerPssKb` | {'int': 4255} |
| `playwrightWorkerPssKb` | {'int': 4255} |
| `sandHostPssKb` | {'int': 4255} |
| `sessionSyncPssKb` | {'int': 4255} |
| `storeFusePssKb` | {'int': 4255} |
| `supervisorPssKb` | {'int': 4255} |
| `systemdJournaldPssKb` | {'int': 4255} |
| `systemdOtherPssKb` | {'int': 4255} |
| `trustAnchorsPssKb` | {'int': 4255} |
| `uaGovernorPssKb` | {'int': 4255} |
| `unrecognizedNodeProcesses` | {'int': 4255} |
| `unrecognizedNodePssKb` | {'int': 4255} |
| `unrecognizedOtherPssKb` | {'int': 4255} |
| `webBotAuthPssKb` | {'int': 4255} |
| `websockifyPssKb` | {'int': 4255} |
| `windowRouterPssKb` | {'int': 4255} |
| `x11vncPssKb` | {'int': 4255} |
| `xfcePanelPssKb` | {'int': 4255} |
| `xfwm4PssKb` | {'int': 4255} |
| `xvfbPssKb` | {'int': 4255} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 908} |
| `kind` | {'str': 908} |
| `source` | {'str': 908} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4255 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
