# sandbox_telemetry_parse — 2026-12-30 22:44:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3768131 lines=5356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2432 |
| `process_role_sample` | 2432 |
| `store_fuse_start` | 480 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2432} |
| `chromeGpuPssKb` | {'int': 2432} |
| `chromeOtherPssKb` | {'int': 2432} |
| `chromeProcesses` | {'int': 2432} |
| `chromeProfiles` | {'int': 2432} |
| `chromeRendererMaxPssKb` | {'int': 2432} |
| `chromeRendererPssKb` | {'int': 2432} |
| `chromeRenderers` | {'int': 2432} |
| `chromeTabs` | {'int': 2432} |
| `chromeTabsProbedProfiles` | {'int': 2432} |
| `chromeUtilityPssKb` | {'int': 2432} |
| `desktopPssKb` | {'int': 2432} |
| `hostPssKb` | {'int': 2432} |
| `initMode` | {'str': 2432} |
| `kind` | {'str': 2432} |
| `memAvailableKb` | {'int': 2432} |
| `memTotalKb` | {'int': 2432} |
| `memoryTuning` | {'bool': 2432} |
| `otherPssKb` | {'int': 2432} |
| `processes` | {'int': 2432} |
| `pssFallbackProcesses` | {'int': 2432} |
| `pssShmemKb` | {'int': 2432} |
| `shmemKb` | {'int': 2432} |
| `systemdProcesses` | {'int': 2432} |
| `systemdPssKb` | {'int': 2432} |
| `tmpfsDevShmKb` | {'int': 2432} |
| `tmpfsOtherKb` | {'int': 2432} |
| `tmpfsRunKb` | {'int': 2432} |
| `tmpfsRunUserKb` | {'int': 2432} |
| `tmpfsTailnetKb` | {'int': 2432} |
| `tmpfsTotalUsedKb` | {'int': 2432} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2432} |
| `boundedLogPssKb` | {'int': 2432} |
| `boxNodeOtherPssKb` | {'int': 2432} |
| `boxSystemPssKb` | {'int': 2432} |
| `cookiePersistPssKb` | {'int': 2432} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2432} |
| `desktopOtherPssKb` | {'int': 2432} |
| `egressTunnelPssKb` | {'int': 2432} |
| `execDaemonPrimaryPssKb` | {'int': 2432} |
| `execDaemonWindowProcesses` | {'int': 2432} |
| `execDaemonWindowPssKb` | {'int': 2432} |
| `exitWatchPssKb` | {'int': 2432} |
| `kind` | {'str': 2432} |
| `memoryTuning` | {'bool': 2432} |
| `memoryWatchPssKb` | {'int': 2432} |
| `picomPssKb` | {'int': 2432} |
| `playwrightServerPssKb` | {'int': 2432} |
| `playwrightWorkerPssKb` | {'int': 2432} |
| `sandHostPssKb` | {'int': 2432} |
| `sessionSyncPssKb` | {'int': 2432} |
| `storeFusePssKb` | {'int': 2432} |
| `supervisorPssKb` | {'int': 2432} |
| `systemdJournaldPssKb` | {'int': 2432} |
| `systemdOtherPssKb` | {'int': 2432} |
| `trustAnchorsPssKb` | {'int': 2432} |
| `uaGovernorPssKb` | {'int': 2432} |
| `unrecognizedNodeProcesses` | {'int': 2432} |
| `unrecognizedNodePssKb` | {'int': 2432} |
| `unrecognizedOtherPssKb` | {'int': 2432} |
| `webBotAuthPssKb` | {'int': 2432} |
| `websockifyPssKb` | {'int': 2432} |
| `windowRouterPssKb` | {'int': 2432} |
| `x11vncPssKb` | {'int': 2432} |
| `xfcePanelPssKb` | {'int': 2432} |
| `xfwm4PssKb` | {'int': 2432} |
| `xvfbPssKb` | {'int': 2432} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 480} |
| `kind` | {'str': 480} |
| `source` | {'str': 480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2432 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
