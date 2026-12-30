# sandbox_telemetry_parse — 2026-12-30 13:35:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3170959 lines=4500
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2047 |
| `process_role_sample` | 2047 |
| `store_fuse_start` | 398 |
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
| `chromeBrowserPssKb` | {'int': 2047} |
| `chromeGpuPssKb` | {'int': 2047} |
| `chromeOtherPssKb` | {'int': 2047} |
| `chromeProcesses` | {'int': 2047} |
| `chromeProfiles` | {'int': 2047} |
| `chromeRendererMaxPssKb` | {'int': 2047} |
| `chromeRendererPssKb` | {'int': 2047} |
| `chromeRenderers` | {'int': 2047} |
| `chromeTabs` | {'int': 2047} |
| `chromeTabsProbedProfiles` | {'int': 2047} |
| `chromeUtilityPssKb` | {'int': 2047} |
| `desktopPssKb` | {'int': 2047} |
| `hostPssKb` | {'int': 2047} |
| `initMode` | {'str': 2047} |
| `kind` | {'str': 2047} |
| `memAvailableKb` | {'int': 2047} |
| `memTotalKb` | {'int': 2047} |
| `memoryTuning` | {'bool': 2047} |
| `otherPssKb` | {'int': 2047} |
| `processes` | {'int': 2047} |
| `pssFallbackProcesses` | {'int': 2047} |
| `pssShmemKb` | {'int': 2047} |
| `shmemKb` | {'int': 2047} |
| `systemdProcesses` | {'int': 2047} |
| `systemdPssKb` | {'int': 2047} |
| `tmpfsDevShmKb` | {'int': 2047} |
| `tmpfsOtherKb` | {'int': 2047} |
| `tmpfsRunKb` | {'int': 2047} |
| `tmpfsRunUserKb` | {'int': 2047} |
| `tmpfsTailnetKb` | {'int': 2047} |
| `tmpfsTotalUsedKb` | {'int': 2047} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2047} |
| `boundedLogPssKb` | {'int': 2047} |
| `boxNodeOtherPssKb` | {'int': 2047} |
| `boxSystemPssKb` | {'int': 2047} |
| `cookiePersistPssKb` | {'int': 2047} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2047} |
| `desktopOtherPssKb` | {'int': 2047} |
| `egressTunnelPssKb` | {'int': 2047} |
| `execDaemonPrimaryPssKb` | {'int': 2047} |
| `execDaemonWindowProcesses` | {'int': 2047} |
| `execDaemonWindowPssKb` | {'int': 2047} |
| `exitWatchPssKb` | {'int': 2047} |
| `kind` | {'str': 2047} |
| `memoryTuning` | {'bool': 2047} |
| `memoryWatchPssKb` | {'int': 2047} |
| `picomPssKb` | {'int': 2047} |
| `playwrightServerPssKb` | {'int': 2047} |
| `playwrightWorkerPssKb` | {'int': 2047} |
| `sandHostPssKb` | {'int': 2047} |
| `sessionSyncPssKb` | {'int': 2047} |
| `storeFusePssKb` | {'int': 2047} |
| `supervisorPssKb` | {'int': 2047} |
| `systemdJournaldPssKb` | {'int': 2047} |
| `systemdOtherPssKb` | {'int': 2047} |
| `trustAnchorsPssKb` | {'int': 2047} |
| `uaGovernorPssKb` | {'int': 2047} |
| `unrecognizedNodeProcesses` | {'int': 2047} |
| `unrecognizedNodePssKb` | {'int': 2047} |
| `unrecognizedOtherPssKb` | {'int': 2047} |
| `webBotAuthPssKb` | {'int': 2047} |
| `websockifyPssKb` | {'int': 2047} |
| `windowRouterPssKb` | {'int': 2047} |
| `x11vncPssKb` | {'int': 2047} |
| `xfcePanelPssKb` | {'int': 2047} |
| `xfwm4PssKb` | {'int': 2047} |
| `xvfbPssKb` | {'int': 2047} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 398} |
| `kind` | {'str': 398} |
| `source` | {'str': 398} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2047 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
