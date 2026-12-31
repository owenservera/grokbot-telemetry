# sandbox_telemetry_parse — 2026-12-31 02:27:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3999470 lines=5691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2581 |
| `process_role_sample` | 2581 |
| `store_fuse_start` | 517 |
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
| `chromeBrowserPssKb` | {'int': 2581} |
| `chromeGpuPssKb` | {'int': 2581} |
| `chromeOtherPssKb` | {'int': 2581} |
| `chromeProcesses` | {'int': 2581} |
| `chromeProfiles` | {'int': 2581} |
| `chromeRendererMaxPssKb` | {'int': 2581} |
| `chromeRendererPssKb` | {'int': 2581} |
| `chromeRenderers` | {'int': 2581} |
| `chromeTabs` | {'int': 2581} |
| `chromeTabsProbedProfiles` | {'int': 2581} |
| `chromeUtilityPssKb` | {'int': 2581} |
| `desktopPssKb` | {'int': 2581} |
| `hostPssKb` | {'int': 2581} |
| `initMode` | {'str': 2581} |
| `kind` | {'str': 2581} |
| `memAvailableKb` | {'int': 2581} |
| `memTotalKb` | {'int': 2581} |
| `memoryTuning` | {'bool': 2581} |
| `otherPssKb` | {'int': 2581} |
| `processes` | {'int': 2581} |
| `pssFallbackProcesses` | {'int': 2581} |
| `pssShmemKb` | {'int': 2581} |
| `shmemKb` | {'int': 2581} |
| `systemdProcesses` | {'int': 2581} |
| `systemdPssKb` | {'int': 2581} |
| `tmpfsDevShmKb` | {'int': 2581} |
| `tmpfsOtherKb` | {'int': 2581} |
| `tmpfsRunKb` | {'int': 2581} |
| `tmpfsRunUserKb` | {'int': 2581} |
| `tmpfsTailnetKb` | {'int': 2581} |
| `tmpfsTotalUsedKb` | {'int': 2581} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2581} |
| `boundedLogPssKb` | {'int': 2581} |
| `boxNodeOtherPssKb` | {'int': 2581} |
| `boxSystemPssKb` | {'int': 2581} |
| `cookiePersistPssKb` | {'int': 2581} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2581} |
| `desktopOtherPssKb` | {'int': 2581} |
| `egressTunnelPssKb` | {'int': 2581} |
| `execDaemonPrimaryPssKb` | {'int': 2581} |
| `execDaemonWindowProcesses` | {'int': 2581} |
| `execDaemonWindowPssKb` | {'int': 2581} |
| `exitWatchPssKb` | {'int': 2581} |
| `kind` | {'str': 2581} |
| `memoryTuning` | {'bool': 2581} |
| `memoryWatchPssKb` | {'int': 2581} |
| `picomPssKb` | {'int': 2581} |
| `playwrightServerPssKb` | {'int': 2581} |
| `playwrightWorkerPssKb` | {'int': 2581} |
| `sandHostPssKb` | {'int': 2581} |
| `sessionSyncPssKb` | {'int': 2581} |
| `storeFusePssKb` | {'int': 2581} |
| `supervisorPssKb` | {'int': 2581} |
| `systemdJournaldPssKb` | {'int': 2581} |
| `systemdOtherPssKb` | {'int': 2581} |
| `trustAnchorsPssKb` | {'int': 2581} |
| `uaGovernorPssKb` | {'int': 2581} |
| `unrecognizedNodeProcesses` | {'int': 2581} |
| `unrecognizedNodePssKb` | {'int': 2581} |
| `unrecognizedOtherPssKb` | {'int': 2581} |
| `webBotAuthPssKb` | {'int': 2581} |
| `websockifyPssKb` | {'int': 2581} |
| `windowRouterPssKb` | {'int': 2581} |
| `x11vncPssKb` | {'int': 2581} |
| `xfcePanelPssKb` | {'int': 2581} |
| `xfwm4PssKb` | {'int': 2581} |
| `xvfbPssKb` | {'int': 2581} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 517} |
| `kind` | {'str': 517} |
| `source` | {'str': 517} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2581 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
