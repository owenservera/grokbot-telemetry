# sandbox_telemetry_parse — 2026-12-30 12:40:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3110393 lines=4412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2008 |
| `process_role_sample` | 2008 |
| `store_fuse_start` | 388 |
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
| `chromeBrowserPssKb` | {'int': 2008} |
| `chromeGpuPssKb` | {'int': 2008} |
| `chromeOtherPssKb` | {'int': 2008} |
| `chromeProcesses` | {'int': 2008} |
| `chromeProfiles` | {'int': 2008} |
| `chromeRendererMaxPssKb` | {'int': 2008} |
| `chromeRendererPssKb` | {'int': 2008} |
| `chromeRenderers` | {'int': 2008} |
| `chromeTabs` | {'int': 2008} |
| `chromeTabsProbedProfiles` | {'int': 2008} |
| `chromeUtilityPssKb` | {'int': 2008} |
| `desktopPssKb` | {'int': 2008} |
| `hostPssKb` | {'int': 2008} |
| `initMode` | {'str': 2008} |
| `kind` | {'str': 2008} |
| `memAvailableKb` | {'int': 2008} |
| `memTotalKb` | {'int': 2008} |
| `memoryTuning` | {'bool': 2008} |
| `otherPssKb` | {'int': 2008} |
| `processes` | {'int': 2008} |
| `pssFallbackProcesses` | {'int': 2008} |
| `pssShmemKb` | {'int': 2008} |
| `shmemKb` | {'int': 2008} |
| `systemdProcesses` | {'int': 2008} |
| `systemdPssKb` | {'int': 2008} |
| `tmpfsDevShmKb` | {'int': 2008} |
| `tmpfsOtherKb` | {'int': 2008} |
| `tmpfsRunKb` | {'int': 2008} |
| `tmpfsRunUserKb` | {'int': 2008} |
| `tmpfsTailnetKb` | {'int': 2008} |
| `tmpfsTotalUsedKb` | {'int': 2008} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2008} |
| `boundedLogPssKb` | {'int': 2008} |
| `boxNodeOtherPssKb` | {'int': 2008} |
| `boxSystemPssKb` | {'int': 2008} |
| `cookiePersistPssKb` | {'int': 2008} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2008} |
| `desktopOtherPssKb` | {'int': 2008} |
| `egressTunnelPssKb` | {'int': 2008} |
| `execDaemonPrimaryPssKb` | {'int': 2008} |
| `execDaemonWindowProcesses` | {'int': 2008} |
| `execDaemonWindowPssKb` | {'int': 2008} |
| `exitWatchPssKb` | {'int': 2008} |
| `kind` | {'str': 2008} |
| `memoryTuning` | {'bool': 2008} |
| `memoryWatchPssKb` | {'int': 2008} |
| `picomPssKb` | {'int': 2008} |
| `playwrightServerPssKb` | {'int': 2008} |
| `playwrightWorkerPssKb` | {'int': 2008} |
| `sandHostPssKb` | {'int': 2008} |
| `sessionSyncPssKb` | {'int': 2008} |
| `storeFusePssKb` | {'int': 2008} |
| `supervisorPssKb` | {'int': 2008} |
| `systemdJournaldPssKb` | {'int': 2008} |
| `systemdOtherPssKb` | {'int': 2008} |
| `trustAnchorsPssKb` | {'int': 2008} |
| `uaGovernorPssKb` | {'int': 2008} |
| `unrecognizedNodeProcesses` | {'int': 2008} |
| `unrecognizedNodePssKb` | {'int': 2008} |
| `unrecognizedOtherPssKb` | {'int': 2008} |
| `webBotAuthPssKb` | {'int': 2008} |
| `websockifyPssKb` | {'int': 2008} |
| `windowRouterPssKb` | {'int': 2008} |
| `x11vncPssKb` | {'int': 2008} |
| `xfcePanelPssKb` | {'int': 2008} |
| `xfwm4PssKb` | {'int': 2008} |
| `xvfbPssKb` | {'int': 2008} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 388} |
| `kind` | {'str': 388} |
| `source` | {'str': 388} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2008 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
