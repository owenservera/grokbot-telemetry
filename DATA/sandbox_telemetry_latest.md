# sandbox_telemetry_parse — 2027-01-01 23:28:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6883563 lines=9838
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4440 |
| `process_role_sample` | 4440 |
| `store_fuse_start` | 946 |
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
| `chromeBrowserPssKb` | {'int': 4440} |
| `chromeGpuPssKb` | {'int': 4440} |
| `chromeOtherPssKb` | {'int': 4440} |
| `chromeProcesses` | {'int': 4440} |
| `chromeProfiles` | {'int': 4440} |
| `chromeRendererMaxPssKb` | {'int': 4440} |
| `chromeRendererPssKb` | {'int': 4440} |
| `chromeRenderers` | {'int': 4440} |
| `chromeTabs` | {'int': 4440} |
| `chromeTabsProbedProfiles` | {'int': 4440} |
| `chromeUtilityPssKb` | {'int': 4440} |
| `desktopPssKb` | {'int': 4440} |
| `hostPssKb` | {'int': 4440} |
| `initMode` | {'str': 4440} |
| `kind` | {'str': 4440} |
| `memAvailableKb` | {'int': 4440} |
| `memTotalKb` | {'int': 4440} |
| `memoryTuning` | {'bool': 4440} |
| `otherPssKb` | {'int': 4440} |
| `processes` | {'int': 4440} |
| `pssFallbackProcesses` | {'int': 4440} |
| `pssShmemKb` | {'int': 4440} |
| `shmemKb` | {'int': 4440} |
| `systemdProcesses` | {'int': 4440} |
| `systemdPssKb` | {'int': 4440} |
| `tmpfsDevShmKb` | {'int': 4440} |
| `tmpfsOtherKb` | {'int': 4440} |
| `tmpfsRunKb` | {'int': 4440} |
| `tmpfsRunUserKb` | {'int': 4440} |
| `tmpfsTailnetKb` | {'int': 4440} |
| `tmpfsTotalUsedKb` | {'int': 4440} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4440} |
| `boundedLogPssKb` | {'int': 4440} |
| `boxNodeOtherPssKb` | {'int': 4440} |
| `boxSystemPssKb` | {'int': 4440} |
| `cookiePersistPssKb` | {'int': 4440} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4440} |
| `desktopOtherPssKb` | {'int': 4440} |
| `egressTunnelPssKb` | {'int': 4440} |
| `execDaemonPrimaryPssKb` | {'int': 4440} |
| `execDaemonWindowProcesses` | {'int': 4440} |
| `execDaemonWindowPssKb` | {'int': 4440} |
| `exitWatchPssKb` | {'int': 4440} |
| `kind` | {'str': 4440} |
| `memoryTuning` | {'bool': 4440} |
| `memoryWatchPssKb` | {'int': 4440} |
| `picomPssKb` | {'int': 4440} |
| `playwrightServerPssKb` | {'int': 4440} |
| `playwrightWorkerPssKb` | {'int': 4440} |
| `sandHostPssKb` | {'int': 4440} |
| `sessionSyncPssKb` | {'int': 4440} |
| `storeFusePssKb` | {'int': 4440} |
| `supervisorPssKb` | {'int': 4440} |
| `systemdJournaldPssKb` | {'int': 4440} |
| `systemdOtherPssKb` | {'int': 4440} |
| `trustAnchorsPssKb` | {'int': 4440} |
| `uaGovernorPssKb` | {'int': 4440} |
| `unrecognizedNodeProcesses` | {'int': 4440} |
| `unrecognizedNodePssKb` | {'int': 4440} |
| `unrecognizedOtherPssKb` | {'int': 4440} |
| `webBotAuthPssKb` | {'int': 4440} |
| `websockifyPssKb` | {'int': 4440} |
| `windowRouterPssKb` | {'int': 4440} |
| `x11vncPssKb` | {'int': 4440} |
| `xfcePanelPssKb` | {'int': 4440} |
| `xfwm4PssKb` | {'int': 4440} |
| `xvfbPssKb` | {'int': 4440} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 946} |
| `kind` | {'str': 946} |
| `source` | {'str': 946} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4440 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
