# sandbox_telemetry_parse — 2026-12-30 21:57:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3715330 lines=5280
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2398 |
| `process_role_sample` | 2398 |
| `store_fuse_start` | 472 |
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
| `chromeBrowserPssKb` | {'int': 2398} |
| `chromeGpuPssKb` | {'int': 2398} |
| `chromeOtherPssKb` | {'int': 2398} |
| `chromeProcesses` | {'int': 2398} |
| `chromeProfiles` | {'int': 2398} |
| `chromeRendererMaxPssKb` | {'int': 2398} |
| `chromeRendererPssKb` | {'int': 2398} |
| `chromeRenderers` | {'int': 2398} |
| `chromeTabs` | {'int': 2398} |
| `chromeTabsProbedProfiles` | {'int': 2398} |
| `chromeUtilityPssKb` | {'int': 2398} |
| `desktopPssKb` | {'int': 2398} |
| `hostPssKb` | {'int': 2398} |
| `initMode` | {'str': 2398} |
| `kind` | {'str': 2398} |
| `memAvailableKb` | {'int': 2398} |
| `memTotalKb` | {'int': 2398} |
| `memoryTuning` | {'bool': 2398} |
| `otherPssKb` | {'int': 2398} |
| `processes` | {'int': 2398} |
| `pssFallbackProcesses` | {'int': 2398} |
| `pssShmemKb` | {'int': 2398} |
| `shmemKb` | {'int': 2398} |
| `systemdProcesses` | {'int': 2398} |
| `systemdPssKb` | {'int': 2398} |
| `tmpfsDevShmKb` | {'int': 2398} |
| `tmpfsOtherKb` | {'int': 2398} |
| `tmpfsRunKb` | {'int': 2398} |
| `tmpfsRunUserKb` | {'int': 2398} |
| `tmpfsTailnetKb` | {'int': 2398} |
| `tmpfsTotalUsedKb` | {'int': 2398} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2398} |
| `boundedLogPssKb` | {'int': 2398} |
| `boxNodeOtherPssKb` | {'int': 2398} |
| `boxSystemPssKb` | {'int': 2398} |
| `cookiePersistPssKb` | {'int': 2398} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2398} |
| `desktopOtherPssKb` | {'int': 2398} |
| `egressTunnelPssKb` | {'int': 2398} |
| `execDaemonPrimaryPssKb` | {'int': 2398} |
| `execDaemonWindowProcesses` | {'int': 2398} |
| `execDaemonWindowPssKb` | {'int': 2398} |
| `exitWatchPssKb` | {'int': 2398} |
| `kind` | {'str': 2398} |
| `memoryTuning` | {'bool': 2398} |
| `memoryWatchPssKb` | {'int': 2398} |
| `picomPssKb` | {'int': 2398} |
| `playwrightServerPssKb` | {'int': 2398} |
| `playwrightWorkerPssKb` | {'int': 2398} |
| `sandHostPssKb` | {'int': 2398} |
| `sessionSyncPssKb` | {'int': 2398} |
| `storeFusePssKb` | {'int': 2398} |
| `supervisorPssKb` | {'int': 2398} |
| `systemdJournaldPssKb` | {'int': 2398} |
| `systemdOtherPssKb` | {'int': 2398} |
| `trustAnchorsPssKb` | {'int': 2398} |
| `uaGovernorPssKb` | {'int': 2398} |
| `unrecognizedNodeProcesses` | {'int': 2398} |
| `unrecognizedNodePssKb` | {'int': 2398} |
| `unrecognizedOtherPssKb` | {'int': 2398} |
| `webBotAuthPssKb` | {'int': 2398} |
| `websockifyPssKb` | {'int': 2398} |
| `windowRouterPssKb` | {'int': 2398} |
| `x11vncPssKb` | {'int': 2398} |
| `xfcePanelPssKb` | {'int': 2398} |
| `xfwm4PssKb` | {'int': 2398} |
| `xvfbPssKb` | {'int': 2398} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2398 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
