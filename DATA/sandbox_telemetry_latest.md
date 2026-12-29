# sandbox_telemetry_parse — 2026-12-30 00:45:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2311402 lines=3283
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1492 |
| `process_role_sample` | 1492 |
| `store_fuse_start` | 291 |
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
| `chromeBrowserPssKb` | {'int': 1492} |
| `chromeGpuPssKb` | {'int': 1492} |
| `chromeOtherPssKb` | {'int': 1492} |
| `chromeProcesses` | {'int': 1492} |
| `chromeProfiles` | {'int': 1492} |
| `chromeRendererMaxPssKb` | {'int': 1492} |
| `chromeRendererPssKb` | {'int': 1492} |
| `chromeRenderers` | {'int': 1492} |
| `chromeTabs` | {'int': 1492} |
| `chromeTabsProbedProfiles` | {'int': 1492} |
| `chromeUtilityPssKb` | {'int': 1492} |
| `desktopPssKb` | {'int': 1492} |
| `hostPssKb` | {'int': 1492} |
| `initMode` | {'str': 1492} |
| `kind` | {'str': 1492} |
| `memAvailableKb` | {'int': 1492} |
| `memTotalKb` | {'int': 1492} |
| `memoryTuning` | {'bool': 1492} |
| `otherPssKb` | {'int': 1492} |
| `processes` | {'int': 1492} |
| `pssFallbackProcesses` | {'int': 1492} |
| `pssShmemKb` | {'int': 1492} |
| `shmemKb` | {'int': 1492} |
| `systemdProcesses` | {'int': 1492} |
| `systemdPssKb` | {'int': 1492} |
| `tmpfsDevShmKb` | {'int': 1492} |
| `tmpfsOtherKb` | {'int': 1492} |
| `tmpfsRunKb` | {'int': 1492} |
| `tmpfsRunUserKb` | {'int': 1492} |
| `tmpfsTailnetKb` | {'int': 1492} |
| `tmpfsTotalUsedKb` | {'int': 1492} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1492} |
| `boundedLogPssKb` | {'int': 1492} |
| `boxNodeOtherPssKb` | {'int': 1492} |
| `boxSystemPssKb` | {'int': 1492} |
| `cookiePersistPssKb` | {'int': 1492} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1492} |
| `desktopOtherPssKb` | {'int': 1492} |
| `egressTunnelPssKb` | {'int': 1492} |
| `execDaemonPrimaryPssKb` | {'int': 1492} |
| `execDaemonWindowProcesses` | {'int': 1492} |
| `execDaemonWindowPssKb` | {'int': 1492} |
| `exitWatchPssKb` | {'int': 1492} |
| `kind` | {'str': 1492} |
| `memoryTuning` | {'bool': 1492} |
| `memoryWatchPssKb` | {'int': 1492} |
| `picomPssKb` | {'int': 1492} |
| `playwrightServerPssKb` | {'int': 1492} |
| `playwrightWorkerPssKb` | {'int': 1492} |
| `sandHostPssKb` | {'int': 1492} |
| `sessionSyncPssKb` | {'int': 1492} |
| `storeFusePssKb` | {'int': 1492} |
| `supervisorPssKb` | {'int': 1492} |
| `systemdJournaldPssKb` | {'int': 1492} |
| `systemdOtherPssKb` | {'int': 1492} |
| `trustAnchorsPssKb` | {'int': 1492} |
| `uaGovernorPssKb` | {'int': 1492} |
| `unrecognizedNodeProcesses` | {'int': 1492} |
| `unrecognizedNodePssKb` | {'int': 1492} |
| `unrecognizedOtherPssKb` | {'int': 1492} |
| `webBotAuthPssKb` | {'int': 1492} |
| `websockifyPssKb` | {'int': 1492} |
| `windowRouterPssKb` | {'int': 1492} |
| `x11vncPssKb` | {'int': 1492} |
| `xfcePanelPssKb` | {'int': 1492} |
| `xfwm4PssKb` | {'int': 1492} |
| `xvfbPssKb` | {'int': 1492} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 291} |
| `kind` | {'str': 291} |
| `source` | {'str': 291} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1492 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
