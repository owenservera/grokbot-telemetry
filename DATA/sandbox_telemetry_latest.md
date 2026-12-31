# sandbox_telemetry_parse — 2026-12-31 21:56:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5243814 lines=7481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3383 |
| `process_role_sample` | 3383 |
| `store_fuse_start` | 703 |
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
| `chromeBrowserPssKb` | {'int': 3383} |
| `chromeGpuPssKb` | {'int': 3383} |
| `chromeOtherPssKb` | {'int': 3383} |
| `chromeProcesses` | {'int': 3383} |
| `chromeProfiles` | {'int': 3383} |
| `chromeRendererMaxPssKb` | {'int': 3383} |
| `chromeRendererPssKb` | {'int': 3383} |
| `chromeRenderers` | {'int': 3383} |
| `chromeTabs` | {'int': 3383} |
| `chromeTabsProbedProfiles` | {'int': 3383} |
| `chromeUtilityPssKb` | {'int': 3383} |
| `desktopPssKb` | {'int': 3383} |
| `hostPssKb` | {'int': 3383} |
| `initMode` | {'str': 3383} |
| `kind` | {'str': 3383} |
| `memAvailableKb` | {'int': 3383} |
| `memTotalKb` | {'int': 3383} |
| `memoryTuning` | {'bool': 3383} |
| `otherPssKb` | {'int': 3383} |
| `processes` | {'int': 3383} |
| `pssFallbackProcesses` | {'int': 3383} |
| `pssShmemKb` | {'int': 3383} |
| `shmemKb` | {'int': 3383} |
| `systemdProcesses` | {'int': 3383} |
| `systemdPssKb` | {'int': 3383} |
| `tmpfsDevShmKb` | {'int': 3383} |
| `tmpfsOtherKb` | {'int': 3383} |
| `tmpfsRunKb` | {'int': 3383} |
| `tmpfsRunUserKb` | {'int': 3383} |
| `tmpfsTailnetKb` | {'int': 3383} |
| `tmpfsTotalUsedKb` | {'int': 3383} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3383} |
| `boundedLogPssKb` | {'int': 3383} |
| `boxNodeOtherPssKb` | {'int': 3383} |
| `boxSystemPssKb` | {'int': 3383} |
| `cookiePersistPssKb` | {'int': 3383} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3383} |
| `desktopOtherPssKb` | {'int': 3383} |
| `egressTunnelPssKb` | {'int': 3383} |
| `execDaemonPrimaryPssKb` | {'int': 3383} |
| `execDaemonWindowProcesses` | {'int': 3383} |
| `execDaemonWindowPssKb` | {'int': 3383} |
| `exitWatchPssKb` | {'int': 3383} |
| `kind` | {'str': 3383} |
| `memoryTuning` | {'bool': 3383} |
| `memoryWatchPssKb` | {'int': 3383} |
| `picomPssKb` | {'int': 3383} |
| `playwrightServerPssKb` | {'int': 3383} |
| `playwrightWorkerPssKb` | {'int': 3383} |
| `sandHostPssKb` | {'int': 3383} |
| `sessionSyncPssKb` | {'int': 3383} |
| `storeFusePssKb` | {'int': 3383} |
| `supervisorPssKb` | {'int': 3383} |
| `systemdJournaldPssKb` | {'int': 3383} |
| `systemdOtherPssKb` | {'int': 3383} |
| `trustAnchorsPssKb` | {'int': 3383} |
| `uaGovernorPssKb` | {'int': 3383} |
| `unrecognizedNodeProcesses` | {'int': 3383} |
| `unrecognizedNodePssKb` | {'int': 3383} |
| `unrecognizedOtherPssKb` | {'int': 3383} |
| `webBotAuthPssKb` | {'int': 3383} |
| `websockifyPssKb` | {'int': 3383} |
| `windowRouterPssKb` | {'int': 3383} |
| `x11vncPssKb` | {'int': 3383} |
| `xfcePanelPssKb` | {'int': 3383} |
| `xfwm4PssKb` | {'int': 3383} |
| `xvfbPssKb` | {'int': 3383} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 703} |
| `kind` | {'str': 703} |
| `source` | {'str': 703} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3383 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
