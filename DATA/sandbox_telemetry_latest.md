# sandbox_telemetry_parse — 2027-01-01 16:09:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6422640 lines=9174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4143 |
| `process_role_sample` | 4143 |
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
| `chromeBrowserPssKb` | {'int': 4143} |
| `chromeGpuPssKb` | {'int': 4143} |
| `chromeOtherPssKb` | {'int': 4143} |
| `chromeProcesses` | {'int': 4143} |
| `chromeProfiles` | {'int': 4143} |
| `chromeRendererMaxPssKb` | {'int': 4143} |
| `chromeRendererPssKb` | {'int': 4143} |
| `chromeRenderers` | {'int': 4143} |
| `chromeTabs` | {'int': 4143} |
| `chromeTabsProbedProfiles` | {'int': 4143} |
| `chromeUtilityPssKb` | {'int': 4143} |
| `desktopPssKb` | {'int': 4143} |
| `hostPssKb` | {'int': 4143} |
| `initMode` | {'str': 4143} |
| `kind` | {'str': 4143} |
| `memAvailableKb` | {'int': 4143} |
| `memTotalKb` | {'int': 4143} |
| `memoryTuning` | {'bool': 4143} |
| `otherPssKb` | {'int': 4143} |
| `processes` | {'int': 4143} |
| `pssFallbackProcesses` | {'int': 4143} |
| `pssShmemKb` | {'int': 4143} |
| `shmemKb` | {'int': 4143} |
| `systemdProcesses` | {'int': 4143} |
| `systemdPssKb` | {'int': 4143} |
| `tmpfsDevShmKb` | {'int': 4143} |
| `tmpfsOtherKb` | {'int': 4143} |
| `tmpfsRunKb` | {'int': 4143} |
| `tmpfsRunUserKb` | {'int': 4143} |
| `tmpfsTailnetKb` | {'int': 4143} |
| `tmpfsTotalUsedKb` | {'int': 4143} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4143} |
| `boundedLogPssKb` | {'int': 4143} |
| `boxNodeOtherPssKb` | {'int': 4143} |
| `boxSystemPssKb` | {'int': 4143} |
| `cookiePersistPssKb` | {'int': 4143} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4143} |
| `desktopOtherPssKb` | {'int': 4143} |
| `egressTunnelPssKb` | {'int': 4143} |
| `execDaemonPrimaryPssKb` | {'int': 4143} |
| `execDaemonWindowProcesses` | {'int': 4143} |
| `execDaemonWindowPssKb` | {'int': 4143} |
| `exitWatchPssKb` | {'int': 4143} |
| `kind` | {'str': 4143} |
| `memoryTuning` | {'bool': 4143} |
| `memoryWatchPssKb` | {'int': 4143} |
| `picomPssKb` | {'int': 4143} |
| `playwrightServerPssKb` | {'int': 4143} |
| `playwrightWorkerPssKb` | {'int': 4143} |
| `sandHostPssKb` | {'int': 4143} |
| `sessionSyncPssKb` | {'int': 4143} |
| `storeFusePssKb` | {'int': 4143} |
| `supervisorPssKb` | {'int': 4143} |
| `systemdJournaldPssKb` | {'int': 4143} |
| `systemdOtherPssKb` | {'int': 4143} |
| `trustAnchorsPssKb` | {'int': 4143} |
| `uaGovernorPssKb` | {'int': 4143} |
| `unrecognizedNodeProcesses` | {'int': 4143} |
| `unrecognizedNodePssKb` | {'int': 4143} |
| `unrecognizedOtherPssKb` | {'int': 4143} |
| `webBotAuthPssKb` | {'int': 4143} |
| `websockifyPssKb` | {'int': 4143} |
| `windowRouterPssKb` | {'int': 4143} |
| `x11vncPssKb` | {'int': 4143} |
| `xfcePanelPssKb` | {'int': 4143} |
| `xfwm4PssKb` | {'int': 4143} |
| `xvfbPssKb` | {'int': 4143} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4143 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
