# sandbox_telemetry_parse — 2026-12-31 21:55:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5242281 lines=7479
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3382 |
| `process_role_sample` | 3382 |
| `store_fuse_start` | 703 |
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
| `chromeBrowserPssKb` | {'int': 3382} |
| `chromeGpuPssKb` | {'int': 3382} |
| `chromeOtherPssKb` | {'int': 3382} |
| `chromeProcesses` | {'int': 3382} |
| `chromeProfiles` | {'int': 3382} |
| `chromeRendererMaxPssKb` | {'int': 3382} |
| `chromeRendererPssKb` | {'int': 3382} |
| `chromeRenderers` | {'int': 3382} |
| `chromeTabs` | {'int': 3382} |
| `chromeTabsProbedProfiles` | {'int': 3382} |
| `chromeUtilityPssKb` | {'int': 3382} |
| `desktopPssKb` | {'int': 3382} |
| `hostPssKb` | {'int': 3382} |
| `initMode` | {'str': 3382} |
| `kind` | {'str': 3382} |
| `memAvailableKb` | {'int': 3382} |
| `memTotalKb` | {'int': 3382} |
| `memoryTuning` | {'bool': 3382} |
| `otherPssKb` | {'int': 3382} |
| `processes` | {'int': 3382} |
| `pssFallbackProcesses` | {'int': 3382} |
| `pssShmemKb` | {'int': 3382} |
| `shmemKb` | {'int': 3382} |
| `systemdProcesses` | {'int': 3382} |
| `systemdPssKb` | {'int': 3382} |
| `tmpfsDevShmKb` | {'int': 3382} |
| `tmpfsOtherKb` | {'int': 3382} |
| `tmpfsRunKb` | {'int': 3382} |
| `tmpfsRunUserKb` | {'int': 3382} |
| `tmpfsTailnetKb` | {'int': 3382} |
| `tmpfsTotalUsedKb` | {'int': 3382} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3382} |
| `boundedLogPssKb` | {'int': 3382} |
| `boxNodeOtherPssKb` | {'int': 3382} |
| `boxSystemPssKb` | {'int': 3382} |
| `cookiePersistPssKb` | {'int': 3382} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3382} |
| `desktopOtherPssKb` | {'int': 3382} |
| `egressTunnelPssKb` | {'int': 3382} |
| `execDaemonPrimaryPssKb` | {'int': 3382} |
| `execDaemonWindowProcesses` | {'int': 3382} |
| `execDaemonWindowPssKb` | {'int': 3382} |
| `exitWatchPssKb` | {'int': 3382} |
| `kind` | {'str': 3382} |
| `memoryTuning` | {'bool': 3382} |
| `memoryWatchPssKb` | {'int': 3382} |
| `picomPssKb` | {'int': 3382} |
| `playwrightServerPssKb` | {'int': 3382} |
| `playwrightWorkerPssKb` | {'int': 3382} |
| `sandHostPssKb` | {'int': 3382} |
| `sessionSyncPssKb` | {'int': 3382} |
| `storeFusePssKb` | {'int': 3382} |
| `supervisorPssKb` | {'int': 3382} |
| `systemdJournaldPssKb` | {'int': 3382} |
| `systemdOtherPssKb` | {'int': 3382} |
| `trustAnchorsPssKb` | {'int': 3382} |
| `uaGovernorPssKb` | {'int': 3382} |
| `unrecognizedNodeProcesses` | {'int': 3382} |
| `unrecognizedNodePssKb` | {'int': 3382} |
| `unrecognizedOtherPssKb` | {'int': 3382} |
| `webBotAuthPssKb` | {'int': 3382} |
| `websockifyPssKb` | {'int': 3382} |
| `windowRouterPssKb` | {'int': 3382} |
| `x11vncPssKb` | {'int': 3382} |
| `xfcePanelPssKb` | {'int': 3382} |
| `xfwm4PssKb` | {'int': 3382} |
| `xvfbPssKb` | {'int': 3382} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 703} |
| `kind` | {'str': 703} |
| `source` | {'str': 703} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3382 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
