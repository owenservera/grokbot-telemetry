# sandbox_telemetry_parse — 2027-01-01 13:47:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6258766 lines=8945
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4037 |
| `process_role_sample` | 4037 |
| `store_fuse_start` | 859 |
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
| `chromeBrowserPssKb` | {'int': 4037} |
| `chromeGpuPssKb` | {'int': 4037} |
| `chromeOtherPssKb` | {'int': 4037} |
| `chromeProcesses` | {'int': 4037} |
| `chromeProfiles` | {'int': 4037} |
| `chromeRendererMaxPssKb` | {'int': 4037} |
| `chromeRendererPssKb` | {'int': 4037} |
| `chromeRenderers` | {'int': 4037} |
| `chromeTabs` | {'int': 4037} |
| `chromeTabsProbedProfiles` | {'int': 4037} |
| `chromeUtilityPssKb` | {'int': 4037} |
| `desktopPssKb` | {'int': 4037} |
| `hostPssKb` | {'int': 4037} |
| `initMode` | {'str': 4037} |
| `kind` | {'str': 4037} |
| `memAvailableKb` | {'int': 4037} |
| `memTotalKb` | {'int': 4037} |
| `memoryTuning` | {'bool': 4037} |
| `otherPssKb` | {'int': 4037} |
| `processes` | {'int': 4037} |
| `pssFallbackProcesses` | {'int': 4037} |
| `pssShmemKb` | {'int': 4037} |
| `shmemKb` | {'int': 4037} |
| `systemdProcesses` | {'int': 4037} |
| `systemdPssKb` | {'int': 4037} |
| `tmpfsDevShmKb` | {'int': 4037} |
| `tmpfsOtherKb` | {'int': 4037} |
| `tmpfsRunKb` | {'int': 4037} |
| `tmpfsRunUserKb` | {'int': 4037} |
| `tmpfsTailnetKb` | {'int': 4037} |
| `tmpfsTotalUsedKb` | {'int': 4037} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4037} |
| `boundedLogPssKb` | {'int': 4037} |
| `boxNodeOtherPssKb` | {'int': 4037} |
| `boxSystemPssKb` | {'int': 4037} |
| `cookiePersistPssKb` | {'int': 4037} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4037} |
| `desktopOtherPssKb` | {'int': 4037} |
| `egressTunnelPssKb` | {'int': 4037} |
| `execDaemonPrimaryPssKb` | {'int': 4037} |
| `execDaemonWindowProcesses` | {'int': 4037} |
| `execDaemonWindowPssKb` | {'int': 4037} |
| `exitWatchPssKb` | {'int': 4037} |
| `kind` | {'str': 4037} |
| `memoryTuning` | {'bool': 4037} |
| `memoryWatchPssKb` | {'int': 4037} |
| `picomPssKb` | {'int': 4037} |
| `playwrightServerPssKb` | {'int': 4037} |
| `playwrightWorkerPssKb` | {'int': 4037} |
| `sandHostPssKb` | {'int': 4037} |
| `sessionSyncPssKb` | {'int': 4037} |
| `storeFusePssKb` | {'int': 4037} |
| `supervisorPssKb` | {'int': 4037} |
| `systemdJournaldPssKb` | {'int': 4037} |
| `systemdOtherPssKb` | {'int': 4037} |
| `trustAnchorsPssKb` | {'int': 4037} |
| `uaGovernorPssKb` | {'int': 4037} |
| `unrecognizedNodeProcesses` | {'int': 4037} |
| `unrecognizedNodePssKb` | {'int': 4037} |
| `unrecognizedOtherPssKb` | {'int': 4037} |
| `webBotAuthPssKb` | {'int': 4037} |
| `websockifyPssKb` | {'int': 4037} |
| `windowRouterPssKb` | {'int': 4037} |
| `x11vncPssKb` | {'int': 4037} |
| `xfcePanelPssKb` | {'int': 4037} |
| `xfwm4PssKb` | {'int': 4037} |
| `xvfbPssKb` | {'int': 4037} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 859} |
| `kind` | {'str': 859} |
| `source` | {'str': 859} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4037 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
