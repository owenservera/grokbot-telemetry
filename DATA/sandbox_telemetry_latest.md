# sandbox_telemetry_parse — 2026-12-31 10:40:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4530959 lines=6447
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2924 |
| `process_role_sample` | 2924 |
| `store_fuse_start` | 587 |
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
| `chromeBrowserPssKb` | {'int': 2924} |
| `chromeGpuPssKb` | {'int': 2924} |
| `chromeOtherPssKb` | {'int': 2924} |
| `chromeProcesses` | {'int': 2924} |
| `chromeProfiles` | {'int': 2924} |
| `chromeRendererMaxPssKb` | {'int': 2924} |
| `chromeRendererPssKb` | {'int': 2924} |
| `chromeRenderers` | {'int': 2924} |
| `chromeTabs` | {'int': 2924} |
| `chromeTabsProbedProfiles` | {'int': 2924} |
| `chromeUtilityPssKb` | {'int': 2924} |
| `desktopPssKb` | {'int': 2924} |
| `hostPssKb` | {'int': 2924} |
| `initMode` | {'str': 2924} |
| `kind` | {'str': 2924} |
| `memAvailableKb` | {'int': 2924} |
| `memTotalKb` | {'int': 2924} |
| `memoryTuning` | {'bool': 2924} |
| `otherPssKb` | {'int': 2924} |
| `processes` | {'int': 2924} |
| `pssFallbackProcesses` | {'int': 2924} |
| `pssShmemKb` | {'int': 2924} |
| `shmemKb` | {'int': 2924} |
| `systemdProcesses` | {'int': 2924} |
| `systemdPssKb` | {'int': 2924} |
| `tmpfsDevShmKb` | {'int': 2924} |
| `tmpfsOtherKb` | {'int': 2924} |
| `tmpfsRunKb` | {'int': 2924} |
| `tmpfsRunUserKb` | {'int': 2924} |
| `tmpfsTailnetKb` | {'int': 2924} |
| `tmpfsTotalUsedKb` | {'int': 2924} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2924} |
| `boundedLogPssKb` | {'int': 2924} |
| `boxNodeOtherPssKb` | {'int': 2924} |
| `boxSystemPssKb` | {'int': 2924} |
| `cookiePersistPssKb` | {'int': 2924} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2924} |
| `desktopOtherPssKb` | {'int': 2924} |
| `egressTunnelPssKb` | {'int': 2924} |
| `execDaemonPrimaryPssKb` | {'int': 2924} |
| `execDaemonWindowProcesses` | {'int': 2924} |
| `execDaemonWindowPssKb` | {'int': 2924} |
| `exitWatchPssKb` | {'int': 2924} |
| `kind` | {'str': 2924} |
| `memoryTuning` | {'bool': 2924} |
| `memoryWatchPssKb` | {'int': 2924} |
| `picomPssKb` | {'int': 2924} |
| `playwrightServerPssKb` | {'int': 2924} |
| `playwrightWorkerPssKb` | {'int': 2924} |
| `sandHostPssKb` | {'int': 2924} |
| `sessionSyncPssKb` | {'int': 2924} |
| `storeFusePssKb` | {'int': 2924} |
| `supervisorPssKb` | {'int': 2924} |
| `systemdJournaldPssKb` | {'int': 2924} |
| `systemdOtherPssKb` | {'int': 2924} |
| `trustAnchorsPssKb` | {'int': 2924} |
| `uaGovernorPssKb` | {'int': 2924} |
| `unrecognizedNodeProcesses` | {'int': 2924} |
| `unrecognizedNodePssKb` | {'int': 2924} |
| `unrecognizedOtherPssKb` | {'int': 2924} |
| `webBotAuthPssKb` | {'int': 2924} |
| `websockifyPssKb` | {'int': 2924} |
| `windowRouterPssKb` | {'int': 2924} |
| `x11vncPssKb` | {'int': 2924} |
| `xfcePanelPssKb` | {'int': 2924} |
| `xfwm4PssKb` | {'int': 2924} |
| `xvfbPssKb` | {'int': 2924} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 587} |
| `kind` | {'str': 587} |
| `source` | {'str': 587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2924 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
