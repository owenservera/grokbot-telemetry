# sandbox_telemetry_parse — 2027-01-01 03:19:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5594208 lines=7983
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3609 |
| `process_role_sample` | 3609 |
| `store_fuse_start` | 753 |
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
| `chromeBrowserPssKb` | {'int': 3609} |
| `chromeGpuPssKb` | {'int': 3609} |
| `chromeOtherPssKb` | {'int': 3609} |
| `chromeProcesses` | {'int': 3609} |
| `chromeProfiles` | {'int': 3609} |
| `chromeRendererMaxPssKb` | {'int': 3609} |
| `chromeRendererPssKb` | {'int': 3609} |
| `chromeRenderers` | {'int': 3609} |
| `chromeTabs` | {'int': 3609} |
| `chromeTabsProbedProfiles` | {'int': 3609} |
| `chromeUtilityPssKb` | {'int': 3609} |
| `desktopPssKb` | {'int': 3609} |
| `hostPssKb` | {'int': 3609} |
| `initMode` | {'str': 3609} |
| `kind` | {'str': 3609} |
| `memAvailableKb` | {'int': 3609} |
| `memTotalKb` | {'int': 3609} |
| `memoryTuning` | {'bool': 3609} |
| `otherPssKb` | {'int': 3609} |
| `processes` | {'int': 3609} |
| `pssFallbackProcesses` | {'int': 3609} |
| `pssShmemKb` | {'int': 3609} |
| `shmemKb` | {'int': 3609} |
| `systemdProcesses` | {'int': 3609} |
| `systemdPssKb` | {'int': 3609} |
| `tmpfsDevShmKb` | {'int': 3609} |
| `tmpfsOtherKb` | {'int': 3609} |
| `tmpfsRunKb` | {'int': 3609} |
| `tmpfsRunUserKb` | {'int': 3609} |
| `tmpfsTailnetKb` | {'int': 3609} |
| `tmpfsTotalUsedKb` | {'int': 3609} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3609} |
| `boundedLogPssKb` | {'int': 3609} |
| `boxNodeOtherPssKb` | {'int': 3609} |
| `boxSystemPssKb` | {'int': 3609} |
| `cookiePersistPssKb` | {'int': 3609} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3609} |
| `desktopOtherPssKb` | {'int': 3609} |
| `egressTunnelPssKb` | {'int': 3609} |
| `execDaemonPrimaryPssKb` | {'int': 3609} |
| `execDaemonWindowProcesses` | {'int': 3609} |
| `execDaemonWindowPssKb` | {'int': 3609} |
| `exitWatchPssKb` | {'int': 3609} |
| `kind` | {'str': 3609} |
| `memoryTuning` | {'bool': 3609} |
| `memoryWatchPssKb` | {'int': 3609} |
| `picomPssKb` | {'int': 3609} |
| `playwrightServerPssKb` | {'int': 3609} |
| `playwrightWorkerPssKb` | {'int': 3609} |
| `sandHostPssKb` | {'int': 3609} |
| `sessionSyncPssKb` | {'int': 3609} |
| `storeFusePssKb` | {'int': 3609} |
| `supervisorPssKb` | {'int': 3609} |
| `systemdJournaldPssKb` | {'int': 3609} |
| `systemdOtherPssKb` | {'int': 3609} |
| `trustAnchorsPssKb` | {'int': 3609} |
| `uaGovernorPssKb` | {'int': 3609} |
| `unrecognizedNodeProcesses` | {'int': 3609} |
| `unrecognizedNodePssKb` | {'int': 3609} |
| `unrecognizedOtherPssKb` | {'int': 3609} |
| `webBotAuthPssKb` | {'int': 3609} |
| `websockifyPssKb` | {'int': 3609} |
| `windowRouterPssKb` | {'int': 3609} |
| `x11vncPssKb` | {'int': 3609} |
| `xfcePanelPssKb` | {'int': 3609} |
| `xfwm4PssKb` | {'int': 3609} |
| `xvfbPssKb` | {'int': 3609} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 753} |
| `kind` | {'str': 753} |
| `source` | {'str': 753} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3609 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
