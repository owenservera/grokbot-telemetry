# sandbox_telemetry_parse — 2026-12-29 03:05:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=863923 lines=1236
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 557 |
| `process_role_sample` | 557 |
| `store_fuse_start` | 114 |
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
| `chromeBrowserPssKb` | {'int': 557} |
| `chromeGpuPssKb` | {'int': 557} |
| `chromeOtherPssKb` | {'int': 557} |
| `chromeProcesses` | {'int': 557} |
| `chromeProfiles` | {'int': 557} |
| `chromeRendererMaxPssKb` | {'int': 557} |
| `chromeRendererPssKb` | {'int': 557} |
| `chromeRenderers` | {'int': 557} |
| `chromeTabs` | {'int': 557} |
| `chromeTabsProbedProfiles` | {'int': 557} |
| `chromeUtilityPssKb` | {'int': 557} |
| `desktopPssKb` | {'int': 557} |
| `hostPssKb` | {'int': 557} |
| `initMode` | {'str': 557} |
| `kind` | {'str': 557} |
| `memAvailableKb` | {'int': 557} |
| `memTotalKb` | {'int': 557} |
| `memoryTuning` | {'bool': 557} |
| `otherPssKb` | {'int': 557} |
| `processes` | {'int': 557} |
| `pssFallbackProcesses` | {'int': 557} |
| `pssShmemKb` | {'int': 557} |
| `shmemKb` | {'int': 557} |
| `systemdProcesses` | {'int': 557} |
| `systemdPssKb` | {'int': 557} |
| `tmpfsDevShmKb` | {'int': 557} |
| `tmpfsOtherKb` | {'int': 557} |
| `tmpfsRunKb` | {'int': 557} |
| `tmpfsRunUserKb` | {'int': 557} |
| `tmpfsTailnetKb` | {'int': 557} |
| `tmpfsTotalUsedKb` | {'int': 557} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 557} |
| `boundedLogPssKb` | {'int': 557} |
| `boxNodeOtherPssKb` | {'int': 557} |
| `boxSystemPssKb` | {'int': 557} |
| `cookiePersistPssKb` | {'int': 557} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 557} |
| `desktopOtherPssKb` | {'int': 557} |
| `egressTunnelPssKb` | {'int': 557} |
| `execDaemonPrimaryPssKb` | {'int': 557} |
| `execDaemonWindowProcesses` | {'int': 557} |
| `execDaemonWindowPssKb` | {'int': 557} |
| `exitWatchPssKb` | {'int': 557} |
| `kind` | {'str': 557} |
| `memoryTuning` | {'bool': 557} |
| `memoryWatchPssKb` | {'int': 557} |
| `picomPssKb` | {'int': 557} |
| `playwrightServerPssKb` | {'int': 557} |
| `playwrightWorkerPssKb` | {'int': 557} |
| `sandHostPssKb` | {'int': 557} |
| `sessionSyncPssKb` | {'int': 557} |
| `storeFusePssKb` | {'int': 557} |
| `supervisorPssKb` | {'int': 557} |
| `systemdJournaldPssKb` | {'int': 557} |
| `systemdOtherPssKb` | {'int': 557} |
| `trustAnchorsPssKb` | {'int': 557} |
| `uaGovernorPssKb` | {'int': 557} |
| `unrecognizedNodeProcesses` | {'int': 557} |
| `unrecognizedNodePssKb` | {'int': 557} |
| `unrecognizedOtherPssKb` | {'int': 557} |
| `webBotAuthPssKb` | {'int': 557} |
| `websockifyPssKb` | {'int': 557} |
| `windowRouterPssKb` | {'int': 557} |
| `x11vncPssKb` | {'int': 557} |
| `xfcePanelPssKb` | {'int': 557} |
| `xfwm4PssKb` | {'int': 557} |
| `xvfbPssKb` | {'int': 557} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 114} |
| `kind` | {'str': 114} |
| `source` | {'str': 114} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=557 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
