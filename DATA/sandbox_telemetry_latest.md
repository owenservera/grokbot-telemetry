# sandbox_telemetry_parse — 2026-12-31 01:25:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3937215 lines=5599
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2541 |
| `process_role_sample` | 2541 |
| `store_fuse_start` | 505 |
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
| `chromeBrowserPssKb` | {'int': 2541} |
| `chromeGpuPssKb` | {'int': 2541} |
| `chromeOtherPssKb` | {'int': 2541} |
| `chromeProcesses` | {'int': 2541} |
| `chromeProfiles` | {'int': 2541} |
| `chromeRendererMaxPssKb` | {'int': 2541} |
| `chromeRendererPssKb` | {'int': 2541} |
| `chromeRenderers` | {'int': 2541} |
| `chromeTabs` | {'int': 2541} |
| `chromeTabsProbedProfiles` | {'int': 2541} |
| `chromeUtilityPssKb` | {'int': 2541} |
| `desktopPssKb` | {'int': 2541} |
| `hostPssKb` | {'int': 2541} |
| `initMode` | {'str': 2541} |
| `kind` | {'str': 2541} |
| `memAvailableKb` | {'int': 2541} |
| `memTotalKb` | {'int': 2541} |
| `memoryTuning` | {'bool': 2541} |
| `otherPssKb` | {'int': 2541} |
| `processes` | {'int': 2541} |
| `pssFallbackProcesses` | {'int': 2541} |
| `pssShmemKb` | {'int': 2541} |
| `shmemKb` | {'int': 2541} |
| `systemdProcesses` | {'int': 2541} |
| `systemdPssKb` | {'int': 2541} |
| `tmpfsDevShmKb` | {'int': 2541} |
| `tmpfsOtherKb` | {'int': 2541} |
| `tmpfsRunKb` | {'int': 2541} |
| `tmpfsRunUserKb` | {'int': 2541} |
| `tmpfsTailnetKb` | {'int': 2541} |
| `tmpfsTotalUsedKb` | {'int': 2541} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2541} |
| `boundedLogPssKb` | {'int': 2541} |
| `boxNodeOtherPssKb` | {'int': 2541} |
| `boxSystemPssKb` | {'int': 2541} |
| `cookiePersistPssKb` | {'int': 2541} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2541} |
| `desktopOtherPssKb` | {'int': 2541} |
| `egressTunnelPssKb` | {'int': 2541} |
| `execDaemonPrimaryPssKb` | {'int': 2541} |
| `execDaemonWindowProcesses` | {'int': 2541} |
| `execDaemonWindowPssKb` | {'int': 2541} |
| `exitWatchPssKb` | {'int': 2541} |
| `kind` | {'str': 2541} |
| `memoryTuning` | {'bool': 2541} |
| `memoryWatchPssKb` | {'int': 2541} |
| `picomPssKb` | {'int': 2541} |
| `playwrightServerPssKb` | {'int': 2541} |
| `playwrightWorkerPssKb` | {'int': 2541} |
| `sandHostPssKb` | {'int': 2541} |
| `sessionSyncPssKb` | {'int': 2541} |
| `storeFusePssKb` | {'int': 2541} |
| `supervisorPssKb` | {'int': 2541} |
| `systemdJournaldPssKb` | {'int': 2541} |
| `systemdOtherPssKb` | {'int': 2541} |
| `trustAnchorsPssKb` | {'int': 2541} |
| `uaGovernorPssKb` | {'int': 2541} |
| `unrecognizedNodeProcesses` | {'int': 2541} |
| `unrecognizedNodePssKb` | {'int': 2541} |
| `unrecognizedOtherPssKb` | {'int': 2541} |
| `webBotAuthPssKb` | {'int': 2541} |
| `websockifyPssKb` | {'int': 2541} |
| `windowRouterPssKb` | {'int': 2541} |
| `x11vncPssKb` | {'int': 2541} |
| `xfcePanelPssKb` | {'int': 2541} |
| `xfwm4PssKb` | {'int': 2541} |
| `xvfbPssKb` | {'int': 2541} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 505} |
| `kind` | {'str': 505} |
| `source` | {'str': 505} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2541 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
