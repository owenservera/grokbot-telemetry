# sandbox_telemetry_parse — 2026-12-30 07:49:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2791224 lines=3959
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1802 |
| `process_role_sample` | 1802 |
| `store_fuse_start` | 347 |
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
| `chromeBrowserPssKb` | {'int': 1802} |
| `chromeGpuPssKb` | {'int': 1802} |
| `chromeOtherPssKb` | {'int': 1802} |
| `chromeProcesses` | {'int': 1802} |
| `chromeProfiles` | {'int': 1802} |
| `chromeRendererMaxPssKb` | {'int': 1802} |
| `chromeRendererPssKb` | {'int': 1802} |
| `chromeRenderers` | {'int': 1802} |
| `chromeTabs` | {'int': 1802} |
| `chromeTabsProbedProfiles` | {'int': 1802} |
| `chromeUtilityPssKb` | {'int': 1802} |
| `desktopPssKb` | {'int': 1802} |
| `hostPssKb` | {'int': 1802} |
| `initMode` | {'str': 1802} |
| `kind` | {'str': 1802} |
| `memAvailableKb` | {'int': 1802} |
| `memTotalKb` | {'int': 1802} |
| `memoryTuning` | {'bool': 1802} |
| `otherPssKb` | {'int': 1802} |
| `processes` | {'int': 1802} |
| `pssFallbackProcesses` | {'int': 1802} |
| `pssShmemKb` | {'int': 1802} |
| `shmemKb` | {'int': 1802} |
| `systemdProcesses` | {'int': 1802} |
| `systemdPssKb` | {'int': 1802} |
| `tmpfsDevShmKb` | {'int': 1802} |
| `tmpfsOtherKb` | {'int': 1802} |
| `tmpfsRunKb` | {'int': 1802} |
| `tmpfsRunUserKb` | {'int': 1802} |
| `tmpfsTailnetKb` | {'int': 1802} |
| `tmpfsTotalUsedKb` | {'int': 1802} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1802} |
| `boundedLogPssKb` | {'int': 1802} |
| `boxNodeOtherPssKb` | {'int': 1802} |
| `boxSystemPssKb` | {'int': 1802} |
| `cookiePersistPssKb` | {'int': 1802} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1802} |
| `desktopOtherPssKb` | {'int': 1802} |
| `egressTunnelPssKb` | {'int': 1802} |
| `execDaemonPrimaryPssKb` | {'int': 1802} |
| `execDaemonWindowProcesses` | {'int': 1802} |
| `execDaemonWindowPssKb` | {'int': 1802} |
| `exitWatchPssKb` | {'int': 1802} |
| `kind` | {'str': 1802} |
| `memoryTuning` | {'bool': 1802} |
| `memoryWatchPssKb` | {'int': 1802} |
| `picomPssKb` | {'int': 1802} |
| `playwrightServerPssKb` | {'int': 1802} |
| `playwrightWorkerPssKb` | {'int': 1802} |
| `sandHostPssKb` | {'int': 1802} |
| `sessionSyncPssKb` | {'int': 1802} |
| `storeFusePssKb` | {'int': 1802} |
| `supervisorPssKb` | {'int': 1802} |
| `systemdJournaldPssKb` | {'int': 1802} |
| `systemdOtherPssKb` | {'int': 1802} |
| `trustAnchorsPssKb` | {'int': 1802} |
| `uaGovernorPssKb` | {'int': 1802} |
| `unrecognizedNodeProcesses` | {'int': 1802} |
| `unrecognizedNodePssKb` | {'int': 1802} |
| `unrecognizedOtherPssKb` | {'int': 1802} |
| `webBotAuthPssKb` | {'int': 1802} |
| `websockifyPssKb` | {'int': 1802} |
| `windowRouterPssKb` | {'int': 1802} |
| `x11vncPssKb` | {'int': 1802} |
| `xfcePanelPssKb` | {'int': 1802} |
| `xfwm4PssKb` | {'int': 1802} |
| `xvfbPssKb` | {'int': 1802} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 347} |
| `kind` | {'str': 347} |
| `source` | {'str': 347} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1802 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
