# sandbox_telemetry_parse — 2026-12-28 22:03:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=513755 lines=741
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 331 |
| `process_role_sample` | 331 |
| `store_fuse_start` | 71 |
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
| `chromeBrowserPssKb` | {'int': 331} |
| `chromeGpuPssKb` | {'int': 331} |
| `chromeOtherPssKb` | {'int': 331} |
| `chromeProcesses` | {'int': 331} |
| `chromeProfiles` | {'int': 331} |
| `chromeRendererMaxPssKb` | {'int': 331} |
| `chromeRendererPssKb` | {'int': 331} |
| `chromeRenderers` | {'int': 331} |
| `chromeTabs` | {'int': 331} |
| `chromeTabsProbedProfiles` | {'int': 331} |
| `chromeUtilityPssKb` | {'int': 331} |
| `desktopPssKb` | {'int': 331} |
| `hostPssKb` | {'int': 331} |
| `initMode` | {'str': 331} |
| `kind` | {'str': 331} |
| `memAvailableKb` | {'int': 331} |
| `memTotalKb` | {'int': 331} |
| `memoryTuning` | {'bool': 331} |
| `otherPssKb` | {'int': 331} |
| `processes` | {'int': 331} |
| `pssFallbackProcesses` | {'int': 331} |
| `pssShmemKb` | {'int': 331} |
| `shmemKb` | {'int': 331} |
| `systemdProcesses` | {'int': 331} |
| `systemdPssKb` | {'int': 331} |
| `tmpfsDevShmKb` | {'int': 331} |
| `tmpfsOtherKb` | {'int': 331} |
| `tmpfsRunKb` | {'int': 331} |
| `tmpfsRunUserKb` | {'int': 331} |
| `tmpfsTailnetKb` | {'int': 331} |
| `tmpfsTotalUsedKb` | {'int': 331} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 331} |
| `boundedLogPssKb` | {'int': 331} |
| `boxNodeOtherPssKb` | {'int': 331} |
| `boxSystemPssKb` | {'int': 331} |
| `cookiePersistPssKb` | {'int': 331} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 331} |
| `desktopOtherPssKb` | {'int': 331} |
| `egressTunnelPssKb` | {'int': 331} |
| `execDaemonPrimaryPssKb` | {'int': 331} |
| `execDaemonWindowProcesses` | {'int': 331} |
| `execDaemonWindowPssKb` | {'int': 331} |
| `exitWatchPssKb` | {'int': 331} |
| `kind` | {'str': 331} |
| `memoryTuning` | {'bool': 331} |
| `memoryWatchPssKb` | {'int': 331} |
| `picomPssKb` | {'int': 331} |
| `playwrightServerPssKb` | {'int': 331} |
| `playwrightWorkerPssKb` | {'int': 331} |
| `sandHostPssKb` | {'int': 331} |
| `sessionSyncPssKb` | {'int': 331} |
| `storeFusePssKb` | {'int': 331} |
| `supervisorPssKb` | {'int': 331} |
| `systemdJournaldPssKb` | {'int': 331} |
| `systemdOtherPssKb` | {'int': 331} |
| `trustAnchorsPssKb` | {'int': 331} |
| `uaGovernorPssKb` | {'int': 331} |
| `unrecognizedNodeProcesses` | {'int': 331} |
| `unrecognizedNodePssKb` | {'int': 331} |
| `unrecognizedOtherPssKb` | {'int': 331} |
| `webBotAuthPssKb` | {'int': 331} |
| `websockifyPssKb` | {'int': 331} |
| `windowRouterPssKb` | {'int': 331} |
| `x11vncPssKb` | {'int': 331} |
| `xfcePanelPssKb` | {'int': 331} |
| `xfwm4PssKb` | {'int': 331} |
| `xvfbPssKb` | {'int': 331} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 71} |
| `kind` | {'str': 71} |
| `source` | {'str': 71} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=331 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
