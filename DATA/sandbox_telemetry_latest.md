# sandbox_telemetry_parse — 2027-01-01 01:50:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5499447 lines=7845
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3548 |
| `process_role_sample` | 3548 |
| `store_fuse_start` | 737 |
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
| `chromeBrowserPssKb` | {'int': 3548} |
| `chromeGpuPssKb` | {'int': 3548} |
| `chromeOtherPssKb` | {'int': 3548} |
| `chromeProcesses` | {'int': 3548} |
| `chromeProfiles` | {'int': 3548} |
| `chromeRendererMaxPssKb` | {'int': 3548} |
| `chromeRendererPssKb` | {'int': 3548} |
| `chromeRenderers` | {'int': 3548} |
| `chromeTabs` | {'int': 3548} |
| `chromeTabsProbedProfiles` | {'int': 3548} |
| `chromeUtilityPssKb` | {'int': 3548} |
| `desktopPssKb` | {'int': 3548} |
| `hostPssKb` | {'int': 3548} |
| `initMode` | {'str': 3548} |
| `kind` | {'str': 3548} |
| `memAvailableKb` | {'int': 3548} |
| `memTotalKb` | {'int': 3548} |
| `memoryTuning` | {'bool': 3548} |
| `otherPssKb` | {'int': 3548} |
| `processes` | {'int': 3548} |
| `pssFallbackProcesses` | {'int': 3548} |
| `pssShmemKb` | {'int': 3548} |
| `shmemKb` | {'int': 3548} |
| `systemdProcesses` | {'int': 3548} |
| `systemdPssKb` | {'int': 3548} |
| `tmpfsDevShmKb` | {'int': 3548} |
| `tmpfsOtherKb` | {'int': 3548} |
| `tmpfsRunKb` | {'int': 3548} |
| `tmpfsRunUserKb` | {'int': 3548} |
| `tmpfsTailnetKb` | {'int': 3548} |
| `tmpfsTotalUsedKb` | {'int': 3548} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3548} |
| `boundedLogPssKb` | {'int': 3548} |
| `boxNodeOtherPssKb` | {'int': 3548} |
| `boxSystemPssKb` | {'int': 3548} |
| `cookiePersistPssKb` | {'int': 3548} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3548} |
| `desktopOtherPssKb` | {'int': 3548} |
| `egressTunnelPssKb` | {'int': 3548} |
| `execDaemonPrimaryPssKb` | {'int': 3548} |
| `execDaemonWindowProcesses` | {'int': 3548} |
| `execDaemonWindowPssKb` | {'int': 3548} |
| `exitWatchPssKb` | {'int': 3548} |
| `kind` | {'str': 3548} |
| `memoryTuning` | {'bool': 3548} |
| `memoryWatchPssKb` | {'int': 3548} |
| `picomPssKb` | {'int': 3548} |
| `playwrightServerPssKb` | {'int': 3548} |
| `playwrightWorkerPssKb` | {'int': 3548} |
| `sandHostPssKb` | {'int': 3548} |
| `sessionSyncPssKb` | {'int': 3548} |
| `storeFusePssKb` | {'int': 3548} |
| `supervisorPssKb` | {'int': 3548} |
| `systemdJournaldPssKb` | {'int': 3548} |
| `systemdOtherPssKb` | {'int': 3548} |
| `trustAnchorsPssKb` | {'int': 3548} |
| `uaGovernorPssKb` | {'int': 3548} |
| `unrecognizedNodeProcesses` | {'int': 3548} |
| `unrecognizedNodePssKb` | {'int': 3548} |
| `unrecognizedOtherPssKb` | {'int': 3548} |
| `webBotAuthPssKb` | {'int': 3548} |
| `websockifyPssKb` | {'int': 3548} |
| `windowRouterPssKb` | {'int': 3548} |
| `x11vncPssKb` | {'int': 3548} |
| `xfcePanelPssKb` | {'int': 3548} |
| `xfwm4PssKb` | {'int': 3548} |
| `xvfbPssKb` | {'int': 3548} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 737} |
| `kind` | {'str': 737} |
| `source` | {'str': 737} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3548 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
