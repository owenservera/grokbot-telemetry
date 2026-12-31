# sandbox_telemetry_parse — 2026-12-31 17:58:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5001430 lines=7128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3227 |
| `process_role_sample` | 3227 |
| `store_fuse_start` | 662 |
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
| `chromeBrowserPssKb` | {'int': 3227} |
| `chromeGpuPssKb` | {'int': 3227} |
| `chromeOtherPssKb` | {'int': 3227} |
| `chromeProcesses` | {'int': 3227} |
| `chromeProfiles` | {'int': 3227} |
| `chromeRendererMaxPssKb` | {'int': 3227} |
| `chromeRendererPssKb` | {'int': 3227} |
| `chromeRenderers` | {'int': 3227} |
| `chromeTabs` | {'int': 3227} |
| `chromeTabsProbedProfiles` | {'int': 3227} |
| `chromeUtilityPssKb` | {'int': 3227} |
| `desktopPssKb` | {'int': 3227} |
| `hostPssKb` | {'int': 3227} |
| `initMode` | {'str': 3227} |
| `kind` | {'str': 3227} |
| `memAvailableKb` | {'int': 3227} |
| `memTotalKb` | {'int': 3227} |
| `memoryTuning` | {'bool': 3227} |
| `otherPssKb` | {'int': 3227} |
| `processes` | {'int': 3227} |
| `pssFallbackProcesses` | {'int': 3227} |
| `pssShmemKb` | {'int': 3227} |
| `shmemKb` | {'int': 3227} |
| `systemdProcesses` | {'int': 3227} |
| `systemdPssKb` | {'int': 3227} |
| `tmpfsDevShmKb` | {'int': 3227} |
| `tmpfsOtherKb` | {'int': 3227} |
| `tmpfsRunKb` | {'int': 3227} |
| `tmpfsRunUserKb` | {'int': 3227} |
| `tmpfsTailnetKb` | {'int': 3227} |
| `tmpfsTotalUsedKb` | {'int': 3227} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3227} |
| `boundedLogPssKb` | {'int': 3227} |
| `boxNodeOtherPssKb` | {'int': 3227} |
| `boxSystemPssKb` | {'int': 3227} |
| `cookiePersistPssKb` | {'int': 3227} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3227} |
| `desktopOtherPssKb` | {'int': 3227} |
| `egressTunnelPssKb` | {'int': 3227} |
| `execDaemonPrimaryPssKb` | {'int': 3227} |
| `execDaemonWindowProcesses` | {'int': 3227} |
| `execDaemonWindowPssKb` | {'int': 3227} |
| `exitWatchPssKb` | {'int': 3227} |
| `kind` | {'str': 3227} |
| `memoryTuning` | {'bool': 3227} |
| `memoryWatchPssKb` | {'int': 3227} |
| `picomPssKb` | {'int': 3227} |
| `playwrightServerPssKb` | {'int': 3227} |
| `playwrightWorkerPssKb` | {'int': 3227} |
| `sandHostPssKb` | {'int': 3227} |
| `sessionSyncPssKb` | {'int': 3227} |
| `storeFusePssKb` | {'int': 3227} |
| `supervisorPssKb` | {'int': 3227} |
| `systemdJournaldPssKb` | {'int': 3227} |
| `systemdOtherPssKb` | {'int': 3227} |
| `trustAnchorsPssKb` | {'int': 3227} |
| `uaGovernorPssKb` | {'int': 3227} |
| `unrecognizedNodeProcesses` | {'int': 3227} |
| `unrecognizedNodePssKb` | {'int': 3227} |
| `unrecognizedOtherPssKb` | {'int': 3227} |
| `webBotAuthPssKb` | {'int': 3227} |
| `websockifyPssKb` | {'int': 3227} |
| `windowRouterPssKb` | {'int': 3227} |
| `x11vncPssKb` | {'int': 3227} |
| `xfcePanelPssKb` | {'int': 3227} |
| `xfwm4PssKb` | {'int': 3227} |
| `xvfbPssKb` | {'int': 3227} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 662} |
| `kind` | {'str': 662} |
| `source` | {'str': 662} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3227 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
