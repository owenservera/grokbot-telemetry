# sandbox_telemetry_parse — 2026-12-30 15:56:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3318318 lines=4711
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2142 |
| `process_role_sample` | 2142 |
| `store_fuse_start` | 419 |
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
| `chromeBrowserPssKb` | {'int': 2142} |
| `chromeGpuPssKb` | {'int': 2142} |
| `chromeOtherPssKb` | {'int': 2142} |
| `chromeProcesses` | {'int': 2142} |
| `chromeProfiles` | {'int': 2142} |
| `chromeRendererMaxPssKb` | {'int': 2142} |
| `chromeRendererPssKb` | {'int': 2142} |
| `chromeRenderers` | {'int': 2142} |
| `chromeTabs` | {'int': 2142} |
| `chromeTabsProbedProfiles` | {'int': 2142} |
| `chromeUtilityPssKb` | {'int': 2142} |
| `desktopPssKb` | {'int': 2142} |
| `hostPssKb` | {'int': 2142} |
| `initMode` | {'str': 2142} |
| `kind` | {'str': 2142} |
| `memAvailableKb` | {'int': 2142} |
| `memTotalKb` | {'int': 2142} |
| `memoryTuning` | {'bool': 2142} |
| `otherPssKb` | {'int': 2142} |
| `processes` | {'int': 2142} |
| `pssFallbackProcesses` | {'int': 2142} |
| `pssShmemKb` | {'int': 2142} |
| `shmemKb` | {'int': 2142} |
| `systemdProcesses` | {'int': 2142} |
| `systemdPssKb` | {'int': 2142} |
| `tmpfsDevShmKb` | {'int': 2142} |
| `tmpfsOtherKb` | {'int': 2142} |
| `tmpfsRunKb` | {'int': 2142} |
| `tmpfsRunUserKb` | {'int': 2142} |
| `tmpfsTailnetKb` | {'int': 2142} |
| `tmpfsTotalUsedKb` | {'int': 2142} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2142} |
| `boundedLogPssKb` | {'int': 2142} |
| `boxNodeOtherPssKb` | {'int': 2142} |
| `boxSystemPssKb` | {'int': 2142} |
| `cookiePersistPssKb` | {'int': 2142} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2142} |
| `desktopOtherPssKb` | {'int': 2142} |
| `egressTunnelPssKb` | {'int': 2142} |
| `execDaemonPrimaryPssKb` | {'int': 2142} |
| `execDaemonWindowProcesses` | {'int': 2142} |
| `execDaemonWindowPssKb` | {'int': 2142} |
| `exitWatchPssKb` | {'int': 2142} |
| `kind` | {'str': 2142} |
| `memoryTuning` | {'bool': 2142} |
| `memoryWatchPssKb` | {'int': 2142} |
| `picomPssKb` | {'int': 2142} |
| `playwrightServerPssKb` | {'int': 2142} |
| `playwrightWorkerPssKb` | {'int': 2142} |
| `sandHostPssKb` | {'int': 2142} |
| `sessionSyncPssKb` | {'int': 2142} |
| `storeFusePssKb` | {'int': 2142} |
| `supervisorPssKb` | {'int': 2142} |
| `systemdJournaldPssKb` | {'int': 2142} |
| `systemdOtherPssKb` | {'int': 2142} |
| `trustAnchorsPssKb` | {'int': 2142} |
| `uaGovernorPssKb` | {'int': 2142} |
| `unrecognizedNodeProcesses` | {'int': 2142} |
| `unrecognizedNodePssKb` | {'int': 2142} |
| `unrecognizedOtherPssKb` | {'int': 2142} |
| `webBotAuthPssKb` | {'int': 2142} |
| `websockifyPssKb` | {'int': 2142} |
| `windowRouterPssKb` | {'int': 2142} |
| `x11vncPssKb` | {'int': 2142} |
| `xfcePanelPssKb` | {'int': 2142} |
| `xfwm4PssKb` | {'int': 2142} |
| `xvfbPssKb` | {'int': 2142} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 419} |
| `kind` | {'str': 419} |
| `source` | {'str': 419} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2142 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
