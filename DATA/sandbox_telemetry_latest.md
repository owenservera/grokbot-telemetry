# sandbox_telemetry_parse — 2027-01-01 23:17:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6865145 lines=9814
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4428 |
| `process_role_sample` | 4428 |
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
| `chromeBrowserPssKb` | {'int': 4428} |
| `chromeGpuPssKb` | {'int': 4428} |
| `chromeOtherPssKb` | {'int': 4428} |
| `chromeProcesses` | {'int': 4428} |
| `chromeProfiles` | {'int': 4428} |
| `chromeRendererMaxPssKb` | {'int': 4428} |
| `chromeRendererPssKb` | {'int': 4428} |
| `chromeRenderers` | {'int': 4428} |
| `chromeTabs` | {'int': 4428} |
| `chromeTabsProbedProfiles` | {'int': 4428} |
| `chromeUtilityPssKb` | {'int': 4428} |
| `desktopPssKb` | {'int': 4428} |
| `hostPssKb` | {'int': 4428} |
| `initMode` | {'str': 4428} |
| `kind` | {'str': 4428} |
| `memAvailableKb` | {'int': 4428} |
| `memTotalKb` | {'int': 4428} |
| `memoryTuning` | {'bool': 4428} |
| `otherPssKb` | {'int': 4428} |
| `processes` | {'int': 4428} |
| `pssFallbackProcesses` | {'int': 4428} |
| `pssShmemKb` | {'int': 4428} |
| `shmemKb` | {'int': 4428} |
| `systemdProcesses` | {'int': 4428} |
| `systemdPssKb` | {'int': 4428} |
| `tmpfsDevShmKb` | {'int': 4428} |
| `tmpfsOtherKb` | {'int': 4428} |
| `tmpfsRunKb` | {'int': 4428} |
| `tmpfsRunUserKb` | {'int': 4428} |
| `tmpfsTailnetKb` | {'int': 4428} |
| `tmpfsTotalUsedKb` | {'int': 4428} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4428} |
| `boundedLogPssKb` | {'int': 4428} |
| `boxNodeOtherPssKb` | {'int': 4428} |
| `boxSystemPssKb` | {'int': 4428} |
| `cookiePersistPssKb` | {'int': 4428} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4428} |
| `desktopOtherPssKb` | {'int': 4428} |
| `egressTunnelPssKb` | {'int': 4428} |
| `execDaemonPrimaryPssKb` | {'int': 4428} |
| `execDaemonWindowProcesses` | {'int': 4428} |
| `execDaemonWindowPssKb` | {'int': 4428} |
| `exitWatchPssKb` | {'int': 4428} |
| `kind` | {'str': 4428} |
| `memoryTuning` | {'bool': 4428} |
| `memoryWatchPssKb` | {'int': 4428} |
| `picomPssKb` | {'int': 4428} |
| `playwrightServerPssKb` | {'int': 4428} |
| `playwrightWorkerPssKb` | {'int': 4428} |
| `sandHostPssKb` | {'int': 4428} |
| `sessionSyncPssKb` | {'int': 4428} |
| `storeFusePssKb` | {'int': 4428} |
| `supervisorPssKb` | {'int': 4428} |
| `systemdJournaldPssKb` | {'int': 4428} |
| `systemdOtherPssKb` | {'int': 4428} |
| `trustAnchorsPssKb` | {'int': 4428} |
| `uaGovernorPssKb` | {'int': 4428} |
| `unrecognizedNodeProcesses` | {'int': 4428} |
| `unrecognizedNodePssKb` | {'int': 4428} |
| `unrecognizedOtherPssKb` | {'int': 4428} |
| `webBotAuthPssKb` | {'int': 4428} |
| `websockifyPssKb` | {'int': 4428} |
| `windowRouterPssKb` | {'int': 4428} |
| `x11vncPssKb` | {'int': 4428} |
| `xfcePanelPssKb` | {'int': 4428} |
| `xfwm4PssKb` | {'int': 4428} |
| `xvfbPssKb` | {'int': 4428} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 946} |
| `kind` | {'str': 946} |
| `source` | {'str': 946} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4428 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
