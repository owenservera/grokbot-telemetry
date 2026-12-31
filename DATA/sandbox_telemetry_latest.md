# sandbox_telemetry_parse — 2026-12-31 22:39:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5288743 lines=7545
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3412 |
| `process_role_sample` | 3412 |
| `store_fuse_start` | 709 |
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
| `chromeBrowserPssKb` | {'int': 3412} |
| `chromeGpuPssKb` | {'int': 3412} |
| `chromeOtherPssKb` | {'int': 3412} |
| `chromeProcesses` | {'int': 3412} |
| `chromeProfiles` | {'int': 3412} |
| `chromeRendererMaxPssKb` | {'int': 3412} |
| `chromeRendererPssKb` | {'int': 3412} |
| `chromeRenderers` | {'int': 3412} |
| `chromeTabs` | {'int': 3412} |
| `chromeTabsProbedProfiles` | {'int': 3412} |
| `chromeUtilityPssKb` | {'int': 3412} |
| `desktopPssKb` | {'int': 3412} |
| `hostPssKb` | {'int': 3412} |
| `initMode` | {'str': 3412} |
| `kind` | {'str': 3412} |
| `memAvailableKb` | {'int': 3412} |
| `memTotalKb` | {'int': 3412} |
| `memoryTuning` | {'bool': 3412} |
| `otherPssKb` | {'int': 3412} |
| `processes` | {'int': 3412} |
| `pssFallbackProcesses` | {'int': 3412} |
| `pssShmemKb` | {'int': 3412} |
| `shmemKb` | {'int': 3412} |
| `systemdProcesses` | {'int': 3412} |
| `systemdPssKb` | {'int': 3412} |
| `tmpfsDevShmKb` | {'int': 3412} |
| `tmpfsOtherKb` | {'int': 3412} |
| `tmpfsRunKb` | {'int': 3412} |
| `tmpfsRunUserKb` | {'int': 3412} |
| `tmpfsTailnetKb` | {'int': 3412} |
| `tmpfsTotalUsedKb` | {'int': 3412} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3412} |
| `boundedLogPssKb` | {'int': 3412} |
| `boxNodeOtherPssKb` | {'int': 3412} |
| `boxSystemPssKb` | {'int': 3412} |
| `cookiePersistPssKb` | {'int': 3412} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3412} |
| `desktopOtherPssKb` | {'int': 3412} |
| `egressTunnelPssKb` | {'int': 3412} |
| `execDaemonPrimaryPssKb` | {'int': 3412} |
| `execDaemonWindowProcesses` | {'int': 3412} |
| `execDaemonWindowPssKb` | {'int': 3412} |
| `exitWatchPssKb` | {'int': 3412} |
| `kind` | {'str': 3412} |
| `memoryTuning` | {'bool': 3412} |
| `memoryWatchPssKb` | {'int': 3412} |
| `picomPssKb` | {'int': 3412} |
| `playwrightServerPssKb` | {'int': 3412} |
| `playwrightWorkerPssKb` | {'int': 3412} |
| `sandHostPssKb` | {'int': 3412} |
| `sessionSyncPssKb` | {'int': 3412} |
| `storeFusePssKb` | {'int': 3412} |
| `supervisorPssKb` | {'int': 3412} |
| `systemdJournaldPssKb` | {'int': 3412} |
| `systemdOtherPssKb` | {'int': 3412} |
| `trustAnchorsPssKb` | {'int': 3412} |
| `uaGovernorPssKb` | {'int': 3412} |
| `unrecognizedNodeProcesses` | {'int': 3412} |
| `unrecognizedNodePssKb` | {'int': 3412} |
| `unrecognizedOtherPssKb` | {'int': 3412} |
| `webBotAuthPssKb` | {'int': 3412} |
| `websockifyPssKb` | {'int': 3412} |
| `windowRouterPssKb` | {'int': 3412} |
| `x11vncPssKb` | {'int': 3412} |
| `xfcePanelPssKb` | {'int': 3412} |
| `xfwm4PssKb` | {'int': 3412} |
| `xvfbPssKb` | {'int': 3412} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 709} |
| `kind` | {'str': 709} |
| `source` | {'str': 709} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3412 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
