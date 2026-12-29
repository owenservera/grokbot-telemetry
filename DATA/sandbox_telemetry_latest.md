# sandbox_telemetry_parse — 2026-12-29 22:55:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2189077 lines=3110
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1413 |
| `process_role_sample` | 1413 |
| `store_fuse_start` | 276 |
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
| `chromeBrowserPssKb` | {'int': 1413} |
| `chromeGpuPssKb` | {'int': 1413} |
| `chromeOtherPssKb` | {'int': 1413} |
| `chromeProcesses` | {'int': 1413} |
| `chromeProfiles` | {'int': 1413} |
| `chromeRendererMaxPssKb` | {'int': 1413} |
| `chromeRendererPssKb` | {'int': 1413} |
| `chromeRenderers` | {'int': 1413} |
| `chromeTabs` | {'int': 1413} |
| `chromeTabsProbedProfiles` | {'int': 1413} |
| `chromeUtilityPssKb` | {'int': 1413} |
| `desktopPssKb` | {'int': 1413} |
| `hostPssKb` | {'int': 1413} |
| `initMode` | {'str': 1413} |
| `kind` | {'str': 1413} |
| `memAvailableKb` | {'int': 1413} |
| `memTotalKb` | {'int': 1413} |
| `memoryTuning` | {'bool': 1413} |
| `otherPssKb` | {'int': 1413} |
| `processes` | {'int': 1413} |
| `pssFallbackProcesses` | {'int': 1413} |
| `pssShmemKb` | {'int': 1413} |
| `shmemKb` | {'int': 1413} |
| `systemdProcesses` | {'int': 1413} |
| `systemdPssKb` | {'int': 1413} |
| `tmpfsDevShmKb` | {'int': 1413} |
| `tmpfsOtherKb` | {'int': 1413} |
| `tmpfsRunKb` | {'int': 1413} |
| `tmpfsRunUserKb` | {'int': 1413} |
| `tmpfsTailnetKb` | {'int': 1413} |
| `tmpfsTotalUsedKb` | {'int': 1413} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1413} |
| `boundedLogPssKb` | {'int': 1413} |
| `boxNodeOtherPssKb` | {'int': 1413} |
| `boxSystemPssKb` | {'int': 1413} |
| `cookiePersistPssKb` | {'int': 1413} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1413} |
| `desktopOtherPssKb` | {'int': 1413} |
| `egressTunnelPssKb` | {'int': 1413} |
| `execDaemonPrimaryPssKb` | {'int': 1413} |
| `execDaemonWindowProcesses` | {'int': 1413} |
| `execDaemonWindowPssKb` | {'int': 1413} |
| `exitWatchPssKb` | {'int': 1413} |
| `kind` | {'str': 1413} |
| `memoryTuning` | {'bool': 1413} |
| `memoryWatchPssKb` | {'int': 1413} |
| `picomPssKb` | {'int': 1413} |
| `playwrightServerPssKb` | {'int': 1413} |
| `playwrightWorkerPssKb` | {'int': 1413} |
| `sandHostPssKb` | {'int': 1413} |
| `sessionSyncPssKb` | {'int': 1413} |
| `storeFusePssKb` | {'int': 1413} |
| `supervisorPssKb` | {'int': 1413} |
| `systemdJournaldPssKb` | {'int': 1413} |
| `systemdOtherPssKb` | {'int': 1413} |
| `trustAnchorsPssKb` | {'int': 1413} |
| `uaGovernorPssKb` | {'int': 1413} |
| `unrecognizedNodeProcesses` | {'int': 1413} |
| `unrecognizedNodePssKb` | {'int': 1413} |
| `unrecognizedOtherPssKb` | {'int': 1413} |
| `webBotAuthPssKb` | {'int': 1413} |
| `websockifyPssKb` | {'int': 1413} |
| `windowRouterPssKb` | {'int': 1413} |
| `x11vncPssKb` | {'int': 1413} |
| `xfcePanelPssKb` | {'int': 1413} |
| `xfwm4PssKb` | {'int': 1413} |
| `xvfbPssKb` | {'int': 1413} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 276} |
| `kind` | {'str': 276} |
| `source` | {'str': 276} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1413 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
