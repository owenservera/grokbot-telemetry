# sandbox_telemetry_parse — 2026-12-30 12:10:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3065743 lines=4352
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1979 |
| `process_role_sample` | 1979 |
| `store_fuse_start` | 386 |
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
| `chromeBrowserPssKb` | {'int': 1979} |
| `chromeGpuPssKb` | {'int': 1979} |
| `chromeOtherPssKb` | {'int': 1979} |
| `chromeProcesses` | {'int': 1979} |
| `chromeProfiles` | {'int': 1979} |
| `chromeRendererMaxPssKb` | {'int': 1979} |
| `chromeRendererPssKb` | {'int': 1979} |
| `chromeRenderers` | {'int': 1979} |
| `chromeTabs` | {'int': 1979} |
| `chromeTabsProbedProfiles` | {'int': 1979} |
| `chromeUtilityPssKb` | {'int': 1979} |
| `desktopPssKb` | {'int': 1979} |
| `hostPssKb` | {'int': 1979} |
| `initMode` | {'str': 1979} |
| `kind` | {'str': 1979} |
| `memAvailableKb` | {'int': 1979} |
| `memTotalKb` | {'int': 1979} |
| `memoryTuning` | {'bool': 1979} |
| `otherPssKb` | {'int': 1979} |
| `processes` | {'int': 1979} |
| `pssFallbackProcesses` | {'int': 1979} |
| `pssShmemKb` | {'int': 1979} |
| `shmemKb` | {'int': 1979} |
| `systemdProcesses` | {'int': 1979} |
| `systemdPssKb` | {'int': 1979} |
| `tmpfsDevShmKb` | {'int': 1979} |
| `tmpfsOtherKb` | {'int': 1979} |
| `tmpfsRunKb` | {'int': 1979} |
| `tmpfsRunUserKb` | {'int': 1979} |
| `tmpfsTailnetKb` | {'int': 1979} |
| `tmpfsTotalUsedKb` | {'int': 1979} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1979} |
| `boundedLogPssKb` | {'int': 1979} |
| `boxNodeOtherPssKb` | {'int': 1979} |
| `boxSystemPssKb` | {'int': 1979} |
| `cookiePersistPssKb` | {'int': 1979} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1979} |
| `desktopOtherPssKb` | {'int': 1979} |
| `egressTunnelPssKb` | {'int': 1979} |
| `execDaemonPrimaryPssKb` | {'int': 1979} |
| `execDaemonWindowProcesses` | {'int': 1979} |
| `execDaemonWindowPssKb` | {'int': 1979} |
| `exitWatchPssKb` | {'int': 1979} |
| `kind` | {'str': 1979} |
| `memoryTuning` | {'bool': 1979} |
| `memoryWatchPssKb` | {'int': 1979} |
| `picomPssKb` | {'int': 1979} |
| `playwrightServerPssKb` | {'int': 1979} |
| `playwrightWorkerPssKb` | {'int': 1979} |
| `sandHostPssKb` | {'int': 1979} |
| `sessionSyncPssKb` | {'int': 1979} |
| `storeFusePssKb` | {'int': 1979} |
| `supervisorPssKb` | {'int': 1979} |
| `systemdJournaldPssKb` | {'int': 1979} |
| `systemdOtherPssKb` | {'int': 1979} |
| `trustAnchorsPssKb` | {'int': 1979} |
| `uaGovernorPssKb` | {'int': 1979} |
| `unrecognizedNodeProcesses` | {'int': 1979} |
| `unrecognizedNodePssKb` | {'int': 1979} |
| `unrecognizedOtherPssKb` | {'int': 1979} |
| `webBotAuthPssKb` | {'int': 1979} |
| `websockifyPssKb` | {'int': 1979} |
| `windowRouterPssKb` | {'int': 1979} |
| `x11vncPssKb` | {'int': 1979} |
| `xfcePanelPssKb` | {'int': 1979} |
| `xfwm4PssKb` | {'int': 1979} |
| `xvfbPssKb` | {'int': 1979} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 386} |
| `kind` | {'str': 386} |
| `source` | {'str': 386} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1979 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
