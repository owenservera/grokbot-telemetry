# sandbox_telemetry_parse — 2027-01-01 12:50:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6198255 lines=8858
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3998 |
| `process_role_sample` | 3998 |
| `store_fuse_start` | 850 |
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
| `chromeBrowserPssKb` | {'int': 3998} |
| `chromeGpuPssKb` | {'int': 3998} |
| `chromeOtherPssKb` | {'int': 3998} |
| `chromeProcesses` | {'int': 3998} |
| `chromeProfiles` | {'int': 3998} |
| `chromeRendererMaxPssKb` | {'int': 3998} |
| `chromeRendererPssKb` | {'int': 3998} |
| `chromeRenderers` | {'int': 3998} |
| `chromeTabs` | {'int': 3998} |
| `chromeTabsProbedProfiles` | {'int': 3998} |
| `chromeUtilityPssKb` | {'int': 3998} |
| `desktopPssKb` | {'int': 3998} |
| `hostPssKb` | {'int': 3998} |
| `initMode` | {'str': 3998} |
| `kind` | {'str': 3998} |
| `memAvailableKb` | {'int': 3998} |
| `memTotalKb` | {'int': 3998} |
| `memoryTuning` | {'bool': 3998} |
| `otherPssKb` | {'int': 3998} |
| `processes` | {'int': 3998} |
| `pssFallbackProcesses` | {'int': 3998} |
| `pssShmemKb` | {'int': 3998} |
| `shmemKb` | {'int': 3998} |
| `systemdProcesses` | {'int': 3998} |
| `systemdPssKb` | {'int': 3998} |
| `tmpfsDevShmKb` | {'int': 3998} |
| `tmpfsOtherKb` | {'int': 3998} |
| `tmpfsRunKb` | {'int': 3998} |
| `tmpfsRunUserKb` | {'int': 3998} |
| `tmpfsTailnetKb` | {'int': 3998} |
| `tmpfsTotalUsedKb` | {'int': 3998} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3998} |
| `boundedLogPssKb` | {'int': 3998} |
| `boxNodeOtherPssKb` | {'int': 3998} |
| `boxSystemPssKb` | {'int': 3998} |
| `cookiePersistPssKb` | {'int': 3998} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3998} |
| `desktopOtherPssKb` | {'int': 3998} |
| `egressTunnelPssKb` | {'int': 3998} |
| `execDaemonPrimaryPssKb` | {'int': 3998} |
| `execDaemonWindowProcesses` | {'int': 3998} |
| `execDaemonWindowPssKb` | {'int': 3998} |
| `exitWatchPssKb` | {'int': 3998} |
| `kind` | {'str': 3998} |
| `memoryTuning` | {'bool': 3998} |
| `memoryWatchPssKb` | {'int': 3998} |
| `picomPssKb` | {'int': 3998} |
| `playwrightServerPssKb` | {'int': 3998} |
| `playwrightWorkerPssKb` | {'int': 3998} |
| `sandHostPssKb` | {'int': 3998} |
| `sessionSyncPssKb` | {'int': 3998} |
| `storeFusePssKb` | {'int': 3998} |
| `supervisorPssKb` | {'int': 3998} |
| `systemdJournaldPssKb` | {'int': 3998} |
| `systemdOtherPssKb` | {'int': 3998} |
| `trustAnchorsPssKb` | {'int': 3998} |
| `uaGovernorPssKb` | {'int': 3998} |
| `unrecognizedNodeProcesses` | {'int': 3998} |
| `unrecognizedNodePssKb` | {'int': 3998} |
| `unrecognizedOtherPssKb` | {'int': 3998} |
| `webBotAuthPssKb` | {'int': 3998} |
| `websockifyPssKb` | {'int': 3998} |
| `windowRouterPssKb` | {'int': 3998} |
| `x11vncPssKb` | {'int': 3998} |
| `xfcePanelPssKb` | {'int': 3998} |
| `xfwm4PssKb` | {'int': 3998} |
| `xvfbPssKb` | {'int': 3998} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 850} |
| `kind` | {'str': 850} |
| `source` | {'str': 850} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3998 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
