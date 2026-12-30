# sandbox_telemetry_parse — 2026-12-30 16:43:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3371066 lines=4787
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2176 |
| `process_role_sample` | 2176 |
| `store_fuse_start` | 427 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2176} |
| `chromeGpuPssKb` | {'int': 2176} |
| `chromeOtherPssKb` | {'int': 2176} |
| `chromeProcesses` | {'int': 2176} |
| `chromeProfiles` | {'int': 2176} |
| `chromeRendererMaxPssKb` | {'int': 2176} |
| `chromeRendererPssKb` | {'int': 2176} |
| `chromeRenderers` | {'int': 2176} |
| `chromeTabs` | {'int': 2176} |
| `chromeTabsProbedProfiles` | {'int': 2176} |
| `chromeUtilityPssKb` | {'int': 2176} |
| `desktopPssKb` | {'int': 2176} |
| `hostPssKb` | {'int': 2176} |
| `initMode` | {'str': 2176} |
| `kind` | {'str': 2176} |
| `memAvailableKb` | {'int': 2176} |
| `memTotalKb` | {'int': 2176} |
| `memoryTuning` | {'bool': 2176} |
| `otherPssKb` | {'int': 2176} |
| `processes` | {'int': 2176} |
| `pssFallbackProcesses` | {'int': 2176} |
| `pssShmemKb` | {'int': 2176} |
| `shmemKb` | {'int': 2176} |
| `systemdProcesses` | {'int': 2176} |
| `systemdPssKb` | {'int': 2176} |
| `tmpfsDevShmKb` | {'int': 2176} |
| `tmpfsOtherKb` | {'int': 2176} |
| `tmpfsRunKb` | {'int': 2176} |
| `tmpfsRunUserKb` | {'int': 2176} |
| `tmpfsTailnetKb` | {'int': 2176} |
| `tmpfsTotalUsedKb` | {'int': 2176} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2176} |
| `boundedLogPssKb` | {'int': 2176} |
| `boxNodeOtherPssKb` | {'int': 2176} |
| `boxSystemPssKb` | {'int': 2176} |
| `cookiePersistPssKb` | {'int': 2176} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2176} |
| `desktopOtherPssKb` | {'int': 2176} |
| `egressTunnelPssKb` | {'int': 2176} |
| `execDaemonPrimaryPssKb` | {'int': 2176} |
| `execDaemonWindowProcesses` | {'int': 2176} |
| `execDaemonWindowPssKb` | {'int': 2176} |
| `exitWatchPssKb` | {'int': 2176} |
| `kind` | {'str': 2176} |
| `memoryTuning` | {'bool': 2176} |
| `memoryWatchPssKb` | {'int': 2176} |
| `picomPssKb` | {'int': 2176} |
| `playwrightServerPssKb` | {'int': 2176} |
| `playwrightWorkerPssKb` | {'int': 2176} |
| `sandHostPssKb` | {'int': 2176} |
| `sessionSyncPssKb` | {'int': 2176} |
| `storeFusePssKb` | {'int': 2176} |
| `supervisorPssKb` | {'int': 2176} |
| `systemdJournaldPssKb` | {'int': 2176} |
| `systemdOtherPssKb` | {'int': 2176} |
| `trustAnchorsPssKb` | {'int': 2176} |
| `uaGovernorPssKb` | {'int': 2176} |
| `unrecognizedNodeProcesses` | {'int': 2176} |
| `unrecognizedNodePssKb` | {'int': 2176} |
| `unrecognizedOtherPssKb` | {'int': 2176} |
| `webBotAuthPssKb` | {'int': 2176} |
| `websockifyPssKb` | {'int': 2176} |
| `windowRouterPssKb` | {'int': 2176} |
| `x11vncPssKb` | {'int': 2176} |
| `xfcePanelPssKb` | {'int': 2176} |
| `xfwm4PssKb` | {'int': 2176} |
| `xvfbPssKb` | {'int': 2176} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 427} |
| `kind` | {'str': 427} |
| `source` | {'str': 427} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2176 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
