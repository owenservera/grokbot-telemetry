# sandbox_telemetry_parse — 2027-01-01 03:38:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5612857 lines=8010
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3621 |
| `process_role_sample` | 3621 |
| `store_fuse_start` | 756 |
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
| `chromeBrowserPssKb` | {'int': 3621} |
| `chromeGpuPssKb` | {'int': 3621} |
| `chromeOtherPssKb` | {'int': 3621} |
| `chromeProcesses` | {'int': 3621} |
| `chromeProfiles` | {'int': 3621} |
| `chromeRendererMaxPssKb` | {'int': 3621} |
| `chromeRendererPssKb` | {'int': 3621} |
| `chromeRenderers` | {'int': 3621} |
| `chromeTabs` | {'int': 3621} |
| `chromeTabsProbedProfiles` | {'int': 3621} |
| `chromeUtilityPssKb` | {'int': 3621} |
| `desktopPssKb` | {'int': 3621} |
| `hostPssKb` | {'int': 3621} |
| `initMode` | {'str': 3621} |
| `kind` | {'str': 3621} |
| `memAvailableKb` | {'int': 3621} |
| `memTotalKb` | {'int': 3621} |
| `memoryTuning` | {'bool': 3621} |
| `otherPssKb` | {'int': 3621} |
| `processes` | {'int': 3621} |
| `pssFallbackProcesses` | {'int': 3621} |
| `pssShmemKb` | {'int': 3621} |
| `shmemKb` | {'int': 3621} |
| `systemdProcesses` | {'int': 3621} |
| `systemdPssKb` | {'int': 3621} |
| `tmpfsDevShmKb` | {'int': 3621} |
| `tmpfsOtherKb` | {'int': 3621} |
| `tmpfsRunKb` | {'int': 3621} |
| `tmpfsRunUserKb` | {'int': 3621} |
| `tmpfsTailnetKb` | {'int': 3621} |
| `tmpfsTotalUsedKb` | {'int': 3621} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3621} |
| `boundedLogPssKb` | {'int': 3621} |
| `boxNodeOtherPssKb` | {'int': 3621} |
| `boxSystemPssKb` | {'int': 3621} |
| `cookiePersistPssKb` | {'int': 3621} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3621} |
| `desktopOtherPssKb` | {'int': 3621} |
| `egressTunnelPssKb` | {'int': 3621} |
| `execDaemonPrimaryPssKb` | {'int': 3621} |
| `execDaemonWindowProcesses` | {'int': 3621} |
| `execDaemonWindowPssKb` | {'int': 3621} |
| `exitWatchPssKb` | {'int': 3621} |
| `kind` | {'str': 3621} |
| `memoryTuning` | {'bool': 3621} |
| `memoryWatchPssKb` | {'int': 3621} |
| `picomPssKb` | {'int': 3621} |
| `playwrightServerPssKb` | {'int': 3621} |
| `playwrightWorkerPssKb` | {'int': 3621} |
| `sandHostPssKb` | {'int': 3621} |
| `sessionSyncPssKb` | {'int': 3621} |
| `storeFusePssKb` | {'int': 3621} |
| `supervisorPssKb` | {'int': 3621} |
| `systemdJournaldPssKb` | {'int': 3621} |
| `systemdOtherPssKb` | {'int': 3621} |
| `trustAnchorsPssKb` | {'int': 3621} |
| `uaGovernorPssKb` | {'int': 3621} |
| `unrecognizedNodeProcesses` | {'int': 3621} |
| `unrecognizedNodePssKb` | {'int': 3621} |
| `unrecognizedOtherPssKb` | {'int': 3621} |
| `webBotAuthPssKb` | {'int': 3621} |
| `websockifyPssKb` | {'int': 3621} |
| `windowRouterPssKb` | {'int': 3621} |
| `x11vncPssKb` | {'int': 3621} |
| `xfcePanelPssKb` | {'int': 3621} |
| `xfwm4PssKb` | {'int': 3621} |
| `xvfbPssKb` | {'int': 3621} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 756} |
| `kind` | {'str': 756} |
| `source` | {'str': 756} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3621 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
