# sandbox_telemetry_parse — 2026-12-29 05:51:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1053035 lines=1506
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 679 |
| `process_role_sample` | 679 |
| `store_fuse_start` | 140 |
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
| `chromeBrowserPssKb` | {'int': 679} |
| `chromeGpuPssKb` | {'int': 679} |
| `chromeOtherPssKb` | {'int': 679} |
| `chromeProcesses` | {'int': 679} |
| `chromeProfiles` | {'int': 679} |
| `chromeRendererMaxPssKb` | {'int': 679} |
| `chromeRendererPssKb` | {'int': 679} |
| `chromeRenderers` | {'int': 679} |
| `chromeTabs` | {'int': 679} |
| `chromeTabsProbedProfiles` | {'int': 679} |
| `chromeUtilityPssKb` | {'int': 679} |
| `desktopPssKb` | {'int': 679} |
| `hostPssKb` | {'int': 679} |
| `initMode` | {'str': 679} |
| `kind` | {'str': 679} |
| `memAvailableKb` | {'int': 679} |
| `memTotalKb` | {'int': 679} |
| `memoryTuning` | {'bool': 679} |
| `otherPssKb` | {'int': 679} |
| `processes` | {'int': 679} |
| `pssFallbackProcesses` | {'int': 679} |
| `pssShmemKb` | {'int': 679} |
| `shmemKb` | {'int': 679} |
| `systemdProcesses` | {'int': 679} |
| `systemdPssKb` | {'int': 679} |
| `tmpfsDevShmKb` | {'int': 679} |
| `tmpfsOtherKb` | {'int': 679} |
| `tmpfsRunKb` | {'int': 679} |
| `tmpfsRunUserKb` | {'int': 679} |
| `tmpfsTailnetKb` | {'int': 679} |
| `tmpfsTotalUsedKb` | {'int': 679} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 679} |
| `boundedLogPssKb` | {'int': 679} |
| `boxNodeOtherPssKb` | {'int': 679} |
| `boxSystemPssKb` | {'int': 679} |
| `cookiePersistPssKb` | {'int': 679} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 679} |
| `desktopOtherPssKb` | {'int': 679} |
| `egressTunnelPssKb` | {'int': 679} |
| `execDaemonPrimaryPssKb` | {'int': 679} |
| `execDaemonWindowProcesses` | {'int': 679} |
| `execDaemonWindowPssKb` | {'int': 679} |
| `exitWatchPssKb` | {'int': 679} |
| `kind` | {'str': 679} |
| `memoryTuning` | {'bool': 679} |
| `memoryWatchPssKb` | {'int': 679} |
| `picomPssKb` | {'int': 679} |
| `playwrightServerPssKb` | {'int': 679} |
| `playwrightWorkerPssKb` | {'int': 679} |
| `sandHostPssKb` | {'int': 679} |
| `sessionSyncPssKb` | {'int': 679} |
| `storeFusePssKb` | {'int': 679} |
| `supervisorPssKb` | {'int': 679} |
| `systemdJournaldPssKb` | {'int': 679} |
| `systemdOtherPssKb` | {'int': 679} |
| `trustAnchorsPssKb` | {'int': 679} |
| `uaGovernorPssKb` | {'int': 679} |
| `unrecognizedNodeProcesses` | {'int': 679} |
| `unrecognizedNodePssKb` | {'int': 679} |
| `unrecognizedOtherPssKb` | {'int': 679} |
| `webBotAuthPssKb` | {'int': 679} |
| `websockifyPssKb` | {'int': 679} |
| `windowRouterPssKb` | {'int': 679} |
| `x11vncPssKb` | {'int': 679} |
| `xfcePanelPssKb` | {'int': 679} |
| `xfwm4PssKb` | {'int': 679} |
| `xvfbPssKb` | {'int': 679} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 140} |
| `kind` | {'str': 140} |
| `source` | {'str': 140} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=679 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
