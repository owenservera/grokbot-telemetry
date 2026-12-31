# sandbox_telemetry_parse — 2026-12-31 15:45:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4869158 lines=6933
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3142 |
| `process_role_sample` | 3142 |
| `store_fuse_start` | 637 |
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
| `chromeBrowserPssKb` | {'int': 3142} |
| `chromeGpuPssKb` | {'int': 3142} |
| `chromeOtherPssKb` | {'int': 3142} |
| `chromeProcesses` | {'int': 3142} |
| `chromeProfiles` | {'int': 3142} |
| `chromeRendererMaxPssKb` | {'int': 3142} |
| `chromeRendererPssKb` | {'int': 3142} |
| `chromeRenderers` | {'int': 3142} |
| `chromeTabs` | {'int': 3142} |
| `chromeTabsProbedProfiles` | {'int': 3142} |
| `chromeUtilityPssKb` | {'int': 3142} |
| `desktopPssKb` | {'int': 3142} |
| `hostPssKb` | {'int': 3142} |
| `initMode` | {'str': 3142} |
| `kind` | {'str': 3142} |
| `memAvailableKb` | {'int': 3142} |
| `memTotalKb` | {'int': 3142} |
| `memoryTuning` | {'bool': 3142} |
| `otherPssKb` | {'int': 3142} |
| `processes` | {'int': 3142} |
| `pssFallbackProcesses` | {'int': 3142} |
| `pssShmemKb` | {'int': 3142} |
| `shmemKb` | {'int': 3142} |
| `systemdProcesses` | {'int': 3142} |
| `systemdPssKb` | {'int': 3142} |
| `tmpfsDevShmKb` | {'int': 3142} |
| `tmpfsOtherKb` | {'int': 3142} |
| `tmpfsRunKb` | {'int': 3142} |
| `tmpfsRunUserKb` | {'int': 3142} |
| `tmpfsTailnetKb` | {'int': 3142} |
| `tmpfsTotalUsedKb` | {'int': 3142} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3142} |
| `boundedLogPssKb` | {'int': 3142} |
| `boxNodeOtherPssKb` | {'int': 3142} |
| `boxSystemPssKb` | {'int': 3142} |
| `cookiePersistPssKb` | {'int': 3142} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3142} |
| `desktopOtherPssKb` | {'int': 3142} |
| `egressTunnelPssKb` | {'int': 3142} |
| `execDaemonPrimaryPssKb` | {'int': 3142} |
| `execDaemonWindowProcesses` | {'int': 3142} |
| `execDaemonWindowPssKb` | {'int': 3142} |
| `exitWatchPssKb` | {'int': 3142} |
| `kind` | {'str': 3142} |
| `memoryTuning` | {'bool': 3142} |
| `memoryWatchPssKb` | {'int': 3142} |
| `picomPssKb` | {'int': 3142} |
| `playwrightServerPssKb` | {'int': 3142} |
| `playwrightWorkerPssKb` | {'int': 3142} |
| `sandHostPssKb` | {'int': 3142} |
| `sessionSyncPssKb` | {'int': 3142} |
| `storeFusePssKb` | {'int': 3142} |
| `supervisorPssKb` | {'int': 3142} |
| `systemdJournaldPssKb` | {'int': 3142} |
| `systemdOtherPssKb` | {'int': 3142} |
| `trustAnchorsPssKb` | {'int': 3142} |
| `uaGovernorPssKb` | {'int': 3142} |
| `unrecognizedNodeProcesses` | {'int': 3142} |
| `unrecognizedNodePssKb` | {'int': 3142} |
| `unrecognizedOtherPssKb` | {'int': 3142} |
| `webBotAuthPssKb` | {'int': 3142} |
| `websockifyPssKb` | {'int': 3142} |
| `windowRouterPssKb` | {'int': 3142} |
| `x11vncPssKb` | {'int': 3142} |
| `xfcePanelPssKb` | {'int': 3142} |
| `xfwm4PssKb` | {'int': 3142} |
| `xvfbPssKb` | {'int': 3142} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 637} |
| `kind` | {'str': 637} |
| `source` | {'str': 637} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3142 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
