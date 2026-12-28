# sandbox_telemetry_parse — 2026-12-29 00:46:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=710420 lines=1018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 458 |
| `process_role_sample` | 458 |
| `store_fuse_start` | 94 |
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
| `chromeBrowserPssKb` | {'int': 458} |
| `chromeGpuPssKb` | {'int': 458} |
| `chromeOtherPssKb` | {'int': 458} |
| `chromeProcesses` | {'int': 458} |
| `chromeProfiles` | {'int': 458} |
| `chromeRendererMaxPssKb` | {'int': 458} |
| `chromeRendererPssKb` | {'int': 458} |
| `chromeRenderers` | {'int': 458} |
| `chromeTabs` | {'int': 458} |
| `chromeTabsProbedProfiles` | {'int': 458} |
| `chromeUtilityPssKb` | {'int': 458} |
| `desktopPssKb` | {'int': 458} |
| `hostPssKb` | {'int': 458} |
| `initMode` | {'str': 458} |
| `kind` | {'str': 458} |
| `memAvailableKb` | {'int': 458} |
| `memTotalKb` | {'int': 458} |
| `memoryTuning` | {'bool': 458} |
| `otherPssKb` | {'int': 458} |
| `processes` | {'int': 458} |
| `pssFallbackProcesses` | {'int': 458} |
| `pssShmemKb` | {'int': 458} |
| `shmemKb` | {'int': 458} |
| `systemdProcesses` | {'int': 458} |
| `systemdPssKb` | {'int': 458} |
| `tmpfsDevShmKb` | {'int': 458} |
| `tmpfsOtherKb` | {'int': 458} |
| `tmpfsRunKb` | {'int': 458} |
| `tmpfsRunUserKb` | {'int': 458} |
| `tmpfsTailnetKb` | {'int': 458} |
| `tmpfsTotalUsedKb` | {'int': 458} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 458} |
| `boundedLogPssKb` | {'int': 458} |
| `boxNodeOtherPssKb` | {'int': 458} |
| `boxSystemPssKb` | {'int': 458} |
| `cookiePersistPssKb` | {'int': 458} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 458} |
| `desktopOtherPssKb` | {'int': 458} |
| `egressTunnelPssKb` | {'int': 458} |
| `execDaemonPrimaryPssKb` | {'int': 458} |
| `execDaemonWindowProcesses` | {'int': 458} |
| `execDaemonWindowPssKb` | {'int': 458} |
| `exitWatchPssKb` | {'int': 458} |
| `kind` | {'str': 458} |
| `memoryTuning` | {'bool': 458} |
| `memoryWatchPssKb` | {'int': 458} |
| `picomPssKb` | {'int': 458} |
| `playwrightServerPssKb` | {'int': 458} |
| `playwrightWorkerPssKb` | {'int': 458} |
| `sandHostPssKb` | {'int': 458} |
| `sessionSyncPssKb` | {'int': 458} |
| `storeFusePssKb` | {'int': 458} |
| `supervisorPssKb` | {'int': 458} |
| `systemdJournaldPssKb` | {'int': 458} |
| `systemdOtherPssKb` | {'int': 458} |
| `trustAnchorsPssKb` | {'int': 458} |
| `uaGovernorPssKb` | {'int': 458} |
| `unrecognizedNodeProcesses` | {'int': 458} |
| `unrecognizedNodePssKb` | {'int': 458} |
| `unrecognizedOtherPssKb` | {'int': 458} |
| `webBotAuthPssKb` | {'int': 458} |
| `websockifyPssKb` | {'int': 458} |
| `windowRouterPssKb` | {'int': 458} |
| `x11vncPssKb` | {'int': 458} |
| `xfcePanelPssKb` | {'int': 458} |
| `xfwm4PssKb` | {'int': 458} |
| `xvfbPssKb` | {'int': 458} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 94} |
| `kind` | {'str': 94} |
| `source` | {'str': 94} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=458 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
