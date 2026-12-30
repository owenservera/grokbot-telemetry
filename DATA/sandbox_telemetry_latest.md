# sandbox_telemetry_parse — 2026-12-30 06:24:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2695104 lines=3822
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1740 |
| `process_role_sample` | 1740 |
| `store_fuse_start` | 334 |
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
| `chromeBrowserPssKb` | {'int': 1740} |
| `chromeGpuPssKb` | {'int': 1740} |
| `chromeOtherPssKb` | {'int': 1740} |
| `chromeProcesses` | {'int': 1740} |
| `chromeProfiles` | {'int': 1740} |
| `chromeRendererMaxPssKb` | {'int': 1740} |
| `chromeRendererPssKb` | {'int': 1740} |
| `chromeRenderers` | {'int': 1740} |
| `chromeTabs` | {'int': 1740} |
| `chromeTabsProbedProfiles` | {'int': 1740} |
| `chromeUtilityPssKb` | {'int': 1740} |
| `desktopPssKb` | {'int': 1740} |
| `hostPssKb` | {'int': 1740} |
| `initMode` | {'str': 1740} |
| `kind` | {'str': 1740} |
| `memAvailableKb` | {'int': 1740} |
| `memTotalKb` | {'int': 1740} |
| `memoryTuning` | {'bool': 1740} |
| `otherPssKb` | {'int': 1740} |
| `processes` | {'int': 1740} |
| `pssFallbackProcesses` | {'int': 1740} |
| `pssShmemKb` | {'int': 1740} |
| `shmemKb` | {'int': 1740} |
| `systemdProcesses` | {'int': 1740} |
| `systemdPssKb` | {'int': 1740} |
| `tmpfsDevShmKb` | {'int': 1740} |
| `tmpfsOtherKb` | {'int': 1740} |
| `tmpfsRunKb` | {'int': 1740} |
| `tmpfsRunUserKb` | {'int': 1740} |
| `tmpfsTailnetKb` | {'int': 1740} |
| `tmpfsTotalUsedKb` | {'int': 1740} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1740} |
| `boundedLogPssKb` | {'int': 1740} |
| `boxNodeOtherPssKb` | {'int': 1740} |
| `boxSystemPssKb` | {'int': 1740} |
| `cookiePersistPssKb` | {'int': 1740} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1740} |
| `desktopOtherPssKb` | {'int': 1740} |
| `egressTunnelPssKb` | {'int': 1740} |
| `execDaemonPrimaryPssKb` | {'int': 1740} |
| `execDaemonWindowProcesses` | {'int': 1740} |
| `execDaemonWindowPssKb` | {'int': 1740} |
| `exitWatchPssKb` | {'int': 1740} |
| `kind` | {'str': 1740} |
| `memoryTuning` | {'bool': 1740} |
| `memoryWatchPssKb` | {'int': 1740} |
| `picomPssKb` | {'int': 1740} |
| `playwrightServerPssKb` | {'int': 1740} |
| `playwrightWorkerPssKb` | {'int': 1740} |
| `sandHostPssKb` | {'int': 1740} |
| `sessionSyncPssKb` | {'int': 1740} |
| `storeFusePssKb` | {'int': 1740} |
| `supervisorPssKb` | {'int': 1740} |
| `systemdJournaldPssKb` | {'int': 1740} |
| `systemdOtherPssKb` | {'int': 1740} |
| `trustAnchorsPssKb` | {'int': 1740} |
| `uaGovernorPssKb` | {'int': 1740} |
| `unrecognizedNodeProcesses` | {'int': 1740} |
| `unrecognizedNodePssKb` | {'int': 1740} |
| `unrecognizedOtherPssKb` | {'int': 1740} |
| `webBotAuthPssKb` | {'int': 1740} |
| `websockifyPssKb` | {'int': 1740} |
| `windowRouterPssKb` | {'int': 1740} |
| `x11vncPssKb` | {'int': 1740} |
| `xfcePanelPssKb` | {'int': 1740} |
| `xfwm4PssKb` | {'int': 1740} |
| `xvfbPssKb` | {'int': 1740} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 334} |
| `kind` | {'str': 334} |
| `source` | {'str': 334} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1740 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
