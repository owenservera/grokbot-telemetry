# sandbox_telemetry_parse — 2026-12-31 07:48:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4341976 lines=6179
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2802 |
| `process_role_sample` | 2802 |
| `store_fuse_start` | 563 |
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
| `chromeBrowserPssKb` | {'int': 2802} |
| `chromeGpuPssKb` | {'int': 2802} |
| `chromeOtherPssKb` | {'int': 2802} |
| `chromeProcesses` | {'int': 2802} |
| `chromeProfiles` | {'int': 2802} |
| `chromeRendererMaxPssKb` | {'int': 2802} |
| `chromeRendererPssKb` | {'int': 2802} |
| `chromeRenderers` | {'int': 2802} |
| `chromeTabs` | {'int': 2802} |
| `chromeTabsProbedProfiles` | {'int': 2802} |
| `chromeUtilityPssKb` | {'int': 2802} |
| `desktopPssKb` | {'int': 2802} |
| `hostPssKb` | {'int': 2802} |
| `initMode` | {'str': 2802} |
| `kind` | {'str': 2802} |
| `memAvailableKb` | {'int': 2802} |
| `memTotalKb` | {'int': 2802} |
| `memoryTuning` | {'bool': 2802} |
| `otherPssKb` | {'int': 2802} |
| `processes` | {'int': 2802} |
| `pssFallbackProcesses` | {'int': 2802} |
| `pssShmemKb` | {'int': 2802} |
| `shmemKb` | {'int': 2802} |
| `systemdProcesses` | {'int': 2802} |
| `systemdPssKb` | {'int': 2802} |
| `tmpfsDevShmKb` | {'int': 2802} |
| `tmpfsOtherKb` | {'int': 2802} |
| `tmpfsRunKb` | {'int': 2802} |
| `tmpfsRunUserKb` | {'int': 2802} |
| `tmpfsTailnetKb` | {'int': 2802} |
| `tmpfsTotalUsedKb` | {'int': 2802} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2802} |
| `boundedLogPssKb` | {'int': 2802} |
| `boxNodeOtherPssKb` | {'int': 2802} |
| `boxSystemPssKb` | {'int': 2802} |
| `cookiePersistPssKb` | {'int': 2802} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2802} |
| `desktopOtherPssKb` | {'int': 2802} |
| `egressTunnelPssKb` | {'int': 2802} |
| `execDaemonPrimaryPssKb` | {'int': 2802} |
| `execDaemonWindowProcesses` | {'int': 2802} |
| `execDaemonWindowPssKb` | {'int': 2802} |
| `exitWatchPssKb` | {'int': 2802} |
| `kind` | {'str': 2802} |
| `memoryTuning` | {'bool': 2802} |
| `memoryWatchPssKb` | {'int': 2802} |
| `picomPssKb` | {'int': 2802} |
| `playwrightServerPssKb` | {'int': 2802} |
| `playwrightWorkerPssKb` | {'int': 2802} |
| `sandHostPssKb` | {'int': 2802} |
| `sessionSyncPssKb` | {'int': 2802} |
| `storeFusePssKb` | {'int': 2802} |
| `supervisorPssKb` | {'int': 2802} |
| `systemdJournaldPssKb` | {'int': 2802} |
| `systemdOtherPssKb` | {'int': 2802} |
| `trustAnchorsPssKb` | {'int': 2802} |
| `uaGovernorPssKb` | {'int': 2802} |
| `unrecognizedNodeProcesses` | {'int': 2802} |
| `unrecognizedNodePssKb` | {'int': 2802} |
| `unrecognizedOtherPssKb` | {'int': 2802} |
| `webBotAuthPssKb` | {'int': 2802} |
| `websockifyPssKb` | {'int': 2802} |
| `windowRouterPssKb` | {'int': 2802} |
| `x11vncPssKb` | {'int': 2802} |
| `xfcePanelPssKb` | {'int': 2802} |
| `xfwm4PssKb` | {'int': 2802} |
| `xvfbPssKb` | {'int': 2802} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 563} |
| `kind` | {'str': 563} |
| `source` | {'str': 563} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2802 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
