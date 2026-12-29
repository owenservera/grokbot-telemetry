# sandbox_telemetry_parse — 2026-12-29 20:49:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2049907 lines=2915
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1323 |
| `process_role_sample` | 1323 |
| `store_fuse_start` | 261 |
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
| `chromeBrowserPssKb` | {'int': 1323} |
| `chromeGpuPssKb` | {'int': 1323} |
| `chromeOtherPssKb` | {'int': 1323} |
| `chromeProcesses` | {'int': 1323} |
| `chromeProfiles` | {'int': 1323} |
| `chromeRendererMaxPssKb` | {'int': 1323} |
| `chromeRendererPssKb` | {'int': 1323} |
| `chromeRenderers` | {'int': 1323} |
| `chromeTabs` | {'int': 1323} |
| `chromeTabsProbedProfiles` | {'int': 1323} |
| `chromeUtilityPssKb` | {'int': 1323} |
| `desktopPssKb` | {'int': 1323} |
| `hostPssKb` | {'int': 1323} |
| `initMode` | {'str': 1323} |
| `kind` | {'str': 1323} |
| `memAvailableKb` | {'int': 1323} |
| `memTotalKb` | {'int': 1323} |
| `memoryTuning` | {'bool': 1323} |
| `otherPssKb` | {'int': 1323} |
| `processes` | {'int': 1323} |
| `pssFallbackProcesses` | {'int': 1323} |
| `pssShmemKb` | {'int': 1323} |
| `shmemKb` | {'int': 1323} |
| `systemdProcesses` | {'int': 1323} |
| `systemdPssKb` | {'int': 1323} |
| `tmpfsDevShmKb` | {'int': 1323} |
| `tmpfsOtherKb` | {'int': 1323} |
| `tmpfsRunKb` | {'int': 1323} |
| `tmpfsRunUserKb` | {'int': 1323} |
| `tmpfsTailnetKb` | {'int': 1323} |
| `tmpfsTotalUsedKb` | {'int': 1323} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1323} |
| `boundedLogPssKb` | {'int': 1323} |
| `boxNodeOtherPssKb` | {'int': 1323} |
| `boxSystemPssKb` | {'int': 1323} |
| `cookiePersistPssKb` | {'int': 1323} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1323} |
| `desktopOtherPssKb` | {'int': 1323} |
| `egressTunnelPssKb` | {'int': 1323} |
| `execDaemonPrimaryPssKb` | {'int': 1323} |
| `execDaemonWindowProcesses` | {'int': 1323} |
| `execDaemonWindowPssKb` | {'int': 1323} |
| `exitWatchPssKb` | {'int': 1323} |
| `kind` | {'str': 1323} |
| `memoryTuning` | {'bool': 1323} |
| `memoryWatchPssKb` | {'int': 1323} |
| `picomPssKb` | {'int': 1323} |
| `playwrightServerPssKb` | {'int': 1323} |
| `playwrightWorkerPssKb` | {'int': 1323} |
| `sandHostPssKb` | {'int': 1323} |
| `sessionSyncPssKb` | {'int': 1323} |
| `storeFusePssKb` | {'int': 1323} |
| `supervisorPssKb` | {'int': 1323} |
| `systemdJournaldPssKb` | {'int': 1323} |
| `systemdOtherPssKb` | {'int': 1323} |
| `trustAnchorsPssKb` | {'int': 1323} |
| `uaGovernorPssKb` | {'int': 1323} |
| `unrecognizedNodeProcesses` | {'int': 1323} |
| `unrecognizedNodePssKb` | {'int': 1323} |
| `unrecognizedOtherPssKb` | {'int': 1323} |
| `webBotAuthPssKb` | {'int': 1323} |
| `websockifyPssKb` | {'int': 1323} |
| `windowRouterPssKb` | {'int': 1323} |
| `x11vncPssKb` | {'int': 1323} |
| `xfcePanelPssKb` | {'int': 1323} |
| `xfwm4PssKb` | {'int': 1323} |
| `xvfbPssKb` | {'int': 1323} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 261} |
| `kind` | {'str': 261} |
| `source` | {'str': 261} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1323 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
