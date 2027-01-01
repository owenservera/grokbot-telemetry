# sandbox_telemetry_parse — 2027-01-01 11:24:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6121988 lines=8745
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3949 |
| `process_role_sample` | 3949 |
| `store_fuse_start` | 835 |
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
| `chromeBrowserPssKb` | {'int': 3949} |
| `chromeGpuPssKb` | {'int': 3949} |
| `chromeOtherPssKb` | {'int': 3949} |
| `chromeProcesses` | {'int': 3949} |
| `chromeProfiles` | {'int': 3949} |
| `chromeRendererMaxPssKb` | {'int': 3949} |
| `chromeRendererPssKb` | {'int': 3949} |
| `chromeRenderers` | {'int': 3949} |
| `chromeTabs` | {'int': 3949} |
| `chromeTabsProbedProfiles` | {'int': 3949} |
| `chromeUtilityPssKb` | {'int': 3949} |
| `desktopPssKb` | {'int': 3949} |
| `hostPssKb` | {'int': 3949} |
| `initMode` | {'str': 3949} |
| `kind` | {'str': 3949} |
| `memAvailableKb` | {'int': 3949} |
| `memTotalKb` | {'int': 3949} |
| `memoryTuning` | {'bool': 3949} |
| `otherPssKb` | {'int': 3949} |
| `processes` | {'int': 3949} |
| `pssFallbackProcesses` | {'int': 3949} |
| `pssShmemKb` | {'int': 3949} |
| `shmemKb` | {'int': 3949} |
| `systemdProcesses` | {'int': 3949} |
| `systemdPssKb` | {'int': 3949} |
| `tmpfsDevShmKb` | {'int': 3949} |
| `tmpfsOtherKb` | {'int': 3949} |
| `tmpfsRunKb` | {'int': 3949} |
| `tmpfsRunUserKb` | {'int': 3949} |
| `tmpfsTailnetKb` | {'int': 3949} |
| `tmpfsTotalUsedKb` | {'int': 3949} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3949} |
| `boundedLogPssKb` | {'int': 3949} |
| `boxNodeOtherPssKb` | {'int': 3949} |
| `boxSystemPssKb` | {'int': 3949} |
| `cookiePersistPssKb` | {'int': 3949} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3949} |
| `desktopOtherPssKb` | {'int': 3949} |
| `egressTunnelPssKb` | {'int': 3949} |
| `execDaemonPrimaryPssKb` | {'int': 3949} |
| `execDaemonWindowProcesses` | {'int': 3949} |
| `execDaemonWindowPssKb` | {'int': 3949} |
| `exitWatchPssKb` | {'int': 3949} |
| `kind` | {'str': 3949} |
| `memoryTuning` | {'bool': 3949} |
| `memoryWatchPssKb` | {'int': 3949} |
| `picomPssKb` | {'int': 3949} |
| `playwrightServerPssKb` | {'int': 3949} |
| `playwrightWorkerPssKb` | {'int': 3949} |
| `sandHostPssKb` | {'int': 3949} |
| `sessionSyncPssKb` | {'int': 3949} |
| `storeFusePssKb` | {'int': 3949} |
| `supervisorPssKb` | {'int': 3949} |
| `systemdJournaldPssKb` | {'int': 3949} |
| `systemdOtherPssKb` | {'int': 3949} |
| `trustAnchorsPssKb` | {'int': 3949} |
| `uaGovernorPssKb` | {'int': 3949} |
| `unrecognizedNodeProcesses` | {'int': 3949} |
| `unrecognizedNodePssKb` | {'int': 3949} |
| `unrecognizedOtherPssKb` | {'int': 3949} |
| `webBotAuthPssKb` | {'int': 3949} |
| `websockifyPssKb` | {'int': 3949} |
| `windowRouterPssKb` | {'int': 3949} |
| `x11vncPssKb` | {'int': 3949} |
| `xfcePanelPssKb` | {'int': 3949} |
| `xfwm4PssKb` | {'int': 3949} |
| `xvfbPssKb` | {'int': 3949} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 835} |
| `kind` | {'str': 835} |
| `source` | {'str': 835} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3949 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
