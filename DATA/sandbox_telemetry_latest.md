# sandbox_telemetry_parse — 2026-12-28 16:52:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=174056 lines=252
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 112 |
| `process_role_sample` | 112 |
| `store_fuse_start` | 20 |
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
| `chromeBrowserPssKb` | {'int': 112} |
| `chromeGpuPssKb` | {'int': 112} |
| `chromeOtherPssKb` | {'int': 112} |
| `chromeProcesses` | {'int': 112} |
| `chromeProfiles` | {'int': 112} |
| `chromeRendererMaxPssKb` | {'int': 112} |
| `chromeRendererPssKb` | {'int': 112} |
| `chromeRenderers` | {'int': 112} |
| `chromeTabs` | {'int': 112} |
| `chromeTabsProbedProfiles` | {'int': 112} |
| `chromeUtilityPssKb` | {'int': 112} |
| `desktopPssKb` | {'int': 112} |
| `hostPssKb` | {'int': 112} |
| `initMode` | {'str': 112} |
| `kind` | {'str': 112} |
| `memAvailableKb` | {'int': 112} |
| `memTotalKb` | {'int': 112} |
| `memoryTuning` | {'bool': 112} |
| `otherPssKb` | {'int': 112} |
| `processes` | {'int': 112} |
| `pssFallbackProcesses` | {'int': 112} |
| `pssShmemKb` | {'int': 112} |
| `shmemKb` | {'int': 112} |
| `systemdProcesses` | {'int': 112} |
| `systemdPssKb` | {'int': 112} |
| `tmpfsDevShmKb` | {'int': 112} |
| `tmpfsOtherKb` | {'int': 112} |
| `tmpfsRunKb` | {'int': 112} |
| `tmpfsRunUserKb` | {'int': 112} |
| `tmpfsTailnetKb` | {'int': 112} |
| `tmpfsTotalUsedKb` | {'int': 112} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 112} |
| `boundedLogPssKb` | {'int': 112} |
| `boxNodeOtherPssKb` | {'int': 112} |
| `boxSystemPssKb` | {'int': 112} |
| `cookiePersistPssKb` | {'int': 112} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 112} |
| `desktopOtherPssKb` | {'int': 112} |
| `egressTunnelPssKb` | {'int': 112} |
| `execDaemonPrimaryPssKb` | {'int': 112} |
| `execDaemonWindowProcesses` | {'int': 112} |
| `execDaemonWindowPssKb` | {'int': 112} |
| `exitWatchPssKb` | {'int': 112} |
| `kind` | {'str': 112} |
| `memoryTuning` | {'bool': 112} |
| `memoryWatchPssKb` | {'int': 112} |
| `picomPssKb` | {'int': 112} |
| `playwrightServerPssKb` | {'int': 112} |
| `playwrightWorkerPssKb` | {'int': 112} |
| `sandHostPssKb` | {'int': 112} |
| `sessionSyncPssKb` | {'int': 112} |
| `storeFusePssKb` | {'int': 112} |
| `supervisorPssKb` | {'int': 112} |
| `systemdJournaldPssKb` | {'int': 112} |
| `systemdOtherPssKb` | {'int': 112} |
| `trustAnchorsPssKb` | {'int': 112} |
| `uaGovernorPssKb` | {'int': 112} |
| `unrecognizedNodeProcesses` | {'int': 112} |
| `unrecognizedNodePssKb` | {'int': 112} |
| `unrecognizedOtherPssKb` | {'int': 112} |
| `webBotAuthPssKb` | {'int': 112} |
| `websockifyPssKb` | {'int': 112} |
| `windowRouterPssKb` | {'int': 112} |
| `x11vncPssKb` | {'int': 112} |
| `xfcePanelPssKb` | {'int': 112} |
| `xfwm4PssKb` | {'int': 112} |
| `xvfbPssKb` | {'int': 112} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 20} |
| `kind` | {'str': 20} |
| `source` | {'str': 20} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=112 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
