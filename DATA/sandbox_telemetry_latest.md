# sandbox_telemetry_parse — 2026-12-31 18:24:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5027961 lines=7168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3244 |
| `process_role_sample` | 3244 |
| `store_fuse_start` | 668 |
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
| `chromeBrowserPssKb` | {'int': 3244} |
| `chromeGpuPssKb` | {'int': 3244} |
| `chromeOtherPssKb` | {'int': 3244} |
| `chromeProcesses` | {'int': 3244} |
| `chromeProfiles` | {'int': 3244} |
| `chromeRendererMaxPssKb` | {'int': 3244} |
| `chromeRendererPssKb` | {'int': 3244} |
| `chromeRenderers` | {'int': 3244} |
| `chromeTabs` | {'int': 3244} |
| `chromeTabsProbedProfiles` | {'int': 3244} |
| `chromeUtilityPssKb` | {'int': 3244} |
| `desktopPssKb` | {'int': 3244} |
| `hostPssKb` | {'int': 3244} |
| `initMode` | {'str': 3244} |
| `kind` | {'str': 3244} |
| `memAvailableKb` | {'int': 3244} |
| `memTotalKb` | {'int': 3244} |
| `memoryTuning` | {'bool': 3244} |
| `otherPssKb` | {'int': 3244} |
| `processes` | {'int': 3244} |
| `pssFallbackProcesses` | {'int': 3244} |
| `pssShmemKb` | {'int': 3244} |
| `shmemKb` | {'int': 3244} |
| `systemdProcesses` | {'int': 3244} |
| `systemdPssKb` | {'int': 3244} |
| `tmpfsDevShmKb` | {'int': 3244} |
| `tmpfsOtherKb` | {'int': 3244} |
| `tmpfsRunKb` | {'int': 3244} |
| `tmpfsRunUserKb` | {'int': 3244} |
| `tmpfsTailnetKb` | {'int': 3244} |
| `tmpfsTotalUsedKb` | {'int': 3244} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3244} |
| `boundedLogPssKb` | {'int': 3244} |
| `boxNodeOtherPssKb` | {'int': 3244} |
| `boxSystemPssKb` | {'int': 3244} |
| `cookiePersistPssKb` | {'int': 3244} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3244} |
| `desktopOtherPssKb` | {'int': 3244} |
| `egressTunnelPssKb` | {'int': 3244} |
| `execDaemonPrimaryPssKb` | {'int': 3244} |
| `execDaemonWindowProcesses` | {'int': 3244} |
| `execDaemonWindowPssKb` | {'int': 3244} |
| `exitWatchPssKb` | {'int': 3244} |
| `kind` | {'str': 3244} |
| `memoryTuning` | {'bool': 3244} |
| `memoryWatchPssKb` | {'int': 3244} |
| `picomPssKb` | {'int': 3244} |
| `playwrightServerPssKb` | {'int': 3244} |
| `playwrightWorkerPssKb` | {'int': 3244} |
| `sandHostPssKb` | {'int': 3244} |
| `sessionSyncPssKb` | {'int': 3244} |
| `storeFusePssKb` | {'int': 3244} |
| `supervisorPssKb` | {'int': 3244} |
| `systemdJournaldPssKb` | {'int': 3244} |
| `systemdOtherPssKb` | {'int': 3244} |
| `trustAnchorsPssKb` | {'int': 3244} |
| `uaGovernorPssKb` | {'int': 3244} |
| `unrecognizedNodeProcesses` | {'int': 3244} |
| `unrecognizedNodePssKb` | {'int': 3244} |
| `unrecognizedOtherPssKb` | {'int': 3244} |
| `webBotAuthPssKb` | {'int': 3244} |
| `websockifyPssKb` | {'int': 3244} |
| `windowRouterPssKb` | {'int': 3244} |
| `x11vncPssKb` | {'int': 3244} |
| `xfcePanelPssKb` | {'int': 3244} |
| `xfwm4PssKb` | {'int': 3244} |
| `xvfbPssKb` | {'int': 3244} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 668} |
| `kind` | {'str': 668} |
| `source` | {'str': 668} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3244 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
