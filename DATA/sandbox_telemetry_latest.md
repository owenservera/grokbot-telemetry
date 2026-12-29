# sandbox_telemetry_parse — 2026-12-29 03:00:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=857716 lines=1227
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 553 |
| `process_role_sample` | 553 |
| `store_fuse_start` | 113 |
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
| `chromeBrowserPssKb` | {'int': 553} |
| `chromeGpuPssKb` | {'int': 553} |
| `chromeOtherPssKb` | {'int': 553} |
| `chromeProcesses` | {'int': 553} |
| `chromeProfiles` | {'int': 553} |
| `chromeRendererMaxPssKb` | {'int': 553} |
| `chromeRendererPssKb` | {'int': 553} |
| `chromeRenderers` | {'int': 553} |
| `chromeTabs` | {'int': 553} |
| `chromeTabsProbedProfiles` | {'int': 553} |
| `chromeUtilityPssKb` | {'int': 553} |
| `desktopPssKb` | {'int': 553} |
| `hostPssKb` | {'int': 553} |
| `initMode` | {'str': 553} |
| `kind` | {'str': 553} |
| `memAvailableKb` | {'int': 553} |
| `memTotalKb` | {'int': 553} |
| `memoryTuning` | {'bool': 553} |
| `otherPssKb` | {'int': 553} |
| `processes` | {'int': 553} |
| `pssFallbackProcesses` | {'int': 553} |
| `pssShmemKb` | {'int': 553} |
| `shmemKb` | {'int': 553} |
| `systemdProcesses` | {'int': 553} |
| `systemdPssKb` | {'int': 553} |
| `tmpfsDevShmKb` | {'int': 553} |
| `tmpfsOtherKb` | {'int': 553} |
| `tmpfsRunKb` | {'int': 553} |
| `tmpfsRunUserKb` | {'int': 553} |
| `tmpfsTailnetKb` | {'int': 553} |
| `tmpfsTotalUsedKb` | {'int': 553} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 553} |
| `boundedLogPssKb` | {'int': 553} |
| `boxNodeOtherPssKb` | {'int': 553} |
| `boxSystemPssKb` | {'int': 553} |
| `cookiePersistPssKb` | {'int': 553} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 553} |
| `desktopOtherPssKb` | {'int': 553} |
| `egressTunnelPssKb` | {'int': 553} |
| `execDaemonPrimaryPssKb` | {'int': 553} |
| `execDaemonWindowProcesses` | {'int': 553} |
| `execDaemonWindowPssKb` | {'int': 553} |
| `exitWatchPssKb` | {'int': 553} |
| `kind` | {'str': 553} |
| `memoryTuning` | {'bool': 553} |
| `memoryWatchPssKb` | {'int': 553} |
| `picomPssKb` | {'int': 553} |
| `playwrightServerPssKb` | {'int': 553} |
| `playwrightWorkerPssKb` | {'int': 553} |
| `sandHostPssKb` | {'int': 553} |
| `sessionSyncPssKb` | {'int': 553} |
| `storeFusePssKb` | {'int': 553} |
| `supervisorPssKb` | {'int': 553} |
| `systemdJournaldPssKb` | {'int': 553} |
| `systemdOtherPssKb` | {'int': 553} |
| `trustAnchorsPssKb` | {'int': 553} |
| `uaGovernorPssKb` | {'int': 553} |
| `unrecognizedNodeProcesses` | {'int': 553} |
| `unrecognizedNodePssKb` | {'int': 553} |
| `unrecognizedOtherPssKb` | {'int': 553} |
| `webBotAuthPssKb` | {'int': 553} |
| `websockifyPssKb` | {'int': 553} |
| `windowRouterPssKb` | {'int': 553} |
| `x11vncPssKb` | {'int': 553} |
| `xfcePanelPssKb` | {'int': 553} |
| `xfwm4PssKb` | {'int': 553} |
| `xvfbPssKb` | {'int': 553} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 113} |
| `kind` | {'str': 113} |
| `source` | {'str': 113} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=553 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
