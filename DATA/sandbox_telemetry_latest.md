# sandbox_telemetry_parse — 2026-12-30 13:50:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3183379 lines=4518
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2055 |
| `process_role_sample` | 2055 |
| `store_fuse_start` | 400 |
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
| `chromeBrowserPssKb` | {'int': 2055} |
| `chromeGpuPssKb` | {'int': 2055} |
| `chromeOtherPssKb` | {'int': 2055} |
| `chromeProcesses` | {'int': 2055} |
| `chromeProfiles` | {'int': 2055} |
| `chromeRendererMaxPssKb` | {'int': 2055} |
| `chromeRendererPssKb` | {'int': 2055} |
| `chromeRenderers` | {'int': 2055} |
| `chromeTabs` | {'int': 2055} |
| `chromeTabsProbedProfiles` | {'int': 2055} |
| `chromeUtilityPssKb` | {'int': 2055} |
| `desktopPssKb` | {'int': 2055} |
| `hostPssKb` | {'int': 2055} |
| `initMode` | {'str': 2055} |
| `kind` | {'str': 2055} |
| `memAvailableKb` | {'int': 2055} |
| `memTotalKb` | {'int': 2055} |
| `memoryTuning` | {'bool': 2055} |
| `otherPssKb` | {'int': 2055} |
| `processes` | {'int': 2055} |
| `pssFallbackProcesses` | {'int': 2055} |
| `pssShmemKb` | {'int': 2055} |
| `shmemKb` | {'int': 2055} |
| `systemdProcesses` | {'int': 2055} |
| `systemdPssKb` | {'int': 2055} |
| `tmpfsDevShmKb` | {'int': 2055} |
| `tmpfsOtherKb` | {'int': 2055} |
| `tmpfsRunKb` | {'int': 2055} |
| `tmpfsRunUserKb` | {'int': 2055} |
| `tmpfsTailnetKb` | {'int': 2055} |
| `tmpfsTotalUsedKb` | {'int': 2055} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2055} |
| `boundedLogPssKb` | {'int': 2055} |
| `boxNodeOtherPssKb` | {'int': 2055} |
| `boxSystemPssKb` | {'int': 2055} |
| `cookiePersistPssKb` | {'int': 2055} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2055} |
| `desktopOtherPssKb` | {'int': 2055} |
| `egressTunnelPssKb` | {'int': 2055} |
| `execDaemonPrimaryPssKb` | {'int': 2055} |
| `execDaemonWindowProcesses` | {'int': 2055} |
| `execDaemonWindowPssKb` | {'int': 2055} |
| `exitWatchPssKb` | {'int': 2055} |
| `kind` | {'str': 2055} |
| `memoryTuning` | {'bool': 2055} |
| `memoryWatchPssKb` | {'int': 2055} |
| `picomPssKb` | {'int': 2055} |
| `playwrightServerPssKb` | {'int': 2055} |
| `playwrightWorkerPssKb` | {'int': 2055} |
| `sandHostPssKb` | {'int': 2055} |
| `sessionSyncPssKb` | {'int': 2055} |
| `storeFusePssKb` | {'int': 2055} |
| `supervisorPssKb` | {'int': 2055} |
| `systemdJournaldPssKb` | {'int': 2055} |
| `systemdOtherPssKb` | {'int': 2055} |
| `trustAnchorsPssKb` | {'int': 2055} |
| `uaGovernorPssKb` | {'int': 2055} |
| `unrecognizedNodeProcesses` | {'int': 2055} |
| `unrecognizedNodePssKb` | {'int': 2055} |
| `unrecognizedOtherPssKb` | {'int': 2055} |
| `webBotAuthPssKb` | {'int': 2055} |
| `websockifyPssKb` | {'int': 2055} |
| `windowRouterPssKb` | {'int': 2055} |
| `x11vncPssKb` | {'int': 2055} |
| `xfcePanelPssKb` | {'int': 2055} |
| `xfwm4PssKb` | {'int': 2055} |
| `xvfbPssKb` | {'int': 2055} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 400} |
| `kind` | {'str': 400} |
| `source` | {'str': 400} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2055 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
