# sandbox_telemetry_parse — 2027-01-01 21:21:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6754713 lines=9652
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4357 |
| `process_role_sample` | 4357 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4357} |
| `chromeGpuPssKb` | {'int': 4357} |
| `chromeOtherPssKb` | {'int': 4357} |
| `chromeProcesses` | {'int': 4357} |
| `chromeProfiles` | {'int': 4357} |
| `chromeRendererMaxPssKb` | {'int': 4357} |
| `chromeRendererPssKb` | {'int': 4357} |
| `chromeRenderers` | {'int': 4357} |
| `chromeTabs` | {'int': 4357} |
| `chromeTabsProbedProfiles` | {'int': 4357} |
| `chromeUtilityPssKb` | {'int': 4357} |
| `desktopPssKb` | {'int': 4357} |
| `hostPssKb` | {'int': 4357} |
| `initMode` | {'str': 4357} |
| `kind` | {'str': 4357} |
| `memAvailableKb` | {'int': 4357} |
| `memTotalKb` | {'int': 4357} |
| `memoryTuning` | {'bool': 4357} |
| `otherPssKb` | {'int': 4357} |
| `processes` | {'int': 4357} |
| `pssFallbackProcesses` | {'int': 4357} |
| `pssShmemKb` | {'int': 4357} |
| `shmemKb` | {'int': 4357} |
| `systemdProcesses` | {'int': 4357} |
| `systemdPssKb` | {'int': 4357} |
| `tmpfsDevShmKb` | {'int': 4357} |
| `tmpfsOtherKb` | {'int': 4357} |
| `tmpfsRunKb` | {'int': 4357} |
| `tmpfsRunUserKb` | {'int': 4357} |
| `tmpfsTailnetKb` | {'int': 4357} |
| `tmpfsTotalUsedKb` | {'int': 4357} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4357} |
| `boundedLogPssKb` | {'int': 4357} |
| `boxNodeOtherPssKb` | {'int': 4357} |
| `boxSystemPssKb` | {'int': 4357} |
| `cookiePersistPssKb` | {'int': 4357} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4357} |
| `desktopOtherPssKb` | {'int': 4357} |
| `egressTunnelPssKb` | {'int': 4357} |
| `execDaemonPrimaryPssKb` | {'int': 4357} |
| `execDaemonWindowProcesses` | {'int': 4357} |
| `execDaemonWindowPssKb` | {'int': 4357} |
| `exitWatchPssKb` | {'int': 4357} |
| `kind` | {'str': 4357} |
| `memoryTuning` | {'bool': 4357} |
| `memoryWatchPssKb` | {'int': 4357} |
| `picomPssKb` | {'int': 4357} |
| `playwrightServerPssKb` | {'int': 4357} |
| `playwrightWorkerPssKb` | {'int': 4357} |
| `sandHostPssKb` | {'int': 4357} |
| `sessionSyncPssKb` | {'int': 4357} |
| `storeFusePssKb` | {'int': 4357} |
| `supervisorPssKb` | {'int': 4357} |
| `systemdJournaldPssKb` | {'int': 4357} |
| `systemdOtherPssKb` | {'int': 4357} |
| `trustAnchorsPssKb` | {'int': 4357} |
| `uaGovernorPssKb` | {'int': 4357} |
| `unrecognizedNodeProcesses` | {'int': 4357} |
| `unrecognizedNodePssKb` | {'int': 4357} |
| `unrecognizedOtherPssKb` | {'int': 4357} |
| `webBotAuthPssKb` | {'int': 4357} |
| `websockifyPssKb` | {'int': 4357} |
| `windowRouterPssKb` | {'int': 4357} |
| `x11vncPssKb` | {'int': 4357} |
| `xfcePanelPssKb` | {'int': 4357} |
| `xfwm4PssKb` | {'int': 4357} |
| `xvfbPssKb` | {'int': 4357} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4357 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
