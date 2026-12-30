# sandbox_telemetry_parse — 2026-12-30 04:37:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2554949 lines=3632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1649 |
| `process_role_sample` | 1649 |
| `store_fuse_start` | 326 |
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
| `chromeBrowserPssKb` | {'int': 1649} |
| `chromeGpuPssKb` | {'int': 1649} |
| `chromeOtherPssKb` | {'int': 1649} |
| `chromeProcesses` | {'int': 1649} |
| `chromeProfiles` | {'int': 1649} |
| `chromeRendererMaxPssKb` | {'int': 1649} |
| `chromeRendererPssKb` | {'int': 1649} |
| `chromeRenderers` | {'int': 1649} |
| `chromeTabs` | {'int': 1649} |
| `chromeTabsProbedProfiles` | {'int': 1649} |
| `chromeUtilityPssKb` | {'int': 1649} |
| `desktopPssKb` | {'int': 1649} |
| `hostPssKb` | {'int': 1649} |
| `initMode` | {'str': 1649} |
| `kind` | {'str': 1649} |
| `memAvailableKb` | {'int': 1649} |
| `memTotalKb` | {'int': 1649} |
| `memoryTuning` | {'bool': 1649} |
| `otherPssKb` | {'int': 1649} |
| `processes` | {'int': 1649} |
| `pssFallbackProcesses` | {'int': 1649} |
| `pssShmemKb` | {'int': 1649} |
| `shmemKb` | {'int': 1649} |
| `systemdProcesses` | {'int': 1649} |
| `systemdPssKb` | {'int': 1649} |
| `tmpfsDevShmKb` | {'int': 1649} |
| `tmpfsOtherKb` | {'int': 1649} |
| `tmpfsRunKb` | {'int': 1649} |
| `tmpfsRunUserKb` | {'int': 1649} |
| `tmpfsTailnetKb` | {'int': 1649} |
| `tmpfsTotalUsedKb` | {'int': 1649} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1649} |
| `boundedLogPssKb` | {'int': 1649} |
| `boxNodeOtherPssKb` | {'int': 1649} |
| `boxSystemPssKb` | {'int': 1649} |
| `cookiePersistPssKb` | {'int': 1649} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1649} |
| `desktopOtherPssKb` | {'int': 1649} |
| `egressTunnelPssKb` | {'int': 1649} |
| `execDaemonPrimaryPssKb` | {'int': 1649} |
| `execDaemonWindowProcesses` | {'int': 1649} |
| `execDaemonWindowPssKb` | {'int': 1649} |
| `exitWatchPssKb` | {'int': 1649} |
| `kind` | {'str': 1649} |
| `memoryTuning` | {'bool': 1649} |
| `memoryWatchPssKb` | {'int': 1649} |
| `picomPssKb` | {'int': 1649} |
| `playwrightServerPssKb` | {'int': 1649} |
| `playwrightWorkerPssKb` | {'int': 1649} |
| `sandHostPssKb` | {'int': 1649} |
| `sessionSyncPssKb` | {'int': 1649} |
| `storeFusePssKb` | {'int': 1649} |
| `supervisorPssKb` | {'int': 1649} |
| `systemdJournaldPssKb` | {'int': 1649} |
| `systemdOtherPssKb` | {'int': 1649} |
| `trustAnchorsPssKb` | {'int': 1649} |
| `uaGovernorPssKb` | {'int': 1649} |
| `unrecognizedNodeProcesses` | {'int': 1649} |
| `unrecognizedNodePssKb` | {'int': 1649} |
| `unrecognizedOtherPssKb` | {'int': 1649} |
| `webBotAuthPssKb` | {'int': 1649} |
| `websockifyPssKb` | {'int': 1649} |
| `windowRouterPssKb` | {'int': 1649} |
| `x11vncPssKb` | {'int': 1649} |
| `xfcePanelPssKb` | {'int': 1649} |
| `xfwm4PssKb` | {'int': 1649} |
| `xvfbPssKb` | {'int': 1649} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 326} |
| `kind` | {'str': 326} |
| `source` | {'str': 326} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1649 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
