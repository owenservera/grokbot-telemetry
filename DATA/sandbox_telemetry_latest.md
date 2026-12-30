# sandbox_telemetry_parse — 2026-12-30 09:02:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2864078 lines=4063
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1849 |
| `process_role_sample` | 1849 |
| `store_fuse_start` | 357 |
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
| `chromeBrowserPssKb` | {'int': 1849} |
| `chromeGpuPssKb` | {'int': 1849} |
| `chromeOtherPssKb` | {'int': 1849} |
| `chromeProcesses` | {'int': 1849} |
| `chromeProfiles` | {'int': 1849} |
| `chromeRendererMaxPssKb` | {'int': 1849} |
| `chromeRendererPssKb` | {'int': 1849} |
| `chromeRenderers` | {'int': 1849} |
| `chromeTabs` | {'int': 1849} |
| `chromeTabsProbedProfiles` | {'int': 1849} |
| `chromeUtilityPssKb` | {'int': 1849} |
| `desktopPssKb` | {'int': 1849} |
| `hostPssKb` | {'int': 1849} |
| `initMode` | {'str': 1849} |
| `kind` | {'str': 1849} |
| `memAvailableKb` | {'int': 1849} |
| `memTotalKb` | {'int': 1849} |
| `memoryTuning` | {'bool': 1849} |
| `otherPssKb` | {'int': 1849} |
| `processes` | {'int': 1849} |
| `pssFallbackProcesses` | {'int': 1849} |
| `pssShmemKb` | {'int': 1849} |
| `shmemKb` | {'int': 1849} |
| `systemdProcesses` | {'int': 1849} |
| `systemdPssKb` | {'int': 1849} |
| `tmpfsDevShmKb` | {'int': 1849} |
| `tmpfsOtherKb` | {'int': 1849} |
| `tmpfsRunKb` | {'int': 1849} |
| `tmpfsRunUserKb` | {'int': 1849} |
| `tmpfsTailnetKb` | {'int': 1849} |
| `tmpfsTotalUsedKb` | {'int': 1849} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1849} |
| `boundedLogPssKb` | {'int': 1849} |
| `boxNodeOtherPssKb` | {'int': 1849} |
| `boxSystemPssKb` | {'int': 1849} |
| `cookiePersistPssKb` | {'int': 1849} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1849} |
| `desktopOtherPssKb` | {'int': 1849} |
| `egressTunnelPssKb` | {'int': 1849} |
| `execDaemonPrimaryPssKb` | {'int': 1849} |
| `execDaemonWindowProcesses` | {'int': 1849} |
| `execDaemonWindowPssKb` | {'int': 1849} |
| `exitWatchPssKb` | {'int': 1849} |
| `kind` | {'str': 1849} |
| `memoryTuning` | {'bool': 1849} |
| `memoryWatchPssKb` | {'int': 1849} |
| `picomPssKb` | {'int': 1849} |
| `playwrightServerPssKb` | {'int': 1849} |
| `playwrightWorkerPssKb` | {'int': 1849} |
| `sandHostPssKb` | {'int': 1849} |
| `sessionSyncPssKb` | {'int': 1849} |
| `storeFusePssKb` | {'int': 1849} |
| `supervisorPssKb` | {'int': 1849} |
| `systemdJournaldPssKb` | {'int': 1849} |
| `systemdOtherPssKb` | {'int': 1849} |
| `trustAnchorsPssKb` | {'int': 1849} |
| `uaGovernorPssKb` | {'int': 1849} |
| `unrecognizedNodeProcesses` | {'int': 1849} |
| `unrecognizedNodePssKb` | {'int': 1849} |
| `unrecognizedOtherPssKb` | {'int': 1849} |
| `webBotAuthPssKb` | {'int': 1849} |
| `websockifyPssKb` | {'int': 1849} |
| `windowRouterPssKb` | {'int': 1849} |
| `x11vncPssKb` | {'int': 1849} |
| `xfcePanelPssKb` | {'int': 1849} |
| `xfwm4PssKb` | {'int': 1849} |
| `xvfbPssKb` | {'int': 1849} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 357} |
| `kind` | {'str': 357} |
| `source` | {'str': 357} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1849 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
