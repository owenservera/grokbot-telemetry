# sandbox_telemetry_parse — 2026-12-31 06:36:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4276669 lines=6083
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2760 |
| `process_role_sample` | 2760 |
| `store_fuse_start` | 551 |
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
| `chromeBrowserPssKb` | {'int': 2760} |
| `chromeGpuPssKb` | {'int': 2760} |
| `chromeOtherPssKb` | {'int': 2760} |
| `chromeProcesses` | {'int': 2760} |
| `chromeProfiles` | {'int': 2760} |
| `chromeRendererMaxPssKb` | {'int': 2760} |
| `chromeRendererPssKb` | {'int': 2760} |
| `chromeRenderers` | {'int': 2760} |
| `chromeTabs` | {'int': 2760} |
| `chromeTabsProbedProfiles` | {'int': 2760} |
| `chromeUtilityPssKb` | {'int': 2760} |
| `desktopPssKb` | {'int': 2760} |
| `hostPssKb` | {'int': 2760} |
| `initMode` | {'str': 2760} |
| `kind` | {'str': 2760} |
| `memAvailableKb` | {'int': 2760} |
| `memTotalKb` | {'int': 2760} |
| `memoryTuning` | {'bool': 2760} |
| `otherPssKb` | {'int': 2760} |
| `processes` | {'int': 2760} |
| `pssFallbackProcesses` | {'int': 2760} |
| `pssShmemKb` | {'int': 2760} |
| `shmemKb` | {'int': 2760} |
| `systemdProcesses` | {'int': 2760} |
| `systemdPssKb` | {'int': 2760} |
| `tmpfsDevShmKb` | {'int': 2760} |
| `tmpfsOtherKb` | {'int': 2760} |
| `tmpfsRunKb` | {'int': 2760} |
| `tmpfsRunUserKb` | {'int': 2760} |
| `tmpfsTailnetKb` | {'int': 2760} |
| `tmpfsTotalUsedKb` | {'int': 2760} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2760} |
| `boundedLogPssKb` | {'int': 2760} |
| `boxNodeOtherPssKb` | {'int': 2760} |
| `boxSystemPssKb` | {'int': 2760} |
| `cookiePersistPssKb` | {'int': 2760} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2760} |
| `desktopOtherPssKb` | {'int': 2760} |
| `egressTunnelPssKb` | {'int': 2760} |
| `execDaemonPrimaryPssKb` | {'int': 2760} |
| `execDaemonWindowProcesses` | {'int': 2760} |
| `execDaemonWindowPssKb` | {'int': 2760} |
| `exitWatchPssKb` | {'int': 2760} |
| `kind` | {'str': 2760} |
| `memoryTuning` | {'bool': 2760} |
| `memoryWatchPssKb` | {'int': 2760} |
| `picomPssKb` | {'int': 2760} |
| `playwrightServerPssKb` | {'int': 2760} |
| `playwrightWorkerPssKb` | {'int': 2760} |
| `sandHostPssKb` | {'int': 2760} |
| `sessionSyncPssKb` | {'int': 2760} |
| `storeFusePssKb` | {'int': 2760} |
| `supervisorPssKb` | {'int': 2760} |
| `systemdJournaldPssKb` | {'int': 2760} |
| `systemdOtherPssKb` | {'int': 2760} |
| `trustAnchorsPssKb` | {'int': 2760} |
| `uaGovernorPssKb` | {'int': 2760} |
| `unrecognizedNodeProcesses` | {'int': 2760} |
| `unrecognizedNodePssKb` | {'int': 2760} |
| `unrecognizedOtherPssKb` | {'int': 2760} |
| `webBotAuthPssKb` | {'int': 2760} |
| `websockifyPssKb` | {'int': 2760} |
| `windowRouterPssKb` | {'int': 2760} |
| `x11vncPssKb` | {'int': 2760} |
| `xfcePanelPssKb` | {'int': 2760} |
| `xfwm4PssKb` | {'int': 2760} |
| `xvfbPssKb` | {'int': 2760} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 551} |
| `kind` | {'str': 551} |
| `source` | {'str': 551} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2760 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
