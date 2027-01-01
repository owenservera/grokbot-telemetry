# sandbox_telemetry_parse — 2027-01-01 08:02:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5903157 lines=8429
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3808 |
| `process_role_sample` | 3808 |
| `store_fuse_start` | 801 |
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
| `chromeBrowserPssKb` | {'int': 3808} |
| `chromeGpuPssKb` | {'int': 3808} |
| `chromeOtherPssKb` | {'int': 3808} |
| `chromeProcesses` | {'int': 3808} |
| `chromeProfiles` | {'int': 3808} |
| `chromeRendererMaxPssKb` | {'int': 3808} |
| `chromeRendererPssKb` | {'int': 3808} |
| `chromeRenderers` | {'int': 3808} |
| `chromeTabs` | {'int': 3808} |
| `chromeTabsProbedProfiles` | {'int': 3808} |
| `chromeUtilityPssKb` | {'int': 3808} |
| `desktopPssKb` | {'int': 3808} |
| `hostPssKb` | {'int': 3808} |
| `initMode` | {'str': 3808} |
| `kind` | {'str': 3808} |
| `memAvailableKb` | {'int': 3808} |
| `memTotalKb` | {'int': 3808} |
| `memoryTuning` | {'bool': 3808} |
| `otherPssKb` | {'int': 3808} |
| `processes` | {'int': 3808} |
| `pssFallbackProcesses` | {'int': 3808} |
| `pssShmemKb` | {'int': 3808} |
| `shmemKb` | {'int': 3808} |
| `systemdProcesses` | {'int': 3808} |
| `systemdPssKb` | {'int': 3808} |
| `tmpfsDevShmKb` | {'int': 3808} |
| `tmpfsOtherKb` | {'int': 3808} |
| `tmpfsRunKb` | {'int': 3808} |
| `tmpfsRunUserKb` | {'int': 3808} |
| `tmpfsTailnetKb` | {'int': 3808} |
| `tmpfsTotalUsedKb` | {'int': 3808} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3808} |
| `boundedLogPssKb` | {'int': 3808} |
| `boxNodeOtherPssKb` | {'int': 3808} |
| `boxSystemPssKb` | {'int': 3808} |
| `cookiePersistPssKb` | {'int': 3808} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3808} |
| `desktopOtherPssKb` | {'int': 3808} |
| `egressTunnelPssKb` | {'int': 3808} |
| `execDaemonPrimaryPssKb` | {'int': 3808} |
| `execDaemonWindowProcesses` | {'int': 3808} |
| `execDaemonWindowPssKb` | {'int': 3808} |
| `exitWatchPssKb` | {'int': 3808} |
| `kind` | {'str': 3808} |
| `memoryTuning` | {'bool': 3808} |
| `memoryWatchPssKb` | {'int': 3808} |
| `picomPssKb` | {'int': 3808} |
| `playwrightServerPssKb` | {'int': 3808} |
| `playwrightWorkerPssKb` | {'int': 3808} |
| `sandHostPssKb` | {'int': 3808} |
| `sessionSyncPssKb` | {'int': 3808} |
| `storeFusePssKb` | {'int': 3808} |
| `supervisorPssKb` | {'int': 3808} |
| `systemdJournaldPssKb` | {'int': 3808} |
| `systemdOtherPssKb` | {'int': 3808} |
| `trustAnchorsPssKb` | {'int': 3808} |
| `uaGovernorPssKb` | {'int': 3808} |
| `unrecognizedNodeProcesses` | {'int': 3808} |
| `unrecognizedNodePssKb` | {'int': 3808} |
| `unrecognizedOtherPssKb` | {'int': 3808} |
| `webBotAuthPssKb` | {'int': 3808} |
| `websockifyPssKb` | {'int': 3808} |
| `windowRouterPssKb` | {'int': 3808} |
| `x11vncPssKb` | {'int': 3808} |
| `xfcePanelPssKb` | {'int': 3808} |
| `xfwm4PssKb` | {'int': 3808} |
| `xvfbPssKb` | {'int': 3808} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 801} |
| `kind` | {'str': 801} |
| `source` | {'str': 801} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3808 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
