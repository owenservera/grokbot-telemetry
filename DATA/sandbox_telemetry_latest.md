# sandbox_telemetry_parse — 2026-12-31 12:07:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4636204 lines=6595
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2992 |
| `process_role_sample` | 2992 |
| `store_fuse_start` | 599 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2992} |
| `chromeGpuPssKb` | {'int': 2992} |
| `chromeOtherPssKb` | {'int': 2992} |
| `chromeProcesses` | {'int': 2992} |
| `chromeProfiles` | {'int': 2992} |
| `chromeRendererMaxPssKb` | {'int': 2992} |
| `chromeRendererPssKb` | {'int': 2992} |
| `chromeRenderers` | {'int': 2992} |
| `chromeTabs` | {'int': 2992} |
| `chromeTabsProbedProfiles` | {'int': 2992} |
| `chromeUtilityPssKb` | {'int': 2992} |
| `desktopPssKb` | {'int': 2992} |
| `hostPssKb` | {'int': 2992} |
| `initMode` | {'str': 2992} |
| `kind` | {'str': 2992} |
| `memAvailableKb` | {'int': 2992} |
| `memTotalKb` | {'int': 2992} |
| `memoryTuning` | {'bool': 2992} |
| `otherPssKb` | {'int': 2992} |
| `processes` | {'int': 2992} |
| `pssFallbackProcesses` | {'int': 2992} |
| `pssShmemKb` | {'int': 2992} |
| `shmemKb` | {'int': 2992} |
| `systemdProcesses` | {'int': 2992} |
| `systemdPssKb` | {'int': 2992} |
| `tmpfsDevShmKb` | {'int': 2992} |
| `tmpfsOtherKb` | {'int': 2992} |
| `tmpfsRunKb` | {'int': 2992} |
| `tmpfsRunUserKb` | {'int': 2992} |
| `tmpfsTailnetKb` | {'int': 2992} |
| `tmpfsTotalUsedKb` | {'int': 2992} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2992} |
| `boundedLogPssKb` | {'int': 2992} |
| `boxNodeOtherPssKb` | {'int': 2992} |
| `boxSystemPssKb` | {'int': 2992} |
| `cookiePersistPssKb` | {'int': 2992} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2992} |
| `desktopOtherPssKb` | {'int': 2992} |
| `egressTunnelPssKb` | {'int': 2992} |
| `execDaemonPrimaryPssKb` | {'int': 2992} |
| `execDaemonWindowProcesses` | {'int': 2992} |
| `execDaemonWindowPssKb` | {'int': 2992} |
| `exitWatchPssKb` | {'int': 2992} |
| `kind` | {'str': 2992} |
| `memoryTuning` | {'bool': 2992} |
| `memoryWatchPssKb` | {'int': 2992} |
| `picomPssKb` | {'int': 2992} |
| `playwrightServerPssKb` | {'int': 2992} |
| `playwrightWorkerPssKb` | {'int': 2992} |
| `sandHostPssKb` | {'int': 2992} |
| `sessionSyncPssKb` | {'int': 2992} |
| `storeFusePssKb` | {'int': 2992} |
| `supervisorPssKb` | {'int': 2992} |
| `systemdJournaldPssKb` | {'int': 2992} |
| `systemdOtherPssKb` | {'int': 2992} |
| `trustAnchorsPssKb` | {'int': 2992} |
| `uaGovernorPssKb` | {'int': 2992} |
| `unrecognizedNodeProcesses` | {'int': 2992} |
| `unrecognizedNodePssKb` | {'int': 2992} |
| `unrecognizedOtherPssKb` | {'int': 2992} |
| `webBotAuthPssKb` | {'int': 2992} |
| `websockifyPssKb` | {'int': 2992} |
| `windowRouterPssKb` | {'int': 2992} |
| `x11vncPssKb` | {'int': 2992} |
| `xfcePanelPssKb` | {'int': 2992} |
| `xfwm4PssKb` | {'int': 2992} |
| `xvfbPssKb` | {'int': 2992} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 599} |
| `kind` | {'str': 599} |
| `source` | {'str': 599} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2992 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
