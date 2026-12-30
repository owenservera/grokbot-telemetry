# sandbox_telemetry_parse — 2026-12-30 06:35:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2712060 lines=3845
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1751 |
| `process_role_sample` | 1751 |
| `store_fuse_start` | 335 |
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
| `chromeBrowserPssKb` | {'int': 1751} |
| `chromeGpuPssKb` | {'int': 1751} |
| `chromeOtherPssKb` | {'int': 1751} |
| `chromeProcesses` | {'int': 1751} |
| `chromeProfiles` | {'int': 1751} |
| `chromeRendererMaxPssKb` | {'int': 1751} |
| `chromeRendererPssKb` | {'int': 1751} |
| `chromeRenderers` | {'int': 1751} |
| `chromeTabs` | {'int': 1751} |
| `chromeTabsProbedProfiles` | {'int': 1751} |
| `chromeUtilityPssKb` | {'int': 1751} |
| `desktopPssKb` | {'int': 1751} |
| `hostPssKb` | {'int': 1751} |
| `initMode` | {'str': 1751} |
| `kind` | {'str': 1751} |
| `memAvailableKb` | {'int': 1751} |
| `memTotalKb` | {'int': 1751} |
| `memoryTuning` | {'bool': 1751} |
| `otherPssKb` | {'int': 1751} |
| `processes` | {'int': 1751} |
| `pssFallbackProcesses` | {'int': 1751} |
| `pssShmemKb` | {'int': 1751} |
| `shmemKb` | {'int': 1751} |
| `systemdProcesses` | {'int': 1751} |
| `systemdPssKb` | {'int': 1751} |
| `tmpfsDevShmKb` | {'int': 1751} |
| `tmpfsOtherKb` | {'int': 1751} |
| `tmpfsRunKb` | {'int': 1751} |
| `tmpfsRunUserKb` | {'int': 1751} |
| `tmpfsTailnetKb` | {'int': 1751} |
| `tmpfsTotalUsedKb` | {'int': 1751} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1751} |
| `boundedLogPssKb` | {'int': 1751} |
| `boxNodeOtherPssKb` | {'int': 1751} |
| `boxSystemPssKb` | {'int': 1751} |
| `cookiePersistPssKb` | {'int': 1751} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1751} |
| `desktopOtherPssKb` | {'int': 1751} |
| `egressTunnelPssKb` | {'int': 1751} |
| `execDaemonPrimaryPssKb` | {'int': 1751} |
| `execDaemonWindowProcesses` | {'int': 1751} |
| `execDaemonWindowPssKb` | {'int': 1751} |
| `exitWatchPssKb` | {'int': 1751} |
| `kind` | {'str': 1751} |
| `memoryTuning` | {'bool': 1751} |
| `memoryWatchPssKb` | {'int': 1751} |
| `picomPssKb` | {'int': 1751} |
| `playwrightServerPssKb` | {'int': 1751} |
| `playwrightWorkerPssKb` | {'int': 1751} |
| `sandHostPssKb` | {'int': 1751} |
| `sessionSyncPssKb` | {'int': 1751} |
| `storeFusePssKb` | {'int': 1751} |
| `supervisorPssKb` | {'int': 1751} |
| `systemdJournaldPssKb` | {'int': 1751} |
| `systemdOtherPssKb` | {'int': 1751} |
| `trustAnchorsPssKb` | {'int': 1751} |
| `uaGovernorPssKb` | {'int': 1751} |
| `unrecognizedNodeProcesses` | {'int': 1751} |
| `unrecognizedNodePssKb` | {'int': 1751} |
| `unrecognizedOtherPssKb` | {'int': 1751} |
| `webBotAuthPssKb` | {'int': 1751} |
| `websockifyPssKb` | {'int': 1751} |
| `windowRouterPssKb` | {'int': 1751} |
| `x11vncPssKb` | {'int': 1751} |
| `xfcePanelPssKb` | {'int': 1751} |
| `xfwm4PssKb` | {'int': 1751} |
| `xvfbPssKb` | {'int': 1751} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 335} |
| `kind` | {'str': 335} |
| `source` | {'str': 335} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1751 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
