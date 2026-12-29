# sandbox_telemetry_parse — 2026-12-29 02:40:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=839014 lines=1199
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 541 |
| `process_role_sample` | 541 |
| `store_fuse_start` | 109 |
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
| `chromeBrowserPssKb` | {'int': 541} |
| `chromeGpuPssKb` | {'int': 541} |
| `chromeOtherPssKb` | {'int': 541} |
| `chromeProcesses` | {'int': 541} |
| `chromeProfiles` | {'int': 541} |
| `chromeRendererMaxPssKb` | {'int': 541} |
| `chromeRendererPssKb` | {'int': 541} |
| `chromeRenderers` | {'int': 541} |
| `chromeTabs` | {'int': 541} |
| `chromeTabsProbedProfiles` | {'int': 541} |
| `chromeUtilityPssKb` | {'int': 541} |
| `desktopPssKb` | {'int': 541} |
| `hostPssKb` | {'int': 541} |
| `initMode` | {'str': 541} |
| `kind` | {'str': 541} |
| `memAvailableKb` | {'int': 541} |
| `memTotalKb` | {'int': 541} |
| `memoryTuning` | {'bool': 541} |
| `otherPssKb` | {'int': 541} |
| `processes` | {'int': 541} |
| `pssFallbackProcesses` | {'int': 541} |
| `pssShmemKb` | {'int': 541} |
| `shmemKb` | {'int': 541} |
| `systemdProcesses` | {'int': 541} |
| `systemdPssKb` | {'int': 541} |
| `tmpfsDevShmKb` | {'int': 541} |
| `tmpfsOtherKb` | {'int': 541} |
| `tmpfsRunKb` | {'int': 541} |
| `tmpfsRunUserKb` | {'int': 541} |
| `tmpfsTailnetKb` | {'int': 541} |
| `tmpfsTotalUsedKb` | {'int': 541} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 541} |
| `boundedLogPssKb` | {'int': 541} |
| `boxNodeOtherPssKb` | {'int': 541} |
| `boxSystemPssKb` | {'int': 541} |
| `cookiePersistPssKb` | {'int': 541} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 541} |
| `desktopOtherPssKb` | {'int': 541} |
| `egressTunnelPssKb` | {'int': 541} |
| `execDaemonPrimaryPssKb` | {'int': 541} |
| `execDaemonWindowProcesses` | {'int': 541} |
| `execDaemonWindowPssKb` | {'int': 541} |
| `exitWatchPssKb` | {'int': 541} |
| `kind` | {'str': 541} |
| `memoryTuning` | {'bool': 541} |
| `memoryWatchPssKb` | {'int': 541} |
| `picomPssKb` | {'int': 541} |
| `playwrightServerPssKb` | {'int': 541} |
| `playwrightWorkerPssKb` | {'int': 541} |
| `sandHostPssKb` | {'int': 541} |
| `sessionSyncPssKb` | {'int': 541} |
| `storeFusePssKb` | {'int': 541} |
| `supervisorPssKb` | {'int': 541} |
| `systemdJournaldPssKb` | {'int': 541} |
| `systemdOtherPssKb` | {'int': 541} |
| `trustAnchorsPssKb` | {'int': 541} |
| `uaGovernorPssKb` | {'int': 541} |
| `unrecognizedNodeProcesses` | {'int': 541} |
| `unrecognizedNodePssKb` | {'int': 541} |
| `unrecognizedOtherPssKb` | {'int': 541} |
| `webBotAuthPssKb` | {'int': 541} |
| `websockifyPssKb` | {'int': 541} |
| `windowRouterPssKb` | {'int': 541} |
| `x11vncPssKb` | {'int': 541} |
| `xfcePanelPssKb` | {'int': 541} |
| `xfwm4PssKb` | {'int': 541} |
| `xvfbPssKb` | {'int': 541} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 109} |
| `kind` | {'str': 109} |
| `source` | {'str': 109} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=541 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
