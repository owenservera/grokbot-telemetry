# sandbox_telemetry_parse — 2027-01-01 20:06:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6666678 lines=9530
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4300 |
| `process_role_sample` | 4300 |
| `store_fuse_start` | 918 |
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
| `chromeBrowserPssKb` | {'int': 4300} |
| `chromeGpuPssKb` | {'int': 4300} |
| `chromeOtherPssKb` | {'int': 4300} |
| `chromeProcesses` | {'int': 4300} |
| `chromeProfiles` | {'int': 4300} |
| `chromeRendererMaxPssKb` | {'int': 4300} |
| `chromeRendererPssKb` | {'int': 4300} |
| `chromeRenderers` | {'int': 4300} |
| `chromeTabs` | {'int': 4300} |
| `chromeTabsProbedProfiles` | {'int': 4300} |
| `chromeUtilityPssKb` | {'int': 4300} |
| `desktopPssKb` | {'int': 4300} |
| `hostPssKb` | {'int': 4300} |
| `initMode` | {'str': 4300} |
| `kind` | {'str': 4300} |
| `memAvailableKb` | {'int': 4300} |
| `memTotalKb` | {'int': 4300} |
| `memoryTuning` | {'bool': 4300} |
| `otherPssKb` | {'int': 4300} |
| `processes` | {'int': 4300} |
| `pssFallbackProcesses` | {'int': 4300} |
| `pssShmemKb` | {'int': 4300} |
| `shmemKb` | {'int': 4300} |
| `systemdProcesses` | {'int': 4300} |
| `systemdPssKb` | {'int': 4300} |
| `tmpfsDevShmKb` | {'int': 4300} |
| `tmpfsOtherKb` | {'int': 4300} |
| `tmpfsRunKb` | {'int': 4300} |
| `tmpfsRunUserKb` | {'int': 4300} |
| `tmpfsTailnetKb` | {'int': 4300} |
| `tmpfsTotalUsedKb` | {'int': 4300} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4300} |
| `boundedLogPssKb` | {'int': 4300} |
| `boxNodeOtherPssKb` | {'int': 4300} |
| `boxSystemPssKb` | {'int': 4300} |
| `cookiePersistPssKb` | {'int': 4300} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4300} |
| `desktopOtherPssKb` | {'int': 4300} |
| `egressTunnelPssKb` | {'int': 4300} |
| `execDaemonPrimaryPssKb` | {'int': 4300} |
| `execDaemonWindowProcesses` | {'int': 4300} |
| `execDaemonWindowPssKb` | {'int': 4300} |
| `exitWatchPssKb` | {'int': 4300} |
| `kind` | {'str': 4300} |
| `memoryTuning` | {'bool': 4300} |
| `memoryWatchPssKb` | {'int': 4300} |
| `picomPssKb` | {'int': 4300} |
| `playwrightServerPssKb` | {'int': 4300} |
| `playwrightWorkerPssKb` | {'int': 4300} |
| `sandHostPssKb` | {'int': 4300} |
| `sessionSyncPssKb` | {'int': 4300} |
| `storeFusePssKb` | {'int': 4300} |
| `supervisorPssKb` | {'int': 4300} |
| `systemdJournaldPssKb` | {'int': 4300} |
| `systemdOtherPssKb` | {'int': 4300} |
| `trustAnchorsPssKb` | {'int': 4300} |
| `uaGovernorPssKb` | {'int': 4300} |
| `unrecognizedNodeProcesses` | {'int': 4300} |
| `unrecognizedNodePssKb` | {'int': 4300} |
| `unrecognizedOtherPssKb` | {'int': 4300} |
| `webBotAuthPssKb` | {'int': 4300} |
| `websockifyPssKb` | {'int': 4300} |
| `windowRouterPssKb` | {'int': 4300} |
| `x11vncPssKb` | {'int': 4300} |
| `xfcePanelPssKb` | {'int': 4300} |
| `xfwm4PssKb` | {'int': 4300} |
| `xvfbPssKb` | {'int': 4300} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 918} |
| `kind` | {'str': 918} |
| `source` | {'str': 918} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4300 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
