# sandbox_telemetry_parse — 2027-01-01 14:02:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6275780 lines=8969
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4048 |
| `process_role_sample` | 4048 |
| `store_fuse_start` | 861 |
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
| `chromeBrowserPssKb` | {'int': 4048} |
| `chromeGpuPssKb` | {'int': 4048} |
| `chromeOtherPssKb` | {'int': 4048} |
| `chromeProcesses` | {'int': 4048} |
| `chromeProfiles` | {'int': 4048} |
| `chromeRendererMaxPssKb` | {'int': 4048} |
| `chromeRendererPssKb` | {'int': 4048} |
| `chromeRenderers` | {'int': 4048} |
| `chromeTabs` | {'int': 4048} |
| `chromeTabsProbedProfiles` | {'int': 4048} |
| `chromeUtilityPssKb` | {'int': 4048} |
| `desktopPssKb` | {'int': 4048} |
| `hostPssKb` | {'int': 4048} |
| `initMode` | {'str': 4048} |
| `kind` | {'str': 4048} |
| `memAvailableKb` | {'int': 4048} |
| `memTotalKb` | {'int': 4048} |
| `memoryTuning` | {'bool': 4048} |
| `otherPssKb` | {'int': 4048} |
| `processes` | {'int': 4048} |
| `pssFallbackProcesses` | {'int': 4048} |
| `pssShmemKb` | {'int': 4048} |
| `shmemKb` | {'int': 4048} |
| `systemdProcesses` | {'int': 4048} |
| `systemdPssKb` | {'int': 4048} |
| `tmpfsDevShmKb` | {'int': 4048} |
| `tmpfsOtherKb` | {'int': 4048} |
| `tmpfsRunKb` | {'int': 4048} |
| `tmpfsRunUserKb` | {'int': 4048} |
| `tmpfsTailnetKb` | {'int': 4048} |
| `tmpfsTotalUsedKb` | {'int': 4048} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4048} |
| `boundedLogPssKb` | {'int': 4048} |
| `boxNodeOtherPssKb` | {'int': 4048} |
| `boxSystemPssKb` | {'int': 4048} |
| `cookiePersistPssKb` | {'int': 4048} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4048} |
| `desktopOtherPssKb` | {'int': 4048} |
| `egressTunnelPssKb` | {'int': 4048} |
| `execDaemonPrimaryPssKb` | {'int': 4048} |
| `execDaemonWindowProcesses` | {'int': 4048} |
| `execDaemonWindowPssKb` | {'int': 4048} |
| `exitWatchPssKb` | {'int': 4048} |
| `kind` | {'str': 4048} |
| `memoryTuning` | {'bool': 4048} |
| `memoryWatchPssKb` | {'int': 4048} |
| `picomPssKb` | {'int': 4048} |
| `playwrightServerPssKb` | {'int': 4048} |
| `playwrightWorkerPssKb` | {'int': 4048} |
| `sandHostPssKb` | {'int': 4048} |
| `sessionSyncPssKb` | {'int': 4048} |
| `storeFusePssKb` | {'int': 4048} |
| `supervisorPssKb` | {'int': 4048} |
| `systemdJournaldPssKb` | {'int': 4048} |
| `systemdOtherPssKb` | {'int': 4048} |
| `trustAnchorsPssKb` | {'int': 4048} |
| `uaGovernorPssKb` | {'int': 4048} |
| `unrecognizedNodeProcesses` | {'int': 4048} |
| `unrecognizedNodePssKb` | {'int': 4048} |
| `unrecognizedOtherPssKb` | {'int': 4048} |
| `webBotAuthPssKb` | {'int': 4048} |
| `websockifyPssKb` | {'int': 4048} |
| `windowRouterPssKb` | {'int': 4048} |
| `x11vncPssKb` | {'int': 4048} |
| `xfcePanelPssKb` | {'int': 4048} |
| `xfwm4PssKb` | {'int': 4048} |
| `xvfbPssKb` | {'int': 4048} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 861} |
| `kind` | {'str': 861} |
| `source` | {'str': 861} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4048 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
