# sandbox_telemetry_parse — 2026-12-30 02:14:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2401444 lines=3413
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1550 |
| `process_role_sample` | 1550 |
| `store_fuse_start` | 305 |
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
| `chromeBrowserPssKb` | {'int': 1550} |
| `chromeGpuPssKb` | {'int': 1550} |
| `chromeOtherPssKb` | {'int': 1550} |
| `chromeProcesses` | {'int': 1550} |
| `chromeProfiles` | {'int': 1550} |
| `chromeRendererMaxPssKb` | {'int': 1550} |
| `chromeRendererPssKb` | {'int': 1550} |
| `chromeRenderers` | {'int': 1550} |
| `chromeTabs` | {'int': 1550} |
| `chromeTabsProbedProfiles` | {'int': 1550} |
| `chromeUtilityPssKb` | {'int': 1550} |
| `desktopPssKb` | {'int': 1550} |
| `hostPssKb` | {'int': 1550} |
| `initMode` | {'str': 1550} |
| `kind` | {'str': 1550} |
| `memAvailableKb` | {'int': 1550} |
| `memTotalKb` | {'int': 1550} |
| `memoryTuning` | {'bool': 1550} |
| `otherPssKb` | {'int': 1550} |
| `processes` | {'int': 1550} |
| `pssFallbackProcesses` | {'int': 1550} |
| `pssShmemKb` | {'int': 1550} |
| `shmemKb` | {'int': 1550} |
| `systemdProcesses` | {'int': 1550} |
| `systemdPssKb` | {'int': 1550} |
| `tmpfsDevShmKb` | {'int': 1550} |
| `tmpfsOtherKb` | {'int': 1550} |
| `tmpfsRunKb` | {'int': 1550} |
| `tmpfsRunUserKb` | {'int': 1550} |
| `tmpfsTailnetKb` | {'int': 1550} |
| `tmpfsTotalUsedKb` | {'int': 1550} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1550} |
| `boundedLogPssKb` | {'int': 1550} |
| `boxNodeOtherPssKb` | {'int': 1550} |
| `boxSystemPssKb` | {'int': 1550} |
| `cookiePersistPssKb` | {'int': 1550} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1550} |
| `desktopOtherPssKb` | {'int': 1550} |
| `egressTunnelPssKb` | {'int': 1550} |
| `execDaemonPrimaryPssKb` | {'int': 1550} |
| `execDaemonWindowProcesses` | {'int': 1550} |
| `execDaemonWindowPssKb` | {'int': 1550} |
| `exitWatchPssKb` | {'int': 1550} |
| `kind` | {'str': 1550} |
| `memoryTuning` | {'bool': 1550} |
| `memoryWatchPssKb` | {'int': 1550} |
| `picomPssKb` | {'int': 1550} |
| `playwrightServerPssKb` | {'int': 1550} |
| `playwrightWorkerPssKb` | {'int': 1550} |
| `sandHostPssKb` | {'int': 1550} |
| `sessionSyncPssKb` | {'int': 1550} |
| `storeFusePssKb` | {'int': 1550} |
| `supervisorPssKb` | {'int': 1550} |
| `systemdJournaldPssKb` | {'int': 1550} |
| `systemdOtherPssKb` | {'int': 1550} |
| `trustAnchorsPssKb` | {'int': 1550} |
| `uaGovernorPssKb` | {'int': 1550} |
| `unrecognizedNodeProcesses` | {'int': 1550} |
| `unrecognizedNodePssKb` | {'int': 1550} |
| `unrecognizedOtherPssKb` | {'int': 1550} |
| `webBotAuthPssKb` | {'int': 1550} |
| `websockifyPssKb` | {'int': 1550} |
| `windowRouterPssKb` | {'int': 1550} |
| `x11vncPssKb` | {'int': 1550} |
| `xfcePanelPssKb` | {'int': 1550} |
| `xfwm4PssKb` | {'int': 1550} |
| `xvfbPssKb` | {'int': 1550} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 305} |
| `kind` | {'str': 305} |
| `source` | {'str': 305} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1550 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
