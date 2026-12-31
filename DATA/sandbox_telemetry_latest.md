# sandbox_telemetry_parse — 2026-12-31 16:07:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4887854 lines=6961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3154 |
| `process_role_sample` | 3154 |
| `store_fuse_start` | 641 |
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
| `chromeBrowserPssKb` | {'int': 3154} |
| `chromeGpuPssKb` | {'int': 3154} |
| `chromeOtherPssKb` | {'int': 3154} |
| `chromeProcesses` | {'int': 3154} |
| `chromeProfiles` | {'int': 3154} |
| `chromeRendererMaxPssKb` | {'int': 3154} |
| `chromeRendererPssKb` | {'int': 3154} |
| `chromeRenderers` | {'int': 3154} |
| `chromeTabs` | {'int': 3154} |
| `chromeTabsProbedProfiles` | {'int': 3154} |
| `chromeUtilityPssKb` | {'int': 3154} |
| `desktopPssKb` | {'int': 3154} |
| `hostPssKb` | {'int': 3154} |
| `initMode` | {'str': 3154} |
| `kind` | {'str': 3154} |
| `memAvailableKb` | {'int': 3154} |
| `memTotalKb` | {'int': 3154} |
| `memoryTuning` | {'bool': 3154} |
| `otherPssKb` | {'int': 3154} |
| `processes` | {'int': 3154} |
| `pssFallbackProcesses` | {'int': 3154} |
| `pssShmemKb` | {'int': 3154} |
| `shmemKb` | {'int': 3154} |
| `systemdProcesses` | {'int': 3154} |
| `systemdPssKb` | {'int': 3154} |
| `tmpfsDevShmKb` | {'int': 3154} |
| `tmpfsOtherKb` | {'int': 3154} |
| `tmpfsRunKb` | {'int': 3154} |
| `tmpfsRunUserKb` | {'int': 3154} |
| `tmpfsTailnetKb` | {'int': 3154} |
| `tmpfsTotalUsedKb` | {'int': 3154} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3154} |
| `boundedLogPssKb` | {'int': 3154} |
| `boxNodeOtherPssKb` | {'int': 3154} |
| `boxSystemPssKb` | {'int': 3154} |
| `cookiePersistPssKb` | {'int': 3154} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3154} |
| `desktopOtherPssKb` | {'int': 3154} |
| `egressTunnelPssKb` | {'int': 3154} |
| `execDaemonPrimaryPssKb` | {'int': 3154} |
| `execDaemonWindowProcesses` | {'int': 3154} |
| `execDaemonWindowPssKb` | {'int': 3154} |
| `exitWatchPssKb` | {'int': 3154} |
| `kind` | {'str': 3154} |
| `memoryTuning` | {'bool': 3154} |
| `memoryWatchPssKb` | {'int': 3154} |
| `picomPssKb` | {'int': 3154} |
| `playwrightServerPssKb` | {'int': 3154} |
| `playwrightWorkerPssKb` | {'int': 3154} |
| `sandHostPssKb` | {'int': 3154} |
| `sessionSyncPssKb` | {'int': 3154} |
| `storeFusePssKb` | {'int': 3154} |
| `supervisorPssKb` | {'int': 3154} |
| `systemdJournaldPssKb` | {'int': 3154} |
| `systemdOtherPssKb` | {'int': 3154} |
| `trustAnchorsPssKb` | {'int': 3154} |
| `uaGovernorPssKb` | {'int': 3154} |
| `unrecognizedNodeProcesses` | {'int': 3154} |
| `unrecognizedNodePssKb` | {'int': 3154} |
| `unrecognizedOtherPssKb` | {'int': 3154} |
| `webBotAuthPssKb` | {'int': 3154} |
| `websockifyPssKb` | {'int': 3154} |
| `windowRouterPssKb` | {'int': 3154} |
| `x11vncPssKb` | {'int': 3154} |
| `xfcePanelPssKb` | {'int': 3154} |
| `xfwm4PssKb` | {'int': 3154} |
| `xvfbPssKb` | {'int': 3154} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 641} |
| `kind` | {'str': 641} |
| `source` | {'str': 641} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3154 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
