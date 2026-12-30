# sandbox_telemetry_parse — 2026-12-30 04:59:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2582810 lines=3671
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1667 |
| `process_role_sample` | 1667 |
| `store_fuse_start` | 329 |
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
| `chromeBrowserPssKb` | {'int': 1667} |
| `chromeGpuPssKb` | {'int': 1667} |
| `chromeOtherPssKb` | {'int': 1667} |
| `chromeProcesses` | {'int': 1667} |
| `chromeProfiles` | {'int': 1667} |
| `chromeRendererMaxPssKb` | {'int': 1667} |
| `chromeRendererPssKb` | {'int': 1667} |
| `chromeRenderers` | {'int': 1667} |
| `chromeTabs` | {'int': 1667} |
| `chromeTabsProbedProfiles` | {'int': 1667} |
| `chromeUtilityPssKb` | {'int': 1667} |
| `desktopPssKb` | {'int': 1667} |
| `hostPssKb` | {'int': 1667} |
| `initMode` | {'str': 1667} |
| `kind` | {'str': 1667} |
| `memAvailableKb` | {'int': 1667} |
| `memTotalKb` | {'int': 1667} |
| `memoryTuning` | {'bool': 1667} |
| `otherPssKb` | {'int': 1667} |
| `processes` | {'int': 1667} |
| `pssFallbackProcesses` | {'int': 1667} |
| `pssShmemKb` | {'int': 1667} |
| `shmemKb` | {'int': 1667} |
| `systemdProcesses` | {'int': 1667} |
| `systemdPssKb` | {'int': 1667} |
| `tmpfsDevShmKb` | {'int': 1667} |
| `tmpfsOtherKb` | {'int': 1667} |
| `tmpfsRunKb` | {'int': 1667} |
| `tmpfsRunUserKb` | {'int': 1667} |
| `tmpfsTailnetKb` | {'int': 1667} |
| `tmpfsTotalUsedKb` | {'int': 1667} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1667} |
| `boundedLogPssKb` | {'int': 1667} |
| `boxNodeOtherPssKb` | {'int': 1667} |
| `boxSystemPssKb` | {'int': 1667} |
| `cookiePersistPssKb` | {'int': 1667} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1667} |
| `desktopOtherPssKb` | {'int': 1667} |
| `egressTunnelPssKb` | {'int': 1667} |
| `execDaemonPrimaryPssKb` | {'int': 1667} |
| `execDaemonWindowProcesses` | {'int': 1667} |
| `execDaemonWindowPssKb` | {'int': 1667} |
| `exitWatchPssKb` | {'int': 1667} |
| `kind` | {'str': 1667} |
| `memoryTuning` | {'bool': 1667} |
| `memoryWatchPssKb` | {'int': 1667} |
| `picomPssKb` | {'int': 1667} |
| `playwrightServerPssKb` | {'int': 1667} |
| `playwrightWorkerPssKb` | {'int': 1667} |
| `sandHostPssKb` | {'int': 1667} |
| `sessionSyncPssKb` | {'int': 1667} |
| `storeFusePssKb` | {'int': 1667} |
| `supervisorPssKb` | {'int': 1667} |
| `systemdJournaldPssKb` | {'int': 1667} |
| `systemdOtherPssKb` | {'int': 1667} |
| `trustAnchorsPssKb` | {'int': 1667} |
| `uaGovernorPssKb` | {'int': 1667} |
| `unrecognizedNodeProcesses` | {'int': 1667} |
| `unrecognizedNodePssKb` | {'int': 1667} |
| `unrecognizedOtherPssKb` | {'int': 1667} |
| `webBotAuthPssKb` | {'int': 1667} |
| `websockifyPssKb` | {'int': 1667} |
| `windowRouterPssKb` | {'int': 1667} |
| `x11vncPssKb` | {'int': 1667} |
| `xfcePanelPssKb` | {'int': 1667} |
| `xfwm4PssKb` | {'int': 1667} |
| `xvfbPssKb` | {'int': 1667} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 329} |
| `kind` | {'str': 329} |
| `source` | {'str': 329} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1667 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
