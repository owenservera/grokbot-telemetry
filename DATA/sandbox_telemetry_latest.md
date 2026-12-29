# sandbox_telemetry_parse — 2026-12-29 01:01:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=735191 lines=1052
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 474 |
| `process_role_sample` | 474 |
| `store_fuse_start` | 96 |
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
| `chromeBrowserPssKb` | {'int': 474} |
| `chromeGpuPssKb` | {'int': 474} |
| `chromeOtherPssKb` | {'int': 474} |
| `chromeProcesses` | {'int': 474} |
| `chromeProfiles` | {'int': 474} |
| `chromeRendererMaxPssKb` | {'int': 474} |
| `chromeRendererPssKb` | {'int': 474} |
| `chromeRenderers` | {'int': 474} |
| `chromeTabs` | {'int': 474} |
| `chromeTabsProbedProfiles` | {'int': 474} |
| `chromeUtilityPssKb` | {'int': 474} |
| `desktopPssKb` | {'int': 474} |
| `hostPssKb` | {'int': 474} |
| `initMode` | {'str': 474} |
| `kind` | {'str': 474} |
| `memAvailableKb` | {'int': 474} |
| `memTotalKb` | {'int': 474} |
| `memoryTuning` | {'bool': 474} |
| `otherPssKb` | {'int': 474} |
| `processes` | {'int': 474} |
| `pssFallbackProcesses` | {'int': 474} |
| `pssShmemKb` | {'int': 474} |
| `shmemKb` | {'int': 474} |
| `systemdProcesses` | {'int': 474} |
| `systemdPssKb` | {'int': 474} |
| `tmpfsDevShmKb` | {'int': 474} |
| `tmpfsOtherKb` | {'int': 474} |
| `tmpfsRunKb` | {'int': 474} |
| `tmpfsRunUserKb` | {'int': 474} |
| `tmpfsTailnetKb` | {'int': 474} |
| `tmpfsTotalUsedKb` | {'int': 474} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 474} |
| `boundedLogPssKb` | {'int': 474} |
| `boxNodeOtherPssKb` | {'int': 474} |
| `boxSystemPssKb` | {'int': 474} |
| `cookiePersistPssKb` | {'int': 474} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 474} |
| `desktopOtherPssKb` | {'int': 474} |
| `egressTunnelPssKb` | {'int': 474} |
| `execDaemonPrimaryPssKb` | {'int': 474} |
| `execDaemonWindowProcesses` | {'int': 474} |
| `execDaemonWindowPssKb` | {'int': 474} |
| `exitWatchPssKb` | {'int': 474} |
| `kind` | {'str': 474} |
| `memoryTuning` | {'bool': 474} |
| `memoryWatchPssKb` | {'int': 474} |
| `picomPssKb` | {'int': 474} |
| `playwrightServerPssKb` | {'int': 474} |
| `playwrightWorkerPssKb` | {'int': 474} |
| `sandHostPssKb` | {'int': 474} |
| `sessionSyncPssKb` | {'int': 474} |
| `storeFusePssKb` | {'int': 474} |
| `supervisorPssKb` | {'int': 474} |
| `systemdJournaldPssKb` | {'int': 474} |
| `systemdOtherPssKb` | {'int': 474} |
| `trustAnchorsPssKb` | {'int': 474} |
| `uaGovernorPssKb` | {'int': 474} |
| `unrecognizedNodeProcesses` | {'int': 474} |
| `unrecognizedNodePssKb` | {'int': 474} |
| `unrecognizedOtherPssKb` | {'int': 474} |
| `webBotAuthPssKb` | {'int': 474} |
| `websockifyPssKb` | {'int': 474} |
| `windowRouterPssKb` | {'int': 474} |
| `x11vncPssKb` | {'int': 474} |
| `xfcePanelPssKb` | {'int': 474} |
| `xfwm4PssKb` | {'int': 474} |
| `xvfbPssKb` | {'int': 474} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 96} |
| `kind` | {'str': 96} |
| `source` | {'str': 96} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=474 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
