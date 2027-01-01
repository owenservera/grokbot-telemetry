# sandbox_telemetry_parse — 2027-01-01 12:56:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6202934 lines=8865
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4001 |
| `process_role_sample` | 4001 |
| `store_fuse_start` | 851 |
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
| `chromeBrowserPssKb` | {'int': 4001} |
| `chromeGpuPssKb` | {'int': 4001} |
| `chromeOtherPssKb` | {'int': 4001} |
| `chromeProcesses` | {'int': 4001} |
| `chromeProfiles` | {'int': 4001} |
| `chromeRendererMaxPssKb` | {'int': 4001} |
| `chromeRendererPssKb` | {'int': 4001} |
| `chromeRenderers` | {'int': 4001} |
| `chromeTabs` | {'int': 4001} |
| `chromeTabsProbedProfiles` | {'int': 4001} |
| `chromeUtilityPssKb` | {'int': 4001} |
| `desktopPssKb` | {'int': 4001} |
| `hostPssKb` | {'int': 4001} |
| `initMode` | {'str': 4001} |
| `kind` | {'str': 4001} |
| `memAvailableKb` | {'int': 4001} |
| `memTotalKb` | {'int': 4001} |
| `memoryTuning` | {'bool': 4001} |
| `otherPssKb` | {'int': 4001} |
| `processes` | {'int': 4001} |
| `pssFallbackProcesses` | {'int': 4001} |
| `pssShmemKb` | {'int': 4001} |
| `shmemKb` | {'int': 4001} |
| `systemdProcesses` | {'int': 4001} |
| `systemdPssKb` | {'int': 4001} |
| `tmpfsDevShmKb` | {'int': 4001} |
| `tmpfsOtherKb` | {'int': 4001} |
| `tmpfsRunKb` | {'int': 4001} |
| `tmpfsRunUserKb` | {'int': 4001} |
| `tmpfsTailnetKb` | {'int': 4001} |
| `tmpfsTotalUsedKb` | {'int': 4001} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4001} |
| `boundedLogPssKb` | {'int': 4001} |
| `boxNodeOtherPssKb` | {'int': 4001} |
| `boxSystemPssKb` | {'int': 4001} |
| `cookiePersistPssKb` | {'int': 4001} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4001} |
| `desktopOtherPssKb` | {'int': 4001} |
| `egressTunnelPssKb` | {'int': 4001} |
| `execDaemonPrimaryPssKb` | {'int': 4001} |
| `execDaemonWindowProcesses` | {'int': 4001} |
| `execDaemonWindowPssKb` | {'int': 4001} |
| `exitWatchPssKb` | {'int': 4001} |
| `kind` | {'str': 4001} |
| `memoryTuning` | {'bool': 4001} |
| `memoryWatchPssKb` | {'int': 4001} |
| `picomPssKb` | {'int': 4001} |
| `playwrightServerPssKb` | {'int': 4001} |
| `playwrightWorkerPssKb` | {'int': 4001} |
| `sandHostPssKb` | {'int': 4001} |
| `sessionSyncPssKb` | {'int': 4001} |
| `storeFusePssKb` | {'int': 4001} |
| `supervisorPssKb` | {'int': 4001} |
| `systemdJournaldPssKb` | {'int': 4001} |
| `systemdOtherPssKb` | {'int': 4001} |
| `trustAnchorsPssKb` | {'int': 4001} |
| `uaGovernorPssKb` | {'int': 4001} |
| `unrecognizedNodeProcesses` | {'int': 4001} |
| `unrecognizedNodePssKb` | {'int': 4001} |
| `unrecognizedOtherPssKb` | {'int': 4001} |
| `webBotAuthPssKb` | {'int': 4001} |
| `websockifyPssKb` | {'int': 4001} |
| `windowRouterPssKb` | {'int': 4001} |
| `x11vncPssKb` | {'int': 4001} |
| `xfcePanelPssKb` | {'int': 4001} |
| `xfwm4PssKb` | {'int': 4001} |
| `xvfbPssKb` | {'int': 4001} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 851} |
| `kind` | {'str': 851} |
| `source` | {'str': 851} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4001 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
