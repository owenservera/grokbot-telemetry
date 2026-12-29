# sandbox_telemetry_parse — 2026-12-30 00:35:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2296072 lines=3263
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1482 |
| `process_role_sample` | 1482 |
| `store_fuse_start` | 291 |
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
| `chromeBrowserPssKb` | {'int': 1482} |
| `chromeGpuPssKb` | {'int': 1482} |
| `chromeOtherPssKb` | {'int': 1482} |
| `chromeProcesses` | {'int': 1482} |
| `chromeProfiles` | {'int': 1482} |
| `chromeRendererMaxPssKb` | {'int': 1482} |
| `chromeRendererPssKb` | {'int': 1482} |
| `chromeRenderers` | {'int': 1482} |
| `chromeTabs` | {'int': 1482} |
| `chromeTabsProbedProfiles` | {'int': 1482} |
| `chromeUtilityPssKb` | {'int': 1482} |
| `desktopPssKb` | {'int': 1482} |
| `hostPssKb` | {'int': 1482} |
| `initMode` | {'str': 1482} |
| `kind` | {'str': 1482} |
| `memAvailableKb` | {'int': 1482} |
| `memTotalKb` | {'int': 1482} |
| `memoryTuning` | {'bool': 1482} |
| `otherPssKb` | {'int': 1482} |
| `processes` | {'int': 1482} |
| `pssFallbackProcesses` | {'int': 1482} |
| `pssShmemKb` | {'int': 1482} |
| `shmemKb` | {'int': 1482} |
| `systemdProcesses` | {'int': 1482} |
| `systemdPssKb` | {'int': 1482} |
| `tmpfsDevShmKb` | {'int': 1482} |
| `tmpfsOtherKb` | {'int': 1482} |
| `tmpfsRunKb` | {'int': 1482} |
| `tmpfsRunUserKb` | {'int': 1482} |
| `tmpfsTailnetKb` | {'int': 1482} |
| `tmpfsTotalUsedKb` | {'int': 1482} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1482} |
| `boundedLogPssKb` | {'int': 1482} |
| `boxNodeOtherPssKb` | {'int': 1482} |
| `boxSystemPssKb` | {'int': 1482} |
| `cookiePersistPssKb` | {'int': 1482} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1482} |
| `desktopOtherPssKb` | {'int': 1482} |
| `egressTunnelPssKb` | {'int': 1482} |
| `execDaemonPrimaryPssKb` | {'int': 1482} |
| `execDaemonWindowProcesses` | {'int': 1482} |
| `execDaemonWindowPssKb` | {'int': 1482} |
| `exitWatchPssKb` | {'int': 1482} |
| `kind` | {'str': 1482} |
| `memoryTuning` | {'bool': 1482} |
| `memoryWatchPssKb` | {'int': 1482} |
| `picomPssKb` | {'int': 1482} |
| `playwrightServerPssKb` | {'int': 1482} |
| `playwrightWorkerPssKb` | {'int': 1482} |
| `sandHostPssKb` | {'int': 1482} |
| `sessionSyncPssKb` | {'int': 1482} |
| `storeFusePssKb` | {'int': 1482} |
| `supervisorPssKb` | {'int': 1482} |
| `systemdJournaldPssKb` | {'int': 1482} |
| `systemdOtherPssKb` | {'int': 1482} |
| `trustAnchorsPssKb` | {'int': 1482} |
| `uaGovernorPssKb` | {'int': 1482} |
| `unrecognizedNodeProcesses` | {'int': 1482} |
| `unrecognizedNodePssKb` | {'int': 1482} |
| `unrecognizedOtherPssKb` | {'int': 1482} |
| `webBotAuthPssKb` | {'int': 1482} |
| `websockifyPssKb` | {'int': 1482} |
| `windowRouterPssKb` | {'int': 1482} |
| `x11vncPssKb` | {'int': 1482} |
| `xfcePanelPssKb` | {'int': 1482} |
| `xfwm4PssKb` | {'int': 1482} |
| `xvfbPssKb` | {'int': 1482} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 291} |
| `kind` | {'str': 291} |
| `source` | {'str': 291} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1482 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
