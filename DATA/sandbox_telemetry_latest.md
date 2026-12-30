# sandbox_telemetry_parse — 2026-12-30 01:05:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2328568 lines=3309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1503 |
| `process_role_sample` | 1503 |
| `store_fuse_start` | 295 |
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
| `chromeBrowserPssKb` | {'int': 1503} |
| `chromeGpuPssKb` | {'int': 1503} |
| `chromeOtherPssKb` | {'int': 1503} |
| `chromeProcesses` | {'int': 1503} |
| `chromeProfiles` | {'int': 1503} |
| `chromeRendererMaxPssKb` | {'int': 1503} |
| `chromeRendererPssKb` | {'int': 1503} |
| `chromeRenderers` | {'int': 1503} |
| `chromeTabs` | {'int': 1503} |
| `chromeTabsProbedProfiles` | {'int': 1503} |
| `chromeUtilityPssKb` | {'int': 1503} |
| `desktopPssKb` | {'int': 1503} |
| `hostPssKb` | {'int': 1503} |
| `initMode` | {'str': 1503} |
| `kind` | {'str': 1503} |
| `memAvailableKb` | {'int': 1503} |
| `memTotalKb` | {'int': 1503} |
| `memoryTuning` | {'bool': 1503} |
| `otherPssKb` | {'int': 1503} |
| `processes` | {'int': 1503} |
| `pssFallbackProcesses` | {'int': 1503} |
| `pssShmemKb` | {'int': 1503} |
| `shmemKb` | {'int': 1503} |
| `systemdProcesses` | {'int': 1503} |
| `systemdPssKb` | {'int': 1503} |
| `tmpfsDevShmKb` | {'int': 1503} |
| `tmpfsOtherKb` | {'int': 1503} |
| `tmpfsRunKb` | {'int': 1503} |
| `tmpfsRunUserKb` | {'int': 1503} |
| `tmpfsTailnetKb` | {'int': 1503} |
| `tmpfsTotalUsedKb` | {'int': 1503} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1503} |
| `boundedLogPssKb` | {'int': 1503} |
| `boxNodeOtherPssKb` | {'int': 1503} |
| `boxSystemPssKb` | {'int': 1503} |
| `cookiePersistPssKb` | {'int': 1503} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1503} |
| `desktopOtherPssKb` | {'int': 1503} |
| `egressTunnelPssKb` | {'int': 1503} |
| `execDaemonPrimaryPssKb` | {'int': 1503} |
| `execDaemonWindowProcesses` | {'int': 1503} |
| `execDaemonWindowPssKb` | {'int': 1503} |
| `exitWatchPssKb` | {'int': 1503} |
| `kind` | {'str': 1503} |
| `memoryTuning` | {'bool': 1503} |
| `memoryWatchPssKb` | {'int': 1503} |
| `picomPssKb` | {'int': 1503} |
| `playwrightServerPssKb` | {'int': 1503} |
| `playwrightWorkerPssKb` | {'int': 1503} |
| `sandHostPssKb` | {'int': 1503} |
| `sessionSyncPssKb` | {'int': 1503} |
| `storeFusePssKb` | {'int': 1503} |
| `supervisorPssKb` | {'int': 1503} |
| `systemdJournaldPssKb` | {'int': 1503} |
| `systemdOtherPssKb` | {'int': 1503} |
| `trustAnchorsPssKb` | {'int': 1503} |
| `uaGovernorPssKb` | {'int': 1503} |
| `unrecognizedNodeProcesses` | {'int': 1503} |
| `unrecognizedNodePssKb` | {'int': 1503} |
| `unrecognizedOtherPssKb` | {'int': 1503} |
| `webBotAuthPssKb` | {'int': 1503} |
| `websockifyPssKb` | {'int': 1503} |
| `windowRouterPssKb` | {'int': 1503} |
| `x11vncPssKb` | {'int': 1503} |
| `xfcePanelPssKb` | {'int': 1503} |
| `xfwm4PssKb` | {'int': 1503} |
| `xvfbPssKb` | {'int': 1503} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 295} |
| `kind` | {'str': 295} |
| `source` | {'str': 295} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1503 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
