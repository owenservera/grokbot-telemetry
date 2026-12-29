# sandbox_telemetry_parse — 2026-12-29 16:34:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1752917 lines=2500
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1131 |
| `process_role_sample` | 1131 |
| `store_fuse_start` | 230 |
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
| `chromeBrowserPssKb` | {'int': 1131} |
| `chromeGpuPssKb` | {'int': 1131} |
| `chromeOtherPssKb` | {'int': 1131} |
| `chromeProcesses` | {'int': 1131} |
| `chromeProfiles` | {'int': 1131} |
| `chromeRendererMaxPssKb` | {'int': 1131} |
| `chromeRendererPssKb` | {'int': 1131} |
| `chromeRenderers` | {'int': 1131} |
| `chromeTabs` | {'int': 1131} |
| `chromeTabsProbedProfiles` | {'int': 1131} |
| `chromeUtilityPssKb` | {'int': 1131} |
| `desktopPssKb` | {'int': 1131} |
| `hostPssKb` | {'int': 1131} |
| `initMode` | {'str': 1131} |
| `kind` | {'str': 1131} |
| `memAvailableKb` | {'int': 1131} |
| `memTotalKb` | {'int': 1131} |
| `memoryTuning` | {'bool': 1131} |
| `otherPssKb` | {'int': 1131} |
| `processes` | {'int': 1131} |
| `pssFallbackProcesses` | {'int': 1131} |
| `pssShmemKb` | {'int': 1131} |
| `shmemKb` | {'int': 1131} |
| `systemdProcesses` | {'int': 1131} |
| `systemdPssKb` | {'int': 1131} |
| `tmpfsDevShmKb` | {'int': 1131} |
| `tmpfsOtherKb` | {'int': 1131} |
| `tmpfsRunKb` | {'int': 1131} |
| `tmpfsRunUserKb` | {'int': 1131} |
| `tmpfsTailnetKb` | {'int': 1131} |
| `tmpfsTotalUsedKb` | {'int': 1131} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1131} |
| `boundedLogPssKb` | {'int': 1131} |
| `boxNodeOtherPssKb` | {'int': 1131} |
| `boxSystemPssKb` | {'int': 1131} |
| `cookiePersistPssKb` | {'int': 1131} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1131} |
| `desktopOtherPssKb` | {'int': 1131} |
| `egressTunnelPssKb` | {'int': 1131} |
| `execDaemonPrimaryPssKb` | {'int': 1131} |
| `execDaemonWindowProcesses` | {'int': 1131} |
| `execDaemonWindowPssKb` | {'int': 1131} |
| `exitWatchPssKb` | {'int': 1131} |
| `kind` | {'str': 1131} |
| `memoryTuning` | {'bool': 1131} |
| `memoryWatchPssKb` | {'int': 1131} |
| `picomPssKb` | {'int': 1131} |
| `playwrightServerPssKb` | {'int': 1131} |
| `playwrightWorkerPssKb` | {'int': 1131} |
| `sandHostPssKb` | {'int': 1131} |
| `sessionSyncPssKb` | {'int': 1131} |
| `storeFusePssKb` | {'int': 1131} |
| `supervisorPssKb` | {'int': 1131} |
| `systemdJournaldPssKb` | {'int': 1131} |
| `systemdOtherPssKb` | {'int': 1131} |
| `trustAnchorsPssKb` | {'int': 1131} |
| `uaGovernorPssKb` | {'int': 1131} |
| `unrecognizedNodeProcesses` | {'int': 1131} |
| `unrecognizedNodePssKb` | {'int': 1131} |
| `unrecognizedOtherPssKb` | {'int': 1131} |
| `webBotAuthPssKb` | {'int': 1131} |
| `websockifyPssKb` | {'int': 1131} |
| `windowRouterPssKb` | {'int': 1131} |
| `x11vncPssKb` | {'int': 1131} |
| `xfcePanelPssKb` | {'int': 1131} |
| `xfwm4PssKb` | {'int': 1131} |
| `xvfbPssKb` | {'int': 1131} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 230} |
| `kind` | {'str': 230} |
| `source` | {'str': 230} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1131 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
