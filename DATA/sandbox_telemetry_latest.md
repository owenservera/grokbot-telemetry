# sandbox_telemetry_parse — 2026-12-31 05:15:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4179208 lines=5947
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2697 |
| `process_role_sample` | 2697 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2697} |
| `chromeGpuPssKb` | {'int': 2697} |
| `chromeOtherPssKb` | {'int': 2697} |
| `chromeProcesses` | {'int': 2697} |
| `chromeProfiles` | {'int': 2697} |
| `chromeRendererMaxPssKb` | {'int': 2697} |
| `chromeRendererPssKb` | {'int': 2697} |
| `chromeRenderers` | {'int': 2697} |
| `chromeTabs` | {'int': 2697} |
| `chromeTabsProbedProfiles` | {'int': 2697} |
| `chromeUtilityPssKb` | {'int': 2697} |
| `desktopPssKb` | {'int': 2697} |
| `hostPssKb` | {'int': 2697} |
| `initMode` | {'str': 2697} |
| `kind` | {'str': 2697} |
| `memAvailableKb` | {'int': 2697} |
| `memTotalKb` | {'int': 2697} |
| `memoryTuning` | {'bool': 2697} |
| `otherPssKb` | {'int': 2697} |
| `processes` | {'int': 2697} |
| `pssFallbackProcesses` | {'int': 2697} |
| `pssShmemKb` | {'int': 2697} |
| `shmemKb` | {'int': 2697} |
| `systemdProcesses` | {'int': 2697} |
| `systemdPssKb` | {'int': 2697} |
| `tmpfsDevShmKb` | {'int': 2697} |
| `tmpfsOtherKb` | {'int': 2697} |
| `tmpfsRunKb` | {'int': 2697} |
| `tmpfsRunUserKb` | {'int': 2697} |
| `tmpfsTailnetKb` | {'int': 2697} |
| `tmpfsTotalUsedKb` | {'int': 2697} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2697} |
| `boundedLogPssKb` | {'int': 2697} |
| `boxNodeOtherPssKb` | {'int': 2697} |
| `boxSystemPssKb` | {'int': 2697} |
| `cookiePersistPssKb` | {'int': 2697} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2697} |
| `desktopOtherPssKb` | {'int': 2697} |
| `egressTunnelPssKb` | {'int': 2697} |
| `execDaemonPrimaryPssKb` | {'int': 2697} |
| `execDaemonWindowProcesses` | {'int': 2697} |
| `execDaemonWindowPssKb` | {'int': 2697} |
| `exitWatchPssKb` | {'int': 2697} |
| `kind` | {'str': 2697} |
| `memoryTuning` | {'bool': 2697} |
| `memoryWatchPssKb` | {'int': 2697} |
| `picomPssKb` | {'int': 2697} |
| `playwrightServerPssKb` | {'int': 2697} |
| `playwrightWorkerPssKb` | {'int': 2697} |
| `sandHostPssKb` | {'int': 2697} |
| `sessionSyncPssKb` | {'int': 2697} |
| `storeFusePssKb` | {'int': 2697} |
| `supervisorPssKb` | {'int': 2697} |
| `systemdJournaldPssKb` | {'int': 2697} |
| `systemdOtherPssKb` | {'int': 2697} |
| `trustAnchorsPssKb` | {'int': 2697} |
| `uaGovernorPssKb` | {'int': 2697} |
| `unrecognizedNodeProcesses` | {'int': 2697} |
| `unrecognizedNodePssKb` | {'int': 2697} |
| `unrecognizedOtherPssKb` | {'int': 2697} |
| `webBotAuthPssKb` | {'int': 2697} |
| `websockifyPssKb` | {'int': 2697} |
| `windowRouterPssKb` | {'int': 2697} |
| `x11vncPssKb` | {'int': 2697} |
| `xfcePanelPssKb` | {'int': 2697} |
| `xfwm4PssKb` | {'int': 2697} |
| `xvfbPssKb` | {'int': 2697} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2697 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
