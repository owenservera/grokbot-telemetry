# sandbox_telemetry_parse — 2026-12-29 08:54:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1246428 lines=1778
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 804 |
| `process_role_sample` | 804 |
| `store_fuse_start` | 162 |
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
| `chromeBrowserPssKb` | {'int': 804} |
| `chromeGpuPssKb` | {'int': 804} |
| `chromeOtherPssKb` | {'int': 804} |
| `chromeProcesses` | {'int': 804} |
| `chromeProfiles` | {'int': 804} |
| `chromeRendererMaxPssKb` | {'int': 804} |
| `chromeRendererPssKb` | {'int': 804} |
| `chromeRenderers` | {'int': 804} |
| `chromeTabs` | {'int': 804} |
| `chromeTabsProbedProfiles` | {'int': 804} |
| `chromeUtilityPssKb` | {'int': 804} |
| `desktopPssKb` | {'int': 804} |
| `hostPssKb` | {'int': 804} |
| `initMode` | {'str': 804} |
| `kind` | {'str': 804} |
| `memAvailableKb` | {'int': 804} |
| `memTotalKb` | {'int': 804} |
| `memoryTuning` | {'bool': 804} |
| `otherPssKb` | {'int': 804} |
| `processes` | {'int': 804} |
| `pssFallbackProcesses` | {'int': 804} |
| `pssShmemKb` | {'int': 804} |
| `shmemKb` | {'int': 804} |
| `systemdProcesses` | {'int': 804} |
| `systemdPssKb` | {'int': 804} |
| `tmpfsDevShmKb` | {'int': 804} |
| `tmpfsOtherKb` | {'int': 804} |
| `tmpfsRunKb` | {'int': 804} |
| `tmpfsRunUserKb` | {'int': 804} |
| `tmpfsTailnetKb` | {'int': 804} |
| `tmpfsTotalUsedKb` | {'int': 804} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 804} |
| `boundedLogPssKb` | {'int': 804} |
| `boxNodeOtherPssKb` | {'int': 804} |
| `boxSystemPssKb` | {'int': 804} |
| `cookiePersistPssKb` | {'int': 804} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 804} |
| `desktopOtherPssKb` | {'int': 804} |
| `egressTunnelPssKb` | {'int': 804} |
| `execDaemonPrimaryPssKb` | {'int': 804} |
| `execDaemonWindowProcesses` | {'int': 804} |
| `execDaemonWindowPssKb` | {'int': 804} |
| `exitWatchPssKb` | {'int': 804} |
| `kind` | {'str': 804} |
| `memoryTuning` | {'bool': 804} |
| `memoryWatchPssKb` | {'int': 804} |
| `picomPssKb` | {'int': 804} |
| `playwrightServerPssKb` | {'int': 804} |
| `playwrightWorkerPssKb` | {'int': 804} |
| `sandHostPssKb` | {'int': 804} |
| `sessionSyncPssKb` | {'int': 804} |
| `storeFusePssKb` | {'int': 804} |
| `supervisorPssKb` | {'int': 804} |
| `systemdJournaldPssKb` | {'int': 804} |
| `systemdOtherPssKb` | {'int': 804} |
| `trustAnchorsPssKb` | {'int': 804} |
| `uaGovernorPssKb` | {'int': 804} |
| `unrecognizedNodeProcesses` | {'int': 804} |
| `unrecognizedNodePssKb` | {'int': 804} |
| `unrecognizedOtherPssKb` | {'int': 804} |
| `webBotAuthPssKb` | {'int': 804} |
| `websockifyPssKb` | {'int': 804} |
| `windowRouterPssKb` | {'int': 804} |
| `x11vncPssKb` | {'int': 804} |
| `xfcePanelPssKb` | {'int': 804} |
| `xfwm4PssKb` | {'int': 804} |
| `xvfbPssKb` | {'int': 804} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 162} |
| `kind` | {'str': 162} |
| `source` | {'str': 162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=804 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
