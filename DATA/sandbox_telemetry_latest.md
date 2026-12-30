# sandbox_telemetry_parse — 2026-12-30 02:59:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2449391 lines=3480
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1581 |
| `process_role_sample` | 1581 |
| `store_fuse_start` | 310 |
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
| `chromeBrowserPssKb` | {'int': 1581} |
| `chromeGpuPssKb` | {'int': 1581} |
| `chromeOtherPssKb` | {'int': 1581} |
| `chromeProcesses` | {'int': 1581} |
| `chromeProfiles` | {'int': 1581} |
| `chromeRendererMaxPssKb` | {'int': 1581} |
| `chromeRendererPssKb` | {'int': 1581} |
| `chromeRenderers` | {'int': 1581} |
| `chromeTabs` | {'int': 1581} |
| `chromeTabsProbedProfiles` | {'int': 1581} |
| `chromeUtilityPssKb` | {'int': 1581} |
| `desktopPssKb` | {'int': 1581} |
| `hostPssKb` | {'int': 1581} |
| `initMode` | {'str': 1581} |
| `kind` | {'str': 1581} |
| `memAvailableKb` | {'int': 1581} |
| `memTotalKb` | {'int': 1581} |
| `memoryTuning` | {'bool': 1581} |
| `otherPssKb` | {'int': 1581} |
| `processes` | {'int': 1581} |
| `pssFallbackProcesses` | {'int': 1581} |
| `pssShmemKb` | {'int': 1581} |
| `shmemKb` | {'int': 1581} |
| `systemdProcesses` | {'int': 1581} |
| `systemdPssKb` | {'int': 1581} |
| `tmpfsDevShmKb` | {'int': 1581} |
| `tmpfsOtherKb` | {'int': 1581} |
| `tmpfsRunKb` | {'int': 1581} |
| `tmpfsRunUserKb` | {'int': 1581} |
| `tmpfsTailnetKb` | {'int': 1581} |
| `tmpfsTotalUsedKb` | {'int': 1581} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1581} |
| `boundedLogPssKb` | {'int': 1581} |
| `boxNodeOtherPssKb` | {'int': 1581} |
| `boxSystemPssKb` | {'int': 1581} |
| `cookiePersistPssKb` | {'int': 1581} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1581} |
| `desktopOtherPssKb` | {'int': 1581} |
| `egressTunnelPssKb` | {'int': 1581} |
| `execDaemonPrimaryPssKb` | {'int': 1581} |
| `execDaemonWindowProcesses` | {'int': 1581} |
| `execDaemonWindowPssKb` | {'int': 1581} |
| `exitWatchPssKb` | {'int': 1581} |
| `kind` | {'str': 1581} |
| `memoryTuning` | {'bool': 1581} |
| `memoryWatchPssKb` | {'int': 1581} |
| `picomPssKb` | {'int': 1581} |
| `playwrightServerPssKb` | {'int': 1581} |
| `playwrightWorkerPssKb` | {'int': 1581} |
| `sandHostPssKb` | {'int': 1581} |
| `sessionSyncPssKb` | {'int': 1581} |
| `storeFusePssKb` | {'int': 1581} |
| `supervisorPssKb` | {'int': 1581} |
| `systemdJournaldPssKb` | {'int': 1581} |
| `systemdOtherPssKb` | {'int': 1581} |
| `trustAnchorsPssKb` | {'int': 1581} |
| `uaGovernorPssKb` | {'int': 1581} |
| `unrecognizedNodeProcesses` | {'int': 1581} |
| `unrecognizedNodePssKb` | {'int': 1581} |
| `unrecognizedOtherPssKb` | {'int': 1581} |
| `webBotAuthPssKb` | {'int': 1581} |
| `websockifyPssKb` | {'int': 1581} |
| `windowRouterPssKb` | {'int': 1581} |
| `x11vncPssKb` | {'int': 1581} |
| `xfcePanelPssKb` | {'int': 1581} |
| `xfwm4PssKb` | {'int': 1581} |
| `xvfbPssKb` | {'int': 1581} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 310} |
| `kind` | {'str': 310} |
| `source` | {'str': 310} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1581 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
