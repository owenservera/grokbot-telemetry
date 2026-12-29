# sandbox_telemetry_parse — 2026-12-29 01:57:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=795539 lines=1136
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 513 |
| `process_role_sample` | 513 |
| `store_fuse_start` | 102 |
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
| `chromeBrowserPssKb` | {'int': 513} |
| `chromeGpuPssKb` | {'int': 513} |
| `chromeOtherPssKb` | {'int': 513} |
| `chromeProcesses` | {'int': 513} |
| `chromeProfiles` | {'int': 513} |
| `chromeRendererMaxPssKb` | {'int': 513} |
| `chromeRendererPssKb` | {'int': 513} |
| `chromeRenderers` | {'int': 513} |
| `chromeTabs` | {'int': 513} |
| `chromeTabsProbedProfiles` | {'int': 513} |
| `chromeUtilityPssKb` | {'int': 513} |
| `desktopPssKb` | {'int': 513} |
| `hostPssKb` | {'int': 513} |
| `initMode` | {'str': 513} |
| `kind` | {'str': 513} |
| `memAvailableKb` | {'int': 513} |
| `memTotalKb` | {'int': 513} |
| `memoryTuning` | {'bool': 513} |
| `otherPssKb` | {'int': 513} |
| `processes` | {'int': 513} |
| `pssFallbackProcesses` | {'int': 513} |
| `pssShmemKb` | {'int': 513} |
| `shmemKb` | {'int': 513} |
| `systemdProcesses` | {'int': 513} |
| `systemdPssKb` | {'int': 513} |
| `tmpfsDevShmKb` | {'int': 513} |
| `tmpfsOtherKb` | {'int': 513} |
| `tmpfsRunKb` | {'int': 513} |
| `tmpfsRunUserKb` | {'int': 513} |
| `tmpfsTailnetKb` | {'int': 513} |
| `tmpfsTotalUsedKb` | {'int': 513} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 513} |
| `boundedLogPssKb` | {'int': 513} |
| `boxNodeOtherPssKb` | {'int': 513} |
| `boxSystemPssKb` | {'int': 513} |
| `cookiePersistPssKb` | {'int': 513} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 513} |
| `desktopOtherPssKb` | {'int': 513} |
| `egressTunnelPssKb` | {'int': 513} |
| `execDaemonPrimaryPssKb` | {'int': 513} |
| `execDaemonWindowProcesses` | {'int': 513} |
| `execDaemonWindowPssKb` | {'int': 513} |
| `exitWatchPssKb` | {'int': 513} |
| `kind` | {'str': 513} |
| `memoryTuning` | {'bool': 513} |
| `memoryWatchPssKb` | {'int': 513} |
| `picomPssKb` | {'int': 513} |
| `playwrightServerPssKb` | {'int': 513} |
| `playwrightWorkerPssKb` | {'int': 513} |
| `sandHostPssKb` | {'int': 513} |
| `sessionSyncPssKb` | {'int': 513} |
| `storeFusePssKb` | {'int': 513} |
| `supervisorPssKb` | {'int': 513} |
| `systemdJournaldPssKb` | {'int': 513} |
| `systemdOtherPssKb` | {'int': 513} |
| `trustAnchorsPssKb` | {'int': 513} |
| `uaGovernorPssKb` | {'int': 513} |
| `unrecognizedNodeProcesses` | {'int': 513} |
| `unrecognizedNodePssKb` | {'int': 513} |
| `unrecognizedOtherPssKb` | {'int': 513} |
| `webBotAuthPssKb` | {'int': 513} |
| `websockifyPssKb` | {'int': 513} |
| `windowRouterPssKb` | {'int': 513} |
| `x11vncPssKb` | {'int': 513} |
| `xfcePanelPssKb` | {'int': 513} |
| `xfwm4PssKb` | {'int': 513} |
| `xvfbPssKb` | {'int': 513} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 102} |
| `kind` | {'str': 102} |
| `source` | {'str': 102} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=513 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
