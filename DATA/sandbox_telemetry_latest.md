# sandbox_telemetry_parse — 2027-01-01 19:12:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6606153 lines=9443
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4261 |
| `process_role_sample` | 4261 |
| `store_fuse_start` | 909 |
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
| `chromeBrowserPssKb` | {'int': 4261} |
| `chromeGpuPssKb` | {'int': 4261} |
| `chromeOtherPssKb` | {'int': 4261} |
| `chromeProcesses` | {'int': 4261} |
| `chromeProfiles` | {'int': 4261} |
| `chromeRendererMaxPssKb` | {'int': 4261} |
| `chromeRendererPssKb` | {'int': 4261} |
| `chromeRenderers` | {'int': 4261} |
| `chromeTabs` | {'int': 4261} |
| `chromeTabsProbedProfiles` | {'int': 4261} |
| `chromeUtilityPssKb` | {'int': 4261} |
| `desktopPssKb` | {'int': 4261} |
| `hostPssKb` | {'int': 4261} |
| `initMode` | {'str': 4261} |
| `kind` | {'str': 4261} |
| `memAvailableKb` | {'int': 4261} |
| `memTotalKb` | {'int': 4261} |
| `memoryTuning` | {'bool': 4261} |
| `otherPssKb` | {'int': 4261} |
| `processes` | {'int': 4261} |
| `pssFallbackProcesses` | {'int': 4261} |
| `pssShmemKb` | {'int': 4261} |
| `shmemKb` | {'int': 4261} |
| `systemdProcesses` | {'int': 4261} |
| `systemdPssKb` | {'int': 4261} |
| `tmpfsDevShmKb` | {'int': 4261} |
| `tmpfsOtherKb` | {'int': 4261} |
| `tmpfsRunKb` | {'int': 4261} |
| `tmpfsRunUserKb` | {'int': 4261} |
| `tmpfsTailnetKb` | {'int': 4261} |
| `tmpfsTotalUsedKb` | {'int': 4261} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4261} |
| `boundedLogPssKb` | {'int': 4261} |
| `boxNodeOtherPssKb` | {'int': 4261} |
| `boxSystemPssKb` | {'int': 4261} |
| `cookiePersistPssKb` | {'int': 4261} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4261} |
| `desktopOtherPssKb` | {'int': 4261} |
| `egressTunnelPssKb` | {'int': 4261} |
| `execDaemonPrimaryPssKb` | {'int': 4261} |
| `execDaemonWindowProcesses` | {'int': 4261} |
| `execDaemonWindowPssKb` | {'int': 4261} |
| `exitWatchPssKb` | {'int': 4261} |
| `kind` | {'str': 4261} |
| `memoryTuning` | {'bool': 4261} |
| `memoryWatchPssKb` | {'int': 4261} |
| `picomPssKb` | {'int': 4261} |
| `playwrightServerPssKb` | {'int': 4261} |
| `playwrightWorkerPssKb` | {'int': 4261} |
| `sandHostPssKb` | {'int': 4261} |
| `sessionSyncPssKb` | {'int': 4261} |
| `storeFusePssKb` | {'int': 4261} |
| `supervisorPssKb` | {'int': 4261} |
| `systemdJournaldPssKb` | {'int': 4261} |
| `systemdOtherPssKb` | {'int': 4261} |
| `trustAnchorsPssKb` | {'int': 4261} |
| `uaGovernorPssKb` | {'int': 4261} |
| `unrecognizedNodeProcesses` | {'int': 4261} |
| `unrecognizedNodePssKb` | {'int': 4261} |
| `unrecognizedOtherPssKb` | {'int': 4261} |
| `webBotAuthPssKb` | {'int': 4261} |
| `websockifyPssKb` | {'int': 4261} |
| `windowRouterPssKb` | {'int': 4261} |
| `x11vncPssKb` | {'int': 4261} |
| `xfcePanelPssKb` | {'int': 4261} |
| `xfwm4PssKb` | {'int': 4261} |
| `xvfbPssKb` | {'int': 4261} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 909} |
| `kind` | {'str': 909} |
| `source` | {'str': 909} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4261 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
