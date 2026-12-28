# sandbox_telemetry_parse — 2026-12-28 15:02:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=50127 lines=76
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 32 |
| `process_role_sample` | 32 |
| `boot_stage` | 4 |
| `store_fuse_start` | 4 |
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
| `chromeBrowserPssKb` | {'int': 32} |
| `chromeGpuPssKb` | {'int': 32} |
| `chromeOtherPssKb` | {'int': 32} |
| `chromeProcesses` | {'int': 32} |
| `chromeProfiles` | {'int': 32} |
| `chromeRendererMaxPssKb` | {'int': 32} |
| `chromeRendererPssKb` | {'int': 32} |
| `chromeRenderers` | {'int': 32} |
| `chromeTabs` | {'int': 32} |
| `chromeTabsProbedProfiles` | {'int': 32} |
| `chromeUtilityPssKb` | {'int': 32} |
| `desktopPssKb` | {'int': 32} |
| `hostPssKb` | {'int': 32} |
| `initMode` | {'str': 32} |
| `kind` | {'str': 32} |
| `memAvailableKb` | {'int': 32} |
| `memTotalKb` | {'int': 32} |
| `memoryTuning` | {'bool': 32} |
| `otherPssKb` | {'int': 32} |
| `processes` | {'int': 32} |
| `pssFallbackProcesses` | {'int': 32} |
| `pssShmemKb` | {'int': 32} |
| `shmemKb` | {'int': 32} |
| `systemdProcesses` | {'int': 32} |
| `systemdPssKb` | {'int': 32} |
| `tmpfsDevShmKb` | {'int': 32} |
| `tmpfsOtherKb` | {'int': 32} |
| `tmpfsRunKb` | {'int': 32} |
| `tmpfsRunUserKb` | {'int': 32} |
| `tmpfsTailnetKb` | {'int': 32} |
| `tmpfsTotalUsedKb` | {'int': 32} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 32} |
| `boundedLogPssKb` | {'int': 32} |
| `boxNodeOtherPssKb` | {'int': 32} |
| `boxSystemPssKb` | {'int': 32} |
| `cookiePersistPssKb` | {'int': 32} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 32} |
| `desktopOtherPssKb` | {'int': 32} |
| `egressTunnelPssKb` | {'int': 32} |
| `execDaemonPrimaryPssKb` | {'int': 32} |
| `execDaemonWindowProcesses` | {'int': 32} |
| `execDaemonWindowPssKb` | {'int': 32} |
| `exitWatchPssKb` | {'int': 32} |
| `kind` | {'str': 32} |
| `memoryTuning` | {'bool': 32} |
| `memoryWatchPssKb` | {'int': 32} |
| `picomPssKb` | {'int': 32} |
| `playwrightServerPssKb` | {'int': 32} |
| `playwrightWorkerPssKb` | {'int': 32} |
| `sandHostPssKb` | {'int': 32} |
| `sessionSyncPssKb` | {'int': 32} |
| `storeFusePssKb` | {'int': 32} |
| `supervisorPssKb` | {'int': 32} |
| `systemdJournaldPssKb` | {'int': 32} |
| `systemdOtherPssKb` | {'int': 32} |
| `trustAnchorsPssKb` | {'int': 32} |
| `uaGovernorPssKb` | {'int': 32} |
| `unrecognizedNodeProcesses` | {'int': 32} |
| `unrecognizedNodePssKb` | {'int': 32} |
| `unrecognizedOtherPssKb` | {'int': 32} |
| `webBotAuthPssKb` | {'int': 32} |
| `websockifyPssKb` | {'int': 32} |
| `windowRouterPssKb` | {'int': 32} |
| `x11vncPssKb` | {'int': 32} |
| `xfcePanelPssKb` | {'int': 32} |
| `xfwm4PssKb` | {'int': 32} |
| `xvfbPssKb` | {'int': 32} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 4} |
| `kind` | {'str': 4} |
| `source` | {'str': 4} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=32 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
