# sandbox_telemetry_parse — 2026-12-29 17:04:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1794579 lines=2557
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1158 |
| `process_role_sample` | 1158 |
| `store_fuse_start` | 233 |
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
| `chromeBrowserPssKb` | {'int': 1158} |
| `chromeGpuPssKb` | {'int': 1158} |
| `chromeOtherPssKb` | {'int': 1158} |
| `chromeProcesses` | {'int': 1158} |
| `chromeProfiles` | {'int': 1158} |
| `chromeRendererMaxPssKb` | {'int': 1158} |
| `chromeRendererPssKb` | {'int': 1158} |
| `chromeRenderers` | {'int': 1158} |
| `chromeTabs` | {'int': 1158} |
| `chromeTabsProbedProfiles` | {'int': 1158} |
| `chromeUtilityPssKb` | {'int': 1158} |
| `desktopPssKb` | {'int': 1158} |
| `hostPssKb` | {'int': 1158} |
| `initMode` | {'str': 1158} |
| `kind` | {'str': 1158} |
| `memAvailableKb` | {'int': 1158} |
| `memTotalKb` | {'int': 1158} |
| `memoryTuning` | {'bool': 1158} |
| `otherPssKb` | {'int': 1158} |
| `processes` | {'int': 1158} |
| `pssFallbackProcesses` | {'int': 1158} |
| `pssShmemKb` | {'int': 1158} |
| `shmemKb` | {'int': 1158} |
| `systemdProcesses` | {'int': 1158} |
| `systemdPssKb` | {'int': 1158} |
| `tmpfsDevShmKb` | {'int': 1158} |
| `tmpfsOtherKb` | {'int': 1158} |
| `tmpfsRunKb` | {'int': 1158} |
| `tmpfsRunUserKb` | {'int': 1158} |
| `tmpfsTailnetKb` | {'int': 1158} |
| `tmpfsTotalUsedKb` | {'int': 1158} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1158} |
| `boundedLogPssKb` | {'int': 1158} |
| `boxNodeOtherPssKb` | {'int': 1158} |
| `boxSystemPssKb` | {'int': 1158} |
| `cookiePersistPssKb` | {'int': 1158} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1158} |
| `desktopOtherPssKb` | {'int': 1158} |
| `egressTunnelPssKb` | {'int': 1158} |
| `execDaemonPrimaryPssKb` | {'int': 1158} |
| `execDaemonWindowProcesses` | {'int': 1158} |
| `execDaemonWindowPssKb` | {'int': 1158} |
| `exitWatchPssKb` | {'int': 1158} |
| `kind` | {'str': 1158} |
| `memoryTuning` | {'bool': 1158} |
| `memoryWatchPssKb` | {'int': 1158} |
| `picomPssKb` | {'int': 1158} |
| `playwrightServerPssKb` | {'int': 1158} |
| `playwrightWorkerPssKb` | {'int': 1158} |
| `sandHostPssKb` | {'int': 1158} |
| `sessionSyncPssKb` | {'int': 1158} |
| `storeFusePssKb` | {'int': 1158} |
| `supervisorPssKb` | {'int': 1158} |
| `systemdJournaldPssKb` | {'int': 1158} |
| `systemdOtherPssKb` | {'int': 1158} |
| `trustAnchorsPssKb` | {'int': 1158} |
| `uaGovernorPssKb` | {'int': 1158} |
| `unrecognizedNodeProcesses` | {'int': 1158} |
| `unrecognizedNodePssKb` | {'int': 1158} |
| `unrecognizedOtherPssKb` | {'int': 1158} |
| `webBotAuthPssKb` | {'int': 1158} |
| `websockifyPssKb` | {'int': 1158} |
| `windowRouterPssKb` | {'int': 1158} |
| `x11vncPssKb` | {'int': 1158} |
| `xfcePanelPssKb` | {'int': 1158} |
| `xfwm4PssKb` | {'int': 1158} |
| `xvfbPssKb` | {'int': 1158} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 233} |
| `kind` | {'str': 233} |
| `source` | {'str': 233} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1158 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
