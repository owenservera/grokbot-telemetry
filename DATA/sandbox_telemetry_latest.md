# sandbox_telemetry_parse — 2026-12-31 13:19:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4709294 lines=6702
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3039 |
| `process_role_sample` | 3039 |
| `store_fuse_start` | 612 |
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
| `chromeBrowserPssKb` | {'int': 3039} |
| `chromeGpuPssKb` | {'int': 3039} |
| `chromeOtherPssKb` | {'int': 3039} |
| `chromeProcesses` | {'int': 3039} |
| `chromeProfiles` | {'int': 3039} |
| `chromeRendererMaxPssKb` | {'int': 3039} |
| `chromeRendererPssKb` | {'int': 3039} |
| `chromeRenderers` | {'int': 3039} |
| `chromeTabs` | {'int': 3039} |
| `chromeTabsProbedProfiles` | {'int': 3039} |
| `chromeUtilityPssKb` | {'int': 3039} |
| `desktopPssKb` | {'int': 3039} |
| `hostPssKb` | {'int': 3039} |
| `initMode` | {'str': 3039} |
| `kind` | {'str': 3039} |
| `memAvailableKb` | {'int': 3039} |
| `memTotalKb` | {'int': 3039} |
| `memoryTuning` | {'bool': 3039} |
| `otherPssKb` | {'int': 3039} |
| `processes` | {'int': 3039} |
| `pssFallbackProcesses` | {'int': 3039} |
| `pssShmemKb` | {'int': 3039} |
| `shmemKb` | {'int': 3039} |
| `systemdProcesses` | {'int': 3039} |
| `systemdPssKb` | {'int': 3039} |
| `tmpfsDevShmKb` | {'int': 3039} |
| `tmpfsOtherKb` | {'int': 3039} |
| `tmpfsRunKb` | {'int': 3039} |
| `tmpfsRunUserKb` | {'int': 3039} |
| `tmpfsTailnetKb` | {'int': 3039} |
| `tmpfsTotalUsedKb` | {'int': 3039} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3039} |
| `boundedLogPssKb` | {'int': 3039} |
| `boxNodeOtherPssKb` | {'int': 3039} |
| `boxSystemPssKb` | {'int': 3039} |
| `cookiePersistPssKb` | {'int': 3039} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3039} |
| `desktopOtherPssKb` | {'int': 3039} |
| `egressTunnelPssKb` | {'int': 3039} |
| `execDaemonPrimaryPssKb` | {'int': 3039} |
| `execDaemonWindowProcesses` | {'int': 3039} |
| `execDaemonWindowPssKb` | {'int': 3039} |
| `exitWatchPssKb` | {'int': 3039} |
| `kind` | {'str': 3039} |
| `memoryTuning` | {'bool': 3039} |
| `memoryWatchPssKb` | {'int': 3039} |
| `picomPssKb` | {'int': 3039} |
| `playwrightServerPssKb` | {'int': 3039} |
| `playwrightWorkerPssKb` | {'int': 3039} |
| `sandHostPssKb` | {'int': 3039} |
| `sessionSyncPssKb` | {'int': 3039} |
| `storeFusePssKb` | {'int': 3039} |
| `supervisorPssKb` | {'int': 3039} |
| `systemdJournaldPssKb` | {'int': 3039} |
| `systemdOtherPssKb` | {'int': 3039} |
| `trustAnchorsPssKb` | {'int': 3039} |
| `uaGovernorPssKb` | {'int': 3039} |
| `unrecognizedNodeProcesses` | {'int': 3039} |
| `unrecognizedNodePssKb` | {'int': 3039} |
| `unrecognizedOtherPssKb` | {'int': 3039} |
| `webBotAuthPssKb` | {'int': 3039} |
| `websockifyPssKb` | {'int': 3039} |
| `windowRouterPssKb` | {'int': 3039} |
| `x11vncPssKb` | {'int': 3039} |
| `xfcePanelPssKb` | {'int': 3039} |
| `xfwm4PssKb` | {'int': 3039} |
| `xvfbPssKb` | {'int': 3039} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 612} |
| `kind` | {'str': 612} |
| `source` | {'str': 612} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3039 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
