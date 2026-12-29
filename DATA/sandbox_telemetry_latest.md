# sandbox_telemetry_parse — 2026-12-29 13:53:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1574821 lines=2246
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1016 |
| `process_role_sample` | 1016 |
| `store_fuse_start` | 206 |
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
| `chromeBrowserPssKb` | {'int': 1016} |
| `chromeGpuPssKb` | {'int': 1016} |
| `chromeOtherPssKb` | {'int': 1016} |
| `chromeProcesses` | {'int': 1016} |
| `chromeProfiles` | {'int': 1016} |
| `chromeRendererMaxPssKb` | {'int': 1016} |
| `chromeRendererPssKb` | {'int': 1016} |
| `chromeRenderers` | {'int': 1016} |
| `chromeTabs` | {'int': 1016} |
| `chromeTabsProbedProfiles` | {'int': 1016} |
| `chromeUtilityPssKb` | {'int': 1016} |
| `desktopPssKb` | {'int': 1016} |
| `hostPssKb` | {'int': 1016} |
| `initMode` | {'str': 1016} |
| `kind` | {'str': 1016} |
| `memAvailableKb` | {'int': 1016} |
| `memTotalKb` | {'int': 1016} |
| `memoryTuning` | {'bool': 1016} |
| `otherPssKb` | {'int': 1016} |
| `processes` | {'int': 1016} |
| `pssFallbackProcesses` | {'int': 1016} |
| `pssShmemKb` | {'int': 1016} |
| `shmemKb` | {'int': 1016} |
| `systemdProcesses` | {'int': 1016} |
| `systemdPssKb` | {'int': 1016} |
| `tmpfsDevShmKb` | {'int': 1016} |
| `tmpfsOtherKb` | {'int': 1016} |
| `tmpfsRunKb` | {'int': 1016} |
| `tmpfsRunUserKb` | {'int': 1016} |
| `tmpfsTailnetKb` | {'int': 1016} |
| `tmpfsTotalUsedKb` | {'int': 1016} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1016} |
| `boundedLogPssKb` | {'int': 1016} |
| `boxNodeOtherPssKb` | {'int': 1016} |
| `boxSystemPssKb` | {'int': 1016} |
| `cookiePersistPssKb` | {'int': 1016} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1016} |
| `desktopOtherPssKb` | {'int': 1016} |
| `egressTunnelPssKb` | {'int': 1016} |
| `execDaemonPrimaryPssKb` | {'int': 1016} |
| `execDaemonWindowProcesses` | {'int': 1016} |
| `execDaemonWindowPssKb` | {'int': 1016} |
| `exitWatchPssKb` | {'int': 1016} |
| `kind` | {'str': 1016} |
| `memoryTuning` | {'bool': 1016} |
| `memoryWatchPssKb` | {'int': 1016} |
| `picomPssKb` | {'int': 1016} |
| `playwrightServerPssKb` | {'int': 1016} |
| `playwrightWorkerPssKb` | {'int': 1016} |
| `sandHostPssKb` | {'int': 1016} |
| `sessionSyncPssKb` | {'int': 1016} |
| `storeFusePssKb` | {'int': 1016} |
| `supervisorPssKb` | {'int': 1016} |
| `systemdJournaldPssKb` | {'int': 1016} |
| `systemdOtherPssKb` | {'int': 1016} |
| `trustAnchorsPssKb` | {'int': 1016} |
| `uaGovernorPssKb` | {'int': 1016} |
| `unrecognizedNodeProcesses` | {'int': 1016} |
| `unrecognizedNodePssKb` | {'int': 1016} |
| `unrecognizedOtherPssKb` | {'int': 1016} |
| `webBotAuthPssKb` | {'int': 1016} |
| `websockifyPssKb` | {'int': 1016} |
| `windowRouterPssKb` | {'int': 1016} |
| `x11vncPssKb` | {'int': 1016} |
| `xfcePanelPssKb` | {'int': 1016} |
| `xfwm4PssKb` | {'int': 1016} |
| `xvfbPssKb` | {'int': 1016} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 206} |
| `kind` | {'str': 206} |
| `source` | {'str': 206} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1016 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
