# sandbox_telemetry_parse — 2026-12-29 20:46:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2045226 lines=2908
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1320 |
| `process_role_sample` | 1320 |
| `store_fuse_start` | 260 |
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
| `chromeBrowserPssKb` | {'int': 1320} |
| `chromeGpuPssKb` | {'int': 1320} |
| `chromeOtherPssKb` | {'int': 1320} |
| `chromeProcesses` | {'int': 1320} |
| `chromeProfiles` | {'int': 1320} |
| `chromeRendererMaxPssKb` | {'int': 1320} |
| `chromeRendererPssKb` | {'int': 1320} |
| `chromeRenderers` | {'int': 1320} |
| `chromeTabs` | {'int': 1320} |
| `chromeTabsProbedProfiles` | {'int': 1320} |
| `chromeUtilityPssKb` | {'int': 1320} |
| `desktopPssKb` | {'int': 1320} |
| `hostPssKb` | {'int': 1320} |
| `initMode` | {'str': 1320} |
| `kind` | {'str': 1320} |
| `memAvailableKb` | {'int': 1320} |
| `memTotalKb` | {'int': 1320} |
| `memoryTuning` | {'bool': 1320} |
| `otherPssKb` | {'int': 1320} |
| `processes` | {'int': 1320} |
| `pssFallbackProcesses` | {'int': 1320} |
| `pssShmemKb` | {'int': 1320} |
| `shmemKb` | {'int': 1320} |
| `systemdProcesses` | {'int': 1320} |
| `systemdPssKb` | {'int': 1320} |
| `tmpfsDevShmKb` | {'int': 1320} |
| `tmpfsOtherKb` | {'int': 1320} |
| `tmpfsRunKb` | {'int': 1320} |
| `tmpfsRunUserKb` | {'int': 1320} |
| `tmpfsTailnetKb` | {'int': 1320} |
| `tmpfsTotalUsedKb` | {'int': 1320} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1320} |
| `boundedLogPssKb` | {'int': 1320} |
| `boxNodeOtherPssKb` | {'int': 1320} |
| `boxSystemPssKb` | {'int': 1320} |
| `cookiePersistPssKb` | {'int': 1320} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1320} |
| `desktopOtherPssKb` | {'int': 1320} |
| `egressTunnelPssKb` | {'int': 1320} |
| `execDaemonPrimaryPssKb` | {'int': 1320} |
| `execDaemonWindowProcesses` | {'int': 1320} |
| `execDaemonWindowPssKb` | {'int': 1320} |
| `exitWatchPssKb` | {'int': 1320} |
| `kind` | {'str': 1320} |
| `memoryTuning` | {'bool': 1320} |
| `memoryWatchPssKb` | {'int': 1320} |
| `picomPssKb` | {'int': 1320} |
| `playwrightServerPssKb` | {'int': 1320} |
| `playwrightWorkerPssKb` | {'int': 1320} |
| `sandHostPssKb` | {'int': 1320} |
| `sessionSyncPssKb` | {'int': 1320} |
| `storeFusePssKb` | {'int': 1320} |
| `supervisorPssKb` | {'int': 1320} |
| `systemdJournaldPssKb` | {'int': 1320} |
| `systemdOtherPssKb` | {'int': 1320} |
| `trustAnchorsPssKb` | {'int': 1320} |
| `uaGovernorPssKb` | {'int': 1320} |
| `unrecognizedNodeProcesses` | {'int': 1320} |
| `unrecognizedNodePssKb` | {'int': 1320} |
| `unrecognizedOtherPssKb` | {'int': 1320} |
| `webBotAuthPssKb` | {'int': 1320} |
| `websockifyPssKb` | {'int': 1320} |
| `windowRouterPssKb` | {'int': 1320} |
| `x11vncPssKb` | {'int': 1320} |
| `xfcePanelPssKb` | {'int': 1320} |
| `xfwm4PssKb` | {'int': 1320} |
| `xvfbPssKb` | {'int': 1320} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 260} |
| `kind` | {'str': 260} |
| `source` | {'str': 260} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1320 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
