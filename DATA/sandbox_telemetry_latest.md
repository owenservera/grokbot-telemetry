# sandbox_telemetry_parse — 2027-01-01 09:41:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6001144 lines=8573
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3871 |
| `process_role_sample` | 3871 |
| `store_fuse_start` | 819 |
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
| `chromeBrowserPssKb` | {'int': 3871} |
| `chromeGpuPssKb` | {'int': 3871} |
| `chromeOtherPssKb` | {'int': 3871} |
| `chromeProcesses` | {'int': 3871} |
| `chromeProfiles` | {'int': 3871} |
| `chromeRendererMaxPssKb` | {'int': 3871} |
| `chromeRendererPssKb` | {'int': 3871} |
| `chromeRenderers` | {'int': 3871} |
| `chromeTabs` | {'int': 3871} |
| `chromeTabsProbedProfiles` | {'int': 3871} |
| `chromeUtilityPssKb` | {'int': 3871} |
| `desktopPssKb` | {'int': 3871} |
| `hostPssKb` | {'int': 3871} |
| `initMode` | {'str': 3871} |
| `kind` | {'str': 3871} |
| `memAvailableKb` | {'int': 3871} |
| `memTotalKb` | {'int': 3871} |
| `memoryTuning` | {'bool': 3871} |
| `otherPssKb` | {'int': 3871} |
| `processes` | {'int': 3871} |
| `pssFallbackProcesses` | {'int': 3871} |
| `pssShmemKb` | {'int': 3871} |
| `shmemKb` | {'int': 3871} |
| `systemdProcesses` | {'int': 3871} |
| `systemdPssKb` | {'int': 3871} |
| `tmpfsDevShmKb` | {'int': 3871} |
| `tmpfsOtherKb` | {'int': 3871} |
| `tmpfsRunKb` | {'int': 3871} |
| `tmpfsRunUserKb` | {'int': 3871} |
| `tmpfsTailnetKb` | {'int': 3871} |
| `tmpfsTotalUsedKb` | {'int': 3871} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3871} |
| `boundedLogPssKb` | {'int': 3871} |
| `boxNodeOtherPssKb` | {'int': 3871} |
| `boxSystemPssKb` | {'int': 3871} |
| `cookiePersistPssKb` | {'int': 3871} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3871} |
| `desktopOtherPssKb` | {'int': 3871} |
| `egressTunnelPssKb` | {'int': 3871} |
| `execDaemonPrimaryPssKb` | {'int': 3871} |
| `execDaemonWindowProcesses` | {'int': 3871} |
| `execDaemonWindowPssKb` | {'int': 3871} |
| `exitWatchPssKb` | {'int': 3871} |
| `kind` | {'str': 3871} |
| `memoryTuning` | {'bool': 3871} |
| `memoryWatchPssKb` | {'int': 3871} |
| `picomPssKb` | {'int': 3871} |
| `playwrightServerPssKb` | {'int': 3871} |
| `playwrightWorkerPssKb` | {'int': 3871} |
| `sandHostPssKb` | {'int': 3871} |
| `sessionSyncPssKb` | {'int': 3871} |
| `storeFusePssKb` | {'int': 3871} |
| `supervisorPssKb` | {'int': 3871} |
| `systemdJournaldPssKb` | {'int': 3871} |
| `systemdOtherPssKb` | {'int': 3871} |
| `trustAnchorsPssKb` | {'int': 3871} |
| `uaGovernorPssKb` | {'int': 3871} |
| `unrecognizedNodeProcesses` | {'int': 3871} |
| `unrecognizedNodePssKb` | {'int': 3871} |
| `unrecognizedOtherPssKb` | {'int': 3871} |
| `webBotAuthPssKb` | {'int': 3871} |
| `websockifyPssKb` | {'int': 3871} |
| `windowRouterPssKb` | {'int': 3871} |
| `x11vncPssKb` | {'int': 3871} |
| `xfcePanelPssKb` | {'int': 3871} |
| `xfwm4PssKb` | {'int': 3871} |
| `xvfbPssKb` | {'int': 3871} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 819} |
| `kind` | {'str': 819} |
| `source` | {'str': 819} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3871 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
