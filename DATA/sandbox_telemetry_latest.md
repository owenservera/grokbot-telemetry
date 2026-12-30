# sandbox_telemetry_parse — 2026-12-30 18:25:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3478068 lines=4941
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2245 |
| `process_role_sample` | 2245 |
| `store_fuse_start` | 443 |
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
| `chromeBrowserPssKb` | {'int': 2245} |
| `chromeGpuPssKb` | {'int': 2245} |
| `chromeOtherPssKb` | {'int': 2245} |
| `chromeProcesses` | {'int': 2245} |
| `chromeProfiles` | {'int': 2245} |
| `chromeRendererMaxPssKb` | {'int': 2245} |
| `chromeRendererPssKb` | {'int': 2245} |
| `chromeRenderers` | {'int': 2245} |
| `chromeTabs` | {'int': 2245} |
| `chromeTabsProbedProfiles` | {'int': 2245} |
| `chromeUtilityPssKb` | {'int': 2245} |
| `desktopPssKb` | {'int': 2245} |
| `hostPssKb` | {'int': 2245} |
| `initMode` | {'str': 2245} |
| `kind` | {'str': 2245} |
| `memAvailableKb` | {'int': 2245} |
| `memTotalKb` | {'int': 2245} |
| `memoryTuning` | {'bool': 2245} |
| `otherPssKb` | {'int': 2245} |
| `processes` | {'int': 2245} |
| `pssFallbackProcesses` | {'int': 2245} |
| `pssShmemKb` | {'int': 2245} |
| `shmemKb` | {'int': 2245} |
| `systemdProcesses` | {'int': 2245} |
| `systemdPssKb` | {'int': 2245} |
| `tmpfsDevShmKb` | {'int': 2245} |
| `tmpfsOtherKb` | {'int': 2245} |
| `tmpfsRunKb` | {'int': 2245} |
| `tmpfsRunUserKb` | {'int': 2245} |
| `tmpfsTailnetKb` | {'int': 2245} |
| `tmpfsTotalUsedKb` | {'int': 2245} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2245} |
| `boundedLogPssKb` | {'int': 2245} |
| `boxNodeOtherPssKb` | {'int': 2245} |
| `boxSystemPssKb` | {'int': 2245} |
| `cookiePersistPssKb` | {'int': 2245} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2245} |
| `desktopOtherPssKb` | {'int': 2245} |
| `egressTunnelPssKb` | {'int': 2245} |
| `execDaemonPrimaryPssKb` | {'int': 2245} |
| `execDaemonWindowProcesses` | {'int': 2245} |
| `execDaemonWindowPssKb` | {'int': 2245} |
| `exitWatchPssKb` | {'int': 2245} |
| `kind` | {'str': 2245} |
| `memoryTuning` | {'bool': 2245} |
| `memoryWatchPssKb` | {'int': 2245} |
| `picomPssKb` | {'int': 2245} |
| `playwrightServerPssKb` | {'int': 2245} |
| `playwrightWorkerPssKb` | {'int': 2245} |
| `sandHostPssKb` | {'int': 2245} |
| `sessionSyncPssKb` | {'int': 2245} |
| `storeFusePssKb` | {'int': 2245} |
| `supervisorPssKb` | {'int': 2245} |
| `systemdJournaldPssKb` | {'int': 2245} |
| `systemdOtherPssKb` | {'int': 2245} |
| `trustAnchorsPssKb` | {'int': 2245} |
| `uaGovernorPssKb` | {'int': 2245} |
| `unrecognizedNodeProcesses` | {'int': 2245} |
| `unrecognizedNodePssKb` | {'int': 2245} |
| `unrecognizedOtherPssKb` | {'int': 2245} |
| `webBotAuthPssKb` | {'int': 2245} |
| `websockifyPssKb` | {'int': 2245} |
| `windowRouterPssKb` | {'int': 2245} |
| `x11vncPssKb` | {'int': 2245} |
| `xfcePanelPssKb` | {'int': 2245} |
| `xfwm4PssKb` | {'int': 2245} |
| `xvfbPssKb` | {'int': 2245} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 443} |
| `kind` | {'str': 443} |
| `source` | {'str': 443} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2245 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
