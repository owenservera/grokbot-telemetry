# sandbox_telemetry_parse — 2026-12-28 17:20:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=205075 lines=297
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 132 |
| `process_role_sample` | 132 |
| `store_fuse_start` | 25 |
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
| `chromeBrowserPssKb` | {'int': 132} |
| `chromeGpuPssKb` | {'int': 132} |
| `chromeOtherPssKb` | {'int': 132} |
| `chromeProcesses` | {'int': 132} |
| `chromeProfiles` | {'int': 132} |
| `chromeRendererMaxPssKb` | {'int': 132} |
| `chromeRendererPssKb` | {'int': 132} |
| `chromeRenderers` | {'int': 132} |
| `chromeTabs` | {'int': 132} |
| `chromeTabsProbedProfiles` | {'int': 132} |
| `chromeUtilityPssKb` | {'int': 132} |
| `desktopPssKb` | {'int': 132} |
| `hostPssKb` | {'int': 132} |
| `initMode` | {'str': 132} |
| `kind` | {'str': 132} |
| `memAvailableKb` | {'int': 132} |
| `memTotalKb` | {'int': 132} |
| `memoryTuning` | {'bool': 132} |
| `otherPssKb` | {'int': 132} |
| `processes` | {'int': 132} |
| `pssFallbackProcesses` | {'int': 132} |
| `pssShmemKb` | {'int': 132} |
| `shmemKb` | {'int': 132} |
| `systemdProcesses` | {'int': 132} |
| `systemdPssKb` | {'int': 132} |
| `tmpfsDevShmKb` | {'int': 132} |
| `tmpfsOtherKb` | {'int': 132} |
| `tmpfsRunKb` | {'int': 132} |
| `tmpfsRunUserKb` | {'int': 132} |
| `tmpfsTailnetKb` | {'int': 132} |
| `tmpfsTotalUsedKb` | {'int': 132} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 132} |
| `boundedLogPssKb` | {'int': 132} |
| `boxNodeOtherPssKb` | {'int': 132} |
| `boxSystemPssKb` | {'int': 132} |
| `cookiePersistPssKb` | {'int': 132} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 132} |
| `desktopOtherPssKb` | {'int': 132} |
| `egressTunnelPssKb` | {'int': 132} |
| `execDaemonPrimaryPssKb` | {'int': 132} |
| `execDaemonWindowProcesses` | {'int': 132} |
| `execDaemonWindowPssKb` | {'int': 132} |
| `exitWatchPssKb` | {'int': 132} |
| `kind` | {'str': 132} |
| `memoryTuning` | {'bool': 132} |
| `memoryWatchPssKb` | {'int': 132} |
| `picomPssKb` | {'int': 132} |
| `playwrightServerPssKb` | {'int': 132} |
| `playwrightWorkerPssKb` | {'int': 132} |
| `sandHostPssKb` | {'int': 132} |
| `sessionSyncPssKb` | {'int': 132} |
| `storeFusePssKb` | {'int': 132} |
| `supervisorPssKb` | {'int': 132} |
| `systemdJournaldPssKb` | {'int': 132} |
| `systemdOtherPssKb` | {'int': 132} |
| `trustAnchorsPssKb` | {'int': 132} |
| `uaGovernorPssKb` | {'int': 132} |
| `unrecognizedNodeProcesses` | {'int': 132} |
| `unrecognizedNodePssKb` | {'int': 132} |
| `unrecognizedOtherPssKb` | {'int': 132} |
| `webBotAuthPssKb` | {'int': 132} |
| `websockifyPssKb` | {'int': 132} |
| `windowRouterPssKb` | {'int': 132} |
| `x11vncPssKb` | {'int': 132} |
| `xfcePanelPssKb` | {'int': 132} |
| `xfwm4PssKb` | {'int': 132} |
| `xvfbPssKb` | {'int': 132} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 25} |
| `kind` | {'str': 25} |
| `source` | {'str': 25} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=132 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
