# sandbox_telemetry_parse — 2026-12-30 11:13:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3000647 lines=4260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1937 |
| `process_role_sample` | 1937 |
| `store_fuse_start` | 378 |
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
| `chromeBrowserPssKb` | {'int': 1937} |
| `chromeGpuPssKb` | {'int': 1937} |
| `chromeOtherPssKb` | {'int': 1937} |
| `chromeProcesses` | {'int': 1937} |
| `chromeProfiles` | {'int': 1937} |
| `chromeRendererMaxPssKb` | {'int': 1937} |
| `chromeRendererPssKb` | {'int': 1937} |
| `chromeRenderers` | {'int': 1937} |
| `chromeTabs` | {'int': 1937} |
| `chromeTabsProbedProfiles` | {'int': 1937} |
| `chromeUtilityPssKb` | {'int': 1937} |
| `desktopPssKb` | {'int': 1937} |
| `hostPssKb` | {'int': 1937} |
| `initMode` | {'str': 1937} |
| `kind` | {'str': 1937} |
| `memAvailableKb` | {'int': 1937} |
| `memTotalKb` | {'int': 1937} |
| `memoryTuning` | {'bool': 1937} |
| `otherPssKb` | {'int': 1937} |
| `processes` | {'int': 1937} |
| `pssFallbackProcesses` | {'int': 1937} |
| `pssShmemKb` | {'int': 1937} |
| `shmemKb` | {'int': 1937} |
| `systemdProcesses` | {'int': 1937} |
| `systemdPssKb` | {'int': 1937} |
| `tmpfsDevShmKb` | {'int': 1937} |
| `tmpfsOtherKb` | {'int': 1937} |
| `tmpfsRunKb` | {'int': 1937} |
| `tmpfsRunUserKb` | {'int': 1937} |
| `tmpfsTailnetKb` | {'int': 1937} |
| `tmpfsTotalUsedKb` | {'int': 1937} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1937} |
| `boundedLogPssKb` | {'int': 1937} |
| `boxNodeOtherPssKb` | {'int': 1937} |
| `boxSystemPssKb` | {'int': 1937} |
| `cookiePersistPssKb` | {'int': 1937} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1937} |
| `desktopOtherPssKb` | {'int': 1937} |
| `egressTunnelPssKb` | {'int': 1937} |
| `execDaemonPrimaryPssKb` | {'int': 1937} |
| `execDaemonWindowProcesses` | {'int': 1937} |
| `execDaemonWindowPssKb` | {'int': 1937} |
| `exitWatchPssKb` | {'int': 1937} |
| `kind` | {'str': 1937} |
| `memoryTuning` | {'bool': 1937} |
| `memoryWatchPssKb` | {'int': 1937} |
| `picomPssKb` | {'int': 1937} |
| `playwrightServerPssKb` | {'int': 1937} |
| `playwrightWorkerPssKb` | {'int': 1937} |
| `sandHostPssKb` | {'int': 1937} |
| `sessionSyncPssKb` | {'int': 1937} |
| `storeFusePssKb` | {'int': 1937} |
| `supervisorPssKb` | {'int': 1937} |
| `systemdJournaldPssKb` | {'int': 1937} |
| `systemdOtherPssKb` | {'int': 1937} |
| `trustAnchorsPssKb` | {'int': 1937} |
| `uaGovernorPssKb` | {'int': 1937} |
| `unrecognizedNodeProcesses` | {'int': 1937} |
| `unrecognizedNodePssKb` | {'int': 1937} |
| `unrecognizedOtherPssKb` | {'int': 1937} |
| `webBotAuthPssKb` | {'int': 1937} |
| `websockifyPssKb` | {'int': 1937} |
| `windowRouterPssKb` | {'int': 1937} |
| `x11vncPssKb` | {'int': 1937} |
| `xfcePanelPssKb` | {'int': 1937} |
| `xfwm4PssKb` | {'int': 1937} |
| `xvfbPssKb` | {'int': 1937} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 378} |
| `kind` | {'str': 378} |
| `source` | {'str': 378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1937 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
