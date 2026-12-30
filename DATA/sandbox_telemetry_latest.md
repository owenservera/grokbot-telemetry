# sandbox_telemetry_parse — 2026-12-30 15:11:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3268696 lines=4640
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2110 |
| `process_role_sample` | 2110 |
| `store_fuse_start` | 412 |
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
| `chromeBrowserPssKb` | {'int': 2110} |
| `chromeGpuPssKb` | {'int': 2110} |
| `chromeOtherPssKb` | {'int': 2110} |
| `chromeProcesses` | {'int': 2110} |
| `chromeProfiles` | {'int': 2110} |
| `chromeRendererMaxPssKb` | {'int': 2110} |
| `chromeRendererPssKb` | {'int': 2110} |
| `chromeRenderers` | {'int': 2110} |
| `chromeTabs` | {'int': 2110} |
| `chromeTabsProbedProfiles` | {'int': 2110} |
| `chromeUtilityPssKb` | {'int': 2110} |
| `desktopPssKb` | {'int': 2110} |
| `hostPssKb` | {'int': 2110} |
| `initMode` | {'str': 2110} |
| `kind` | {'str': 2110} |
| `memAvailableKb` | {'int': 2110} |
| `memTotalKb` | {'int': 2110} |
| `memoryTuning` | {'bool': 2110} |
| `otherPssKb` | {'int': 2110} |
| `processes` | {'int': 2110} |
| `pssFallbackProcesses` | {'int': 2110} |
| `pssShmemKb` | {'int': 2110} |
| `shmemKb` | {'int': 2110} |
| `systemdProcesses` | {'int': 2110} |
| `systemdPssKb` | {'int': 2110} |
| `tmpfsDevShmKb` | {'int': 2110} |
| `tmpfsOtherKb` | {'int': 2110} |
| `tmpfsRunKb` | {'int': 2110} |
| `tmpfsRunUserKb` | {'int': 2110} |
| `tmpfsTailnetKb` | {'int': 2110} |
| `tmpfsTotalUsedKb` | {'int': 2110} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2110} |
| `boundedLogPssKb` | {'int': 2110} |
| `boxNodeOtherPssKb` | {'int': 2110} |
| `boxSystemPssKb` | {'int': 2110} |
| `cookiePersistPssKb` | {'int': 2110} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2110} |
| `desktopOtherPssKb` | {'int': 2110} |
| `egressTunnelPssKb` | {'int': 2110} |
| `execDaemonPrimaryPssKb` | {'int': 2110} |
| `execDaemonWindowProcesses` | {'int': 2110} |
| `execDaemonWindowPssKb` | {'int': 2110} |
| `exitWatchPssKb` | {'int': 2110} |
| `kind` | {'str': 2110} |
| `memoryTuning` | {'bool': 2110} |
| `memoryWatchPssKb` | {'int': 2110} |
| `picomPssKb` | {'int': 2110} |
| `playwrightServerPssKb` | {'int': 2110} |
| `playwrightWorkerPssKb` | {'int': 2110} |
| `sandHostPssKb` | {'int': 2110} |
| `sessionSyncPssKb` | {'int': 2110} |
| `storeFusePssKb` | {'int': 2110} |
| `supervisorPssKb` | {'int': 2110} |
| `systemdJournaldPssKb` | {'int': 2110} |
| `systemdOtherPssKb` | {'int': 2110} |
| `trustAnchorsPssKb` | {'int': 2110} |
| `uaGovernorPssKb` | {'int': 2110} |
| `unrecognizedNodeProcesses` | {'int': 2110} |
| `unrecognizedNodePssKb` | {'int': 2110} |
| `unrecognizedOtherPssKb` | {'int': 2110} |
| `webBotAuthPssKb` | {'int': 2110} |
| `websockifyPssKb` | {'int': 2110} |
| `windowRouterPssKb` | {'int': 2110} |
| `x11vncPssKb` | {'int': 2110} |
| `xfcePanelPssKb` | {'int': 2110} |
| `xfwm4PssKb` | {'int': 2110} |
| `xvfbPssKb` | {'int': 2110} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 412} |
| `kind` | {'str': 412} |
| `source` | {'str': 412} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2110 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
