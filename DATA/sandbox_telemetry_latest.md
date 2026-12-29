# sandbox_telemetry_parse — 2026-12-29 21:34:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2102447 lines=2988
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1357 |
| `process_role_sample` | 1357 |
| `store_fuse_start` | 266 |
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
| `chromeBrowserPssKb` | {'int': 1357} |
| `chromeGpuPssKb` | {'int': 1357} |
| `chromeOtherPssKb` | {'int': 1357} |
| `chromeProcesses` | {'int': 1357} |
| `chromeProfiles` | {'int': 1357} |
| `chromeRendererMaxPssKb` | {'int': 1357} |
| `chromeRendererPssKb` | {'int': 1357} |
| `chromeRenderers` | {'int': 1357} |
| `chromeTabs` | {'int': 1357} |
| `chromeTabsProbedProfiles` | {'int': 1357} |
| `chromeUtilityPssKb` | {'int': 1357} |
| `desktopPssKb` | {'int': 1357} |
| `hostPssKb` | {'int': 1357} |
| `initMode` | {'str': 1357} |
| `kind` | {'str': 1357} |
| `memAvailableKb` | {'int': 1357} |
| `memTotalKb` | {'int': 1357} |
| `memoryTuning` | {'bool': 1357} |
| `otherPssKb` | {'int': 1357} |
| `processes` | {'int': 1357} |
| `pssFallbackProcesses` | {'int': 1357} |
| `pssShmemKb` | {'int': 1357} |
| `shmemKb` | {'int': 1357} |
| `systemdProcesses` | {'int': 1357} |
| `systemdPssKb` | {'int': 1357} |
| `tmpfsDevShmKb` | {'int': 1357} |
| `tmpfsOtherKb` | {'int': 1357} |
| `tmpfsRunKb` | {'int': 1357} |
| `tmpfsRunUserKb` | {'int': 1357} |
| `tmpfsTailnetKb` | {'int': 1357} |
| `tmpfsTotalUsedKb` | {'int': 1357} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1357} |
| `boundedLogPssKb` | {'int': 1357} |
| `boxNodeOtherPssKb` | {'int': 1357} |
| `boxSystemPssKb` | {'int': 1357} |
| `cookiePersistPssKb` | {'int': 1357} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1357} |
| `desktopOtherPssKb` | {'int': 1357} |
| `egressTunnelPssKb` | {'int': 1357} |
| `execDaemonPrimaryPssKb` | {'int': 1357} |
| `execDaemonWindowProcesses` | {'int': 1357} |
| `execDaemonWindowPssKb` | {'int': 1357} |
| `exitWatchPssKb` | {'int': 1357} |
| `kind` | {'str': 1357} |
| `memoryTuning` | {'bool': 1357} |
| `memoryWatchPssKb` | {'int': 1357} |
| `picomPssKb` | {'int': 1357} |
| `playwrightServerPssKb` | {'int': 1357} |
| `playwrightWorkerPssKb` | {'int': 1357} |
| `sandHostPssKb` | {'int': 1357} |
| `sessionSyncPssKb` | {'int': 1357} |
| `storeFusePssKb` | {'int': 1357} |
| `supervisorPssKb` | {'int': 1357} |
| `systemdJournaldPssKb` | {'int': 1357} |
| `systemdOtherPssKb` | {'int': 1357} |
| `trustAnchorsPssKb` | {'int': 1357} |
| `uaGovernorPssKb` | {'int': 1357} |
| `unrecognizedNodeProcesses` | {'int': 1357} |
| `unrecognizedNodePssKb` | {'int': 1357} |
| `unrecognizedOtherPssKb` | {'int': 1357} |
| `webBotAuthPssKb` | {'int': 1357} |
| `websockifyPssKb` | {'int': 1357} |
| `windowRouterPssKb` | {'int': 1357} |
| `x11vncPssKb` | {'int': 1357} |
| `xfcePanelPssKb` | {'int': 1357} |
| `xfwm4PssKb` | {'int': 1357} |
| `xvfbPssKb` | {'int': 1357} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 266} |
| `kind` | {'str': 266} |
| `source` | {'str': 266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1357 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
