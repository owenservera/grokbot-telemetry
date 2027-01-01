# sandbox_telemetry_parse — 2027-01-01 01:10:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5452970 lines=7779
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3518 |
| `process_role_sample` | 3518 |
| `store_fuse_start` | 731 |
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
| `chromeBrowserPssKb` | {'int': 3518} |
| `chromeGpuPssKb` | {'int': 3518} |
| `chromeOtherPssKb` | {'int': 3518} |
| `chromeProcesses` | {'int': 3518} |
| `chromeProfiles` | {'int': 3518} |
| `chromeRendererMaxPssKb` | {'int': 3518} |
| `chromeRendererPssKb` | {'int': 3518} |
| `chromeRenderers` | {'int': 3518} |
| `chromeTabs` | {'int': 3518} |
| `chromeTabsProbedProfiles` | {'int': 3518} |
| `chromeUtilityPssKb` | {'int': 3518} |
| `desktopPssKb` | {'int': 3518} |
| `hostPssKb` | {'int': 3518} |
| `initMode` | {'str': 3518} |
| `kind` | {'str': 3518} |
| `memAvailableKb` | {'int': 3518} |
| `memTotalKb` | {'int': 3518} |
| `memoryTuning` | {'bool': 3518} |
| `otherPssKb` | {'int': 3518} |
| `processes` | {'int': 3518} |
| `pssFallbackProcesses` | {'int': 3518} |
| `pssShmemKb` | {'int': 3518} |
| `shmemKb` | {'int': 3518} |
| `systemdProcesses` | {'int': 3518} |
| `systemdPssKb` | {'int': 3518} |
| `tmpfsDevShmKb` | {'int': 3518} |
| `tmpfsOtherKb` | {'int': 3518} |
| `tmpfsRunKb` | {'int': 3518} |
| `tmpfsRunUserKb` | {'int': 3518} |
| `tmpfsTailnetKb` | {'int': 3518} |
| `tmpfsTotalUsedKb` | {'int': 3518} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3518} |
| `boundedLogPssKb` | {'int': 3518} |
| `boxNodeOtherPssKb` | {'int': 3518} |
| `boxSystemPssKb` | {'int': 3518} |
| `cookiePersistPssKb` | {'int': 3518} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3518} |
| `desktopOtherPssKb` | {'int': 3518} |
| `egressTunnelPssKb` | {'int': 3518} |
| `execDaemonPrimaryPssKb` | {'int': 3518} |
| `execDaemonWindowProcesses` | {'int': 3518} |
| `execDaemonWindowPssKb` | {'int': 3518} |
| `exitWatchPssKb` | {'int': 3518} |
| `kind` | {'str': 3518} |
| `memoryTuning` | {'bool': 3518} |
| `memoryWatchPssKb` | {'int': 3518} |
| `picomPssKb` | {'int': 3518} |
| `playwrightServerPssKb` | {'int': 3518} |
| `playwrightWorkerPssKb` | {'int': 3518} |
| `sandHostPssKb` | {'int': 3518} |
| `sessionSyncPssKb` | {'int': 3518} |
| `storeFusePssKb` | {'int': 3518} |
| `supervisorPssKb` | {'int': 3518} |
| `systemdJournaldPssKb` | {'int': 3518} |
| `systemdOtherPssKb` | {'int': 3518} |
| `trustAnchorsPssKb` | {'int': 3518} |
| `uaGovernorPssKb` | {'int': 3518} |
| `unrecognizedNodeProcesses` | {'int': 3518} |
| `unrecognizedNodePssKb` | {'int': 3518} |
| `unrecognizedOtherPssKb` | {'int': 3518} |
| `webBotAuthPssKb` | {'int': 3518} |
| `websockifyPssKb` | {'int': 3518} |
| `windowRouterPssKb` | {'int': 3518} |
| `x11vncPssKb` | {'int': 3518} |
| `xfcePanelPssKb` | {'int': 3518} |
| `xfwm4PssKb` | {'int': 3518} |
| `xvfbPssKb` | {'int': 3518} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 731} |
| `kind` | {'str': 731} |
| `source` | {'str': 731} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3518 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
