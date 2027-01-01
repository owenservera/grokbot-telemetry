# sandbox_telemetry_parse — 2027-01-01 12:43:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6191975 lines=8848
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3994 |
| `process_role_sample` | 3994 |
| `store_fuse_start` | 848 |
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
| `chromeBrowserPssKb` | {'int': 3994} |
| `chromeGpuPssKb` | {'int': 3994} |
| `chromeOtherPssKb` | {'int': 3994} |
| `chromeProcesses` | {'int': 3994} |
| `chromeProfiles` | {'int': 3994} |
| `chromeRendererMaxPssKb` | {'int': 3994} |
| `chromeRendererPssKb` | {'int': 3994} |
| `chromeRenderers` | {'int': 3994} |
| `chromeTabs` | {'int': 3994} |
| `chromeTabsProbedProfiles` | {'int': 3994} |
| `chromeUtilityPssKb` | {'int': 3994} |
| `desktopPssKb` | {'int': 3994} |
| `hostPssKb` | {'int': 3994} |
| `initMode` | {'str': 3994} |
| `kind` | {'str': 3994} |
| `memAvailableKb` | {'int': 3994} |
| `memTotalKb` | {'int': 3994} |
| `memoryTuning` | {'bool': 3994} |
| `otherPssKb` | {'int': 3994} |
| `processes` | {'int': 3994} |
| `pssFallbackProcesses` | {'int': 3994} |
| `pssShmemKb` | {'int': 3994} |
| `shmemKb` | {'int': 3994} |
| `systemdProcesses` | {'int': 3994} |
| `systemdPssKb` | {'int': 3994} |
| `tmpfsDevShmKb` | {'int': 3994} |
| `tmpfsOtherKb` | {'int': 3994} |
| `tmpfsRunKb` | {'int': 3994} |
| `tmpfsRunUserKb` | {'int': 3994} |
| `tmpfsTailnetKb` | {'int': 3994} |
| `tmpfsTotalUsedKb` | {'int': 3994} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3994} |
| `boundedLogPssKb` | {'int': 3994} |
| `boxNodeOtherPssKb` | {'int': 3994} |
| `boxSystemPssKb` | {'int': 3994} |
| `cookiePersistPssKb` | {'int': 3994} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3994} |
| `desktopOtherPssKb` | {'int': 3994} |
| `egressTunnelPssKb` | {'int': 3994} |
| `execDaemonPrimaryPssKb` | {'int': 3994} |
| `execDaemonWindowProcesses` | {'int': 3994} |
| `execDaemonWindowPssKb` | {'int': 3994} |
| `exitWatchPssKb` | {'int': 3994} |
| `kind` | {'str': 3994} |
| `memoryTuning` | {'bool': 3994} |
| `memoryWatchPssKb` | {'int': 3994} |
| `picomPssKb` | {'int': 3994} |
| `playwrightServerPssKb` | {'int': 3994} |
| `playwrightWorkerPssKb` | {'int': 3994} |
| `sandHostPssKb` | {'int': 3994} |
| `sessionSyncPssKb` | {'int': 3994} |
| `storeFusePssKb` | {'int': 3994} |
| `supervisorPssKb` | {'int': 3994} |
| `systemdJournaldPssKb` | {'int': 3994} |
| `systemdOtherPssKb` | {'int': 3994} |
| `trustAnchorsPssKb` | {'int': 3994} |
| `uaGovernorPssKb` | {'int': 3994} |
| `unrecognizedNodeProcesses` | {'int': 3994} |
| `unrecognizedNodePssKb` | {'int': 3994} |
| `unrecognizedOtherPssKb` | {'int': 3994} |
| `webBotAuthPssKb` | {'int': 3994} |
| `websockifyPssKb` | {'int': 3994} |
| `windowRouterPssKb` | {'int': 3994} |
| `x11vncPssKb` | {'int': 3994} |
| `xfcePanelPssKb` | {'int': 3994} |
| `xfwm4PssKb` | {'int': 3994} |
| `xvfbPssKb` | {'int': 3994} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 848} |
| `kind` | {'str': 848} |
| `source` | {'str': 848} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3994 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
