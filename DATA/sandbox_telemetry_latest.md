# sandbox_telemetry_parse — 2026-12-29 23:22:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2215468 lines=3148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1430 |
| `process_role_sample` | 1430 |
| `store_fuse_start` | 280 |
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
| `chromeBrowserPssKb` | {'int': 1430} |
| `chromeGpuPssKb` | {'int': 1430} |
| `chromeOtherPssKb` | {'int': 1430} |
| `chromeProcesses` | {'int': 1430} |
| `chromeProfiles` | {'int': 1430} |
| `chromeRendererMaxPssKb` | {'int': 1430} |
| `chromeRendererPssKb` | {'int': 1430} |
| `chromeRenderers` | {'int': 1430} |
| `chromeTabs` | {'int': 1430} |
| `chromeTabsProbedProfiles` | {'int': 1430} |
| `chromeUtilityPssKb` | {'int': 1430} |
| `desktopPssKb` | {'int': 1430} |
| `hostPssKb` | {'int': 1430} |
| `initMode` | {'str': 1430} |
| `kind` | {'str': 1430} |
| `memAvailableKb` | {'int': 1430} |
| `memTotalKb` | {'int': 1430} |
| `memoryTuning` | {'bool': 1430} |
| `otherPssKb` | {'int': 1430} |
| `processes` | {'int': 1430} |
| `pssFallbackProcesses` | {'int': 1430} |
| `pssShmemKb` | {'int': 1430} |
| `shmemKb` | {'int': 1430} |
| `systemdProcesses` | {'int': 1430} |
| `systemdPssKb` | {'int': 1430} |
| `tmpfsDevShmKb` | {'int': 1430} |
| `tmpfsOtherKb` | {'int': 1430} |
| `tmpfsRunKb` | {'int': 1430} |
| `tmpfsRunUserKb` | {'int': 1430} |
| `tmpfsTailnetKb` | {'int': 1430} |
| `tmpfsTotalUsedKb` | {'int': 1430} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1430} |
| `boundedLogPssKb` | {'int': 1430} |
| `boxNodeOtherPssKb` | {'int': 1430} |
| `boxSystemPssKb` | {'int': 1430} |
| `cookiePersistPssKb` | {'int': 1430} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1430} |
| `desktopOtherPssKb` | {'int': 1430} |
| `egressTunnelPssKb` | {'int': 1430} |
| `execDaemonPrimaryPssKb` | {'int': 1430} |
| `execDaemonWindowProcesses` | {'int': 1430} |
| `execDaemonWindowPssKb` | {'int': 1430} |
| `exitWatchPssKb` | {'int': 1430} |
| `kind` | {'str': 1430} |
| `memoryTuning` | {'bool': 1430} |
| `memoryWatchPssKb` | {'int': 1430} |
| `picomPssKb` | {'int': 1430} |
| `playwrightServerPssKb` | {'int': 1430} |
| `playwrightWorkerPssKb` | {'int': 1430} |
| `sandHostPssKb` | {'int': 1430} |
| `sessionSyncPssKb` | {'int': 1430} |
| `storeFusePssKb` | {'int': 1430} |
| `supervisorPssKb` | {'int': 1430} |
| `systemdJournaldPssKb` | {'int': 1430} |
| `systemdOtherPssKb` | {'int': 1430} |
| `trustAnchorsPssKb` | {'int': 1430} |
| `uaGovernorPssKb` | {'int': 1430} |
| `unrecognizedNodeProcesses` | {'int': 1430} |
| `unrecognizedNodePssKb` | {'int': 1430} |
| `unrecognizedOtherPssKb` | {'int': 1430} |
| `webBotAuthPssKb` | {'int': 1430} |
| `websockifyPssKb` | {'int': 1430} |
| `windowRouterPssKb` | {'int': 1430} |
| `x11vncPssKb` | {'int': 1430} |
| `xfcePanelPssKb` | {'int': 1430} |
| `xfwm4PssKb` | {'int': 1430} |
| `xvfbPssKb` | {'int': 1430} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 280} |
| `kind` | {'str': 280} |
| `source` | {'str': 280} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1430 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
