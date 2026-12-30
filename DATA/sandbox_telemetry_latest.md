# sandbox_telemetry_parse — 2026-12-30 01:17:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2339458 lines=3325
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1510 |
| `process_role_sample` | 1510 |
| `store_fuse_start` | 297 |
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
| `chromeBrowserPssKb` | {'int': 1510} |
| `chromeGpuPssKb` | {'int': 1510} |
| `chromeOtherPssKb` | {'int': 1510} |
| `chromeProcesses` | {'int': 1510} |
| `chromeProfiles` | {'int': 1510} |
| `chromeRendererMaxPssKb` | {'int': 1510} |
| `chromeRendererPssKb` | {'int': 1510} |
| `chromeRenderers` | {'int': 1510} |
| `chromeTabs` | {'int': 1510} |
| `chromeTabsProbedProfiles` | {'int': 1510} |
| `chromeUtilityPssKb` | {'int': 1510} |
| `desktopPssKb` | {'int': 1510} |
| `hostPssKb` | {'int': 1510} |
| `initMode` | {'str': 1510} |
| `kind` | {'str': 1510} |
| `memAvailableKb` | {'int': 1510} |
| `memTotalKb` | {'int': 1510} |
| `memoryTuning` | {'bool': 1510} |
| `otherPssKb` | {'int': 1510} |
| `processes` | {'int': 1510} |
| `pssFallbackProcesses` | {'int': 1510} |
| `pssShmemKb` | {'int': 1510} |
| `shmemKb` | {'int': 1510} |
| `systemdProcesses` | {'int': 1510} |
| `systemdPssKb` | {'int': 1510} |
| `tmpfsDevShmKb` | {'int': 1510} |
| `tmpfsOtherKb` | {'int': 1510} |
| `tmpfsRunKb` | {'int': 1510} |
| `tmpfsRunUserKb` | {'int': 1510} |
| `tmpfsTailnetKb` | {'int': 1510} |
| `tmpfsTotalUsedKb` | {'int': 1510} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1510} |
| `boundedLogPssKb` | {'int': 1510} |
| `boxNodeOtherPssKb` | {'int': 1510} |
| `boxSystemPssKb` | {'int': 1510} |
| `cookiePersistPssKb` | {'int': 1510} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1510} |
| `desktopOtherPssKb` | {'int': 1510} |
| `egressTunnelPssKb` | {'int': 1510} |
| `execDaemonPrimaryPssKb` | {'int': 1510} |
| `execDaemonWindowProcesses` | {'int': 1510} |
| `execDaemonWindowPssKb` | {'int': 1510} |
| `exitWatchPssKb` | {'int': 1510} |
| `kind` | {'str': 1510} |
| `memoryTuning` | {'bool': 1510} |
| `memoryWatchPssKb` | {'int': 1510} |
| `picomPssKb` | {'int': 1510} |
| `playwrightServerPssKb` | {'int': 1510} |
| `playwrightWorkerPssKb` | {'int': 1510} |
| `sandHostPssKb` | {'int': 1510} |
| `sessionSyncPssKb` | {'int': 1510} |
| `storeFusePssKb` | {'int': 1510} |
| `supervisorPssKb` | {'int': 1510} |
| `systemdJournaldPssKb` | {'int': 1510} |
| `systemdOtherPssKb` | {'int': 1510} |
| `trustAnchorsPssKb` | {'int': 1510} |
| `uaGovernorPssKb` | {'int': 1510} |
| `unrecognizedNodeProcesses` | {'int': 1510} |
| `unrecognizedNodePssKb` | {'int': 1510} |
| `unrecognizedOtherPssKb` | {'int': 1510} |
| `webBotAuthPssKb` | {'int': 1510} |
| `websockifyPssKb` | {'int': 1510} |
| `windowRouterPssKb` | {'int': 1510} |
| `x11vncPssKb` | {'int': 1510} |
| `xfcePanelPssKb` | {'int': 1510} |
| `xfwm4PssKb` | {'int': 1510} |
| `xvfbPssKb` | {'int': 1510} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 297} |
| `kind` | {'str': 297} |
| `source` | {'str': 297} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1510 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
