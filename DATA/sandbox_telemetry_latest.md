# sandbox_telemetry_parse — 2027-01-01 09:05:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5969938 lines=8526
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3851 |
| `process_role_sample` | 3851 |
| `store_fuse_start` | 812 |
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
| `chromeBrowserPssKb` | {'int': 3851} |
| `chromeGpuPssKb` | {'int': 3851} |
| `chromeOtherPssKb` | {'int': 3851} |
| `chromeProcesses` | {'int': 3851} |
| `chromeProfiles` | {'int': 3851} |
| `chromeRendererMaxPssKb` | {'int': 3851} |
| `chromeRendererPssKb` | {'int': 3851} |
| `chromeRenderers` | {'int': 3851} |
| `chromeTabs` | {'int': 3851} |
| `chromeTabsProbedProfiles` | {'int': 3851} |
| `chromeUtilityPssKb` | {'int': 3851} |
| `desktopPssKb` | {'int': 3851} |
| `hostPssKb` | {'int': 3851} |
| `initMode` | {'str': 3851} |
| `kind` | {'str': 3851} |
| `memAvailableKb` | {'int': 3851} |
| `memTotalKb` | {'int': 3851} |
| `memoryTuning` | {'bool': 3851} |
| `otherPssKb` | {'int': 3851} |
| `processes` | {'int': 3851} |
| `pssFallbackProcesses` | {'int': 3851} |
| `pssShmemKb` | {'int': 3851} |
| `shmemKb` | {'int': 3851} |
| `systemdProcesses` | {'int': 3851} |
| `systemdPssKb` | {'int': 3851} |
| `tmpfsDevShmKb` | {'int': 3851} |
| `tmpfsOtherKb` | {'int': 3851} |
| `tmpfsRunKb` | {'int': 3851} |
| `tmpfsRunUserKb` | {'int': 3851} |
| `tmpfsTailnetKb` | {'int': 3851} |
| `tmpfsTotalUsedKb` | {'int': 3851} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3851} |
| `boundedLogPssKb` | {'int': 3851} |
| `boxNodeOtherPssKb` | {'int': 3851} |
| `boxSystemPssKb` | {'int': 3851} |
| `cookiePersistPssKb` | {'int': 3851} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3851} |
| `desktopOtherPssKb` | {'int': 3851} |
| `egressTunnelPssKb` | {'int': 3851} |
| `execDaemonPrimaryPssKb` | {'int': 3851} |
| `execDaemonWindowProcesses` | {'int': 3851} |
| `execDaemonWindowPssKb` | {'int': 3851} |
| `exitWatchPssKb` | {'int': 3851} |
| `kind` | {'str': 3851} |
| `memoryTuning` | {'bool': 3851} |
| `memoryWatchPssKb` | {'int': 3851} |
| `picomPssKb` | {'int': 3851} |
| `playwrightServerPssKb` | {'int': 3851} |
| `playwrightWorkerPssKb` | {'int': 3851} |
| `sandHostPssKb` | {'int': 3851} |
| `sessionSyncPssKb` | {'int': 3851} |
| `storeFusePssKb` | {'int': 3851} |
| `supervisorPssKb` | {'int': 3851} |
| `systemdJournaldPssKb` | {'int': 3851} |
| `systemdOtherPssKb` | {'int': 3851} |
| `trustAnchorsPssKb` | {'int': 3851} |
| `uaGovernorPssKb` | {'int': 3851} |
| `unrecognizedNodeProcesses` | {'int': 3851} |
| `unrecognizedNodePssKb` | {'int': 3851} |
| `unrecognizedOtherPssKb` | {'int': 3851} |
| `webBotAuthPssKb` | {'int': 3851} |
| `websockifyPssKb` | {'int': 3851} |
| `windowRouterPssKb` | {'int': 3851} |
| `x11vncPssKb` | {'int': 3851} |
| `xfcePanelPssKb` | {'int': 3851} |
| `xfwm4PssKb` | {'int': 3851} |
| `xvfbPssKb` | {'int': 3851} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 812} |
| `kind` | {'str': 812} |
| `source` | {'str': 812} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3851 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
