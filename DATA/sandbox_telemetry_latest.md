# sandbox_telemetry_parse — 2027-01-01 15:05:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6342422 lines=9064
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4091 |
| `process_role_sample` | 4091 |
| `store_fuse_start` | 870 |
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
| `chromeBrowserPssKb` | {'int': 4091} |
| `chromeGpuPssKb` | {'int': 4091} |
| `chromeOtherPssKb` | {'int': 4091} |
| `chromeProcesses` | {'int': 4091} |
| `chromeProfiles` | {'int': 4091} |
| `chromeRendererMaxPssKb` | {'int': 4091} |
| `chromeRendererPssKb` | {'int': 4091} |
| `chromeRenderers` | {'int': 4091} |
| `chromeTabs` | {'int': 4091} |
| `chromeTabsProbedProfiles` | {'int': 4091} |
| `chromeUtilityPssKb` | {'int': 4091} |
| `desktopPssKb` | {'int': 4091} |
| `hostPssKb` | {'int': 4091} |
| `initMode` | {'str': 4091} |
| `kind` | {'str': 4091} |
| `memAvailableKb` | {'int': 4091} |
| `memTotalKb` | {'int': 4091} |
| `memoryTuning` | {'bool': 4091} |
| `otherPssKb` | {'int': 4091} |
| `processes` | {'int': 4091} |
| `pssFallbackProcesses` | {'int': 4091} |
| `pssShmemKb` | {'int': 4091} |
| `shmemKb` | {'int': 4091} |
| `systemdProcesses` | {'int': 4091} |
| `systemdPssKb` | {'int': 4091} |
| `tmpfsDevShmKb` | {'int': 4091} |
| `tmpfsOtherKb` | {'int': 4091} |
| `tmpfsRunKb` | {'int': 4091} |
| `tmpfsRunUserKb` | {'int': 4091} |
| `tmpfsTailnetKb` | {'int': 4091} |
| `tmpfsTotalUsedKb` | {'int': 4091} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4091} |
| `boundedLogPssKb` | {'int': 4091} |
| `boxNodeOtherPssKb` | {'int': 4091} |
| `boxSystemPssKb` | {'int': 4091} |
| `cookiePersistPssKb` | {'int': 4091} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4091} |
| `desktopOtherPssKb` | {'int': 4091} |
| `egressTunnelPssKb` | {'int': 4091} |
| `execDaemonPrimaryPssKb` | {'int': 4091} |
| `execDaemonWindowProcesses` | {'int': 4091} |
| `execDaemonWindowPssKb` | {'int': 4091} |
| `exitWatchPssKb` | {'int': 4091} |
| `kind` | {'str': 4091} |
| `memoryTuning` | {'bool': 4091} |
| `memoryWatchPssKb` | {'int': 4091} |
| `picomPssKb` | {'int': 4091} |
| `playwrightServerPssKb` | {'int': 4091} |
| `playwrightWorkerPssKb` | {'int': 4091} |
| `sandHostPssKb` | {'int': 4091} |
| `sessionSyncPssKb` | {'int': 4091} |
| `storeFusePssKb` | {'int': 4091} |
| `supervisorPssKb` | {'int': 4091} |
| `systemdJournaldPssKb` | {'int': 4091} |
| `systemdOtherPssKb` | {'int': 4091} |
| `trustAnchorsPssKb` | {'int': 4091} |
| `uaGovernorPssKb` | {'int': 4091} |
| `unrecognizedNodeProcesses` | {'int': 4091} |
| `unrecognizedNodePssKb` | {'int': 4091} |
| `unrecognizedOtherPssKb` | {'int': 4091} |
| `webBotAuthPssKb` | {'int': 4091} |
| `websockifyPssKb` | {'int': 4091} |
| `windowRouterPssKb` | {'int': 4091} |
| `x11vncPssKb` | {'int': 4091} |
| `xfcePanelPssKb` | {'int': 4091} |
| `xfwm4PssKb` | {'int': 4091} |
| `xvfbPssKb` | {'int': 4091} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 870} |
| `kind` | {'str': 870} |
| `source` | {'str': 870} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4091 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
