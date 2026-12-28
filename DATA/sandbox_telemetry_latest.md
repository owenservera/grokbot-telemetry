# sandbox_telemetry_parse — 2026-12-29 00:58:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=730503 lines=1045
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 471 |
| `process_role_sample` | 471 |
| `store_fuse_start` | 95 |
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
| `chromeBrowserPssKb` | {'int': 471} |
| `chromeGpuPssKb` | {'int': 471} |
| `chromeOtherPssKb` | {'int': 471} |
| `chromeProcesses` | {'int': 471} |
| `chromeProfiles` | {'int': 471} |
| `chromeRendererMaxPssKb` | {'int': 471} |
| `chromeRendererPssKb` | {'int': 471} |
| `chromeRenderers` | {'int': 471} |
| `chromeTabs` | {'int': 471} |
| `chromeTabsProbedProfiles` | {'int': 471} |
| `chromeUtilityPssKb` | {'int': 471} |
| `desktopPssKb` | {'int': 471} |
| `hostPssKb` | {'int': 471} |
| `initMode` | {'str': 471} |
| `kind` | {'str': 471} |
| `memAvailableKb` | {'int': 471} |
| `memTotalKb` | {'int': 471} |
| `memoryTuning` | {'bool': 471} |
| `otherPssKb` | {'int': 471} |
| `processes` | {'int': 471} |
| `pssFallbackProcesses` | {'int': 471} |
| `pssShmemKb` | {'int': 471} |
| `shmemKb` | {'int': 471} |
| `systemdProcesses` | {'int': 471} |
| `systemdPssKb` | {'int': 471} |
| `tmpfsDevShmKb` | {'int': 471} |
| `tmpfsOtherKb` | {'int': 471} |
| `tmpfsRunKb` | {'int': 471} |
| `tmpfsRunUserKb` | {'int': 471} |
| `tmpfsTailnetKb` | {'int': 471} |
| `tmpfsTotalUsedKb` | {'int': 471} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 471} |
| `boundedLogPssKb` | {'int': 471} |
| `boxNodeOtherPssKb` | {'int': 471} |
| `boxSystemPssKb` | {'int': 471} |
| `cookiePersistPssKb` | {'int': 471} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 471} |
| `desktopOtherPssKb` | {'int': 471} |
| `egressTunnelPssKb` | {'int': 471} |
| `execDaemonPrimaryPssKb` | {'int': 471} |
| `execDaemonWindowProcesses` | {'int': 471} |
| `execDaemonWindowPssKb` | {'int': 471} |
| `exitWatchPssKb` | {'int': 471} |
| `kind` | {'str': 471} |
| `memoryTuning` | {'bool': 471} |
| `memoryWatchPssKb` | {'int': 471} |
| `picomPssKb` | {'int': 471} |
| `playwrightServerPssKb` | {'int': 471} |
| `playwrightWorkerPssKb` | {'int': 471} |
| `sandHostPssKb` | {'int': 471} |
| `sessionSyncPssKb` | {'int': 471} |
| `storeFusePssKb` | {'int': 471} |
| `supervisorPssKb` | {'int': 471} |
| `systemdJournaldPssKb` | {'int': 471} |
| `systemdOtherPssKb` | {'int': 471} |
| `trustAnchorsPssKb` | {'int': 471} |
| `uaGovernorPssKb` | {'int': 471} |
| `unrecognizedNodeProcesses` | {'int': 471} |
| `unrecognizedNodePssKb` | {'int': 471} |
| `unrecognizedOtherPssKb` | {'int': 471} |
| `webBotAuthPssKb` | {'int': 471} |
| `websockifyPssKb` | {'int': 471} |
| `windowRouterPssKb` | {'int': 471} |
| `x11vncPssKb` | {'int': 471} |
| `xfcePanelPssKb` | {'int': 471} |
| `xfwm4PssKb` | {'int': 471} |
| `xvfbPssKb` | {'int': 471} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 95} |
| `kind` | {'str': 95} |
| `source` | {'str': 95} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=471 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
