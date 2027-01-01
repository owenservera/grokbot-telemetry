# sandbox_telemetry_parse — 2027-01-01 10:42:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6073759 lines=8674
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3918 |
| `process_role_sample` | 3918 |
| `store_fuse_start` | 826 |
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
| `chromeBrowserPssKb` | {'int': 3918} |
| `chromeGpuPssKb` | {'int': 3918} |
| `chromeOtherPssKb` | {'int': 3918} |
| `chromeProcesses` | {'int': 3918} |
| `chromeProfiles` | {'int': 3918} |
| `chromeRendererMaxPssKb` | {'int': 3918} |
| `chromeRendererPssKb` | {'int': 3918} |
| `chromeRenderers` | {'int': 3918} |
| `chromeTabs` | {'int': 3918} |
| `chromeTabsProbedProfiles` | {'int': 3918} |
| `chromeUtilityPssKb` | {'int': 3918} |
| `desktopPssKb` | {'int': 3918} |
| `hostPssKb` | {'int': 3918} |
| `initMode` | {'str': 3918} |
| `kind` | {'str': 3918} |
| `memAvailableKb` | {'int': 3918} |
| `memTotalKb` | {'int': 3918} |
| `memoryTuning` | {'bool': 3918} |
| `otherPssKb` | {'int': 3918} |
| `processes` | {'int': 3918} |
| `pssFallbackProcesses` | {'int': 3918} |
| `pssShmemKb` | {'int': 3918} |
| `shmemKb` | {'int': 3918} |
| `systemdProcesses` | {'int': 3918} |
| `systemdPssKb` | {'int': 3918} |
| `tmpfsDevShmKb` | {'int': 3918} |
| `tmpfsOtherKb` | {'int': 3918} |
| `tmpfsRunKb` | {'int': 3918} |
| `tmpfsRunUserKb` | {'int': 3918} |
| `tmpfsTailnetKb` | {'int': 3918} |
| `tmpfsTotalUsedKb` | {'int': 3918} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3918} |
| `boundedLogPssKb` | {'int': 3918} |
| `boxNodeOtherPssKb` | {'int': 3918} |
| `boxSystemPssKb` | {'int': 3918} |
| `cookiePersistPssKb` | {'int': 3918} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3918} |
| `desktopOtherPssKb` | {'int': 3918} |
| `egressTunnelPssKb` | {'int': 3918} |
| `execDaemonPrimaryPssKb` | {'int': 3918} |
| `execDaemonWindowProcesses` | {'int': 3918} |
| `execDaemonWindowPssKb` | {'int': 3918} |
| `exitWatchPssKb` | {'int': 3918} |
| `kind` | {'str': 3918} |
| `memoryTuning` | {'bool': 3918} |
| `memoryWatchPssKb` | {'int': 3918} |
| `picomPssKb` | {'int': 3918} |
| `playwrightServerPssKb` | {'int': 3918} |
| `playwrightWorkerPssKb` | {'int': 3918} |
| `sandHostPssKb` | {'int': 3918} |
| `sessionSyncPssKb` | {'int': 3918} |
| `storeFusePssKb` | {'int': 3918} |
| `supervisorPssKb` | {'int': 3918} |
| `systemdJournaldPssKb` | {'int': 3918} |
| `systemdOtherPssKb` | {'int': 3918} |
| `trustAnchorsPssKb` | {'int': 3918} |
| `uaGovernorPssKb` | {'int': 3918} |
| `unrecognizedNodeProcesses` | {'int': 3918} |
| `unrecognizedNodePssKb` | {'int': 3918} |
| `unrecognizedOtherPssKb` | {'int': 3918} |
| `webBotAuthPssKb` | {'int': 3918} |
| `websockifyPssKb` | {'int': 3918} |
| `windowRouterPssKb` | {'int': 3918} |
| `x11vncPssKb` | {'int': 3918} |
| `xfcePanelPssKb` | {'int': 3918} |
| `xfwm4PssKb` | {'int': 3918} |
| `xvfbPssKb` | {'int': 3918} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 826} |
| `kind` | {'str': 826} |
| `source` | {'str': 826} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3918 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
