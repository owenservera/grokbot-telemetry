# sandbox_telemetry_parse — 2026-12-31 04:43:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4143630 lines=5897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2674 |
| `process_role_sample` | 2674 |
| `store_fuse_start` | 537 |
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
| `chromeBrowserPssKb` | {'int': 2674} |
| `chromeGpuPssKb` | {'int': 2674} |
| `chromeOtherPssKb` | {'int': 2674} |
| `chromeProcesses` | {'int': 2674} |
| `chromeProfiles` | {'int': 2674} |
| `chromeRendererMaxPssKb` | {'int': 2674} |
| `chromeRendererPssKb` | {'int': 2674} |
| `chromeRenderers` | {'int': 2674} |
| `chromeTabs` | {'int': 2674} |
| `chromeTabsProbedProfiles` | {'int': 2674} |
| `chromeUtilityPssKb` | {'int': 2674} |
| `desktopPssKb` | {'int': 2674} |
| `hostPssKb` | {'int': 2674} |
| `initMode` | {'str': 2674} |
| `kind` | {'str': 2674} |
| `memAvailableKb` | {'int': 2674} |
| `memTotalKb` | {'int': 2674} |
| `memoryTuning` | {'bool': 2674} |
| `otherPssKb` | {'int': 2674} |
| `processes` | {'int': 2674} |
| `pssFallbackProcesses` | {'int': 2674} |
| `pssShmemKb` | {'int': 2674} |
| `shmemKb` | {'int': 2674} |
| `systemdProcesses` | {'int': 2674} |
| `systemdPssKb` | {'int': 2674} |
| `tmpfsDevShmKb` | {'int': 2674} |
| `tmpfsOtherKb` | {'int': 2674} |
| `tmpfsRunKb` | {'int': 2674} |
| `tmpfsRunUserKb` | {'int': 2674} |
| `tmpfsTailnetKb` | {'int': 2674} |
| `tmpfsTotalUsedKb` | {'int': 2674} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2674} |
| `boundedLogPssKb` | {'int': 2674} |
| `boxNodeOtherPssKb` | {'int': 2674} |
| `boxSystemPssKb` | {'int': 2674} |
| `cookiePersistPssKb` | {'int': 2674} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2674} |
| `desktopOtherPssKb` | {'int': 2674} |
| `egressTunnelPssKb` | {'int': 2674} |
| `execDaemonPrimaryPssKb` | {'int': 2674} |
| `execDaemonWindowProcesses` | {'int': 2674} |
| `execDaemonWindowPssKb` | {'int': 2674} |
| `exitWatchPssKb` | {'int': 2674} |
| `kind` | {'str': 2674} |
| `memoryTuning` | {'bool': 2674} |
| `memoryWatchPssKb` | {'int': 2674} |
| `picomPssKb` | {'int': 2674} |
| `playwrightServerPssKb` | {'int': 2674} |
| `playwrightWorkerPssKb` | {'int': 2674} |
| `sandHostPssKb` | {'int': 2674} |
| `sessionSyncPssKb` | {'int': 2674} |
| `storeFusePssKb` | {'int': 2674} |
| `supervisorPssKb` | {'int': 2674} |
| `systemdJournaldPssKb` | {'int': 2674} |
| `systemdOtherPssKb` | {'int': 2674} |
| `trustAnchorsPssKb` | {'int': 2674} |
| `uaGovernorPssKb` | {'int': 2674} |
| `unrecognizedNodeProcesses` | {'int': 2674} |
| `unrecognizedNodePssKb` | {'int': 2674} |
| `unrecognizedOtherPssKb` | {'int': 2674} |
| `webBotAuthPssKb` | {'int': 2674} |
| `websockifyPssKb` | {'int': 2674} |
| `windowRouterPssKb` | {'int': 2674} |
| `x11vncPssKb` | {'int': 2674} |
| `xfcePanelPssKb` | {'int': 2674} |
| `xfwm4PssKb` | {'int': 2674} |
| `xvfbPssKb` | {'int': 2674} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 537} |
| `kind` | {'str': 537} |
| `source` | {'str': 537} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2674 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
