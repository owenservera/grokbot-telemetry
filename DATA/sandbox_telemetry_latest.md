# sandbox_telemetry_parse — 2026-12-30 00:55:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2319216 lines=3295
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1497 |
| `process_role_sample` | 1497 |
| `store_fuse_start` | 293 |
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
| `chromeBrowserPssKb` | {'int': 1497} |
| `chromeGpuPssKb` | {'int': 1497} |
| `chromeOtherPssKb` | {'int': 1497} |
| `chromeProcesses` | {'int': 1497} |
| `chromeProfiles` | {'int': 1497} |
| `chromeRendererMaxPssKb` | {'int': 1497} |
| `chromeRendererPssKb` | {'int': 1497} |
| `chromeRenderers` | {'int': 1497} |
| `chromeTabs` | {'int': 1497} |
| `chromeTabsProbedProfiles` | {'int': 1497} |
| `chromeUtilityPssKb` | {'int': 1497} |
| `desktopPssKb` | {'int': 1497} |
| `hostPssKb` | {'int': 1497} |
| `initMode` | {'str': 1497} |
| `kind` | {'str': 1497} |
| `memAvailableKb` | {'int': 1497} |
| `memTotalKb` | {'int': 1497} |
| `memoryTuning` | {'bool': 1497} |
| `otherPssKb` | {'int': 1497} |
| `processes` | {'int': 1497} |
| `pssFallbackProcesses` | {'int': 1497} |
| `pssShmemKb` | {'int': 1497} |
| `shmemKb` | {'int': 1497} |
| `systemdProcesses` | {'int': 1497} |
| `systemdPssKb` | {'int': 1497} |
| `tmpfsDevShmKb` | {'int': 1497} |
| `tmpfsOtherKb` | {'int': 1497} |
| `tmpfsRunKb` | {'int': 1497} |
| `tmpfsRunUserKb` | {'int': 1497} |
| `tmpfsTailnetKb` | {'int': 1497} |
| `tmpfsTotalUsedKb` | {'int': 1497} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1497} |
| `boundedLogPssKb` | {'int': 1497} |
| `boxNodeOtherPssKb` | {'int': 1497} |
| `boxSystemPssKb` | {'int': 1497} |
| `cookiePersistPssKb` | {'int': 1497} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1497} |
| `desktopOtherPssKb` | {'int': 1497} |
| `egressTunnelPssKb` | {'int': 1497} |
| `execDaemonPrimaryPssKb` | {'int': 1497} |
| `execDaemonWindowProcesses` | {'int': 1497} |
| `execDaemonWindowPssKb` | {'int': 1497} |
| `exitWatchPssKb` | {'int': 1497} |
| `kind` | {'str': 1497} |
| `memoryTuning` | {'bool': 1497} |
| `memoryWatchPssKb` | {'int': 1497} |
| `picomPssKb` | {'int': 1497} |
| `playwrightServerPssKb` | {'int': 1497} |
| `playwrightWorkerPssKb` | {'int': 1497} |
| `sandHostPssKb` | {'int': 1497} |
| `sessionSyncPssKb` | {'int': 1497} |
| `storeFusePssKb` | {'int': 1497} |
| `supervisorPssKb` | {'int': 1497} |
| `systemdJournaldPssKb` | {'int': 1497} |
| `systemdOtherPssKb` | {'int': 1497} |
| `trustAnchorsPssKb` | {'int': 1497} |
| `uaGovernorPssKb` | {'int': 1497} |
| `unrecognizedNodeProcesses` | {'int': 1497} |
| `unrecognizedNodePssKb` | {'int': 1497} |
| `unrecognizedOtherPssKb` | {'int': 1497} |
| `webBotAuthPssKb` | {'int': 1497} |
| `websockifyPssKb` | {'int': 1497} |
| `windowRouterPssKb` | {'int': 1497} |
| `x11vncPssKb` | {'int': 1497} |
| `xfcePanelPssKb` | {'int': 1497} |
| `xfwm4PssKb` | {'int': 1497} |
| `xvfbPssKb` | {'int': 1497} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 293} |
| `kind` | {'str': 293} |
| `source` | {'str': 293} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1497 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
