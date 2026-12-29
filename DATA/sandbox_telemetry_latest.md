# sandbox_telemetry_parse — 2026-12-29 19:12:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1935260 lines=2753
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1249 |
| `process_role_sample` | 1249 |
| `store_fuse_start` | 247 |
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
| `chromeBrowserPssKb` | {'int': 1249} |
| `chromeGpuPssKb` | {'int': 1249} |
| `chromeOtherPssKb` | {'int': 1249} |
| `chromeProcesses` | {'int': 1249} |
| `chromeProfiles` | {'int': 1249} |
| `chromeRendererMaxPssKb` | {'int': 1249} |
| `chromeRendererPssKb` | {'int': 1249} |
| `chromeRenderers` | {'int': 1249} |
| `chromeTabs` | {'int': 1249} |
| `chromeTabsProbedProfiles` | {'int': 1249} |
| `chromeUtilityPssKb` | {'int': 1249} |
| `desktopPssKb` | {'int': 1249} |
| `hostPssKb` | {'int': 1249} |
| `initMode` | {'str': 1249} |
| `kind` | {'str': 1249} |
| `memAvailableKb` | {'int': 1249} |
| `memTotalKb` | {'int': 1249} |
| `memoryTuning` | {'bool': 1249} |
| `otherPssKb` | {'int': 1249} |
| `processes` | {'int': 1249} |
| `pssFallbackProcesses` | {'int': 1249} |
| `pssShmemKb` | {'int': 1249} |
| `shmemKb` | {'int': 1249} |
| `systemdProcesses` | {'int': 1249} |
| `systemdPssKb` | {'int': 1249} |
| `tmpfsDevShmKb` | {'int': 1249} |
| `tmpfsOtherKb` | {'int': 1249} |
| `tmpfsRunKb` | {'int': 1249} |
| `tmpfsRunUserKb` | {'int': 1249} |
| `tmpfsTailnetKb` | {'int': 1249} |
| `tmpfsTotalUsedKb` | {'int': 1249} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1249} |
| `boundedLogPssKb` | {'int': 1249} |
| `boxNodeOtherPssKb` | {'int': 1249} |
| `boxSystemPssKb` | {'int': 1249} |
| `cookiePersistPssKb` | {'int': 1249} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1249} |
| `desktopOtherPssKb` | {'int': 1249} |
| `egressTunnelPssKb` | {'int': 1249} |
| `execDaemonPrimaryPssKb` | {'int': 1249} |
| `execDaemonWindowProcesses` | {'int': 1249} |
| `execDaemonWindowPssKb` | {'int': 1249} |
| `exitWatchPssKb` | {'int': 1249} |
| `kind` | {'str': 1249} |
| `memoryTuning` | {'bool': 1249} |
| `memoryWatchPssKb` | {'int': 1249} |
| `picomPssKb` | {'int': 1249} |
| `playwrightServerPssKb` | {'int': 1249} |
| `playwrightWorkerPssKb` | {'int': 1249} |
| `sandHostPssKb` | {'int': 1249} |
| `sessionSyncPssKb` | {'int': 1249} |
| `storeFusePssKb` | {'int': 1249} |
| `supervisorPssKb` | {'int': 1249} |
| `systemdJournaldPssKb` | {'int': 1249} |
| `systemdOtherPssKb` | {'int': 1249} |
| `trustAnchorsPssKb` | {'int': 1249} |
| `uaGovernorPssKb` | {'int': 1249} |
| `unrecognizedNodeProcesses` | {'int': 1249} |
| `unrecognizedNodePssKb` | {'int': 1249} |
| `unrecognizedOtherPssKb` | {'int': 1249} |
| `webBotAuthPssKb` | {'int': 1249} |
| `websockifyPssKb` | {'int': 1249} |
| `windowRouterPssKb` | {'int': 1249} |
| `x11vncPssKb` | {'int': 1249} |
| `xfcePanelPssKb` | {'int': 1249} |
| `xfwm4PssKb` | {'int': 1249} |
| `xvfbPssKb` | {'int': 1249} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 247} |
| `kind` | {'str': 247} |
| `source` | {'str': 247} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1249 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
