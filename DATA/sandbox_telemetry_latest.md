# sandbox_telemetry_parse — 2026-12-30 11:38:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3036271 lines=4310
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1960 |
| `process_role_sample` | 1960 |
| `store_fuse_start` | 382 |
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
| `chromeBrowserPssKb` | {'int': 1960} |
| `chromeGpuPssKb` | {'int': 1960} |
| `chromeOtherPssKb` | {'int': 1960} |
| `chromeProcesses` | {'int': 1960} |
| `chromeProfiles` | {'int': 1960} |
| `chromeRendererMaxPssKb` | {'int': 1960} |
| `chromeRendererPssKb` | {'int': 1960} |
| `chromeRenderers` | {'int': 1960} |
| `chromeTabs` | {'int': 1960} |
| `chromeTabsProbedProfiles` | {'int': 1960} |
| `chromeUtilityPssKb` | {'int': 1960} |
| `desktopPssKb` | {'int': 1960} |
| `hostPssKb` | {'int': 1960} |
| `initMode` | {'str': 1960} |
| `kind` | {'str': 1960} |
| `memAvailableKb` | {'int': 1960} |
| `memTotalKb` | {'int': 1960} |
| `memoryTuning` | {'bool': 1960} |
| `otherPssKb` | {'int': 1960} |
| `processes` | {'int': 1960} |
| `pssFallbackProcesses` | {'int': 1960} |
| `pssShmemKb` | {'int': 1960} |
| `shmemKb` | {'int': 1960} |
| `systemdProcesses` | {'int': 1960} |
| `systemdPssKb` | {'int': 1960} |
| `tmpfsDevShmKb` | {'int': 1960} |
| `tmpfsOtherKb` | {'int': 1960} |
| `tmpfsRunKb` | {'int': 1960} |
| `tmpfsRunUserKb` | {'int': 1960} |
| `tmpfsTailnetKb` | {'int': 1960} |
| `tmpfsTotalUsedKb` | {'int': 1960} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1960} |
| `boundedLogPssKb` | {'int': 1960} |
| `boxNodeOtherPssKb` | {'int': 1960} |
| `boxSystemPssKb` | {'int': 1960} |
| `cookiePersistPssKb` | {'int': 1960} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1960} |
| `desktopOtherPssKb` | {'int': 1960} |
| `egressTunnelPssKb` | {'int': 1960} |
| `execDaemonPrimaryPssKb` | {'int': 1960} |
| `execDaemonWindowProcesses` | {'int': 1960} |
| `execDaemonWindowPssKb` | {'int': 1960} |
| `exitWatchPssKb` | {'int': 1960} |
| `kind` | {'str': 1960} |
| `memoryTuning` | {'bool': 1960} |
| `memoryWatchPssKb` | {'int': 1960} |
| `picomPssKb` | {'int': 1960} |
| `playwrightServerPssKb` | {'int': 1960} |
| `playwrightWorkerPssKb` | {'int': 1960} |
| `sandHostPssKb` | {'int': 1960} |
| `sessionSyncPssKb` | {'int': 1960} |
| `storeFusePssKb` | {'int': 1960} |
| `supervisorPssKb` | {'int': 1960} |
| `systemdJournaldPssKb` | {'int': 1960} |
| `systemdOtherPssKb` | {'int': 1960} |
| `trustAnchorsPssKb` | {'int': 1960} |
| `uaGovernorPssKb` | {'int': 1960} |
| `unrecognizedNodeProcesses` | {'int': 1960} |
| `unrecognizedNodePssKb` | {'int': 1960} |
| `unrecognizedOtherPssKb` | {'int': 1960} |
| `webBotAuthPssKb` | {'int': 1960} |
| `websockifyPssKb` | {'int': 1960} |
| `windowRouterPssKb` | {'int': 1960} |
| `x11vncPssKb` | {'int': 1960} |
| `xfcePanelPssKb` | {'int': 1960} |
| `xfwm4PssKb` | {'int': 1960} |
| `xvfbPssKb` | {'int': 1960} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 382} |
| `kind` | {'str': 382} |
| `source` | {'str': 382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1960 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
