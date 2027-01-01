# sandbox_telemetry_parse — 2027-01-01 09:59:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6018236 lines=8598
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3882 |
| `process_role_sample` | 3882 |
| `store_fuse_start` | 822 |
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
| `chromeBrowserPssKb` | {'int': 3882} |
| `chromeGpuPssKb` | {'int': 3882} |
| `chromeOtherPssKb` | {'int': 3882} |
| `chromeProcesses` | {'int': 3882} |
| `chromeProfiles` | {'int': 3882} |
| `chromeRendererMaxPssKb` | {'int': 3882} |
| `chromeRendererPssKb` | {'int': 3882} |
| `chromeRenderers` | {'int': 3882} |
| `chromeTabs` | {'int': 3882} |
| `chromeTabsProbedProfiles` | {'int': 3882} |
| `chromeUtilityPssKb` | {'int': 3882} |
| `desktopPssKb` | {'int': 3882} |
| `hostPssKb` | {'int': 3882} |
| `initMode` | {'str': 3882} |
| `kind` | {'str': 3882} |
| `memAvailableKb` | {'int': 3882} |
| `memTotalKb` | {'int': 3882} |
| `memoryTuning` | {'bool': 3882} |
| `otherPssKb` | {'int': 3882} |
| `processes` | {'int': 3882} |
| `pssFallbackProcesses` | {'int': 3882} |
| `pssShmemKb` | {'int': 3882} |
| `shmemKb` | {'int': 3882} |
| `systemdProcesses` | {'int': 3882} |
| `systemdPssKb` | {'int': 3882} |
| `tmpfsDevShmKb` | {'int': 3882} |
| `tmpfsOtherKb` | {'int': 3882} |
| `tmpfsRunKb` | {'int': 3882} |
| `tmpfsRunUserKb` | {'int': 3882} |
| `tmpfsTailnetKb` | {'int': 3882} |
| `tmpfsTotalUsedKb` | {'int': 3882} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3882} |
| `boundedLogPssKb` | {'int': 3882} |
| `boxNodeOtherPssKb` | {'int': 3882} |
| `boxSystemPssKb` | {'int': 3882} |
| `cookiePersistPssKb` | {'int': 3882} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3882} |
| `desktopOtherPssKb` | {'int': 3882} |
| `egressTunnelPssKb` | {'int': 3882} |
| `execDaemonPrimaryPssKb` | {'int': 3882} |
| `execDaemonWindowProcesses` | {'int': 3882} |
| `execDaemonWindowPssKb` | {'int': 3882} |
| `exitWatchPssKb` | {'int': 3882} |
| `kind` | {'str': 3882} |
| `memoryTuning` | {'bool': 3882} |
| `memoryWatchPssKb` | {'int': 3882} |
| `picomPssKb` | {'int': 3882} |
| `playwrightServerPssKb` | {'int': 3882} |
| `playwrightWorkerPssKb` | {'int': 3882} |
| `sandHostPssKb` | {'int': 3882} |
| `sessionSyncPssKb` | {'int': 3882} |
| `storeFusePssKb` | {'int': 3882} |
| `supervisorPssKb` | {'int': 3882} |
| `systemdJournaldPssKb` | {'int': 3882} |
| `systemdOtherPssKb` | {'int': 3882} |
| `trustAnchorsPssKb` | {'int': 3882} |
| `uaGovernorPssKb` | {'int': 3882} |
| `unrecognizedNodeProcesses` | {'int': 3882} |
| `unrecognizedNodePssKb` | {'int': 3882} |
| `unrecognizedOtherPssKb` | {'int': 3882} |
| `webBotAuthPssKb` | {'int': 3882} |
| `websockifyPssKb` | {'int': 3882} |
| `windowRouterPssKb` | {'int': 3882} |
| `x11vncPssKb` | {'int': 3882} |
| `xfcePanelPssKb` | {'int': 3882} |
| `xfwm4PssKb` | {'int': 3882} |
| `xvfbPssKb` | {'int': 3882} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 822} |
| `kind` | {'str': 822} |
| `source` | {'str': 822} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3882 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
