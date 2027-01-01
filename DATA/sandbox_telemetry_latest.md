# sandbox_telemetry_parse — 2027-01-01 20:01:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6662001 lines=9523
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4297 |
| `process_role_sample` | 4297 |
| `store_fuse_start` | 917 |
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
| `chromeBrowserPssKb` | {'int': 4297} |
| `chromeGpuPssKb` | {'int': 4297} |
| `chromeOtherPssKb` | {'int': 4297} |
| `chromeProcesses` | {'int': 4297} |
| `chromeProfiles` | {'int': 4297} |
| `chromeRendererMaxPssKb` | {'int': 4297} |
| `chromeRendererPssKb` | {'int': 4297} |
| `chromeRenderers` | {'int': 4297} |
| `chromeTabs` | {'int': 4297} |
| `chromeTabsProbedProfiles` | {'int': 4297} |
| `chromeUtilityPssKb` | {'int': 4297} |
| `desktopPssKb` | {'int': 4297} |
| `hostPssKb` | {'int': 4297} |
| `initMode` | {'str': 4297} |
| `kind` | {'str': 4297} |
| `memAvailableKb` | {'int': 4297} |
| `memTotalKb` | {'int': 4297} |
| `memoryTuning` | {'bool': 4297} |
| `otherPssKb` | {'int': 4297} |
| `processes` | {'int': 4297} |
| `pssFallbackProcesses` | {'int': 4297} |
| `pssShmemKb` | {'int': 4297} |
| `shmemKb` | {'int': 4297} |
| `systemdProcesses` | {'int': 4297} |
| `systemdPssKb` | {'int': 4297} |
| `tmpfsDevShmKb` | {'int': 4297} |
| `tmpfsOtherKb` | {'int': 4297} |
| `tmpfsRunKb` | {'int': 4297} |
| `tmpfsRunUserKb` | {'int': 4297} |
| `tmpfsTailnetKb` | {'int': 4297} |
| `tmpfsTotalUsedKb` | {'int': 4297} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4297} |
| `boundedLogPssKb` | {'int': 4297} |
| `boxNodeOtherPssKb` | {'int': 4297} |
| `boxSystemPssKb` | {'int': 4297} |
| `cookiePersistPssKb` | {'int': 4297} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4297} |
| `desktopOtherPssKb` | {'int': 4297} |
| `egressTunnelPssKb` | {'int': 4297} |
| `execDaemonPrimaryPssKb` | {'int': 4297} |
| `execDaemonWindowProcesses` | {'int': 4297} |
| `execDaemonWindowPssKb` | {'int': 4297} |
| `exitWatchPssKb` | {'int': 4297} |
| `kind` | {'str': 4297} |
| `memoryTuning` | {'bool': 4297} |
| `memoryWatchPssKb` | {'int': 4297} |
| `picomPssKb` | {'int': 4297} |
| `playwrightServerPssKb` | {'int': 4297} |
| `playwrightWorkerPssKb` | {'int': 4297} |
| `sandHostPssKb` | {'int': 4297} |
| `sessionSyncPssKb` | {'int': 4297} |
| `storeFusePssKb` | {'int': 4297} |
| `supervisorPssKb` | {'int': 4297} |
| `systemdJournaldPssKb` | {'int': 4297} |
| `systemdOtherPssKb` | {'int': 4297} |
| `trustAnchorsPssKb` | {'int': 4297} |
| `uaGovernorPssKb` | {'int': 4297} |
| `unrecognizedNodeProcesses` | {'int': 4297} |
| `unrecognizedNodePssKb` | {'int': 4297} |
| `unrecognizedOtherPssKb` | {'int': 4297} |
| `webBotAuthPssKb` | {'int': 4297} |
| `websockifyPssKb` | {'int': 4297} |
| `windowRouterPssKb` | {'int': 4297} |
| `x11vncPssKb` | {'int': 4297} |
| `xfcePanelPssKb` | {'int': 4297} |
| `xfwm4PssKb` | {'int': 4297} |
| `xvfbPssKb` | {'int': 4297} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 917} |
| `kind` | {'str': 917} |
| `source` | {'str': 917} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4297 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
