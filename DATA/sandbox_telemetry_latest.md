# sandbox_telemetry_parse — 2027-01-01 15:59:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6407310 lines=9154
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4133 |
| `process_role_sample` | 4133 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 4133} |
| `chromeGpuPssKb` | {'int': 4133} |
| `chromeOtherPssKb` | {'int': 4133} |
| `chromeProcesses` | {'int': 4133} |
| `chromeProfiles` | {'int': 4133} |
| `chromeRendererMaxPssKb` | {'int': 4133} |
| `chromeRendererPssKb` | {'int': 4133} |
| `chromeRenderers` | {'int': 4133} |
| `chromeTabs` | {'int': 4133} |
| `chromeTabsProbedProfiles` | {'int': 4133} |
| `chromeUtilityPssKb` | {'int': 4133} |
| `desktopPssKb` | {'int': 4133} |
| `hostPssKb` | {'int': 4133} |
| `initMode` | {'str': 4133} |
| `kind` | {'str': 4133} |
| `memAvailableKb` | {'int': 4133} |
| `memTotalKb` | {'int': 4133} |
| `memoryTuning` | {'bool': 4133} |
| `otherPssKb` | {'int': 4133} |
| `processes` | {'int': 4133} |
| `pssFallbackProcesses` | {'int': 4133} |
| `pssShmemKb` | {'int': 4133} |
| `shmemKb` | {'int': 4133} |
| `systemdProcesses` | {'int': 4133} |
| `systemdPssKb` | {'int': 4133} |
| `tmpfsDevShmKb` | {'int': 4133} |
| `tmpfsOtherKb` | {'int': 4133} |
| `tmpfsRunKb` | {'int': 4133} |
| `tmpfsRunUserKb` | {'int': 4133} |
| `tmpfsTailnetKb` | {'int': 4133} |
| `tmpfsTotalUsedKb` | {'int': 4133} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4133} |
| `boundedLogPssKb` | {'int': 4133} |
| `boxNodeOtherPssKb` | {'int': 4133} |
| `boxSystemPssKb` | {'int': 4133} |
| `cookiePersistPssKb` | {'int': 4133} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4133} |
| `desktopOtherPssKb` | {'int': 4133} |
| `egressTunnelPssKb` | {'int': 4133} |
| `execDaemonPrimaryPssKb` | {'int': 4133} |
| `execDaemonWindowProcesses` | {'int': 4133} |
| `execDaemonWindowPssKb` | {'int': 4133} |
| `exitWatchPssKb` | {'int': 4133} |
| `kind` | {'str': 4133} |
| `memoryTuning` | {'bool': 4133} |
| `memoryWatchPssKb` | {'int': 4133} |
| `picomPssKb` | {'int': 4133} |
| `playwrightServerPssKb` | {'int': 4133} |
| `playwrightWorkerPssKb` | {'int': 4133} |
| `sandHostPssKb` | {'int': 4133} |
| `sessionSyncPssKb` | {'int': 4133} |
| `storeFusePssKb` | {'int': 4133} |
| `supervisorPssKb` | {'int': 4133} |
| `systemdJournaldPssKb` | {'int': 4133} |
| `systemdOtherPssKb` | {'int': 4133} |
| `trustAnchorsPssKb` | {'int': 4133} |
| `uaGovernorPssKb` | {'int': 4133} |
| `unrecognizedNodeProcesses` | {'int': 4133} |
| `unrecognizedNodePssKb` | {'int': 4133} |
| `unrecognizedOtherPssKb` | {'int': 4133} |
| `webBotAuthPssKb` | {'int': 4133} |
| `websockifyPssKb` | {'int': 4133} |
| `windowRouterPssKb` | {'int': 4133} |
| `x11vncPssKb` | {'int': 4133} |
| `xfcePanelPssKb` | {'int': 4133} |
| `xfwm4PssKb` | {'int': 4133} |
| `xvfbPssKb` | {'int': 4133} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4133 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
