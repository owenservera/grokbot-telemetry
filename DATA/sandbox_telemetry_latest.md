# sandbox_telemetry_parse — 2026-12-30 22:16:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3737122 lines=5312
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2412 |
| `process_role_sample` | 2412 |
| `store_fuse_start` | 476 |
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
| `chromeBrowserPssKb` | {'int': 2412} |
| `chromeGpuPssKb` | {'int': 2412} |
| `chromeOtherPssKb` | {'int': 2412} |
| `chromeProcesses` | {'int': 2412} |
| `chromeProfiles` | {'int': 2412} |
| `chromeRendererMaxPssKb` | {'int': 2412} |
| `chromeRendererPssKb` | {'int': 2412} |
| `chromeRenderers` | {'int': 2412} |
| `chromeTabs` | {'int': 2412} |
| `chromeTabsProbedProfiles` | {'int': 2412} |
| `chromeUtilityPssKb` | {'int': 2412} |
| `desktopPssKb` | {'int': 2412} |
| `hostPssKb` | {'int': 2412} |
| `initMode` | {'str': 2412} |
| `kind` | {'str': 2412} |
| `memAvailableKb` | {'int': 2412} |
| `memTotalKb` | {'int': 2412} |
| `memoryTuning` | {'bool': 2412} |
| `otherPssKb` | {'int': 2412} |
| `processes` | {'int': 2412} |
| `pssFallbackProcesses` | {'int': 2412} |
| `pssShmemKb` | {'int': 2412} |
| `shmemKb` | {'int': 2412} |
| `systemdProcesses` | {'int': 2412} |
| `systemdPssKb` | {'int': 2412} |
| `tmpfsDevShmKb` | {'int': 2412} |
| `tmpfsOtherKb` | {'int': 2412} |
| `tmpfsRunKb` | {'int': 2412} |
| `tmpfsRunUserKb` | {'int': 2412} |
| `tmpfsTailnetKb` | {'int': 2412} |
| `tmpfsTotalUsedKb` | {'int': 2412} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2412} |
| `boundedLogPssKb` | {'int': 2412} |
| `boxNodeOtherPssKb` | {'int': 2412} |
| `boxSystemPssKb` | {'int': 2412} |
| `cookiePersistPssKb` | {'int': 2412} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2412} |
| `desktopOtherPssKb` | {'int': 2412} |
| `egressTunnelPssKb` | {'int': 2412} |
| `execDaemonPrimaryPssKb` | {'int': 2412} |
| `execDaemonWindowProcesses` | {'int': 2412} |
| `execDaemonWindowPssKb` | {'int': 2412} |
| `exitWatchPssKb` | {'int': 2412} |
| `kind` | {'str': 2412} |
| `memoryTuning` | {'bool': 2412} |
| `memoryWatchPssKb` | {'int': 2412} |
| `picomPssKb` | {'int': 2412} |
| `playwrightServerPssKb` | {'int': 2412} |
| `playwrightWorkerPssKb` | {'int': 2412} |
| `sandHostPssKb` | {'int': 2412} |
| `sessionSyncPssKb` | {'int': 2412} |
| `storeFusePssKb` | {'int': 2412} |
| `supervisorPssKb` | {'int': 2412} |
| `systemdJournaldPssKb` | {'int': 2412} |
| `systemdOtherPssKb` | {'int': 2412} |
| `trustAnchorsPssKb` | {'int': 2412} |
| `uaGovernorPssKb` | {'int': 2412} |
| `unrecognizedNodeProcesses` | {'int': 2412} |
| `unrecognizedNodePssKb` | {'int': 2412} |
| `unrecognizedOtherPssKb` | {'int': 2412} |
| `webBotAuthPssKb` | {'int': 2412} |
| `websockifyPssKb` | {'int': 2412} |
| `windowRouterPssKb` | {'int': 2412} |
| `x11vncPssKb` | {'int': 2412} |
| `xfcePanelPssKb` | {'int': 2412} |
| `xfwm4PssKb` | {'int': 2412} |
| `xvfbPssKb` | {'int': 2412} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 476} |
| `kind` | {'str': 476} |
| `source` | {'str': 476} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2412 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
