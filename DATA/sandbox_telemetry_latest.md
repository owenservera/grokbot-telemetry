# sandbox_telemetry_parse — 2026-12-29 22:50:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2181412 lines=3100
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1408 |
| `process_role_sample` | 1408 |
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
| `chromeBrowserPssKb` | {'int': 1408} |
| `chromeGpuPssKb` | {'int': 1408} |
| `chromeOtherPssKb` | {'int': 1408} |
| `chromeProcesses` | {'int': 1408} |
| `chromeProfiles` | {'int': 1408} |
| `chromeRendererMaxPssKb` | {'int': 1408} |
| `chromeRendererPssKb` | {'int': 1408} |
| `chromeRenderers` | {'int': 1408} |
| `chromeTabs` | {'int': 1408} |
| `chromeTabsProbedProfiles` | {'int': 1408} |
| `chromeUtilityPssKb` | {'int': 1408} |
| `desktopPssKb` | {'int': 1408} |
| `hostPssKb` | {'int': 1408} |
| `initMode` | {'str': 1408} |
| `kind` | {'str': 1408} |
| `memAvailableKb` | {'int': 1408} |
| `memTotalKb` | {'int': 1408} |
| `memoryTuning` | {'bool': 1408} |
| `otherPssKb` | {'int': 1408} |
| `processes` | {'int': 1408} |
| `pssFallbackProcesses` | {'int': 1408} |
| `pssShmemKb` | {'int': 1408} |
| `shmemKb` | {'int': 1408} |
| `systemdProcesses` | {'int': 1408} |
| `systemdPssKb` | {'int': 1408} |
| `tmpfsDevShmKb` | {'int': 1408} |
| `tmpfsOtherKb` | {'int': 1408} |
| `tmpfsRunKb` | {'int': 1408} |
| `tmpfsRunUserKb` | {'int': 1408} |
| `tmpfsTailnetKb` | {'int': 1408} |
| `tmpfsTotalUsedKb` | {'int': 1408} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1408} |
| `boundedLogPssKb` | {'int': 1408} |
| `boxNodeOtherPssKb` | {'int': 1408} |
| `boxSystemPssKb` | {'int': 1408} |
| `cookiePersistPssKb` | {'int': 1408} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1408} |
| `desktopOtherPssKb` | {'int': 1408} |
| `egressTunnelPssKb` | {'int': 1408} |
| `execDaemonPrimaryPssKb` | {'int': 1408} |
| `execDaemonWindowProcesses` | {'int': 1408} |
| `execDaemonWindowPssKb` | {'int': 1408} |
| `exitWatchPssKb` | {'int': 1408} |
| `kind` | {'str': 1408} |
| `memoryTuning` | {'bool': 1408} |
| `memoryWatchPssKb` | {'int': 1408} |
| `picomPssKb` | {'int': 1408} |
| `playwrightServerPssKb` | {'int': 1408} |
| `playwrightWorkerPssKb` | {'int': 1408} |
| `sandHostPssKb` | {'int': 1408} |
| `sessionSyncPssKb` | {'int': 1408} |
| `storeFusePssKb` | {'int': 1408} |
| `supervisorPssKb` | {'int': 1408} |
| `systemdJournaldPssKb` | {'int': 1408} |
| `systemdOtherPssKb` | {'int': 1408} |
| `trustAnchorsPssKb` | {'int': 1408} |
| `uaGovernorPssKb` | {'int': 1408} |
| `unrecognizedNodeProcesses` | {'int': 1408} |
| `unrecognizedNodePssKb` | {'int': 1408} |
| `unrecognizedOtherPssKb` | {'int': 1408} |
| `webBotAuthPssKb` | {'int': 1408} |
| `websockifyPssKb` | {'int': 1408} |
| `windowRouterPssKb` | {'int': 1408} |
| `x11vncPssKb` | {'int': 1408} |
| `xfcePanelPssKb` | {'int': 1408} |
| `xfwm4PssKb` | {'int': 1408} |
| `xvfbPssKb` | {'int': 1408} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 276} |
| `kind` | {'str': 276} |
| `source` | {'str': 276} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1408 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
