# sandbox_telemetry_parse — 2026-12-29 14:15:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1595040 lines=2276
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1029 |
| `process_role_sample` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 1029} |
| `chromeGpuPssKb` | {'int': 1029} |
| `chromeOtherPssKb` | {'int': 1029} |
| `chromeProcesses` | {'int': 1029} |
| `chromeProfiles` | {'int': 1029} |
| `chromeRendererMaxPssKb` | {'int': 1029} |
| `chromeRendererPssKb` | {'int': 1029} |
| `chromeRenderers` | {'int': 1029} |
| `chromeTabs` | {'int': 1029} |
| `chromeTabsProbedProfiles` | {'int': 1029} |
| `chromeUtilityPssKb` | {'int': 1029} |
| `desktopPssKb` | {'int': 1029} |
| `hostPssKb` | {'int': 1029} |
| `initMode` | {'str': 1029} |
| `kind` | {'str': 1029} |
| `memAvailableKb` | {'int': 1029} |
| `memTotalKb` | {'int': 1029} |
| `memoryTuning` | {'bool': 1029} |
| `otherPssKb` | {'int': 1029} |
| `processes` | {'int': 1029} |
| `pssFallbackProcesses` | {'int': 1029} |
| `pssShmemKb` | {'int': 1029} |
| `shmemKb` | {'int': 1029} |
| `systemdProcesses` | {'int': 1029} |
| `systemdPssKb` | {'int': 1029} |
| `tmpfsDevShmKb` | {'int': 1029} |
| `tmpfsOtherKb` | {'int': 1029} |
| `tmpfsRunKb` | {'int': 1029} |
| `tmpfsRunUserKb` | {'int': 1029} |
| `tmpfsTailnetKb` | {'int': 1029} |
| `tmpfsTotalUsedKb` | {'int': 1029} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1029} |
| `boundedLogPssKb` | {'int': 1029} |
| `boxNodeOtherPssKb` | {'int': 1029} |
| `boxSystemPssKb` | {'int': 1029} |
| `cookiePersistPssKb` | {'int': 1029} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1029} |
| `desktopOtherPssKb` | {'int': 1029} |
| `egressTunnelPssKb` | {'int': 1029} |
| `execDaemonPrimaryPssKb` | {'int': 1029} |
| `execDaemonWindowProcesses` | {'int': 1029} |
| `execDaemonWindowPssKb` | {'int': 1029} |
| `exitWatchPssKb` | {'int': 1029} |
| `kind` | {'str': 1029} |
| `memoryTuning` | {'bool': 1029} |
| `memoryWatchPssKb` | {'int': 1029} |
| `picomPssKb` | {'int': 1029} |
| `playwrightServerPssKb` | {'int': 1029} |
| `playwrightWorkerPssKb` | {'int': 1029} |
| `sandHostPssKb` | {'int': 1029} |
| `sessionSyncPssKb` | {'int': 1029} |
| `storeFusePssKb` | {'int': 1029} |
| `supervisorPssKb` | {'int': 1029} |
| `systemdJournaldPssKb` | {'int': 1029} |
| `systemdOtherPssKb` | {'int': 1029} |
| `trustAnchorsPssKb` | {'int': 1029} |
| `uaGovernorPssKb` | {'int': 1029} |
| `unrecognizedNodeProcesses` | {'int': 1029} |
| `unrecognizedNodePssKb` | {'int': 1029} |
| `unrecognizedOtherPssKb` | {'int': 1029} |
| `webBotAuthPssKb` | {'int': 1029} |
| `websockifyPssKb` | {'int': 1029} |
| `windowRouterPssKb` | {'int': 1029} |
| `x11vncPssKb` | {'int': 1029} |
| `xfcePanelPssKb` | {'int': 1029} |
| `xfwm4PssKb` | {'int': 1029} |
| `xvfbPssKb` | {'int': 1029} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 210} |
| `kind` | {'str': 210} |
| `source` | {'str': 210} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1029 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
