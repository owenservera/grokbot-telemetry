# sandbox_telemetry_parse — 2026-12-30 01:23:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2342602 lines=3330
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1512 |
| `process_role_sample` | 1512 |
| `store_fuse_start` | 298 |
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
| `chromeBrowserPssKb` | {'int': 1512} |
| `chromeGpuPssKb` | {'int': 1512} |
| `chromeOtherPssKb` | {'int': 1512} |
| `chromeProcesses` | {'int': 1512} |
| `chromeProfiles` | {'int': 1512} |
| `chromeRendererMaxPssKb` | {'int': 1512} |
| `chromeRendererPssKb` | {'int': 1512} |
| `chromeRenderers` | {'int': 1512} |
| `chromeTabs` | {'int': 1512} |
| `chromeTabsProbedProfiles` | {'int': 1512} |
| `chromeUtilityPssKb` | {'int': 1512} |
| `desktopPssKb` | {'int': 1512} |
| `hostPssKb` | {'int': 1512} |
| `initMode` | {'str': 1512} |
| `kind` | {'str': 1512} |
| `memAvailableKb` | {'int': 1512} |
| `memTotalKb` | {'int': 1512} |
| `memoryTuning` | {'bool': 1512} |
| `otherPssKb` | {'int': 1512} |
| `processes` | {'int': 1512} |
| `pssFallbackProcesses` | {'int': 1512} |
| `pssShmemKb` | {'int': 1512} |
| `shmemKb` | {'int': 1512} |
| `systemdProcesses` | {'int': 1512} |
| `systemdPssKb` | {'int': 1512} |
| `tmpfsDevShmKb` | {'int': 1512} |
| `tmpfsOtherKb` | {'int': 1512} |
| `tmpfsRunKb` | {'int': 1512} |
| `tmpfsRunUserKb` | {'int': 1512} |
| `tmpfsTailnetKb` | {'int': 1512} |
| `tmpfsTotalUsedKb` | {'int': 1512} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1512} |
| `boundedLogPssKb` | {'int': 1512} |
| `boxNodeOtherPssKb` | {'int': 1512} |
| `boxSystemPssKb` | {'int': 1512} |
| `cookiePersistPssKb` | {'int': 1512} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1512} |
| `desktopOtherPssKb` | {'int': 1512} |
| `egressTunnelPssKb` | {'int': 1512} |
| `execDaemonPrimaryPssKb` | {'int': 1512} |
| `execDaemonWindowProcesses` | {'int': 1512} |
| `execDaemonWindowPssKb` | {'int': 1512} |
| `exitWatchPssKb` | {'int': 1512} |
| `kind` | {'str': 1512} |
| `memoryTuning` | {'bool': 1512} |
| `memoryWatchPssKb` | {'int': 1512} |
| `picomPssKb` | {'int': 1512} |
| `playwrightServerPssKb` | {'int': 1512} |
| `playwrightWorkerPssKb` | {'int': 1512} |
| `sandHostPssKb` | {'int': 1512} |
| `sessionSyncPssKb` | {'int': 1512} |
| `storeFusePssKb` | {'int': 1512} |
| `supervisorPssKb` | {'int': 1512} |
| `systemdJournaldPssKb` | {'int': 1512} |
| `systemdOtherPssKb` | {'int': 1512} |
| `trustAnchorsPssKb` | {'int': 1512} |
| `uaGovernorPssKb` | {'int': 1512} |
| `unrecognizedNodeProcesses` | {'int': 1512} |
| `unrecognizedNodePssKb` | {'int': 1512} |
| `unrecognizedOtherPssKb` | {'int': 1512} |
| `webBotAuthPssKb` | {'int': 1512} |
| `websockifyPssKb` | {'int': 1512} |
| `windowRouterPssKb` | {'int': 1512} |
| `x11vncPssKb` | {'int': 1512} |
| `xfcePanelPssKb` | {'int': 1512} |
| `xfwm4PssKb` | {'int': 1512} |
| `xvfbPssKb` | {'int': 1512} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 298} |
| `kind` | {'str': 298} |
| `source` | {'str': 298} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1512 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
