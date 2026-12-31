# sandbox_telemetry_parse — 2026-12-31 05:41:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4211756 lines=5993
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2718 |
| `process_role_sample` | 2718 |
| `store_fuse_start` | 545 |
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
| `chromeBrowserPssKb` | {'int': 2718} |
| `chromeGpuPssKb` | {'int': 2718} |
| `chromeOtherPssKb` | {'int': 2718} |
| `chromeProcesses` | {'int': 2718} |
| `chromeProfiles` | {'int': 2718} |
| `chromeRendererMaxPssKb` | {'int': 2718} |
| `chromeRendererPssKb` | {'int': 2718} |
| `chromeRenderers` | {'int': 2718} |
| `chromeTabs` | {'int': 2718} |
| `chromeTabsProbedProfiles` | {'int': 2718} |
| `chromeUtilityPssKb` | {'int': 2718} |
| `desktopPssKb` | {'int': 2718} |
| `hostPssKb` | {'int': 2718} |
| `initMode` | {'str': 2718} |
| `kind` | {'str': 2718} |
| `memAvailableKb` | {'int': 2718} |
| `memTotalKb` | {'int': 2718} |
| `memoryTuning` | {'bool': 2718} |
| `otherPssKb` | {'int': 2718} |
| `processes` | {'int': 2718} |
| `pssFallbackProcesses` | {'int': 2718} |
| `pssShmemKb` | {'int': 2718} |
| `shmemKb` | {'int': 2718} |
| `systemdProcesses` | {'int': 2718} |
| `systemdPssKb` | {'int': 2718} |
| `tmpfsDevShmKb` | {'int': 2718} |
| `tmpfsOtherKb` | {'int': 2718} |
| `tmpfsRunKb` | {'int': 2718} |
| `tmpfsRunUserKb` | {'int': 2718} |
| `tmpfsTailnetKb` | {'int': 2718} |
| `tmpfsTotalUsedKb` | {'int': 2718} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2718} |
| `boundedLogPssKb` | {'int': 2718} |
| `boxNodeOtherPssKb` | {'int': 2718} |
| `boxSystemPssKb` | {'int': 2718} |
| `cookiePersistPssKb` | {'int': 2718} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2718} |
| `desktopOtherPssKb` | {'int': 2718} |
| `egressTunnelPssKb` | {'int': 2718} |
| `execDaemonPrimaryPssKb` | {'int': 2718} |
| `execDaemonWindowProcesses` | {'int': 2718} |
| `execDaemonWindowPssKb` | {'int': 2718} |
| `exitWatchPssKb` | {'int': 2718} |
| `kind` | {'str': 2718} |
| `memoryTuning` | {'bool': 2718} |
| `memoryWatchPssKb` | {'int': 2718} |
| `picomPssKb` | {'int': 2718} |
| `playwrightServerPssKb` | {'int': 2718} |
| `playwrightWorkerPssKb` | {'int': 2718} |
| `sandHostPssKb` | {'int': 2718} |
| `sessionSyncPssKb` | {'int': 2718} |
| `storeFusePssKb` | {'int': 2718} |
| `supervisorPssKb` | {'int': 2718} |
| `systemdJournaldPssKb` | {'int': 2718} |
| `systemdOtherPssKb` | {'int': 2718} |
| `trustAnchorsPssKb` | {'int': 2718} |
| `uaGovernorPssKb` | {'int': 2718} |
| `unrecognizedNodeProcesses` | {'int': 2718} |
| `unrecognizedNodePssKb` | {'int': 2718} |
| `unrecognizedOtherPssKb` | {'int': 2718} |
| `webBotAuthPssKb` | {'int': 2718} |
| `websockifyPssKb` | {'int': 2718} |
| `windowRouterPssKb` | {'int': 2718} |
| `x11vncPssKb` | {'int': 2718} |
| `xfcePanelPssKb` | {'int': 2718} |
| `xfwm4PssKb` | {'int': 2718} |
| `xvfbPssKb` | {'int': 2718} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 545} |
| `kind` | {'str': 545} |
| `source` | {'str': 545} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2718 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
