# sandbox_telemetry_parse — 2026-12-30 04:47:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2567316 lines=3649
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1657 |
| `process_role_sample` | 1657 |
| `store_fuse_start` | 327 |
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
| `chromeBrowserPssKb` | {'int': 1657} |
| `chromeGpuPssKb` | {'int': 1657} |
| `chromeOtherPssKb` | {'int': 1657} |
| `chromeProcesses` | {'int': 1657} |
| `chromeProfiles` | {'int': 1657} |
| `chromeRendererMaxPssKb` | {'int': 1657} |
| `chromeRendererPssKb` | {'int': 1657} |
| `chromeRenderers` | {'int': 1657} |
| `chromeTabs` | {'int': 1657} |
| `chromeTabsProbedProfiles` | {'int': 1657} |
| `chromeUtilityPssKb` | {'int': 1657} |
| `desktopPssKb` | {'int': 1657} |
| `hostPssKb` | {'int': 1657} |
| `initMode` | {'str': 1657} |
| `kind` | {'str': 1657} |
| `memAvailableKb` | {'int': 1657} |
| `memTotalKb` | {'int': 1657} |
| `memoryTuning` | {'bool': 1657} |
| `otherPssKb` | {'int': 1657} |
| `processes` | {'int': 1657} |
| `pssFallbackProcesses` | {'int': 1657} |
| `pssShmemKb` | {'int': 1657} |
| `shmemKb` | {'int': 1657} |
| `systemdProcesses` | {'int': 1657} |
| `systemdPssKb` | {'int': 1657} |
| `tmpfsDevShmKb` | {'int': 1657} |
| `tmpfsOtherKb` | {'int': 1657} |
| `tmpfsRunKb` | {'int': 1657} |
| `tmpfsRunUserKb` | {'int': 1657} |
| `tmpfsTailnetKb` | {'int': 1657} |
| `tmpfsTotalUsedKb` | {'int': 1657} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1657} |
| `boundedLogPssKb` | {'int': 1657} |
| `boxNodeOtherPssKb` | {'int': 1657} |
| `boxSystemPssKb` | {'int': 1657} |
| `cookiePersistPssKb` | {'int': 1657} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1657} |
| `desktopOtherPssKb` | {'int': 1657} |
| `egressTunnelPssKb` | {'int': 1657} |
| `execDaemonPrimaryPssKb` | {'int': 1657} |
| `execDaemonWindowProcesses` | {'int': 1657} |
| `execDaemonWindowPssKb` | {'int': 1657} |
| `exitWatchPssKb` | {'int': 1657} |
| `kind` | {'str': 1657} |
| `memoryTuning` | {'bool': 1657} |
| `memoryWatchPssKb` | {'int': 1657} |
| `picomPssKb` | {'int': 1657} |
| `playwrightServerPssKb` | {'int': 1657} |
| `playwrightWorkerPssKb` | {'int': 1657} |
| `sandHostPssKb` | {'int': 1657} |
| `sessionSyncPssKb` | {'int': 1657} |
| `storeFusePssKb` | {'int': 1657} |
| `supervisorPssKb` | {'int': 1657} |
| `systemdJournaldPssKb` | {'int': 1657} |
| `systemdOtherPssKb` | {'int': 1657} |
| `trustAnchorsPssKb` | {'int': 1657} |
| `uaGovernorPssKb` | {'int': 1657} |
| `unrecognizedNodeProcesses` | {'int': 1657} |
| `unrecognizedNodePssKb` | {'int': 1657} |
| `unrecognizedOtherPssKb` | {'int': 1657} |
| `webBotAuthPssKb` | {'int': 1657} |
| `websockifyPssKb` | {'int': 1657} |
| `windowRouterPssKb` | {'int': 1657} |
| `x11vncPssKb` | {'int': 1657} |
| `xfcePanelPssKb` | {'int': 1657} |
| `xfwm4PssKb` | {'int': 1657} |
| `xvfbPssKb` | {'int': 1657} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 327} |
| `kind` | {'str': 327} |
| `source` | {'str': 327} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1657 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
