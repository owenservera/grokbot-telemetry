# sandbox_telemetry_parse — 2026-12-30 07:57:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2802036 lines=3974
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1809 |
| `process_role_sample` | 1809 |
| `store_fuse_start` | 348 |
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
| `chromeBrowserPssKb` | {'int': 1809} |
| `chromeGpuPssKb` | {'int': 1809} |
| `chromeOtherPssKb` | {'int': 1809} |
| `chromeProcesses` | {'int': 1809} |
| `chromeProfiles` | {'int': 1809} |
| `chromeRendererMaxPssKb` | {'int': 1809} |
| `chromeRendererPssKb` | {'int': 1809} |
| `chromeRenderers` | {'int': 1809} |
| `chromeTabs` | {'int': 1809} |
| `chromeTabsProbedProfiles` | {'int': 1809} |
| `chromeUtilityPssKb` | {'int': 1809} |
| `desktopPssKb` | {'int': 1809} |
| `hostPssKb` | {'int': 1809} |
| `initMode` | {'str': 1809} |
| `kind` | {'str': 1809} |
| `memAvailableKb` | {'int': 1809} |
| `memTotalKb` | {'int': 1809} |
| `memoryTuning` | {'bool': 1809} |
| `otherPssKb` | {'int': 1809} |
| `processes` | {'int': 1809} |
| `pssFallbackProcesses` | {'int': 1809} |
| `pssShmemKb` | {'int': 1809} |
| `shmemKb` | {'int': 1809} |
| `systemdProcesses` | {'int': 1809} |
| `systemdPssKb` | {'int': 1809} |
| `tmpfsDevShmKb` | {'int': 1809} |
| `tmpfsOtherKb` | {'int': 1809} |
| `tmpfsRunKb` | {'int': 1809} |
| `tmpfsRunUserKb` | {'int': 1809} |
| `tmpfsTailnetKb` | {'int': 1809} |
| `tmpfsTotalUsedKb` | {'int': 1809} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1809} |
| `boundedLogPssKb` | {'int': 1809} |
| `boxNodeOtherPssKb` | {'int': 1809} |
| `boxSystemPssKb` | {'int': 1809} |
| `cookiePersistPssKb` | {'int': 1809} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1809} |
| `desktopOtherPssKb` | {'int': 1809} |
| `egressTunnelPssKb` | {'int': 1809} |
| `execDaemonPrimaryPssKb` | {'int': 1809} |
| `execDaemonWindowProcesses` | {'int': 1809} |
| `execDaemonWindowPssKb` | {'int': 1809} |
| `exitWatchPssKb` | {'int': 1809} |
| `kind` | {'str': 1809} |
| `memoryTuning` | {'bool': 1809} |
| `memoryWatchPssKb` | {'int': 1809} |
| `picomPssKb` | {'int': 1809} |
| `playwrightServerPssKb` | {'int': 1809} |
| `playwrightWorkerPssKb` | {'int': 1809} |
| `sandHostPssKb` | {'int': 1809} |
| `sessionSyncPssKb` | {'int': 1809} |
| `storeFusePssKb` | {'int': 1809} |
| `supervisorPssKb` | {'int': 1809} |
| `systemdJournaldPssKb` | {'int': 1809} |
| `systemdOtherPssKb` | {'int': 1809} |
| `trustAnchorsPssKb` | {'int': 1809} |
| `uaGovernorPssKb` | {'int': 1809} |
| `unrecognizedNodeProcesses` | {'int': 1809} |
| `unrecognizedNodePssKb` | {'int': 1809} |
| `unrecognizedOtherPssKb` | {'int': 1809} |
| `webBotAuthPssKb` | {'int': 1809} |
| `websockifyPssKb` | {'int': 1809} |
| `windowRouterPssKb` | {'int': 1809} |
| `x11vncPssKb` | {'int': 1809} |
| `xfcePanelPssKb` | {'int': 1809} |
| `xfwm4PssKb` | {'int': 1809} |
| `xvfbPssKb` | {'int': 1809} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 348} |
| `kind` | {'str': 348} |
| `source` | {'str': 348} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1809 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
