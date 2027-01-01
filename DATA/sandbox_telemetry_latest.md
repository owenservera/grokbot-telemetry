# sandbox_telemetry_parse — 2027-01-01 15:15:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6353310 lines=9080
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4098 |
| `process_role_sample` | 4098 |
| `store_fuse_start` | 872 |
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
| `chromeBrowserPssKb` | {'int': 4098} |
| `chromeGpuPssKb` | {'int': 4098} |
| `chromeOtherPssKb` | {'int': 4098} |
| `chromeProcesses` | {'int': 4098} |
| `chromeProfiles` | {'int': 4098} |
| `chromeRendererMaxPssKb` | {'int': 4098} |
| `chromeRendererPssKb` | {'int': 4098} |
| `chromeRenderers` | {'int': 4098} |
| `chromeTabs` | {'int': 4098} |
| `chromeTabsProbedProfiles` | {'int': 4098} |
| `chromeUtilityPssKb` | {'int': 4098} |
| `desktopPssKb` | {'int': 4098} |
| `hostPssKb` | {'int': 4098} |
| `initMode` | {'str': 4098} |
| `kind` | {'str': 4098} |
| `memAvailableKb` | {'int': 4098} |
| `memTotalKb` | {'int': 4098} |
| `memoryTuning` | {'bool': 4098} |
| `otherPssKb` | {'int': 4098} |
| `processes` | {'int': 4098} |
| `pssFallbackProcesses` | {'int': 4098} |
| `pssShmemKb` | {'int': 4098} |
| `shmemKb` | {'int': 4098} |
| `systemdProcesses` | {'int': 4098} |
| `systemdPssKb` | {'int': 4098} |
| `tmpfsDevShmKb` | {'int': 4098} |
| `tmpfsOtherKb` | {'int': 4098} |
| `tmpfsRunKb` | {'int': 4098} |
| `tmpfsRunUserKb` | {'int': 4098} |
| `tmpfsTailnetKb` | {'int': 4098} |
| `tmpfsTotalUsedKb` | {'int': 4098} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4098} |
| `boundedLogPssKb` | {'int': 4098} |
| `boxNodeOtherPssKb` | {'int': 4098} |
| `boxSystemPssKb` | {'int': 4098} |
| `cookiePersistPssKb` | {'int': 4098} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4098} |
| `desktopOtherPssKb` | {'int': 4098} |
| `egressTunnelPssKb` | {'int': 4098} |
| `execDaemonPrimaryPssKb` | {'int': 4098} |
| `execDaemonWindowProcesses` | {'int': 4098} |
| `execDaemonWindowPssKb` | {'int': 4098} |
| `exitWatchPssKb` | {'int': 4098} |
| `kind` | {'str': 4098} |
| `memoryTuning` | {'bool': 4098} |
| `memoryWatchPssKb` | {'int': 4098} |
| `picomPssKb` | {'int': 4098} |
| `playwrightServerPssKb` | {'int': 4098} |
| `playwrightWorkerPssKb` | {'int': 4098} |
| `sandHostPssKb` | {'int': 4098} |
| `sessionSyncPssKb` | {'int': 4098} |
| `storeFusePssKb` | {'int': 4098} |
| `supervisorPssKb` | {'int': 4098} |
| `systemdJournaldPssKb` | {'int': 4098} |
| `systemdOtherPssKb` | {'int': 4098} |
| `trustAnchorsPssKb` | {'int': 4098} |
| `uaGovernorPssKb` | {'int': 4098} |
| `unrecognizedNodeProcesses` | {'int': 4098} |
| `unrecognizedNodePssKb` | {'int': 4098} |
| `unrecognizedOtherPssKb` | {'int': 4098} |
| `webBotAuthPssKb` | {'int': 4098} |
| `websockifyPssKb` | {'int': 4098} |
| `windowRouterPssKb` | {'int': 4098} |
| `x11vncPssKb` | {'int': 4098} |
| `xfcePanelPssKb` | {'int': 4098} |
| `xfwm4PssKb` | {'int': 4098} |
| `xvfbPssKb` | {'int': 4098} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 872} |
| `kind` | {'str': 872} |
| `source` | {'str': 872} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4098 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
