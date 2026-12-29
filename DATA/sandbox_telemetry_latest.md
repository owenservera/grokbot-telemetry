# sandbox_telemetry_parse — 2026-12-29 11:49:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1452354 lines=2070
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 937 |
| `process_role_sample` | 937 |
| `store_fuse_start` | 188 |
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
| `chromeBrowserPssKb` | {'int': 937} |
| `chromeGpuPssKb` | {'int': 937} |
| `chromeOtherPssKb` | {'int': 937} |
| `chromeProcesses` | {'int': 937} |
| `chromeProfiles` | {'int': 937} |
| `chromeRendererMaxPssKb` | {'int': 937} |
| `chromeRendererPssKb` | {'int': 937} |
| `chromeRenderers` | {'int': 937} |
| `chromeTabs` | {'int': 937} |
| `chromeTabsProbedProfiles` | {'int': 937} |
| `chromeUtilityPssKb` | {'int': 937} |
| `desktopPssKb` | {'int': 937} |
| `hostPssKb` | {'int': 937} |
| `initMode` | {'str': 937} |
| `kind` | {'str': 937} |
| `memAvailableKb` | {'int': 937} |
| `memTotalKb` | {'int': 937} |
| `memoryTuning` | {'bool': 937} |
| `otherPssKb` | {'int': 937} |
| `processes` | {'int': 937} |
| `pssFallbackProcesses` | {'int': 937} |
| `pssShmemKb` | {'int': 937} |
| `shmemKb` | {'int': 937} |
| `systemdProcesses` | {'int': 937} |
| `systemdPssKb` | {'int': 937} |
| `tmpfsDevShmKb` | {'int': 937} |
| `tmpfsOtherKb` | {'int': 937} |
| `tmpfsRunKb` | {'int': 937} |
| `tmpfsRunUserKb` | {'int': 937} |
| `tmpfsTailnetKb` | {'int': 937} |
| `tmpfsTotalUsedKb` | {'int': 937} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 937} |
| `boundedLogPssKb` | {'int': 937} |
| `boxNodeOtherPssKb` | {'int': 937} |
| `boxSystemPssKb` | {'int': 937} |
| `cookiePersistPssKb` | {'int': 937} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 937} |
| `desktopOtherPssKb` | {'int': 937} |
| `egressTunnelPssKb` | {'int': 937} |
| `execDaemonPrimaryPssKb` | {'int': 937} |
| `execDaemonWindowProcesses` | {'int': 937} |
| `execDaemonWindowPssKb` | {'int': 937} |
| `exitWatchPssKb` | {'int': 937} |
| `kind` | {'str': 937} |
| `memoryTuning` | {'bool': 937} |
| `memoryWatchPssKb` | {'int': 937} |
| `picomPssKb` | {'int': 937} |
| `playwrightServerPssKb` | {'int': 937} |
| `playwrightWorkerPssKb` | {'int': 937} |
| `sandHostPssKb` | {'int': 937} |
| `sessionSyncPssKb` | {'int': 937} |
| `storeFusePssKb` | {'int': 937} |
| `supervisorPssKb` | {'int': 937} |
| `systemdJournaldPssKb` | {'int': 937} |
| `systemdOtherPssKb` | {'int': 937} |
| `trustAnchorsPssKb` | {'int': 937} |
| `uaGovernorPssKb` | {'int': 937} |
| `unrecognizedNodeProcesses` | {'int': 937} |
| `unrecognizedNodePssKb` | {'int': 937} |
| `unrecognizedOtherPssKb` | {'int': 937} |
| `webBotAuthPssKb` | {'int': 937} |
| `websockifyPssKb` | {'int': 937} |
| `windowRouterPssKb` | {'int': 937} |
| `x11vncPssKb` | {'int': 937} |
| `xfcePanelPssKb` | {'int': 937} |
| `xfwm4PssKb` | {'int': 937} |
| `xvfbPssKb` | {'int': 937} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 188} |
| `kind` | {'str': 188} |
| `source` | {'str': 188} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=937 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
