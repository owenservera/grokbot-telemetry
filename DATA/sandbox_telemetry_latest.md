# sandbox_telemetry_parse — 2026-12-28 21:09:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=451841 lines=654
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 291 |
| `process_role_sample` | 291 |
| `store_fuse_start` | 64 |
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
| `chromeBrowserPssKb` | {'int': 291} |
| `chromeGpuPssKb` | {'int': 291} |
| `chromeOtherPssKb` | {'int': 291} |
| `chromeProcesses` | {'int': 291} |
| `chromeProfiles` | {'int': 291} |
| `chromeRendererMaxPssKb` | {'int': 291} |
| `chromeRendererPssKb` | {'int': 291} |
| `chromeRenderers` | {'int': 291} |
| `chromeTabs` | {'int': 291} |
| `chromeTabsProbedProfiles` | {'int': 291} |
| `chromeUtilityPssKb` | {'int': 291} |
| `desktopPssKb` | {'int': 291} |
| `hostPssKb` | {'int': 291} |
| `initMode` | {'str': 291} |
| `kind` | {'str': 291} |
| `memAvailableKb` | {'int': 291} |
| `memTotalKb` | {'int': 291} |
| `memoryTuning` | {'bool': 291} |
| `otherPssKb` | {'int': 291} |
| `processes` | {'int': 291} |
| `pssFallbackProcesses` | {'int': 291} |
| `pssShmemKb` | {'int': 291} |
| `shmemKb` | {'int': 291} |
| `systemdProcesses` | {'int': 291} |
| `systemdPssKb` | {'int': 291} |
| `tmpfsDevShmKb` | {'int': 291} |
| `tmpfsOtherKb` | {'int': 291} |
| `tmpfsRunKb` | {'int': 291} |
| `tmpfsRunUserKb` | {'int': 291} |
| `tmpfsTailnetKb` | {'int': 291} |
| `tmpfsTotalUsedKb` | {'int': 291} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 291} |
| `boundedLogPssKb` | {'int': 291} |
| `boxNodeOtherPssKb` | {'int': 291} |
| `boxSystemPssKb` | {'int': 291} |
| `cookiePersistPssKb` | {'int': 291} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 291} |
| `desktopOtherPssKb` | {'int': 291} |
| `egressTunnelPssKb` | {'int': 291} |
| `execDaemonPrimaryPssKb` | {'int': 291} |
| `execDaemonWindowProcesses` | {'int': 291} |
| `execDaemonWindowPssKb` | {'int': 291} |
| `exitWatchPssKb` | {'int': 291} |
| `kind` | {'str': 291} |
| `memoryTuning` | {'bool': 291} |
| `memoryWatchPssKb` | {'int': 291} |
| `picomPssKb` | {'int': 291} |
| `playwrightServerPssKb` | {'int': 291} |
| `playwrightWorkerPssKb` | {'int': 291} |
| `sandHostPssKb` | {'int': 291} |
| `sessionSyncPssKb` | {'int': 291} |
| `storeFusePssKb` | {'int': 291} |
| `supervisorPssKb` | {'int': 291} |
| `systemdJournaldPssKb` | {'int': 291} |
| `systemdOtherPssKb` | {'int': 291} |
| `trustAnchorsPssKb` | {'int': 291} |
| `uaGovernorPssKb` | {'int': 291} |
| `unrecognizedNodeProcesses` | {'int': 291} |
| `unrecognizedNodePssKb` | {'int': 291} |
| `unrecognizedOtherPssKb` | {'int': 291} |
| `webBotAuthPssKb` | {'int': 291} |
| `websockifyPssKb` | {'int': 291} |
| `windowRouterPssKb` | {'int': 291} |
| `x11vncPssKb` | {'int': 291} |
| `xfcePanelPssKb` | {'int': 291} |
| `xfwm4PssKb` | {'int': 291} |
| `xvfbPssKb` | {'int': 291} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 64} |
| `kind` | {'str': 64} |
| `source` | {'str': 64} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=291 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
