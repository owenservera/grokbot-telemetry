# sandbox_telemetry_parse — 2026-12-30 11:59:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3057925 lines=4340
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1974 |
| `process_role_sample` | 1974 |
| `store_fuse_start` | 384 |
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
| `chromeBrowserPssKb` | {'int': 1974} |
| `chromeGpuPssKb` | {'int': 1974} |
| `chromeOtherPssKb` | {'int': 1974} |
| `chromeProcesses` | {'int': 1974} |
| `chromeProfiles` | {'int': 1974} |
| `chromeRendererMaxPssKb` | {'int': 1974} |
| `chromeRendererPssKb` | {'int': 1974} |
| `chromeRenderers` | {'int': 1974} |
| `chromeTabs` | {'int': 1974} |
| `chromeTabsProbedProfiles` | {'int': 1974} |
| `chromeUtilityPssKb` | {'int': 1974} |
| `desktopPssKb` | {'int': 1974} |
| `hostPssKb` | {'int': 1974} |
| `initMode` | {'str': 1974} |
| `kind` | {'str': 1974} |
| `memAvailableKb` | {'int': 1974} |
| `memTotalKb` | {'int': 1974} |
| `memoryTuning` | {'bool': 1974} |
| `otherPssKb` | {'int': 1974} |
| `processes` | {'int': 1974} |
| `pssFallbackProcesses` | {'int': 1974} |
| `pssShmemKb` | {'int': 1974} |
| `shmemKb` | {'int': 1974} |
| `systemdProcesses` | {'int': 1974} |
| `systemdPssKb` | {'int': 1974} |
| `tmpfsDevShmKb` | {'int': 1974} |
| `tmpfsOtherKb` | {'int': 1974} |
| `tmpfsRunKb` | {'int': 1974} |
| `tmpfsRunUserKb` | {'int': 1974} |
| `tmpfsTailnetKb` | {'int': 1974} |
| `tmpfsTotalUsedKb` | {'int': 1974} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1974} |
| `boundedLogPssKb` | {'int': 1974} |
| `boxNodeOtherPssKb` | {'int': 1974} |
| `boxSystemPssKb` | {'int': 1974} |
| `cookiePersistPssKb` | {'int': 1974} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1974} |
| `desktopOtherPssKb` | {'int': 1974} |
| `egressTunnelPssKb` | {'int': 1974} |
| `execDaemonPrimaryPssKb` | {'int': 1974} |
| `execDaemonWindowProcesses` | {'int': 1974} |
| `execDaemonWindowPssKb` | {'int': 1974} |
| `exitWatchPssKb` | {'int': 1974} |
| `kind` | {'str': 1974} |
| `memoryTuning` | {'bool': 1974} |
| `memoryWatchPssKb` | {'int': 1974} |
| `picomPssKb` | {'int': 1974} |
| `playwrightServerPssKb` | {'int': 1974} |
| `playwrightWorkerPssKb` | {'int': 1974} |
| `sandHostPssKb` | {'int': 1974} |
| `sessionSyncPssKb` | {'int': 1974} |
| `storeFusePssKb` | {'int': 1974} |
| `supervisorPssKb` | {'int': 1974} |
| `systemdJournaldPssKb` | {'int': 1974} |
| `systemdOtherPssKb` | {'int': 1974} |
| `trustAnchorsPssKb` | {'int': 1974} |
| `uaGovernorPssKb` | {'int': 1974} |
| `unrecognizedNodeProcesses` | {'int': 1974} |
| `unrecognizedNodePssKb` | {'int': 1974} |
| `unrecognizedOtherPssKb` | {'int': 1974} |
| `webBotAuthPssKb` | {'int': 1974} |
| `websockifyPssKb` | {'int': 1974} |
| `windowRouterPssKb` | {'int': 1974} |
| `x11vncPssKb` | {'int': 1974} |
| `xfcePanelPssKb` | {'int': 1974} |
| `xfwm4PssKb` | {'int': 1974} |
| `xvfbPssKb` | {'int': 1974} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 384} |
| `kind` | {'str': 384} |
| `source` | {'str': 384} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1974 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
