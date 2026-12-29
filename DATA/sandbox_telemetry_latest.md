# sandbox_telemetry_parse — 2026-12-29 04:15:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=941526 lines=1348
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 607 |
| `process_role_sample` | 607 |
| `store_fuse_start` | 126 |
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
| `chromeBrowserPssKb` | {'int': 607} |
| `chromeGpuPssKb` | {'int': 607} |
| `chromeOtherPssKb` | {'int': 607} |
| `chromeProcesses` | {'int': 607} |
| `chromeProfiles` | {'int': 607} |
| `chromeRendererMaxPssKb` | {'int': 607} |
| `chromeRendererPssKb` | {'int': 607} |
| `chromeRenderers` | {'int': 607} |
| `chromeTabs` | {'int': 607} |
| `chromeTabsProbedProfiles` | {'int': 607} |
| `chromeUtilityPssKb` | {'int': 607} |
| `desktopPssKb` | {'int': 607} |
| `hostPssKb` | {'int': 607} |
| `initMode` | {'str': 607} |
| `kind` | {'str': 607} |
| `memAvailableKb` | {'int': 607} |
| `memTotalKb` | {'int': 607} |
| `memoryTuning` | {'bool': 607} |
| `otherPssKb` | {'int': 607} |
| `processes` | {'int': 607} |
| `pssFallbackProcesses` | {'int': 607} |
| `pssShmemKb` | {'int': 607} |
| `shmemKb` | {'int': 607} |
| `systemdProcesses` | {'int': 607} |
| `systemdPssKb` | {'int': 607} |
| `tmpfsDevShmKb` | {'int': 607} |
| `tmpfsOtherKb` | {'int': 607} |
| `tmpfsRunKb` | {'int': 607} |
| `tmpfsRunUserKb` | {'int': 607} |
| `tmpfsTailnetKb` | {'int': 607} |
| `tmpfsTotalUsedKb` | {'int': 607} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 607} |
| `boundedLogPssKb` | {'int': 607} |
| `boxNodeOtherPssKb` | {'int': 607} |
| `boxSystemPssKb` | {'int': 607} |
| `cookiePersistPssKb` | {'int': 607} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 607} |
| `desktopOtherPssKb` | {'int': 607} |
| `egressTunnelPssKb` | {'int': 607} |
| `execDaemonPrimaryPssKb` | {'int': 607} |
| `execDaemonWindowProcesses` | {'int': 607} |
| `execDaemonWindowPssKb` | {'int': 607} |
| `exitWatchPssKb` | {'int': 607} |
| `kind` | {'str': 607} |
| `memoryTuning` | {'bool': 607} |
| `memoryWatchPssKb` | {'int': 607} |
| `picomPssKb` | {'int': 607} |
| `playwrightServerPssKb` | {'int': 607} |
| `playwrightWorkerPssKb` | {'int': 607} |
| `sandHostPssKb` | {'int': 607} |
| `sessionSyncPssKb` | {'int': 607} |
| `storeFusePssKb` | {'int': 607} |
| `supervisorPssKb` | {'int': 607} |
| `systemdJournaldPssKb` | {'int': 607} |
| `systemdOtherPssKb` | {'int': 607} |
| `trustAnchorsPssKb` | {'int': 607} |
| `uaGovernorPssKb` | {'int': 607} |
| `unrecognizedNodeProcesses` | {'int': 607} |
| `unrecognizedNodePssKb` | {'int': 607} |
| `unrecognizedOtherPssKb` | {'int': 607} |
| `webBotAuthPssKb` | {'int': 607} |
| `websockifyPssKb` | {'int': 607} |
| `windowRouterPssKb` | {'int': 607} |
| `x11vncPssKb` | {'int': 607} |
| `xfcePanelPssKb` | {'int': 607} |
| `xfwm4PssKb` | {'int': 607} |
| `xvfbPssKb` | {'int': 607} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 126} |
| `kind` | {'str': 126} |
| `source` | {'str': 126} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=607 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
