# sandbox_telemetry_parse — 2026-12-30 12:17:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3076549 lines=4367
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1986 |
| `process_role_sample` | 1986 |
| `store_fuse_start` | 387 |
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
| `chromeBrowserPssKb` | {'int': 1986} |
| `chromeGpuPssKb` | {'int': 1986} |
| `chromeOtherPssKb` | {'int': 1986} |
| `chromeProcesses` | {'int': 1986} |
| `chromeProfiles` | {'int': 1986} |
| `chromeRendererMaxPssKb` | {'int': 1986} |
| `chromeRendererPssKb` | {'int': 1986} |
| `chromeRenderers` | {'int': 1986} |
| `chromeTabs` | {'int': 1986} |
| `chromeTabsProbedProfiles` | {'int': 1986} |
| `chromeUtilityPssKb` | {'int': 1986} |
| `desktopPssKb` | {'int': 1986} |
| `hostPssKb` | {'int': 1986} |
| `initMode` | {'str': 1986} |
| `kind` | {'str': 1986} |
| `memAvailableKb` | {'int': 1986} |
| `memTotalKb` | {'int': 1986} |
| `memoryTuning` | {'bool': 1986} |
| `otherPssKb` | {'int': 1986} |
| `processes` | {'int': 1986} |
| `pssFallbackProcesses` | {'int': 1986} |
| `pssShmemKb` | {'int': 1986} |
| `shmemKb` | {'int': 1986} |
| `systemdProcesses` | {'int': 1986} |
| `systemdPssKb` | {'int': 1986} |
| `tmpfsDevShmKb` | {'int': 1986} |
| `tmpfsOtherKb` | {'int': 1986} |
| `tmpfsRunKb` | {'int': 1986} |
| `tmpfsRunUserKb` | {'int': 1986} |
| `tmpfsTailnetKb` | {'int': 1986} |
| `tmpfsTotalUsedKb` | {'int': 1986} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1986} |
| `boundedLogPssKb` | {'int': 1986} |
| `boxNodeOtherPssKb` | {'int': 1986} |
| `boxSystemPssKb` | {'int': 1986} |
| `cookiePersistPssKb` | {'int': 1986} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1986} |
| `desktopOtherPssKb` | {'int': 1986} |
| `egressTunnelPssKb` | {'int': 1986} |
| `execDaemonPrimaryPssKb` | {'int': 1986} |
| `execDaemonWindowProcesses` | {'int': 1986} |
| `execDaemonWindowPssKb` | {'int': 1986} |
| `exitWatchPssKb` | {'int': 1986} |
| `kind` | {'str': 1986} |
| `memoryTuning` | {'bool': 1986} |
| `memoryWatchPssKb` | {'int': 1986} |
| `picomPssKb` | {'int': 1986} |
| `playwrightServerPssKb` | {'int': 1986} |
| `playwrightWorkerPssKb` | {'int': 1986} |
| `sandHostPssKb` | {'int': 1986} |
| `sessionSyncPssKb` | {'int': 1986} |
| `storeFusePssKb` | {'int': 1986} |
| `supervisorPssKb` | {'int': 1986} |
| `systemdJournaldPssKb` | {'int': 1986} |
| `systemdOtherPssKb` | {'int': 1986} |
| `trustAnchorsPssKb` | {'int': 1986} |
| `uaGovernorPssKb` | {'int': 1986} |
| `unrecognizedNodeProcesses` | {'int': 1986} |
| `unrecognizedNodePssKb` | {'int': 1986} |
| `unrecognizedOtherPssKb` | {'int': 1986} |
| `webBotAuthPssKb` | {'int': 1986} |
| `websockifyPssKb` | {'int': 1986} |
| `windowRouterPssKb` | {'int': 1986} |
| `x11vncPssKb` | {'int': 1986} |
| `xfcePanelPssKb` | {'int': 1986} |
| `xfwm4PssKb` | {'int': 1986} |
| `xvfbPssKb` | {'int': 1986} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 387} |
| `kind` | {'str': 387} |
| `source` | {'str': 387} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1986 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
