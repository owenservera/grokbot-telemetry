# sandbox_telemetry_parse — 2027-01-01 02:15:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5522740 lines=7879
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3563 |
| `process_role_sample` | 3563 |
| `store_fuse_start` | 741 |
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
| `chromeBrowserPssKb` | {'int': 3563} |
| `chromeGpuPssKb` | {'int': 3563} |
| `chromeOtherPssKb` | {'int': 3563} |
| `chromeProcesses` | {'int': 3563} |
| `chromeProfiles` | {'int': 3563} |
| `chromeRendererMaxPssKb` | {'int': 3563} |
| `chromeRendererPssKb` | {'int': 3563} |
| `chromeRenderers` | {'int': 3563} |
| `chromeTabs` | {'int': 3563} |
| `chromeTabsProbedProfiles` | {'int': 3563} |
| `chromeUtilityPssKb` | {'int': 3563} |
| `desktopPssKb` | {'int': 3563} |
| `hostPssKb` | {'int': 3563} |
| `initMode` | {'str': 3563} |
| `kind` | {'str': 3563} |
| `memAvailableKb` | {'int': 3563} |
| `memTotalKb` | {'int': 3563} |
| `memoryTuning` | {'bool': 3563} |
| `otherPssKb` | {'int': 3563} |
| `processes` | {'int': 3563} |
| `pssFallbackProcesses` | {'int': 3563} |
| `pssShmemKb` | {'int': 3563} |
| `shmemKb` | {'int': 3563} |
| `systemdProcesses` | {'int': 3563} |
| `systemdPssKb` | {'int': 3563} |
| `tmpfsDevShmKb` | {'int': 3563} |
| `tmpfsOtherKb` | {'int': 3563} |
| `tmpfsRunKb` | {'int': 3563} |
| `tmpfsRunUserKb` | {'int': 3563} |
| `tmpfsTailnetKb` | {'int': 3563} |
| `tmpfsTotalUsedKb` | {'int': 3563} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3563} |
| `boundedLogPssKb` | {'int': 3563} |
| `boxNodeOtherPssKb` | {'int': 3563} |
| `boxSystemPssKb` | {'int': 3563} |
| `cookiePersistPssKb` | {'int': 3563} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3563} |
| `desktopOtherPssKb` | {'int': 3563} |
| `egressTunnelPssKb` | {'int': 3563} |
| `execDaemonPrimaryPssKb` | {'int': 3563} |
| `execDaemonWindowProcesses` | {'int': 3563} |
| `execDaemonWindowPssKb` | {'int': 3563} |
| `exitWatchPssKb` | {'int': 3563} |
| `kind` | {'str': 3563} |
| `memoryTuning` | {'bool': 3563} |
| `memoryWatchPssKb` | {'int': 3563} |
| `picomPssKb` | {'int': 3563} |
| `playwrightServerPssKb` | {'int': 3563} |
| `playwrightWorkerPssKb` | {'int': 3563} |
| `sandHostPssKb` | {'int': 3563} |
| `sessionSyncPssKb` | {'int': 3563} |
| `storeFusePssKb` | {'int': 3563} |
| `supervisorPssKb` | {'int': 3563} |
| `systemdJournaldPssKb` | {'int': 3563} |
| `systemdOtherPssKb` | {'int': 3563} |
| `trustAnchorsPssKb` | {'int': 3563} |
| `uaGovernorPssKb` | {'int': 3563} |
| `unrecognizedNodeProcesses` | {'int': 3563} |
| `unrecognizedNodePssKb` | {'int': 3563} |
| `unrecognizedOtherPssKb` | {'int': 3563} |
| `webBotAuthPssKb` | {'int': 3563} |
| `websockifyPssKb` | {'int': 3563} |
| `windowRouterPssKb` | {'int': 3563} |
| `x11vncPssKb` | {'int': 3563} |
| `xfcePanelPssKb` | {'int': 3563} |
| `xfwm4PssKb` | {'int': 3563} |
| `xvfbPssKb` | {'int': 3563} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 741} |
| `kind` | {'str': 741} |
| `source` | {'str': 741} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3563 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
