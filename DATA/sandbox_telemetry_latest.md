# sandbox_telemetry_parse — 2027-01-01 13:16:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6226093 lines=8897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4016 |
| `process_role_sample` | 4016 |
| `store_fuse_start` | 853 |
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
| `chromeBrowserPssKb` | {'int': 4016} |
| `chromeGpuPssKb` | {'int': 4016} |
| `chromeOtherPssKb` | {'int': 4016} |
| `chromeProcesses` | {'int': 4016} |
| `chromeProfiles` | {'int': 4016} |
| `chromeRendererMaxPssKb` | {'int': 4016} |
| `chromeRendererPssKb` | {'int': 4016} |
| `chromeRenderers` | {'int': 4016} |
| `chromeTabs` | {'int': 4016} |
| `chromeTabsProbedProfiles` | {'int': 4016} |
| `chromeUtilityPssKb` | {'int': 4016} |
| `desktopPssKb` | {'int': 4016} |
| `hostPssKb` | {'int': 4016} |
| `initMode` | {'str': 4016} |
| `kind` | {'str': 4016} |
| `memAvailableKb` | {'int': 4016} |
| `memTotalKb` | {'int': 4016} |
| `memoryTuning` | {'bool': 4016} |
| `otherPssKb` | {'int': 4016} |
| `processes` | {'int': 4016} |
| `pssFallbackProcesses` | {'int': 4016} |
| `pssShmemKb` | {'int': 4016} |
| `shmemKb` | {'int': 4016} |
| `systemdProcesses` | {'int': 4016} |
| `systemdPssKb` | {'int': 4016} |
| `tmpfsDevShmKb` | {'int': 4016} |
| `tmpfsOtherKb` | {'int': 4016} |
| `tmpfsRunKb` | {'int': 4016} |
| `tmpfsRunUserKb` | {'int': 4016} |
| `tmpfsTailnetKb` | {'int': 4016} |
| `tmpfsTotalUsedKb` | {'int': 4016} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4016} |
| `boundedLogPssKb` | {'int': 4016} |
| `boxNodeOtherPssKb` | {'int': 4016} |
| `boxSystemPssKb` | {'int': 4016} |
| `cookiePersistPssKb` | {'int': 4016} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4016} |
| `desktopOtherPssKb` | {'int': 4016} |
| `egressTunnelPssKb` | {'int': 4016} |
| `execDaemonPrimaryPssKb` | {'int': 4016} |
| `execDaemonWindowProcesses` | {'int': 4016} |
| `execDaemonWindowPssKb` | {'int': 4016} |
| `exitWatchPssKb` | {'int': 4016} |
| `kind` | {'str': 4016} |
| `memoryTuning` | {'bool': 4016} |
| `memoryWatchPssKb` | {'int': 4016} |
| `picomPssKb` | {'int': 4016} |
| `playwrightServerPssKb` | {'int': 4016} |
| `playwrightWorkerPssKb` | {'int': 4016} |
| `sandHostPssKb` | {'int': 4016} |
| `sessionSyncPssKb` | {'int': 4016} |
| `storeFusePssKb` | {'int': 4016} |
| `supervisorPssKb` | {'int': 4016} |
| `systemdJournaldPssKb` | {'int': 4016} |
| `systemdOtherPssKb` | {'int': 4016} |
| `trustAnchorsPssKb` | {'int': 4016} |
| `uaGovernorPssKb` | {'int': 4016} |
| `unrecognizedNodeProcesses` | {'int': 4016} |
| `unrecognizedNodePssKb` | {'int': 4016} |
| `unrecognizedOtherPssKb` | {'int': 4016} |
| `webBotAuthPssKb` | {'int': 4016} |
| `websockifyPssKb` | {'int': 4016} |
| `windowRouterPssKb` | {'int': 4016} |
| `x11vncPssKb` | {'int': 4016} |
| `xfcePanelPssKb` | {'int': 4016} |
| `xfwm4PssKb` | {'int': 4016} |
| `xvfbPssKb` | {'int': 4016} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 853} |
| `kind` | {'str': 853} |
| `source` | {'str': 853} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4016 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
