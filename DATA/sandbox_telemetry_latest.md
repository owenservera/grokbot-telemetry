# sandbox_telemetry_parse — 2026-12-31 08:46:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4403973 lines=6267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2842 |
| `process_role_sample` | 2842 |
| `store_fuse_start` | 571 |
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
| `chromeBrowserPssKb` | {'int': 2842} |
| `chromeGpuPssKb` | {'int': 2842} |
| `chromeOtherPssKb` | {'int': 2842} |
| `chromeProcesses` | {'int': 2842} |
| `chromeProfiles` | {'int': 2842} |
| `chromeRendererMaxPssKb` | {'int': 2842} |
| `chromeRendererPssKb` | {'int': 2842} |
| `chromeRenderers` | {'int': 2842} |
| `chromeTabs` | {'int': 2842} |
| `chromeTabsProbedProfiles` | {'int': 2842} |
| `chromeUtilityPssKb` | {'int': 2842} |
| `desktopPssKb` | {'int': 2842} |
| `hostPssKb` | {'int': 2842} |
| `initMode` | {'str': 2842} |
| `kind` | {'str': 2842} |
| `memAvailableKb` | {'int': 2842} |
| `memTotalKb` | {'int': 2842} |
| `memoryTuning` | {'bool': 2842} |
| `otherPssKb` | {'int': 2842} |
| `processes` | {'int': 2842} |
| `pssFallbackProcesses` | {'int': 2842} |
| `pssShmemKb` | {'int': 2842} |
| `shmemKb` | {'int': 2842} |
| `systemdProcesses` | {'int': 2842} |
| `systemdPssKb` | {'int': 2842} |
| `tmpfsDevShmKb` | {'int': 2842} |
| `tmpfsOtherKb` | {'int': 2842} |
| `tmpfsRunKb` | {'int': 2842} |
| `tmpfsRunUserKb` | {'int': 2842} |
| `tmpfsTailnetKb` | {'int': 2842} |
| `tmpfsTotalUsedKb` | {'int': 2842} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2842} |
| `boundedLogPssKb` | {'int': 2842} |
| `boxNodeOtherPssKb` | {'int': 2842} |
| `boxSystemPssKb` | {'int': 2842} |
| `cookiePersistPssKb` | {'int': 2842} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2842} |
| `desktopOtherPssKb` | {'int': 2842} |
| `egressTunnelPssKb` | {'int': 2842} |
| `execDaemonPrimaryPssKb` | {'int': 2842} |
| `execDaemonWindowProcesses` | {'int': 2842} |
| `execDaemonWindowPssKb` | {'int': 2842} |
| `exitWatchPssKb` | {'int': 2842} |
| `kind` | {'str': 2842} |
| `memoryTuning` | {'bool': 2842} |
| `memoryWatchPssKb` | {'int': 2842} |
| `picomPssKb` | {'int': 2842} |
| `playwrightServerPssKb` | {'int': 2842} |
| `playwrightWorkerPssKb` | {'int': 2842} |
| `sandHostPssKb` | {'int': 2842} |
| `sessionSyncPssKb` | {'int': 2842} |
| `storeFusePssKb` | {'int': 2842} |
| `supervisorPssKb` | {'int': 2842} |
| `systemdJournaldPssKb` | {'int': 2842} |
| `systemdOtherPssKb` | {'int': 2842} |
| `trustAnchorsPssKb` | {'int': 2842} |
| `uaGovernorPssKb` | {'int': 2842} |
| `unrecognizedNodeProcesses` | {'int': 2842} |
| `unrecognizedNodePssKb` | {'int': 2842} |
| `unrecognizedOtherPssKb` | {'int': 2842} |
| `webBotAuthPssKb` | {'int': 2842} |
| `websockifyPssKb` | {'int': 2842} |
| `windowRouterPssKb` | {'int': 2842} |
| `x11vncPssKb` | {'int': 2842} |
| `xfcePanelPssKb` | {'int': 2842} |
| `xfwm4PssKb` | {'int': 2842} |
| `xvfbPssKb` | {'int': 2842} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 571} |
| `kind` | {'str': 571} |
| `source` | {'str': 571} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2842 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
