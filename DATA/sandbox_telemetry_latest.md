# sandbox_telemetry_parse — 2026-12-29 20:53:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2054511 lines=2921
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1326 |
| `process_role_sample` | 1326 |
| `store_fuse_start` | 261 |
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
| `chromeBrowserPssKb` | {'int': 1326} |
| `chromeGpuPssKb` | {'int': 1326} |
| `chromeOtherPssKb` | {'int': 1326} |
| `chromeProcesses` | {'int': 1326} |
| `chromeProfiles` | {'int': 1326} |
| `chromeRendererMaxPssKb` | {'int': 1326} |
| `chromeRendererPssKb` | {'int': 1326} |
| `chromeRenderers` | {'int': 1326} |
| `chromeTabs` | {'int': 1326} |
| `chromeTabsProbedProfiles` | {'int': 1326} |
| `chromeUtilityPssKb` | {'int': 1326} |
| `desktopPssKb` | {'int': 1326} |
| `hostPssKb` | {'int': 1326} |
| `initMode` | {'str': 1326} |
| `kind` | {'str': 1326} |
| `memAvailableKb` | {'int': 1326} |
| `memTotalKb` | {'int': 1326} |
| `memoryTuning` | {'bool': 1326} |
| `otherPssKb` | {'int': 1326} |
| `processes` | {'int': 1326} |
| `pssFallbackProcesses` | {'int': 1326} |
| `pssShmemKb` | {'int': 1326} |
| `shmemKb` | {'int': 1326} |
| `systemdProcesses` | {'int': 1326} |
| `systemdPssKb` | {'int': 1326} |
| `tmpfsDevShmKb` | {'int': 1326} |
| `tmpfsOtherKb` | {'int': 1326} |
| `tmpfsRunKb` | {'int': 1326} |
| `tmpfsRunUserKb` | {'int': 1326} |
| `tmpfsTailnetKb` | {'int': 1326} |
| `tmpfsTotalUsedKb` | {'int': 1326} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1326} |
| `boundedLogPssKb` | {'int': 1326} |
| `boxNodeOtherPssKb` | {'int': 1326} |
| `boxSystemPssKb` | {'int': 1326} |
| `cookiePersistPssKb` | {'int': 1326} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1326} |
| `desktopOtherPssKb` | {'int': 1326} |
| `egressTunnelPssKb` | {'int': 1326} |
| `execDaemonPrimaryPssKb` | {'int': 1326} |
| `execDaemonWindowProcesses` | {'int': 1326} |
| `execDaemonWindowPssKb` | {'int': 1326} |
| `exitWatchPssKb` | {'int': 1326} |
| `kind` | {'str': 1326} |
| `memoryTuning` | {'bool': 1326} |
| `memoryWatchPssKb` | {'int': 1326} |
| `picomPssKb` | {'int': 1326} |
| `playwrightServerPssKb` | {'int': 1326} |
| `playwrightWorkerPssKb` | {'int': 1326} |
| `sandHostPssKb` | {'int': 1326} |
| `sessionSyncPssKb` | {'int': 1326} |
| `storeFusePssKb` | {'int': 1326} |
| `supervisorPssKb` | {'int': 1326} |
| `systemdJournaldPssKb` | {'int': 1326} |
| `systemdOtherPssKb` | {'int': 1326} |
| `trustAnchorsPssKb` | {'int': 1326} |
| `uaGovernorPssKb` | {'int': 1326} |
| `unrecognizedNodeProcesses` | {'int': 1326} |
| `unrecognizedNodePssKb` | {'int': 1326} |
| `unrecognizedOtherPssKb` | {'int': 1326} |
| `webBotAuthPssKb` | {'int': 1326} |
| `websockifyPssKb` | {'int': 1326} |
| `windowRouterPssKb` | {'int': 1326} |
| `x11vncPssKb` | {'int': 1326} |
| `xfcePanelPssKb` | {'int': 1326} |
| `xfwm4PssKb` | {'int': 1326} |
| `xvfbPssKb` | {'int': 1326} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 261} |
| `kind` | {'str': 261} |
| `source` | {'str': 261} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1326 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
