# sandbox_telemetry_parse — 2026-12-29 08:02:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1196890 lines=1708
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 772 |
| `process_role_sample` | 772 |
| `store_fuse_start` | 156 |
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
| `chromeBrowserPssKb` | {'int': 772} |
| `chromeGpuPssKb` | {'int': 772} |
| `chromeOtherPssKb` | {'int': 772} |
| `chromeProcesses` | {'int': 772} |
| `chromeProfiles` | {'int': 772} |
| `chromeRendererMaxPssKb` | {'int': 772} |
| `chromeRendererPssKb` | {'int': 772} |
| `chromeRenderers` | {'int': 772} |
| `chromeTabs` | {'int': 772} |
| `chromeTabsProbedProfiles` | {'int': 772} |
| `chromeUtilityPssKb` | {'int': 772} |
| `desktopPssKb` | {'int': 772} |
| `hostPssKb` | {'int': 772} |
| `initMode` | {'str': 772} |
| `kind` | {'str': 772} |
| `memAvailableKb` | {'int': 772} |
| `memTotalKb` | {'int': 772} |
| `memoryTuning` | {'bool': 772} |
| `otherPssKb` | {'int': 772} |
| `processes` | {'int': 772} |
| `pssFallbackProcesses` | {'int': 772} |
| `pssShmemKb` | {'int': 772} |
| `shmemKb` | {'int': 772} |
| `systemdProcesses` | {'int': 772} |
| `systemdPssKb` | {'int': 772} |
| `tmpfsDevShmKb` | {'int': 772} |
| `tmpfsOtherKb` | {'int': 772} |
| `tmpfsRunKb` | {'int': 772} |
| `tmpfsRunUserKb` | {'int': 772} |
| `tmpfsTailnetKb` | {'int': 772} |
| `tmpfsTotalUsedKb` | {'int': 772} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 772} |
| `boundedLogPssKb` | {'int': 772} |
| `boxNodeOtherPssKb` | {'int': 772} |
| `boxSystemPssKb` | {'int': 772} |
| `cookiePersistPssKb` | {'int': 772} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 772} |
| `desktopOtherPssKb` | {'int': 772} |
| `egressTunnelPssKb` | {'int': 772} |
| `execDaemonPrimaryPssKb` | {'int': 772} |
| `execDaemonWindowProcesses` | {'int': 772} |
| `execDaemonWindowPssKb` | {'int': 772} |
| `exitWatchPssKb` | {'int': 772} |
| `kind` | {'str': 772} |
| `memoryTuning` | {'bool': 772} |
| `memoryWatchPssKb` | {'int': 772} |
| `picomPssKb` | {'int': 772} |
| `playwrightServerPssKb` | {'int': 772} |
| `playwrightWorkerPssKb` | {'int': 772} |
| `sandHostPssKb` | {'int': 772} |
| `sessionSyncPssKb` | {'int': 772} |
| `storeFusePssKb` | {'int': 772} |
| `supervisorPssKb` | {'int': 772} |
| `systemdJournaldPssKb` | {'int': 772} |
| `systemdOtherPssKb` | {'int': 772} |
| `trustAnchorsPssKb` | {'int': 772} |
| `uaGovernorPssKb` | {'int': 772} |
| `unrecognizedNodeProcesses` | {'int': 772} |
| `unrecognizedNodePssKb` | {'int': 772} |
| `unrecognizedOtherPssKb` | {'int': 772} |
| `webBotAuthPssKb` | {'int': 772} |
| `websockifyPssKb` | {'int': 772} |
| `windowRouterPssKb` | {'int': 772} |
| `x11vncPssKb` | {'int': 772} |
| `xfcePanelPssKb` | {'int': 772} |
| `xfwm4PssKb` | {'int': 772} |
| `xvfbPssKb` | {'int': 772} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 156} |
| `kind` | {'str': 156} |
| `source` | {'str': 156} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=772 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
