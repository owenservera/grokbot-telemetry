# sandbox_telemetry_parse — 2026-12-30 12:47:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3118133 lines=4423
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2013 |
| `process_role_sample` | 2013 |
| `store_fuse_start` | 389 |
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
| `chromeBrowserPssKb` | {'int': 2013} |
| `chromeGpuPssKb` | {'int': 2013} |
| `chromeOtherPssKb` | {'int': 2013} |
| `chromeProcesses` | {'int': 2013} |
| `chromeProfiles` | {'int': 2013} |
| `chromeRendererMaxPssKb` | {'int': 2013} |
| `chromeRendererPssKb` | {'int': 2013} |
| `chromeRenderers` | {'int': 2013} |
| `chromeTabs` | {'int': 2013} |
| `chromeTabsProbedProfiles` | {'int': 2013} |
| `chromeUtilityPssKb` | {'int': 2013} |
| `desktopPssKb` | {'int': 2013} |
| `hostPssKb` | {'int': 2013} |
| `initMode` | {'str': 2013} |
| `kind` | {'str': 2013} |
| `memAvailableKb` | {'int': 2013} |
| `memTotalKb` | {'int': 2013} |
| `memoryTuning` | {'bool': 2013} |
| `otherPssKb` | {'int': 2013} |
| `processes` | {'int': 2013} |
| `pssFallbackProcesses` | {'int': 2013} |
| `pssShmemKb` | {'int': 2013} |
| `shmemKb` | {'int': 2013} |
| `systemdProcesses` | {'int': 2013} |
| `systemdPssKb` | {'int': 2013} |
| `tmpfsDevShmKb` | {'int': 2013} |
| `tmpfsOtherKb` | {'int': 2013} |
| `tmpfsRunKb` | {'int': 2013} |
| `tmpfsRunUserKb` | {'int': 2013} |
| `tmpfsTailnetKb` | {'int': 2013} |
| `tmpfsTotalUsedKb` | {'int': 2013} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2013} |
| `boundedLogPssKb` | {'int': 2013} |
| `boxNodeOtherPssKb` | {'int': 2013} |
| `boxSystemPssKb` | {'int': 2013} |
| `cookiePersistPssKb` | {'int': 2013} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2013} |
| `desktopOtherPssKb` | {'int': 2013} |
| `egressTunnelPssKb` | {'int': 2013} |
| `execDaemonPrimaryPssKb` | {'int': 2013} |
| `execDaemonWindowProcesses` | {'int': 2013} |
| `execDaemonWindowPssKb` | {'int': 2013} |
| `exitWatchPssKb` | {'int': 2013} |
| `kind` | {'str': 2013} |
| `memoryTuning` | {'bool': 2013} |
| `memoryWatchPssKb` | {'int': 2013} |
| `picomPssKb` | {'int': 2013} |
| `playwrightServerPssKb` | {'int': 2013} |
| `playwrightWorkerPssKb` | {'int': 2013} |
| `sandHostPssKb` | {'int': 2013} |
| `sessionSyncPssKb` | {'int': 2013} |
| `storeFusePssKb` | {'int': 2013} |
| `supervisorPssKb` | {'int': 2013} |
| `systemdJournaldPssKb` | {'int': 2013} |
| `systemdOtherPssKb` | {'int': 2013} |
| `trustAnchorsPssKb` | {'int': 2013} |
| `uaGovernorPssKb` | {'int': 2013} |
| `unrecognizedNodeProcesses` | {'int': 2013} |
| `unrecognizedNodePssKb` | {'int': 2013} |
| `unrecognizedOtherPssKb` | {'int': 2013} |
| `webBotAuthPssKb` | {'int': 2013} |
| `websockifyPssKb` | {'int': 2013} |
| `windowRouterPssKb` | {'int': 2013} |
| `x11vncPssKb` | {'int': 2013} |
| `xfcePanelPssKb` | {'int': 2013} |
| `xfwm4PssKb` | {'int': 2013} |
| `xvfbPssKb` | {'int': 2013} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 389} |
| `kind` | {'str': 389} |
| `source` | {'str': 389} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2013 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
