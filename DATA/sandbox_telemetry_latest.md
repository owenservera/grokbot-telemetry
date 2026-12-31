# sandbox_telemetry_parse — 2026-12-31 09:08:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4421144 lines=6293
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2853 |
| `process_role_sample` | 2853 |
| `store_fuse_start` | 575 |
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
| `chromeBrowserPssKb` | {'int': 2853} |
| `chromeGpuPssKb` | {'int': 2853} |
| `chromeOtherPssKb` | {'int': 2853} |
| `chromeProcesses` | {'int': 2853} |
| `chromeProfiles` | {'int': 2853} |
| `chromeRendererMaxPssKb` | {'int': 2853} |
| `chromeRendererPssKb` | {'int': 2853} |
| `chromeRenderers` | {'int': 2853} |
| `chromeTabs` | {'int': 2853} |
| `chromeTabsProbedProfiles` | {'int': 2853} |
| `chromeUtilityPssKb` | {'int': 2853} |
| `desktopPssKb` | {'int': 2853} |
| `hostPssKb` | {'int': 2853} |
| `initMode` | {'str': 2853} |
| `kind` | {'str': 2853} |
| `memAvailableKb` | {'int': 2853} |
| `memTotalKb` | {'int': 2853} |
| `memoryTuning` | {'bool': 2853} |
| `otherPssKb` | {'int': 2853} |
| `processes` | {'int': 2853} |
| `pssFallbackProcesses` | {'int': 2853} |
| `pssShmemKb` | {'int': 2853} |
| `shmemKb` | {'int': 2853} |
| `systemdProcesses` | {'int': 2853} |
| `systemdPssKb` | {'int': 2853} |
| `tmpfsDevShmKb` | {'int': 2853} |
| `tmpfsOtherKb` | {'int': 2853} |
| `tmpfsRunKb` | {'int': 2853} |
| `tmpfsRunUserKb` | {'int': 2853} |
| `tmpfsTailnetKb` | {'int': 2853} |
| `tmpfsTotalUsedKb` | {'int': 2853} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2853} |
| `boundedLogPssKb` | {'int': 2853} |
| `boxNodeOtherPssKb` | {'int': 2853} |
| `boxSystemPssKb` | {'int': 2853} |
| `cookiePersistPssKb` | {'int': 2853} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2853} |
| `desktopOtherPssKb` | {'int': 2853} |
| `egressTunnelPssKb` | {'int': 2853} |
| `execDaemonPrimaryPssKb` | {'int': 2853} |
| `execDaemonWindowProcesses` | {'int': 2853} |
| `execDaemonWindowPssKb` | {'int': 2853} |
| `exitWatchPssKb` | {'int': 2853} |
| `kind` | {'str': 2853} |
| `memoryTuning` | {'bool': 2853} |
| `memoryWatchPssKb` | {'int': 2853} |
| `picomPssKb` | {'int': 2853} |
| `playwrightServerPssKb` | {'int': 2853} |
| `playwrightWorkerPssKb` | {'int': 2853} |
| `sandHostPssKb` | {'int': 2853} |
| `sessionSyncPssKb` | {'int': 2853} |
| `storeFusePssKb` | {'int': 2853} |
| `supervisorPssKb` | {'int': 2853} |
| `systemdJournaldPssKb` | {'int': 2853} |
| `systemdOtherPssKb` | {'int': 2853} |
| `trustAnchorsPssKb` | {'int': 2853} |
| `uaGovernorPssKb` | {'int': 2853} |
| `unrecognizedNodeProcesses` | {'int': 2853} |
| `unrecognizedNodePssKb` | {'int': 2853} |
| `unrecognizedOtherPssKb` | {'int': 2853} |
| `webBotAuthPssKb` | {'int': 2853} |
| `websockifyPssKb` | {'int': 2853} |
| `windowRouterPssKb` | {'int': 2853} |
| `x11vncPssKb` | {'int': 2853} |
| `xfcePanelPssKb` | {'int': 2853} |
| `xfwm4PssKb` | {'int': 2853} |
| `xvfbPssKb` | {'int': 2853} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 575} |
| `kind` | {'str': 575} |
| `source` | {'str': 575} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2853 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
