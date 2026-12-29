# sandbox_telemetry_parse — 2026-12-29 05:32:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1034335 lines=1478
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 667 |
| `process_role_sample` | 667 |
| `store_fuse_start` | 136 |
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
| `chromeBrowserPssKb` | {'int': 667} |
| `chromeGpuPssKb` | {'int': 667} |
| `chromeOtherPssKb` | {'int': 667} |
| `chromeProcesses` | {'int': 667} |
| `chromeProfiles` | {'int': 667} |
| `chromeRendererMaxPssKb` | {'int': 667} |
| `chromeRendererPssKb` | {'int': 667} |
| `chromeRenderers` | {'int': 667} |
| `chromeTabs` | {'int': 667} |
| `chromeTabsProbedProfiles` | {'int': 667} |
| `chromeUtilityPssKb` | {'int': 667} |
| `desktopPssKb` | {'int': 667} |
| `hostPssKb` | {'int': 667} |
| `initMode` | {'str': 667} |
| `kind` | {'str': 667} |
| `memAvailableKb` | {'int': 667} |
| `memTotalKb` | {'int': 667} |
| `memoryTuning` | {'bool': 667} |
| `otherPssKb` | {'int': 667} |
| `processes` | {'int': 667} |
| `pssFallbackProcesses` | {'int': 667} |
| `pssShmemKb` | {'int': 667} |
| `shmemKb` | {'int': 667} |
| `systemdProcesses` | {'int': 667} |
| `systemdPssKb` | {'int': 667} |
| `tmpfsDevShmKb` | {'int': 667} |
| `tmpfsOtherKb` | {'int': 667} |
| `tmpfsRunKb` | {'int': 667} |
| `tmpfsRunUserKb` | {'int': 667} |
| `tmpfsTailnetKb` | {'int': 667} |
| `tmpfsTotalUsedKb` | {'int': 667} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 667} |
| `boundedLogPssKb` | {'int': 667} |
| `boxNodeOtherPssKb` | {'int': 667} |
| `boxSystemPssKb` | {'int': 667} |
| `cookiePersistPssKb` | {'int': 667} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 667} |
| `desktopOtherPssKb` | {'int': 667} |
| `egressTunnelPssKb` | {'int': 667} |
| `execDaemonPrimaryPssKb` | {'int': 667} |
| `execDaemonWindowProcesses` | {'int': 667} |
| `execDaemonWindowPssKb` | {'int': 667} |
| `exitWatchPssKb` | {'int': 667} |
| `kind` | {'str': 667} |
| `memoryTuning` | {'bool': 667} |
| `memoryWatchPssKb` | {'int': 667} |
| `picomPssKb` | {'int': 667} |
| `playwrightServerPssKb` | {'int': 667} |
| `playwrightWorkerPssKb` | {'int': 667} |
| `sandHostPssKb` | {'int': 667} |
| `sessionSyncPssKb` | {'int': 667} |
| `storeFusePssKb` | {'int': 667} |
| `supervisorPssKb` | {'int': 667} |
| `systemdJournaldPssKb` | {'int': 667} |
| `systemdOtherPssKb` | {'int': 667} |
| `trustAnchorsPssKb` | {'int': 667} |
| `uaGovernorPssKb` | {'int': 667} |
| `unrecognizedNodeProcesses` | {'int': 667} |
| `unrecognizedNodePssKb` | {'int': 667} |
| `unrecognizedOtherPssKb` | {'int': 667} |
| `webBotAuthPssKb` | {'int': 667} |
| `websockifyPssKb` | {'int': 667} |
| `windowRouterPssKb` | {'int': 667} |
| `x11vncPssKb` | {'int': 667} |
| `xfcePanelPssKb` | {'int': 667} |
| `xfwm4PssKb` | {'int': 667} |
| `xvfbPssKb` | {'int': 667} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 136} |
| `kind` | {'str': 136} |
| `source` | {'str': 136} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=667 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
