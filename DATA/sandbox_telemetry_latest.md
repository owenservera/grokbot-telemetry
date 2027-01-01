# sandbox_telemetry_parse — 2027-01-01 20:36:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6697737 lines=9575
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4320 |
| `process_role_sample` | 4320 |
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
| `chromeBrowserPssKb` | {'int': 4320} |
| `chromeGpuPssKb` | {'int': 4320} |
| `chromeOtherPssKb` | {'int': 4320} |
| `chromeProcesses` | {'int': 4320} |
| `chromeProfiles` | {'int': 4320} |
| `chromeRendererMaxPssKb` | {'int': 4320} |
| `chromeRendererPssKb` | {'int': 4320} |
| `chromeRenderers` | {'int': 4320} |
| `chromeTabs` | {'int': 4320} |
| `chromeTabsProbedProfiles` | {'int': 4320} |
| `chromeUtilityPssKb` | {'int': 4320} |
| `desktopPssKb` | {'int': 4320} |
| `hostPssKb` | {'int': 4320} |
| `initMode` | {'str': 4320} |
| `kind` | {'str': 4320} |
| `memAvailableKb` | {'int': 4320} |
| `memTotalKb` | {'int': 4320} |
| `memoryTuning` | {'bool': 4320} |
| `otherPssKb` | {'int': 4320} |
| `processes` | {'int': 4320} |
| `pssFallbackProcesses` | {'int': 4320} |
| `pssShmemKb` | {'int': 4320} |
| `shmemKb` | {'int': 4320} |
| `systemdProcesses` | {'int': 4320} |
| `systemdPssKb` | {'int': 4320} |
| `tmpfsDevShmKb` | {'int': 4320} |
| `tmpfsOtherKb` | {'int': 4320} |
| `tmpfsRunKb` | {'int': 4320} |
| `tmpfsRunUserKb` | {'int': 4320} |
| `tmpfsTailnetKb` | {'int': 4320} |
| `tmpfsTotalUsedKb` | {'int': 4320} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4320} |
| `boundedLogPssKb` | {'int': 4320} |
| `boxNodeOtherPssKb` | {'int': 4320} |
| `boxSystemPssKb` | {'int': 4320} |
| `cookiePersistPssKb` | {'int': 4320} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4320} |
| `desktopOtherPssKb` | {'int': 4320} |
| `egressTunnelPssKb` | {'int': 4320} |
| `execDaemonPrimaryPssKb` | {'int': 4320} |
| `execDaemonWindowProcesses` | {'int': 4320} |
| `execDaemonWindowPssKb` | {'int': 4320} |
| `exitWatchPssKb` | {'int': 4320} |
| `kind` | {'str': 4320} |
| `memoryTuning` | {'bool': 4320} |
| `memoryWatchPssKb` | {'int': 4320} |
| `picomPssKb` | {'int': 4320} |
| `playwrightServerPssKb` | {'int': 4320} |
| `playwrightWorkerPssKb` | {'int': 4320} |
| `sandHostPssKb` | {'int': 4320} |
| `sessionSyncPssKb` | {'int': 4320} |
| `storeFusePssKb` | {'int': 4320} |
| `supervisorPssKb` | {'int': 4320} |
| `systemdJournaldPssKb` | {'int': 4320} |
| `systemdOtherPssKb` | {'int': 4320} |
| `trustAnchorsPssKb` | {'int': 4320} |
| `uaGovernorPssKb` | {'int': 4320} |
| `unrecognizedNodeProcesses` | {'int': 4320} |
| `unrecognizedNodePssKb` | {'int': 4320} |
| `unrecognizedOtherPssKb` | {'int': 4320} |
| `webBotAuthPssKb` | {'int': 4320} |
| `websockifyPssKb` | {'int': 4320} |
| `windowRouterPssKb` | {'int': 4320} |
| `x11vncPssKb` | {'int': 4320} |
| `xfcePanelPssKb` | {'int': 4320} |
| `xfwm4PssKb` | {'int': 4320} |
| `xvfbPssKb` | {'int': 4320} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 923} |
| `kind` | {'str': 923} |
| `source` | {'str': 923} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4320 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
