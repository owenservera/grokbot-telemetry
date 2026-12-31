# sandbox_telemetry_parse — 2026-12-31 21:40:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5228253 lines=7458
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3373 |
| `process_role_sample` | 3373 |
| `store_fuse_start` | 700 |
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
| `chromeBrowserPssKb` | {'int': 3373} |
| `chromeGpuPssKb` | {'int': 3373} |
| `chromeOtherPssKb` | {'int': 3373} |
| `chromeProcesses` | {'int': 3373} |
| `chromeProfiles` | {'int': 3373} |
| `chromeRendererMaxPssKb` | {'int': 3373} |
| `chromeRendererPssKb` | {'int': 3373} |
| `chromeRenderers` | {'int': 3373} |
| `chromeTabs` | {'int': 3373} |
| `chromeTabsProbedProfiles` | {'int': 3373} |
| `chromeUtilityPssKb` | {'int': 3373} |
| `desktopPssKb` | {'int': 3373} |
| `hostPssKb` | {'int': 3373} |
| `initMode` | {'str': 3373} |
| `kind` | {'str': 3373} |
| `memAvailableKb` | {'int': 3373} |
| `memTotalKb` | {'int': 3373} |
| `memoryTuning` | {'bool': 3373} |
| `otherPssKb` | {'int': 3373} |
| `processes` | {'int': 3373} |
| `pssFallbackProcesses` | {'int': 3373} |
| `pssShmemKb` | {'int': 3373} |
| `shmemKb` | {'int': 3373} |
| `systemdProcesses` | {'int': 3373} |
| `systemdPssKb` | {'int': 3373} |
| `tmpfsDevShmKb` | {'int': 3373} |
| `tmpfsOtherKb` | {'int': 3373} |
| `tmpfsRunKb` | {'int': 3373} |
| `tmpfsRunUserKb` | {'int': 3373} |
| `tmpfsTailnetKb` | {'int': 3373} |
| `tmpfsTotalUsedKb` | {'int': 3373} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3373} |
| `boundedLogPssKb` | {'int': 3373} |
| `boxNodeOtherPssKb` | {'int': 3373} |
| `boxSystemPssKb` | {'int': 3373} |
| `cookiePersistPssKb` | {'int': 3373} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3373} |
| `desktopOtherPssKb` | {'int': 3373} |
| `egressTunnelPssKb` | {'int': 3373} |
| `execDaemonPrimaryPssKb` | {'int': 3373} |
| `execDaemonWindowProcesses` | {'int': 3373} |
| `execDaemonWindowPssKb` | {'int': 3373} |
| `exitWatchPssKb` | {'int': 3373} |
| `kind` | {'str': 3373} |
| `memoryTuning` | {'bool': 3373} |
| `memoryWatchPssKb` | {'int': 3373} |
| `picomPssKb` | {'int': 3373} |
| `playwrightServerPssKb` | {'int': 3373} |
| `playwrightWorkerPssKb` | {'int': 3373} |
| `sandHostPssKb` | {'int': 3373} |
| `sessionSyncPssKb` | {'int': 3373} |
| `storeFusePssKb` | {'int': 3373} |
| `supervisorPssKb` | {'int': 3373} |
| `systemdJournaldPssKb` | {'int': 3373} |
| `systemdOtherPssKb` | {'int': 3373} |
| `trustAnchorsPssKb` | {'int': 3373} |
| `uaGovernorPssKb` | {'int': 3373} |
| `unrecognizedNodeProcesses` | {'int': 3373} |
| `unrecognizedNodePssKb` | {'int': 3373} |
| `unrecognizedOtherPssKb` | {'int': 3373} |
| `webBotAuthPssKb` | {'int': 3373} |
| `websockifyPssKb` | {'int': 3373} |
| `windowRouterPssKb` | {'int': 3373} |
| `x11vncPssKb` | {'int': 3373} |
| `xfcePanelPssKb` | {'int': 3373} |
| `xfwm4PssKb` | {'int': 3373} |
| `xvfbPssKb` | {'int': 3373} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 700} |
| `kind` | {'str': 700} |
| `source` | {'str': 700} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3373 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
