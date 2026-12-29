# sandbox_telemetry_parse — 2026-12-29 23:58:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2257434 lines=3209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1457 |
| `process_role_sample` | 1457 |
| `store_fuse_start` | 287 |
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
| `chromeBrowserPssKb` | {'int': 1457} |
| `chromeGpuPssKb` | {'int': 1457} |
| `chromeOtherPssKb` | {'int': 1457} |
| `chromeProcesses` | {'int': 1457} |
| `chromeProfiles` | {'int': 1457} |
| `chromeRendererMaxPssKb` | {'int': 1457} |
| `chromeRendererPssKb` | {'int': 1457} |
| `chromeRenderers` | {'int': 1457} |
| `chromeTabs` | {'int': 1457} |
| `chromeTabsProbedProfiles` | {'int': 1457} |
| `chromeUtilityPssKb` | {'int': 1457} |
| `desktopPssKb` | {'int': 1457} |
| `hostPssKb` | {'int': 1457} |
| `initMode` | {'str': 1457} |
| `kind` | {'str': 1457} |
| `memAvailableKb` | {'int': 1457} |
| `memTotalKb` | {'int': 1457} |
| `memoryTuning` | {'bool': 1457} |
| `otherPssKb` | {'int': 1457} |
| `processes` | {'int': 1457} |
| `pssFallbackProcesses` | {'int': 1457} |
| `pssShmemKb` | {'int': 1457} |
| `shmemKb` | {'int': 1457} |
| `systemdProcesses` | {'int': 1457} |
| `systemdPssKb` | {'int': 1457} |
| `tmpfsDevShmKb` | {'int': 1457} |
| `tmpfsOtherKb` | {'int': 1457} |
| `tmpfsRunKb` | {'int': 1457} |
| `tmpfsRunUserKb` | {'int': 1457} |
| `tmpfsTailnetKb` | {'int': 1457} |
| `tmpfsTotalUsedKb` | {'int': 1457} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1457} |
| `boundedLogPssKb` | {'int': 1457} |
| `boxNodeOtherPssKb` | {'int': 1457} |
| `boxSystemPssKb` | {'int': 1457} |
| `cookiePersistPssKb` | {'int': 1457} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1457} |
| `desktopOtherPssKb` | {'int': 1457} |
| `egressTunnelPssKb` | {'int': 1457} |
| `execDaemonPrimaryPssKb` | {'int': 1457} |
| `execDaemonWindowProcesses` | {'int': 1457} |
| `execDaemonWindowPssKb` | {'int': 1457} |
| `exitWatchPssKb` | {'int': 1457} |
| `kind` | {'str': 1457} |
| `memoryTuning` | {'bool': 1457} |
| `memoryWatchPssKb` | {'int': 1457} |
| `picomPssKb` | {'int': 1457} |
| `playwrightServerPssKb` | {'int': 1457} |
| `playwrightWorkerPssKb` | {'int': 1457} |
| `sandHostPssKb` | {'int': 1457} |
| `sessionSyncPssKb` | {'int': 1457} |
| `storeFusePssKb` | {'int': 1457} |
| `supervisorPssKb` | {'int': 1457} |
| `systemdJournaldPssKb` | {'int': 1457} |
| `systemdOtherPssKb` | {'int': 1457} |
| `trustAnchorsPssKb` | {'int': 1457} |
| `uaGovernorPssKb` | {'int': 1457} |
| `unrecognizedNodeProcesses` | {'int': 1457} |
| `unrecognizedNodePssKb` | {'int': 1457} |
| `unrecognizedOtherPssKb` | {'int': 1457} |
| `webBotAuthPssKb` | {'int': 1457} |
| `websockifyPssKb` | {'int': 1457} |
| `windowRouterPssKb` | {'int': 1457} |
| `x11vncPssKb` | {'int': 1457} |
| `xfcePanelPssKb` | {'int': 1457} |
| `xfwm4PssKb` | {'int': 1457} |
| `xvfbPssKb` | {'int': 1457} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 287} |
| `kind` | {'str': 287} |
| `source` | {'str': 287} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1457 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
