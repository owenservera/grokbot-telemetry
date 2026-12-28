# sandbox_telemetry_parse — 2026-12-28 23:23:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=617451 lines=887
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 398 |
| `process_role_sample` | 398 |
| `store_fuse_start` | 83 |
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
| `chromeBrowserPssKb` | {'int': 398} |
| `chromeGpuPssKb` | {'int': 398} |
| `chromeOtherPssKb` | {'int': 398} |
| `chromeProcesses` | {'int': 398} |
| `chromeProfiles` | {'int': 398} |
| `chromeRendererMaxPssKb` | {'int': 398} |
| `chromeRendererPssKb` | {'int': 398} |
| `chromeRenderers` | {'int': 398} |
| `chromeTabs` | {'int': 398} |
| `chromeTabsProbedProfiles` | {'int': 398} |
| `chromeUtilityPssKb` | {'int': 398} |
| `desktopPssKb` | {'int': 398} |
| `hostPssKb` | {'int': 398} |
| `initMode` | {'str': 398} |
| `kind` | {'str': 398} |
| `memAvailableKb` | {'int': 398} |
| `memTotalKb` | {'int': 398} |
| `memoryTuning` | {'bool': 398} |
| `otherPssKb` | {'int': 398} |
| `processes` | {'int': 398} |
| `pssFallbackProcesses` | {'int': 398} |
| `pssShmemKb` | {'int': 398} |
| `shmemKb` | {'int': 398} |
| `systemdProcesses` | {'int': 398} |
| `systemdPssKb` | {'int': 398} |
| `tmpfsDevShmKb` | {'int': 398} |
| `tmpfsOtherKb` | {'int': 398} |
| `tmpfsRunKb` | {'int': 398} |
| `tmpfsRunUserKb` | {'int': 398} |
| `tmpfsTailnetKb` | {'int': 398} |
| `tmpfsTotalUsedKb` | {'int': 398} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 398} |
| `boundedLogPssKb` | {'int': 398} |
| `boxNodeOtherPssKb` | {'int': 398} |
| `boxSystemPssKb` | {'int': 398} |
| `cookiePersistPssKb` | {'int': 398} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 398} |
| `desktopOtherPssKb` | {'int': 398} |
| `egressTunnelPssKb` | {'int': 398} |
| `execDaemonPrimaryPssKb` | {'int': 398} |
| `execDaemonWindowProcesses` | {'int': 398} |
| `execDaemonWindowPssKb` | {'int': 398} |
| `exitWatchPssKb` | {'int': 398} |
| `kind` | {'str': 398} |
| `memoryTuning` | {'bool': 398} |
| `memoryWatchPssKb` | {'int': 398} |
| `picomPssKb` | {'int': 398} |
| `playwrightServerPssKb` | {'int': 398} |
| `playwrightWorkerPssKb` | {'int': 398} |
| `sandHostPssKb` | {'int': 398} |
| `sessionSyncPssKb` | {'int': 398} |
| `storeFusePssKb` | {'int': 398} |
| `supervisorPssKb` | {'int': 398} |
| `systemdJournaldPssKb` | {'int': 398} |
| `systemdOtherPssKb` | {'int': 398} |
| `trustAnchorsPssKb` | {'int': 398} |
| `uaGovernorPssKb` | {'int': 398} |
| `unrecognizedNodeProcesses` | {'int': 398} |
| `unrecognizedNodePssKb` | {'int': 398} |
| `unrecognizedOtherPssKb` | {'int': 398} |
| `webBotAuthPssKb` | {'int': 398} |
| `websockifyPssKb` | {'int': 398} |
| `windowRouterPssKb` | {'int': 398} |
| `x11vncPssKb` | {'int': 398} |
| `xfcePanelPssKb` | {'int': 398} |
| `xfwm4PssKb` | {'int': 398} |
| `xvfbPssKb` | {'int': 398} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 83} |
| `kind` | {'str': 83} |
| `source` | {'str': 83} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=398 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
