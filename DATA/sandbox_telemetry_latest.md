# sandbox_telemetry_parse — 2026-12-29 04:09:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=933861 lines=1338
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 602 |
| `process_role_sample` | 602 |
| `store_fuse_start` | 126 |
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
| `chromeBrowserPssKb` | {'int': 602} |
| `chromeGpuPssKb` | {'int': 602} |
| `chromeOtherPssKb` | {'int': 602} |
| `chromeProcesses` | {'int': 602} |
| `chromeProfiles` | {'int': 602} |
| `chromeRendererMaxPssKb` | {'int': 602} |
| `chromeRendererPssKb` | {'int': 602} |
| `chromeRenderers` | {'int': 602} |
| `chromeTabs` | {'int': 602} |
| `chromeTabsProbedProfiles` | {'int': 602} |
| `chromeUtilityPssKb` | {'int': 602} |
| `desktopPssKb` | {'int': 602} |
| `hostPssKb` | {'int': 602} |
| `initMode` | {'str': 602} |
| `kind` | {'str': 602} |
| `memAvailableKb` | {'int': 602} |
| `memTotalKb` | {'int': 602} |
| `memoryTuning` | {'bool': 602} |
| `otherPssKb` | {'int': 602} |
| `processes` | {'int': 602} |
| `pssFallbackProcesses` | {'int': 602} |
| `pssShmemKb` | {'int': 602} |
| `shmemKb` | {'int': 602} |
| `systemdProcesses` | {'int': 602} |
| `systemdPssKb` | {'int': 602} |
| `tmpfsDevShmKb` | {'int': 602} |
| `tmpfsOtherKb` | {'int': 602} |
| `tmpfsRunKb` | {'int': 602} |
| `tmpfsRunUserKb` | {'int': 602} |
| `tmpfsTailnetKb` | {'int': 602} |
| `tmpfsTotalUsedKb` | {'int': 602} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 602} |
| `boundedLogPssKb` | {'int': 602} |
| `boxNodeOtherPssKb` | {'int': 602} |
| `boxSystemPssKb` | {'int': 602} |
| `cookiePersistPssKb` | {'int': 602} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 602} |
| `desktopOtherPssKb` | {'int': 602} |
| `egressTunnelPssKb` | {'int': 602} |
| `execDaemonPrimaryPssKb` | {'int': 602} |
| `execDaemonWindowProcesses` | {'int': 602} |
| `execDaemonWindowPssKb` | {'int': 602} |
| `exitWatchPssKb` | {'int': 602} |
| `kind` | {'str': 602} |
| `memoryTuning` | {'bool': 602} |
| `memoryWatchPssKb` | {'int': 602} |
| `picomPssKb` | {'int': 602} |
| `playwrightServerPssKb` | {'int': 602} |
| `playwrightWorkerPssKb` | {'int': 602} |
| `sandHostPssKb` | {'int': 602} |
| `sessionSyncPssKb` | {'int': 602} |
| `storeFusePssKb` | {'int': 602} |
| `supervisorPssKb` | {'int': 602} |
| `systemdJournaldPssKb` | {'int': 602} |
| `systemdOtherPssKb` | {'int': 602} |
| `trustAnchorsPssKb` | {'int': 602} |
| `uaGovernorPssKb` | {'int': 602} |
| `unrecognizedNodeProcesses` | {'int': 602} |
| `unrecognizedNodePssKb` | {'int': 602} |
| `unrecognizedOtherPssKb` | {'int': 602} |
| `webBotAuthPssKb` | {'int': 602} |
| `websockifyPssKb` | {'int': 602} |
| `windowRouterPssKb` | {'int': 602} |
| `x11vncPssKb` | {'int': 602} |
| `xfcePanelPssKb` | {'int': 602} |
| `xfwm4PssKb` | {'int': 602} |
| `xvfbPssKb` | {'int': 602} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 126} |
| `kind` | {'str': 126} |
| `source` | {'str': 126} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=602 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
