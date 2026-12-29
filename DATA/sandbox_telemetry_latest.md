# sandbox_telemetry_parse — 2026-12-29 14:12:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1590441 lines=2270
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1026 |
| `process_role_sample` | 1026 |
| `store_fuse_start` | 210 |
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
| `chromeBrowserPssKb` | {'int': 1026} |
| `chromeGpuPssKb` | {'int': 1026} |
| `chromeOtherPssKb` | {'int': 1026} |
| `chromeProcesses` | {'int': 1026} |
| `chromeProfiles` | {'int': 1026} |
| `chromeRendererMaxPssKb` | {'int': 1026} |
| `chromeRendererPssKb` | {'int': 1026} |
| `chromeRenderers` | {'int': 1026} |
| `chromeTabs` | {'int': 1026} |
| `chromeTabsProbedProfiles` | {'int': 1026} |
| `chromeUtilityPssKb` | {'int': 1026} |
| `desktopPssKb` | {'int': 1026} |
| `hostPssKb` | {'int': 1026} |
| `initMode` | {'str': 1026} |
| `kind` | {'str': 1026} |
| `memAvailableKb` | {'int': 1026} |
| `memTotalKb` | {'int': 1026} |
| `memoryTuning` | {'bool': 1026} |
| `otherPssKb` | {'int': 1026} |
| `processes` | {'int': 1026} |
| `pssFallbackProcesses` | {'int': 1026} |
| `pssShmemKb` | {'int': 1026} |
| `shmemKb` | {'int': 1026} |
| `systemdProcesses` | {'int': 1026} |
| `systemdPssKb` | {'int': 1026} |
| `tmpfsDevShmKb` | {'int': 1026} |
| `tmpfsOtherKb` | {'int': 1026} |
| `tmpfsRunKb` | {'int': 1026} |
| `tmpfsRunUserKb` | {'int': 1026} |
| `tmpfsTailnetKb` | {'int': 1026} |
| `tmpfsTotalUsedKb` | {'int': 1026} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1026} |
| `boundedLogPssKb` | {'int': 1026} |
| `boxNodeOtherPssKb` | {'int': 1026} |
| `boxSystemPssKb` | {'int': 1026} |
| `cookiePersistPssKb` | {'int': 1026} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1026} |
| `desktopOtherPssKb` | {'int': 1026} |
| `egressTunnelPssKb` | {'int': 1026} |
| `execDaemonPrimaryPssKb` | {'int': 1026} |
| `execDaemonWindowProcesses` | {'int': 1026} |
| `execDaemonWindowPssKb` | {'int': 1026} |
| `exitWatchPssKb` | {'int': 1026} |
| `kind` | {'str': 1026} |
| `memoryTuning` | {'bool': 1026} |
| `memoryWatchPssKb` | {'int': 1026} |
| `picomPssKb` | {'int': 1026} |
| `playwrightServerPssKb` | {'int': 1026} |
| `playwrightWorkerPssKb` | {'int': 1026} |
| `sandHostPssKb` | {'int': 1026} |
| `sessionSyncPssKb` | {'int': 1026} |
| `storeFusePssKb` | {'int': 1026} |
| `supervisorPssKb` | {'int': 1026} |
| `systemdJournaldPssKb` | {'int': 1026} |
| `systemdOtherPssKb` | {'int': 1026} |
| `trustAnchorsPssKb` | {'int': 1026} |
| `uaGovernorPssKb` | {'int': 1026} |
| `unrecognizedNodeProcesses` | {'int': 1026} |
| `unrecognizedNodePssKb` | {'int': 1026} |
| `unrecognizedOtherPssKb` | {'int': 1026} |
| `webBotAuthPssKb` | {'int': 1026} |
| `websockifyPssKb` | {'int': 1026} |
| `windowRouterPssKb` | {'int': 1026} |
| `x11vncPssKb` | {'int': 1026} |
| `xfcePanelPssKb` | {'int': 1026} |
| `xfwm4PssKb` | {'int': 1026} |
| `xvfbPssKb` | {'int': 1026} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 210} |
| `kind` | {'str': 210} |
| `source` | {'str': 210} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1026 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
