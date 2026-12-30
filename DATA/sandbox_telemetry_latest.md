# sandbox_telemetry_parse — 2026-12-30 02:35:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2430808 lines=3454
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1569 |
| `process_role_sample` | 1569 |
| `store_fuse_start` | 308 |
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
| `chromeBrowserPssKb` | {'int': 1569} |
| `chromeGpuPssKb` | {'int': 1569} |
| `chromeOtherPssKb` | {'int': 1569} |
| `chromeProcesses` | {'int': 1569} |
| `chromeProfiles` | {'int': 1569} |
| `chromeRendererMaxPssKb` | {'int': 1569} |
| `chromeRendererPssKb` | {'int': 1569} |
| `chromeRenderers` | {'int': 1569} |
| `chromeTabs` | {'int': 1569} |
| `chromeTabsProbedProfiles` | {'int': 1569} |
| `chromeUtilityPssKb` | {'int': 1569} |
| `desktopPssKb` | {'int': 1569} |
| `hostPssKb` | {'int': 1569} |
| `initMode` | {'str': 1569} |
| `kind` | {'str': 1569} |
| `memAvailableKb` | {'int': 1569} |
| `memTotalKb` | {'int': 1569} |
| `memoryTuning` | {'bool': 1569} |
| `otherPssKb` | {'int': 1569} |
| `processes` | {'int': 1569} |
| `pssFallbackProcesses` | {'int': 1569} |
| `pssShmemKb` | {'int': 1569} |
| `shmemKb` | {'int': 1569} |
| `systemdProcesses` | {'int': 1569} |
| `systemdPssKb` | {'int': 1569} |
| `tmpfsDevShmKb` | {'int': 1569} |
| `tmpfsOtherKb` | {'int': 1569} |
| `tmpfsRunKb` | {'int': 1569} |
| `tmpfsRunUserKb` | {'int': 1569} |
| `tmpfsTailnetKb` | {'int': 1569} |
| `tmpfsTotalUsedKb` | {'int': 1569} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1569} |
| `boundedLogPssKb` | {'int': 1569} |
| `boxNodeOtherPssKb` | {'int': 1569} |
| `boxSystemPssKb` | {'int': 1569} |
| `cookiePersistPssKb` | {'int': 1569} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1569} |
| `desktopOtherPssKb` | {'int': 1569} |
| `egressTunnelPssKb` | {'int': 1569} |
| `execDaemonPrimaryPssKb` | {'int': 1569} |
| `execDaemonWindowProcesses` | {'int': 1569} |
| `execDaemonWindowPssKb` | {'int': 1569} |
| `exitWatchPssKb` | {'int': 1569} |
| `kind` | {'str': 1569} |
| `memoryTuning` | {'bool': 1569} |
| `memoryWatchPssKb` | {'int': 1569} |
| `picomPssKb` | {'int': 1569} |
| `playwrightServerPssKb` | {'int': 1569} |
| `playwrightWorkerPssKb` | {'int': 1569} |
| `sandHostPssKb` | {'int': 1569} |
| `sessionSyncPssKb` | {'int': 1569} |
| `storeFusePssKb` | {'int': 1569} |
| `supervisorPssKb` | {'int': 1569} |
| `systemdJournaldPssKb` | {'int': 1569} |
| `systemdOtherPssKb` | {'int': 1569} |
| `trustAnchorsPssKb` | {'int': 1569} |
| `uaGovernorPssKb` | {'int': 1569} |
| `unrecognizedNodeProcesses` | {'int': 1569} |
| `unrecognizedNodePssKb` | {'int': 1569} |
| `unrecognizedOtherPssKb` | {'int': 1569} |
| `webBotAuthPssKb` | {'int': 1569} |
| `websockifyPssKb` | {'int': 1569} |
| `windowRouterPssKb` | {'int': 1569} |
| `x11vncPssKb` | {'int': 1569} |
| `xfcePanelPssKb` | {'int': 1569} |
| `xfwm4PssKb` | {'int': 1569} |
| `xvfbPssKb` | {'int': 1569} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 308} |
| `kind` | {'str': 308} |
| `source` | {'str': 308} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1569 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
