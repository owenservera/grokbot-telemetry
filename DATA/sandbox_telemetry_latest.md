# sandbox_telemetry_parse — 2026-12-29 23:50:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2248076 lines=3195
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1451 |
| `process_role_sample` | 1451 |
| `store_fuse_start` | 285 |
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
| `chromeBrowserPssKb` | {'int': 1451} |
| `chromeGpuPssKb` | {'int': 1451} |
| `chromeOtherPssKb` | {'int': 1451} |
| `chromeProcesses` | {'int': 1451} |
| `chromeProfiles` | {'int': 1451} |
| `chromeRendererMaxPssKb` | {'int': 1451} |
| `chromeRendererPssKb` | {'int': 1451} |
| `chromeRenderers` | {'int': 1451} |
| `chromeTabs` | {'int': 1451} |
| `chromeTabsProbedProfiles` | {'int': 1451} |
| `chromeUtilityPssKb` | {'int': 1451} |
| `desktopPssKb` | {'int': 1451} |
| `hostPssKb` | {'int': 1451} |
| `initMode` | {'str': 1451} |
| `kind` | {'str': 1451} |
| `memAvailableKb` | {'int': 1451} |
| `memTotalKb` | {'int': 1451} |
| `memoryTuning` | {'bool': 1451} |
| `otherPssKb` | {'int': 1451} |
| `processes` | {'int': 1451} |
| `pssFallbackProcesses` | {'int': 1451} |
| `pssShmemKb` | {'int': 1451} |
| `shmemKb` | {'int': 1451} |
| `systemdProcesses` | {'int': 1451} |
| `systemdPssKb` | {'int': 1451} |
| `tmpfsDevShmKb` | {'int': 1451} |
| `tmpfsOtherKb` | {'int': 1451} |
| `tmpfsRunKb` | {'int': 1451} |
| `tmpfsRunUserKb` | {'int': 1451} |
| `tmpfsTailnetKb` | {'int': 1451} |
| `tmpfsTotalUsedKb` | {'int': 1451} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1451} |
| `boundedLogPssKb` | {'int': 1451} |
| `boxNodeOtherPssKb` | {'int': 1451} |
| `boxSystemPssKb` | {'int': 1451} |
| `cookiePersistPssKb` | {'int': 1451} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1451} |
| `desktopOtherPssKb` | {'int': 1451} |
| `egressTunnelPssKb` | {'int': 1451} |
| `execDaemonPrimaryPssKb` | {'int': 1451} |
| `execDaemonWindowProcesses` | {'int': 1451} |
| `execDaemonWindowPssKb` | {'int': 1451} |
| `exitWatchPssKb` | {'int': 1451} |
| `kind` | {'str': 1451} |
| `memoryTuning` | {'bool': 1451} |
| `memoryWatchPssKb` | {'int': 1451} |
| `picomPssKb` | {'int': 1451} |
| `playwrightServerPssKb` | {'int': 1451} |
| `playwrightWorkerPssKb` | {'int': 1451} |
| `sandHostPssKb` | {'int': 1451} |
| `sessionSyncPssKb` | {'int': 1451} |
| `storeFusePssKb` | {'int': 1451} |
| `supervisorPssKb` | {'int': 1451} |
| `systemdJournaldPssKb` | {'int': 1451} |
| `systemdOtherPssKb` | {'int': 1451} |
| `trustAnchorsPssKb` | {'int': 1451} |
| `uaGovernorPssKb` | {'int': 1451} |
| `unrecognizedNodeProcesses` | {'int': 1451} |
| `unrecognizedNodePssKb` | {'int': 1451} |
| `unrecognizedOtherPssKb` | {'int': 1451} |
| `webBotAuthPssKb` | {'int': 1451} |
| `websockifyPssKb` | {'int': 1451} |
| `windowRouterPssKb` | {'int': 1451} |
| `x11vncPssKb` | {'int': 1451} |
| `xfcePanelPssKb` | {'int': 1451} |
| `xfwm4PssKb` | {'int': 1451} |
| `xvfbPssKb` | {'int': 1451} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 285} |
| `kind` | {'str': 285} |
| `source` | {'str': 285} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1451 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
