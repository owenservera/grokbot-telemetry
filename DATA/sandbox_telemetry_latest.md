# sandbox_telemetry_parse — 2026-12-30 19:58:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3572679 lines=5077
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2306 |
| `process_role_sample` | 2306 |
| `store_fuse_start` | 457 |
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
| `chromeBrowserPssKb` | {'int': 2306} |
| `chromeGpuPssKb` | {'int': 2306} |
| `chromeOtherPssKb` | {'int': 2306} |
| `chromeProcesses` | {'int': 2306} |
| `chromeProfiles` | {'int': 2306} |
| `chromeRendererMaxPssKb` | {'int': 2306} |
| `chromeRendererPssKb` | {'int': 2306} |
| `chromeRenderers` | {'int': 2306} |
| `chromeTabs` | {'int': 2306} |
| `chromeTabsProbedProfiles` | {'int': 2306} |
| `chromeUtilityPssKb` | {'int': 2306} |
| `desktopPssKb` | {'int': 2306} |
| `hostPssKb` | {'int': 2306} |
| `initMode` | {'str': 2306} |
| `kind` | {'str': 2306} |
| `memAvailableKb` | {'int': 2306} |
| `memTotalKb` | {'int': 2306} |
| `memoryTuning` | {'bool': 2306} |
| `otherPssKb` | {'int': 2306} |
| `processes` | {'int': 2306} |
| `pssFallbackProcesses` | {'int': 2306} |
| `pssShmemKb` | {'int': 2306} |
| `shmemKb` | {'int': 2306} |
| `systemdProcesses` | {'int': 2306} |
| `systemdPssKb` | {'int': 2306} |
| `tmpfsDevShmKb` | {'int': 2306} |
| `tmpfsOtherKb` | {'int': 2306} |
| `tmpfsRunKb` | {'int': 2306} |
| `tmpfsRunUserKb` | {'int': 2306} |
| `tmpfsTailnetKb` | {'int': 2306} |
| `tmpfsTotalUsedKb` | {'int': 2306} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2306} |
| `boundedLogPssKb` | {'int': 2306} |
| `boxNodeOtherPssKb` | {'int': 2306} |
| `boxSystemPssKb` | {'int': 2306} |
| `cookiePersistPssKb` | {'int': 2306} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2306} |
| `desktopOtherPssKb` | {'int': 2306} |
| `egressTunnelPssKb` | {'int': 2306} |
| `execDaemonPrimaryPssKb` | {'int': 2306} |
| `execDaemonWindowProcesses` | {'int': 2306} |
| `execDaemonWindowPssKb` | {'int': 2306} |
| `exitWatchPssKb` | {'int': 2306} |
| `kind` | {'str': 2306} |
| `memoryTuning` | {'bool': 2306} |
| `memoryWatchPssKb` | {'int': 2306} |
| `picomPssKb` | {'int': 2306} |
| `playwrightServerPssKb` | {'int': 2306} |
| `playwrightWorkerPssKb` | {'int': 2306} |
| `sandHostPssKb` | {'int': 2306} |
| `sessionSyncPssKb` | {'int': 2306} |
| `storeFusePssKb` | {'int': 2306} |
| `supervisorPssKb` | {'int': 2306} |
| `systemdJournaldPssKb` | {'int': 2306} |
| `systemdOtherPssKb` | {'int': 2306} |
| `trustAnchorsPssKb` | {'int': 2306} |
| `uaGovernorPssKb` | {'int': 2306} |
| `unrecognizedNodeProcesses` | {'int': 2306} |
| `unrecognizedNodePssKb` | {'int': 2306} |
| `unrecognizedOtherPssKb` | {'int': 2306} |
| `webBotAuthPssKb` | {'int': 2306} |
| `websockifyPssKb` | {'int': 2306} |
| `windowRouterPssKb` | {'int': 2306} |
| `x11vncPssKb` | {'int': 2306} |
| `xfcePanelPssKb` | {'int': 2306} |
| `xfwm4PssKb` | {'int': 2306} |
| `xvfbPssKb` | {'int': 2306} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 457} |
| `kind` | {'str': 457} |
| `source` | {'str': 457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2306 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
