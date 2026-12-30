# sandbox_telemetry_parse — 2026-12-30 14:29:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3217722 lines=4570
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2077 |
| `process_role_sample` | 2077 |
| `store_fuse_start` | 408 |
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
| `chromeBrowserPssKb` | {'int': 2077} |
| `chromeGpuPssKb` | {'int': 2077} |
| `chromeOtherPssKb` | {'int': 2077} |
| `chromeProcesses` | {'int': 2077} |
| `chromeProfiles` | {'int': 2077} |
| `chromeRendererMaxPssKb` | {'int': 2077} |
| `chromeRendererPssKb` | {'int': 2077} |
| `chromeRenderers` | {'int': 2077} |
| `chromeTabs` | {'int': 2077} |
| `chromeTabsProbedProfiles` | {'int': 2077} |
| `chromeUtilityPssKb` | {'int': 2077} |
| `desktopPssKb` | {'int': 2077} |
| `hostPssKb` | {'int': 2077} |
| `initMode` | {'str': 2077} |
| `kind` | {'str': 2077} |
| `memAvailableKb` | {'int': 2077} |
| `memTotalKb` | {'int': 2077} |
| `memoryTuning` | {'bool': 2077} |
| `otherPssKb` | {'int': 2077} |
| `processes` | {'int': 2077} |
| `pssFallbackProcesses` | {'int': 2077} |
| `pssShmemKb` | {'int': 2077} |
| `shmemKb` | {'int': 2077} |
| `systemdProcesses` | {'int': 2077} |
| `systemdPssKb` | {'int': 2077} |
| `tmpfsDevShmKb` | {'int': 2077} |
| `tmpfsOtherKb` | {'int': 2077} |
| `tmpfsRunKb` | {'int': 2077} |
| `tmpfsRunUserKb` | {'int': 2077} |
| `tmpfsTailnetKb` | {'int': 2077} |
| `tmpfsTotalUsedKb` | {'int': 2077} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2077} |
| `boundedLogPssKb` | {'int': 2077} |
| `boxNodeOtherPssKb` | {'int': 2077} |
| `boxSystemPssKb` | {'int': 2077} |
| `cookiePersistPssKb` | {'int': 2077} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2077} |
| `desktopOtherPssKb` | {'int': 2077} |
| `egressTunnelPssKb` | {'int': 2077} |
| `execDaemonPrimaryPssKb` | {'int': 2077} |
| `execDaemonWindowProcesses` | {'int': 2077} |
| `execDaemonWindowPssKb` | {'int': 2077} |
| `exitWatchPssKb` | {'int': 2077} |
| `kind` | {'str': 2077} |
| `memoryTuning` | {'bool': 2077} |
| `memoryWatchPssKb` | {'int': 2077} |
| `picomPssKb` | {'int': 2077} |
| `playwrightServerPssKb` | {'int': 2077} |
| `playwrightWorkerPssKb` | {'int': 2077} |
| `sandHostPssKb` | {'int': 2077} |
| `sessionSyncPssKb` | {'int': 2077} |
| `storeFusePssKb` | {'int': 2077} |
| `supervisorPssKb` | {'int': 2077} |
| `systemdJournaldPssKb` | {'int': 2077} |
| `systemdOtherPssKb` | {'int': 2077} |
| `trustAnchorsPssKb` | {'int': 2077} |
| `uaGovernorPssKb` | {'int': 2077} |
| `unrecognizedNodeProcesses` | {'int': 2077} |
| `unrecognizedNodePssKb` | {'int': 2077} |
| `unrecognizedOtherPssKb` | {'int': 2077} |
| `webBotAuthPssKb` | {'int': 2077} |
| `websockifyPssKb` | {'int': 2077} |
| `windowRouterPssKb` | {'int': 2077} |
| `x11vncPssKb` | {'int': 2077} |
| `xfcePanelPssKb` | {'int': 2077} |
| `xfwm4PssKb` | {'int': 2077} |
| `xvfbPssKb` | {'int': 2077} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 408} |
| `kind` | {'str': 408} |
| `source` | {'str': 408} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2077 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
