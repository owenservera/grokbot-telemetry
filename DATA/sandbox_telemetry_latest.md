# sandbox_telemetry_parse — 2026-12-28 17:35:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=226679 lines=327
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 146 |
| `process_role_sample` | 146 |
| `store_fuse_start` | 27 |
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
| `chromeBrowserPssKb` | {'int': 146} |
| `chromeGpuPssKb` | {'int': 146} |
| `chromeOtherPssKb` | {'int': 146} |
| `chromeProcesses` | {'int': 146} |
| `chromeProfiles` | {'int': 146} |
| `chromeRendererMaxPssKb` | {'int': 146} |
| `chromeRendererPssKb` | {'int': 146} |
| `chromeRenderers` | {'int': 146} |
| `chromeTabs` | {'int': 146} |
| `chromeTabsProbedProfiles` | {'int': 146} |
| `chromeUtilityPssKb` | {'int': 146} |
| `desktopPssKb` | {'int': 146} |
| `hostPssKb` | {'int': 146} |
| `initMode` | {'str': 146} |
| `kind` | {'str': 146} |
| `memAvailableKb` | {'int': 146} |
| `memTotalKb` | {'int': 146} |
| `memoryTuning` | {'bool': 146} |
| `otherPssKb` | {'int': 146} |
| `processes` | {'int': 146} |
| `pssFallbackProcesses` | {'int': 146} |
| `pssShmemKb` | {'int': 146} |
| `shmemKb` | {'int': 146} |
| `systemdProcesses` | {'int': 146} |
| `systemdPssKb` | {'int': 146} |
| `tmpfsDevShmKb` | {'int': 146} |
| `tmpfsOtherKb` | {'int': 146} |
| `tmpfsRunKb` | {'int': 146} |
| `tmpfsRunUserKb` | {'int': 146} |
| `tmpfsTailnetKb` | {'int': 146} |
| `tmpfsTotalUsedKb` | {'int': 146} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 146} |
| `boundedLogPssKb` | {'int': 146} |
| `boxNodeOtherPssKb` | {'int': 146} |
| `boxSystemPssKb` | {'int': 146} |
| `cookiePersistPssKb` | {'int': 146} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 146} |
| `desktopOtherPssKb` | {'int': 146} |
| `egressTunnelPssKb` | {'int': 146} |
| `execDaemonPrimaryPssKb` | {'int': 146} |
| `execDaemonWindowProcesses` | {'int': 146} |
| `execDaemonWindowPssKb` | {'int': 146} |
| `exitWatchPssKb` | {'int': 146} |
| `kind` | {'str': 146} |
| `memoryTuning` | {'bool': 146} |
| `memoryWatchPssKb` | {'int': 146} |
| `picomPssKb` | {'int': 146} |
| `playwrightServerPssKb` | {'int': 146} |
| `playwrightWorkerPssKb` | {'int': 146} |
| `sandHostPssKb` | {'int': 146} |
| `sessionSyncPssKb` | {'int': 146} |
| `storeFusePssKb` | {'int': 146} |
| `supervisorPssKb` | {'int': 146} |
| `systemdJournaldPssKb` | {'int': 146} |
| `systemdOtherPssKb` | {'int': 146} |
| `trustAnchorsPssKb` | {'int': 146} |
| `uaGovernorPssKb` | {'int': 146} |
| `unrecognizedNodeProcesses` | {'int': 146} |
| `unrecognizedNodePssKb` | {'int': 146} |
| `unrecognizedOtherPssKb` | {'int': 146} |
| `webBotAuthPssKb` | {'int': 146} |
| `websockifyPssKb` | {'int': 146} |
| `windowRouterPssKb` | {'int': 146} |
| `x11vncPssKb` | {'int': 146} |
| `xfcePanelPssKb` | {'int': 146} |
| `xfwm4PssKb` | {'int': 146} |
| `xvfbPssKb` | {'int': 146} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 27} |
| `kind` | {'str': 27} |
| `source` | {'str': 27} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=146 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
