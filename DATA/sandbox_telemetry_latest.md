# sandbox_telemetry_parse — 2026-12-29 22:36:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2166008 lines=3079
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1398 |
| `process_role_sample` | 1398 |
| `store_fuse_start` | 275 |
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
| `chromeBrowserPssKb` | {'int': 1398} |
| `chromeGpuPssKb` | {'int': 1398} |
| `chromeOtherPssKb` | {'int': 1398} |
| `chromeProcesses` | {'int': 1398} |
| `chromeProfiles` | {'int': 1398} |
| `chromeRendererMaxPssKb` | {'int': 1398} |
| `chromeRendererPssKb` | {'int': 1398} |
| `chromeRenderers` | {'int': 1398} |
| `chromeTabs` | {'int': 1398} |
| `chromeTabsProbedProfiles` | {'int': 1398} |
| `chromeUtilityPssKb` | {'int': 1398} |
| `desktopPssKb` | {'int': 1398} |
| `hostPssKb` | {'int': 1398} |
| `initMode` | {'str': 1398} |
| `kind` | {'str': 1398} |
| `memAvailableKb` | {'int': 1398} |
| `memTotalKb` | {'int': 1398} |
| `memoryTuning` | {'bool': 1398} |
| `otherPssKb` | {'int': 1398} |
| `processes` | {'int': 1398} |
| `pssFallbackProcesses` | {'int': 1398} |
| `pssShmemKb` | {'int': 1398} |
| `shmemKb` | {'int': 1398} |
| `systemdProcesses` | {'int': 1398} |
| `systemdPssKb` | {'int': 1398} |
| `tmpfsDevShmKb` | {'int': 1398} |
| `tmpfsOtherKb` | {'int': 1398} |
| `tmpfsRunKb` | {'int': 1398} |
| `tmpfsRunUserKb` | {'int': 1398} |
| `tmpfsTailnetKb` | {'int': 1398} |
| `tmpfsTotalUsedKb` | {'int': 1398} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1398} |
| `boundedLogPssKb` | {'int': 1398} |
| `boxNodeOtherPssKb` | {'int': 1398} |
| `boxSystemPssKb` | {'int': 1398} |
| `cookiePersistPssKb` | {'int': 1398} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1398} |
| `desktopOtherPssKb` | {'int': 1398} |
| `egressTunnelPssKb` | {'int': 1398} |
| `execDaemonPrimaryPssKb` | {'int': 1398} |
| `execDaemonWindowProcesses` | {'int': 1398} |
| `execDaemonWindowPssKb` | {'int': 1398} |
| `exitWatchPssKb` | {'int': 1398} |
| `kind` | {'str': 1398} |
| `memoryTuning` | {'bool': 1398} |
| `memoryWatchPssKb` | {'int': 1398} |
| `picomPssKb` | {'int': 1398} |
| `playwrightServerPssKb` | {'int': 1398} |
| `playwrightWorkerPssKb` | {'int': 1398} |
| `sandHostPssKb` | {'int': 1398} |
| `sessionSyncPssKb` | {'int': 1398} |
| `storeFusePssKb` | {'int': 1398} |
| `supervisorPssKb` | {'int': 1398} |
| `systemdJournaldPssKb` | {'int': 1398} |
| `systemdOtherPssKb` | {'int': 1398} |
| `trustAnchorsPssKb` | {'int': 1398} |
| `uaGovernorPssKb` | {'int': 1398} |
| `unrecognizedNodeProcesses` | {'int': 1398} |
| `unrecognizedNodePssKb` | {'int': 1398} |
| `unrecognizedOtherPssKb` | {'int': 1398} |
| `webBotAuthPssKb` | {'int': 1398} |
| `websockifyPssKb` | {'int': 1398} |
| `windowRouterPssKb` | {'int': 1398} |
| `x11vncPssKb` | {'int': 1398} |
| `xfcePanelPssKb` | {'int': 1398} |
| `xfwm4PssKb` | {'int': 1398} |
| `xvfbPssKb` | {'int': 1398} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 275} |
| `kind` | {'str': 275} |
| `source` | {'str': 275} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1398 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
