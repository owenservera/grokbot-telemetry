# sandbox_telemetry_parse — 2026-12-29 09:47:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1314228 lines=1870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 848 |
| `process_role_sample` | 848 |
| `store_fuse_start` | 166 |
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
| `chromeBrowserPssKb` | {'int': 848} |
| `chromeGpuPssKb` | {'int': 848} |
| `chromeOtherPssKb` | {'int': 848} |
| `chromeProcesses` | {'int': 848} |
| `chromeProfiles` | {'int': 848} |
| `chromeRendererMaxPssKb` | {'int': 848} |
| `chromeRendererPssKb` | {'int': 848} |
| `chromeRenderers` | {'int': 848} |
| `chromeTabs` | {'int': 848} |
| `chromeTabsProbedProfiles` | {'int': 848} |
| `chromeUtilityPssKb` | {'int': 848} |
| `desktopPssKb` | {'int': 848} |
| `hostPssKb` | {'int': 848} |
| `initMode` | {'str': 848} |
| `kind` | {'str': 848} |
| `memAvailableKb` | {'int': 848} |
| `memTotalKb` | {'int': 848} |
| `memoryTuning` | {'bool': 848} |
| `otherPssKb` | {'int': 848} |
| `processes` | {'int': 848} |
| `pssFallbackProcesses` | {'int': 848} |
| `pssShmemKb` | {'int': 848} |
| `shmemKb` | {'int': 848} |
| `systemdProcesses` | {'int': 848} |
| `systemdPssKb` | {'int': 848} |
| `tmpfsDevShmKb` | {'int': 848} |
| `tmpfsOtherKb` | {'int': 848} |
| `tmpfsRunKb` | {'int': 848} |
| `tmpfsRunUserKb` | {'int': 848} |
| `tmpfsTailnetKb` | {'int': 848} |
| `tmpfsTotalUsedKb` | {'int': 848} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 848} |
| `boundedLogPssKb` | {'int': 848} |
| `boxNodeOtherPssKb` | {'int': 848} |
| `boxSystemPssKb` | {'int': 848} |
| `cookiePersistPssKb` | {'int': 848} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 848} |
| `desktopOtherPssKb` | {'int': 848} |
| `egressTunnelPssKb` | {'int': 848} |
| `execDaemonPrimaryPssKb` | {'int': 848} |
| `execDaemonWindowProcesses` | {'int': 848} |
| `execDaemonWindowPssKb` | {'int': 848} |
| `exitWatchPssKb` | {'int': 848} |
| `kind` | {'str': 848} |
| `memoryTuning` | {'bool': 848} |
| `memoryWatchPssKb` | {'int': 848} |
| `picomPssKb` | {'int': 848} |
| `playwrightServerPssKb` | {'int': 848} |
| `playwrightWorkerPssKb` | {'int': 848} |
| `sandHostPssKb` | {'int': 848} |
| `sessionSyncPssKb` | {'int': 848} |
| `storeFusePssKb` | {'int': 848} |
| `supervisorPssKb` | {'int': 848} |
| `systemdJournaldPssKb` | {'int': 848} |
| `systemdOtherPssKb` | {'int': 848} |
| `trustAnchorsPssKb` | {'int': 848} |
| `uaGovernorPssKb` | {'int': 848} |
| `unrecognizedNodeProcesses` | {'int': 848} |
| `unrecognizedNodePssKb` | {'int': 848} |
| `unrecognizedOtherPssKb` | {'int': 848} |
| `webBotAuthPssKb` | {'int': 848} |
| `websockifyPssKb` | {'int': 848} |
| `windowRouterPssKb` | {'int': 848} |
| `x11vncPssKb` | {'int': 848} |
| `xfcePanelPssKb` | {'int': 848} |
| `xfwm4PssKb` | {'int': 848} |
| `xvfbPssKb` | {'int': 848} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 166} |
| `kind` | {'str': 166} |
| `source` | {'str': 166} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=848 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
