# sandbox_telemetry_parse — 2026-12-31 03:23:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4059882 lines=5777
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2620 |
| `process_role_sample` | 2620 |
| `store_fuse_start` | 525 |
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
| `chromeBrowserPssKb` | {'int': 2620} |
| `chromeGpuPssKb` | {'int': 2620} |
| `chromeOtherPssKb` | {'int': 2620} |
| `chromeProcesses` | {'int': 2620} |
| `chromeProfiles` | {'int': 2620} |
| `chromeRendererMaxPssKb` | {'int': 2620} |
| `chromeRendererPssKb` | {'int': 2620} |
| `chromeRenderers` | {'int': 2620} |
| `chromeTabs` | {'int': 2620} |
| `chromeTabsProbedProfiles` | {'int': 2620} |
| `chromeUtilityPssKb` | {'int': 2620} |
| `desktopPssKb` | {'int': 2620} |
| `hostPssKb` | {'int': 2620} |
| `initMode` | {'str': 2620} |
| `kind` | {'str': 2620} |
| `memAvailableKb` | {'int': 2620} |
| `memTotalKb` | {'int': 2620} |
| `memoryTuning` | {'bool': 2620} |
| `otherPssKb` | {'int': 2620} |
| `processes` | {'int': 2620} |
| `pssFallbackProcesses` | {'int': 2620} |
| `pssShmemKb` | {'int': 2620} |
| `shmemKb` | {'int': 2620} |
| `systemdProcesses` | {'int': 2620} |
| `systemdPssKb` | {'int': 2620} |
| `tmpfsDevShmKb` | {'int': 2620} |
| `tmpfsOtherKb` | {'int': 2620} |
| `tmpfsRunKb` | {'int': 2620} |
| `tmpfsRunUserKb` | {'int': 2620} |
| `tmpfsTailnetKb` | {'int': 2620} |
| `tmpfsTotalUsedKb` | {'int': 2620} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2620} |
| `boundedLogPssKb` | {'int': 2620} |
| `boxNodeOtherPssKb` | {'int': 2620} |
| `boxSystemPssKb` | {'int': 2620} |
| `cookiePersistPssKb` | {'int': 2620} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2620} |
| `desktopOtherPssKb` | {'int': 2620} |
| `egressTunnelPssKb` | {'int': 2620} |
| `execDaemonPrimaryPssKb` | {'int': 2620} |
| `execDaemonWindowProcesses` | {'int': 2620} |
| `execDaemonWindowPssKb` | {'int': 2620} |
| `exitWatchPssKb` | {'int': 2620} |
| `kind` | {'str': 2620} |
| `memoryTuning` | {'bool': 2620} |
| `memoryWatchPssKb` | {'int': 2620} |
| `picomPssKb` | {'int': 2620} |
| `playwrightServerPssKb` | {'int': 2620} |
| `playwrightWorkerPssKb` | {'int': 2620} |
| `sandHostPssKb` | {'int': 2620} |
| `sessionSyncPssKb` | {'int': 2620} |
| `storeFusePssKb` | {'int': 2620} |
| `supervisorPssKb` | {'int': 2620} |
| `systemdJournaldPssKb` | {'int': 2620} |
| `systemdOtherPssKb` | {'int': 2620} |
| `trustAnchorsPssKb` | {'int': 2620} |
| `uaGovernorPssKb` | {'int': 2620} |
| `unrecognizedNodeProcesses` | {'int': 2620} |
| `unrecognizedNodePssKb` | {'int': 2620} |
| `unrecognizedOtherPssKb` | {'int': 2620} |
| `webBotAuthPssKb` | {'int': 2620} |
| `websockifyPssKb` | {'int': 2620} |
| `windowRouterPssKb` | {'int': 2620} |
| `x11vncPssKb` | {'int': 2620} |
| `xfcePanelPssKb` | {'int': 2620} |
| `xfwm4PssKb` | {'int': 2620} |
| `xvfbPssKb` | {'int': 2620} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 525} |
| `kind` | {'str': 525} |
| `source` | {'str': 525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2620 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
