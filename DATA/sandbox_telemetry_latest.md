# sandbox_telemetry_parse — 2026-12-31 15:42:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4864483 lines=6926
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3139 |
| `process_role_sample` | 3139 |
| `store_fuse_start` | 636 |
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
| `chromeBrowserPssKb` | {'int': 3139} |
| `chromeGpuPssKb` | {'int': 3139} |
| `chromeOtherPssKb` | {'int': 3139} |
| `chromeProcesses` | {'int': 3139} |
| `chromeProfiles` | {'int': 3139} |
| `chromeRendererMaxPssKb` | {'int': 3139} |
| `chromeRendererPssKb` | {'int': 3139} |
| `chromeRenderers` | {'int': 3139} |
| `chromeTabs` | {'int': 3139} |
| `chromeTabsProbedProfiles` | {'int': 3139} |
| `chromeUtilityPssKb` | {'int': 3139} |
| `desktopPssKb` | {'int': 3139} |
| `hostPssKb` | {'int': 3139} |
| `initMode` | {'str': 3139} |
| `kind` | {'str': 3139} |
| `memAvailableKb` | {'int': 3139} |
| `memTotalKb` | {'int': 3139} |
| `memoryTuning` | {'bool': 3139} |
| `otherPssKb` | {'int': 3139} |
| `processes` | {'int': 3139} |
| `pssFallbackProcesses` | {'int': 3139} |
| `pssShmemKb` | {'int': 3139} |
| `shmemKb` | {'int': 3139} |
| `systemdProcesses` | {'int': 3139} |
| `systemdPssKb` | {'int': 3139} |
| `tmpfsDevShmKb` | {'int': 3139} |
| `tmpfsOtherKb` | {'int': 3139} |
| `tmpfsRunKb` | {'int': 3139} |
| `tmpfsRunUserKb` | {'int': 3139} |
| `tmpfsTailnetKb` | {'int': 3139} |
| `tmpfsTotalUsedKb` | {'int': 3139} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3139} |
| `boundedLogPssKb` | {'int': 3139} |
| `boxNodeOtherPssKb` | {'int': 3139} |
| `boxSystemPssKb` | {'int': 3139} |
| `cookiePersistPssKb` | {'int': 3139} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3139} |
| `desktopOtherPssKb` | {'int': 3139} |
| `egressTunnelPssKb` | {'int': 3139} |
| `execDaemonPrimaryPssKb` | {'int': 3139} |
| `execDaemonWindowProcesses` | {'int': 3139} |
| `execDaemonWindowPssKb` | {'int': 3139} |
| `exitWatchPssKb` | {'int': 3139} |
| `kind` | {'str': 3139} |
| `memoryTuning` | {'bool': 3139} |
| `memoryWatchPssKb` | {'int': 3139} |
| `picomPssKb` | {'int': 3139} |
| `playwrightServerPssKb` | {'int': 3139} |
| `playwrightWorkerPssKb` | {'int': 3139} |
| `sandHostPssKb` | {'int': 3139} |
| `sessionSyncPssKb` | {'int': 3139} |
| `storeFusePssKb` | {'int': 3139} |
| `supervisorPssKb` | {'int': 3139} |
| `systemdJournaldPssKb` | {'int': 3139} |
| `systemdOtherPssKb` | {'int': 3139} |
| `trustAnchorsPssKb` | {'int': 3139} |
| `uaGovernorPssKb` | {'int': 3139} |
| `unrecognizedNodeProcesses` | {'int': 3139} |
| `unrecognizedNodePssKb` | {'int': 3139} |
| `unrecognizedOtherPssKb` | {'int': 3139} |
| `webBotAuthPssKb` | {'int': 3139} |
| `websockifyPssKb` | {'int': 3139} |
| `windowRouterPssKb` | {'int': 3139} |
| `x11vncPssKb` | {'int': 3139} |
| `xfcePanelPssKb` | {'int': 3139} |
| `xfwm4PssKb` | {'int': 3139} |
| `xvfbPssKb` | {'int': 3139} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 636} |
| `kind` | {'str': 636} |
| `source` | {'str': 636} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3139 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
