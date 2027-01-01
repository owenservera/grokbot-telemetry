# sandbox_telemetry_parse — 2027-01-01 20:47:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6707086 lines=9589
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4326 |
| `process_role_sample` | 4326 |
| `store_fuse_start` | 925 |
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
| `chromeBrowserPssKb` | {'int': 4326} |
| `chromeGpuPssKb` | {'int': 4326} |
| `chromeOtherPssKb` | {'int': 4326} |
| `chromeProcesses` | {'int': 4326} |
| `chromeProfiles` | {'int': 4326} |
| `chromeRendererMaxPssKb` | {'int': 4326} |
| `chromeRendererPssKb` | {'int': 4326} |
| `chromeRenderers` | {'int': 4326} |
| `chromeTabs` | {'int': 4326} |
| `chromeTabsProbedProfiles` | {'int': 4326} |
| `chromeUtilityPssKb` | {'int': 4326} |
| `desktopPssKb` | {'int': 4326} |
| `hostPssKb` | {'int': 4326} |
| `initMode` | {'str': 4326} |
| `kind` | {'str': 4326} |
| `memAvailableKb` | {'int': 4326} |
| `memTotalKb` | {'int': 4326} |
| `memoryTuning` | {'bool': 4326} |
| `otherPssKb` | {'int': 4326} |
| `processes` | {'int': 4326} |
| `pssFallbackProcesses` | {'int': 4326} |
| `pssShmemKb` | {'int': 4326} |
| `shmemKb` | {'int': 4326} |
| `systemdProcesses` | {'int': 4326} |
| `systemdPssKb` | {'int': 4326} |
| `tmpfsDevShmKb` | {'int': 4326} |
| `tmpfsOtherKb` | {'int': 4326} |
| `tmpfsRunKb` | {'int': 4326} |
| `tmpfsRunUserKb` | {'int': 4326} |
| `tmpfsTailnetKb` | {'int': 4326} |
| `tmpfsTotalUsedKb` | {'int': 4326} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4326} |
| `boundedLogPssKb` | {'int': 4326} |
| `boxNodeOtherPssKb` | {'int': 4326} |
| `boxSystemPssKb` | {'int': 4326} |
| `cookiePersistPssKb` | {'int': 4326} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4326} |
| `desktopOtherPssKb` | {'int': 4326} |
| `egressTunnelPssKb` | {'int': 4326} |
| `execDaemonPrimaryPssKb` | {'int': 4326} |
| `execDaemonWindowProcesses` | {'int': 4326} |
| `execDaemonWindowPssKb` | {'int': 4326} |
| `exitWatchPssKb` | {'int': 4326} |
| `kind` | {'str': 4326} |
| `memoryTuning` | {'bool': 4326} |
| `memoryWatchPssKb` | {'int': 4326} |
| `picomPssKb` | {'int': 4326} |
| `playwrightServerPssKb` | {'int': 4326} |
| `playwrightWorkerPssKb` | {'int': 4326} |
| `sandHostPssKb` | {'int': 4326} |
| `sessionSyncPssKb` | {'int': 4326} |
| `storeFusePssKb` | {'int': 4326} |
| `supervisorPssKb` | {'int': 4326} |
| `systemdJournaldPssKb` | {'int': 4326} |
| `systemdOtherPssKb` | {'int': 4326} |
| `trustAnchorsPssKb` | {'int': 4326} |
| `uaGovernorPssKb` | {'int': 4326} |
| `unrecognizedNodeProcesses` | {'int': 4326} |
| `unrecognizedNodePssKb` | {'int': 4326} |
| `unrecognizedOtherPssKb` | {'int': 4326} |
| `webBotAuthPssKb` | {'int': 4326} |
| `websockifyPssKb` | {'int': 4326} |
| `windowRouterPssKb` | {'int': 4326} |
| `x11vncPssKb` | {'int': 4326} |
| `xfcePanelPssKb` | {'int': 4326} |
| `xfwm4PssKb` | {'int': 4326} |
| `xvfbPssKb` | {'int': 4326} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 925} |
| `kind` | {'str': 925} |
| `source` | {'str': 925} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4326 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
