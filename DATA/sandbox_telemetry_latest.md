# sandbox_telemetry_parse — 2026-12-28 14:34:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=20672 lines=35
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 13 |
| `process_role_sample` | 13 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |
| `store_fuse_start` | 1 |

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
| `chromeBrowserPssKb` | {'int': 13} |
| `chromeGpuPssKb` | {'int': 13} |
| `chromeOtherPssKb` | {'int': 13} |
| `chromeProcesses` | {'int': 13} |
| `chromeProfiles` | {'int': 13} |
| `chromeRendererMaxPssKb` | {'int': 13} |
| `chromeRendererPssKb` | {'int': 13} |
| `chromeRenderers` | {'int': 13} |
| `chromeTabs` | {'int': 13} |
| `chromeTabsProbedProfiles` | {'int': 13} |
| `chromeUtilityPssKb` | {'int': 13} |
| `desktopPssKb` | {'int': 13} |
| `hostPssKb` | {'int': 13} |
| `initMode` | {'str': 13} |
| `kind` | {'str': 13} |
| `memAvailableKb` | {'int': 13} |
| `memTotalKb` | {'int': 13} |
| `memoryTuning` | {'bool': 13} |
| `otherPssKb` | {'int': 13} |
| `processes` | {'int': 13} |
| `pssFallbackProcesses` | {'int': 13} |
| `pssShmemKb` | {'int': 13} |
| `shmemKb` | {'int': 13} |
| `systemdProcesses` | {'int': 13} |
| `systemdPssKb` | {'int': 13} |
| `tmpfsDevShmKb` | {'int': 13} |
| `tmpfsOtherKb` | {'int': 13} |
| `tmpfsRunKb` | {'int': 13} |
| `tmpfsRunUserKb` | {'int': 13} |
| `tmpfsTailnetKb` | {'int': 13} |
| `tmpfsTotalUsedKb` | {'int': 13} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 13} |
| `boundedLogPssKb` | {'int': 13} |
| `boxNodeOtherPssKb` | {'int': 13} |
| `boxSystemPssKb` | {'int': 13} |
| `cookiePersistPssKb` | {'int': 13} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 13} |
| `desktopOtherPssKb` | {'int': 13} |
| `egressTunnelPssKb` | {'int': 13} |
| `execDaemonPrimaryPssKb` | {'int': 13} |
| `execDaemonWindowProcesses` | {'int': 13} |
| `execDaemonWindowPssKb` | {'int': 13} |
| `exitWatchPssKb` | {'int': 13} |
| `kind` | {'str': 13} |
| `memoryTuning` | {'bool': 13} |
| `memoryWatchPssKb` | {'int': 13} |
| `picomPssKb` | {'int': 13} |
| `playwrightServerPssKb` | {'int': 13} |
| `playwrightWorkerPssKb` | {'int': 13} |
| `sandHostPssKb` | {'int': 13} |
| `sessionSyncPssKb` | {'int': 13} |
| `storeFusePssKb` | {'int': 13} |
| `supervisorPssKb` | {'int': 13} |
| `systemdJournaldPssKb` | {'int': 13} |
| `systemdOtherPssKb` | {'int': 13} |
| `trustAnchorsPssKb` | {'int': 13} |
| `uaGovernorPssKb` | {'int': 13} |
| `unrecognizedNodeProcesses` | {'int': 13} |
| `unrecognizedNodePssKb` | {'int': 13} |
| `unrecognizedOtherPssKb` | {'int': 13} |
| `webBotAuthPssKb` | {'int': 13} |
| `websockifyPssKb` | {'int': 13} |
| `windowRouterPssKb` | {'int': 13} |
| `x11vncPssKb` | {'int': 13} |
| `xfcePanelPssKb` | {'int': 13} |
| `xfwm4PssKb` | {'int': 13} |
| `xvfbPssKb` | {'int': 13} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=13 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
