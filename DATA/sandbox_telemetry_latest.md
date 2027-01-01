# sandbox_telemetry_parse — 2027-01-01 11:16:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6109486 lines=8726
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3941 |
| `process_role_sample` | 3941 |
| `store_fuse_start` | 832 |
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
| `chromeBrowserPssKb` | {'int': 3941} |
| `chromeGpuPssKb` | {'int': 3941} |
| `chromeOtherPssKb` | {'int': 3941} |
| `chromeProcesses` | {'int': 3941} |
| `chromeProfiles` | {'int': 3941} |
| `chromeRendererMaxPssKb` | {'int': 3941} |
| `chromeRendererPssKb` | {'int': 3941} |
| `chromeRenderers` | {'int': 3941} |
| `chromeTabs` | {'int': 3941} |
| `chromeTabsProbedProfiles` | {'int': 3941} |
| `chromeUtilityPssKb` | {'int': 3941} |
| `desktopPssKb` | {'int': 3941} |
| `hostPssKb` | {'int': 3941} |
| `initMode` | {'str': 3941} |
| `kind` | {'str': 3941} |
| `memAvailableKb` | {'int': 3941} |
| `memTotalKb` | {'int': 3941} |
| `memoryTuning` | {'bool': 3941} |
| `otherPssKb` | {'int': 3941} |
| `processes` | {'int': 3941} |
| `pssFallbackProcesses` | {'int': 3941} |
| `pssShmemKb` | {'int': 3941} |
| `shmemKb` | {'int': 3941} |
| `systemdProcesses` | {'int': 3941} |
| `systemdPssKb` | {'int': 3941} |
| `tmpfsDevShmKb` | {'int': 3941} |
| `tmpfsOtherKb` | {'int': 3941} |
| `tmpfsRunKb` | {'int': 3941} |
| `tmpfsRunUserKb` | {'int': 3941} |
| `tmpfsTailnetKb` | {'int': 3941} |
| `tmpfsTotalUsedKb` | {'int': 3941} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3941} |
| `boundedLogPssKb` | {'int': 3941} |
| `boxNodeOtherPssKb` | {'int': 3941} |
| `boxSystemPssKb` | {'int': 3941} |
| `cookiePersistPssKb` | {'int': 3941} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3941} |
| `desktopOtherPssKb` | {'int': 3941} |
| `egressTunnelPssKb` | {'int': 3941} |
| `execDaemonPrimaryPssKb` | {'int': 3941} |
| `execDaemonWindowProcesses` | {'int': 3941} |
| `execDaemonWindowPssKb` | {'int': 3941} |
| `exitWatchPssKb` | {'int': 3941} |
| `kind` | {'str': 3941} |
| `memoryTuning` | {'bool': 3941} |
| `memoryWatchPssKb` | {'int': 3941} |
| `picomPssKb` | {'int': 3941} |
| `playwrightServerPssKb` | {'int': 3941} |
| `playwrightWorkerPssKb` | {'int': 3941} |
| `sandHostPssKb` | {'int': 3941} |
| `sessionSyncPssKb` | {'int': 3941} |
| `storeFusePssKb` | {'int': 3941} |
| `supervisorPssKb` | {'int': 3941} |
| `systemdJournaldPssKb` | {'int': 3941} |
| `systemdOtherPssKb` | {'int': 3941} |
| `trustAnchorsPssKb` | {'int': 3941} |
| `uaGovernorPssKb` | {'int': 3941} |
| `unrecognizedNodeProcesses` | {'int': 3941} |
| `unrecognizedNodePssKb` | {'int': 3941} |
| `unrecognizedOtherPssKb` | {'int': 3941} |
| `webBotAuthPssKb` | {'int': 3941} |
| `websockifyPssKb` | {'int': 3941} |
| `windowRouterPssKb` | {'int': 3941} |
| `x11vncPssKb` | {'int': 3941} |
| `xfcePanelPssKb` | {'int': 3941} |
| `xfwm4PssKb` | {'int': 3941} |
| `xvfbPssKb` | {'int': 3941} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 832} |
| `kind` | {'str': 832} |
| `source` | {'str': 832} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3941 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
