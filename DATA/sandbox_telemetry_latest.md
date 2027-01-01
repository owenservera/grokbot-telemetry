# sandbox_telemetry_parse — 2027-01-01 16:21:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6438135 lines=9196
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4153 |
| `process_role_sample` | 4153 |
| `store_fuse_start` | 878 |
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
| `chromeBrowserPssKb` | {'int': 4153} |
| `chromeGpuPssKb` | {'int': 4153} |
| `chromeOtherPssKb` | {'int': 4153} |
| `chromeProcesses` | {'int': 4153} |
| `chromeProfiles` | {'int': 4153} |
| `chromeRendererMaxPssKb` | {'int': 4153} |
| `chromeRendererPssKb` | {'int': 4153} |
| `chromeRenderers` | {'int': 4153} |
| `chromeTabs` | {'int': 4153} |
| `chromeTabsProbedProfiles` | {'int': 4153} |
| `chromeUtilityPssKb` | {'int': 4153} |
| `desktopPssKb` | {'int': 4153} |
| `hostPssKb` | {'int': 4153} |
| `initMode` | {'str': 4153} |
| `kind` | {'str': 4153} |
| `memAvailableKb` | {'int': 4153} |
| `memTotalKb` | {'int': 4153} |
| `memoryTuning` | {'bool': 4153} |
| `otherPssKb` | {'int': 4153} |
| `processes` | {'int': 4153} |
| `pssFallbackProcesses` | {'int': 4153} |
| `pssShmemKb` | {'int': 4153} |
| `shmemKb` | {'int': 4153} |
| `systemdProcesses` | {'int': 4153} |
| `systemdPssKb` | {'int': 4153} |
| `tmpfsDevShmKb` | {'int': 4153} |
| `tmpfsOtherKb` | {'int': 4153} |
| `tmpfsRunKb` | {'int': 4153} |
| `tmpfsRunUserKb` | {'int': 4153} |
| `tmpfsTailnetKb` | {'int': 4153} |
| `tmpfsTotalUsedKb` | {'int': 4153} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4153} |
| `boundedLogPssKb` | {'int': 4153} |
| `boxNodeOtherPssKb` | {'int': 4153} |
| `boxSystemPssKb` | {'int': 4153} |
| `cookiePersistPssKb` | {'int': 4153} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4153} |
| `desktopOtherPssKb` | {'int': 4153} |
| `egressTunnelPssKb` | {'int': 4153} |
| `execDaemonPrimaryPssKb` | {'int': 4153} |
| `execDaemonWindowProcesses` | {'int': 4153} |
| `execDaemonWindowPssKb` | {'int': 4153} |
| `exitWatchPssKb` | {'int': 4153} |
| `kind` | {'str': 4153} |
| `memoryTuning` | {'bool': 4153} |
| `memoryWatchPssKb` | {'int': 4153} |
| `picomPssKb` | {'int': 4153} |
| `playwrightServerPssKb` | {'int': 4153} |
| `playwrightWorkerPssKb` | {'int': 4153} |
| `sandHostPssKb` | {'int': 4153} |
| `sessionSyncPssKb` | {'int': 4153} |
| `storeFusePssKb` | {'int': 4153} |
| `supervisorPssKb` | {'int': 4153} |
| `systemdJournaldPssKb` | {'int': 4153} |
| `systemdOtherPssKb` | {'int': 4153} |
| `trustAnchorsPssKb` | {'int': 4153} |
| `uaGovernorPssKb` | {'int': 4153} |
| `unrecognizedNodeProcesses` | {'int': 4153} |
| `unrecognizedNodePssKb` | {'int': 4153} |
| `unrecognizedOtherPssKb` | {'int': 4153} |
| `webBotAuthPssKb` | {'int': 4153} |
| `websockifyPssKb` | {'int': 4153} |
| `windowRouterPssKb` | {'int': 4153} |
| `x11vncPssKb` | {'int': 4153} |
| `xfcePanelPssKb` | {'int': 4153} |
| `xfwm4PssKb` | {'int': 4153} |
| `xvfbPssKb` | {'int': 4153} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 878} |
| `kind` | {'str': 878} |
| `source` | {'str': 878} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4153 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
