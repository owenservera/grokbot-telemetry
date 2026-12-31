# sandbox_telemetry_parse — 2026-12-31 19:21:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5080800 lines=7245
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3278 |
| `process_role_sample` | 3278 |
| `store_fuse_start` | 677 |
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
| `chromeBrowserPssKb` | {'int': 3278} |
| `chromeGpuPssKb` | {'int': 3278} |
| `chromeOtherPssKb` | {'int': 3278} |
| `chromeProcesses` | {'int': 3278} |
| `chromeProfiles` | {'int': 3278} |
| `chromeRendererMaxPssKb` | {'int': 3278} |
| `chromeRendererPssKb` | {'int': 3278} |
| `chromeRenderers` | {'int': 3278} |
| `chromeTabs` | {'int': 3278} |
| `chromeTabsProbedProfiles` | {'int': 3278} |
| `chromeUtilityPssKb` | {'int': 3278} |
| `desktopPssKb` | {'int': 3278} |
| `hostPssKb` | {'int': 3278} |
| `initMode` | {'str': 3278} |
| `kind` | {'str': 3278} |
| `memAvailableKb` | {'int': 3278} |
| `memTotalKb` | {'int': 3278} |
| `memoryTuning` | {'bool': 3278} |
| `otherPssKb` | {'int': 3278} |
| `processes` | {'int': 3278} |
| `pssFallbackProcesses` | {'int': 3278} |
| `pssShmemKb` | {'int': 3278} |
| `shmemKb` | {'int': 3278} |
| `systemdProcesses` | {'int': 3278} |
| `systemdPssKb` | {'int': 3278} |
| `tmpfsDevShmKb` | {'int': 3278} |
| `tmpfsOtherKb` | {'int': 3278} |
| `tmpfsRunKb` | {'int': 3278} |
| `tmpfsRunUserKb` | {'int': 3278} |
| `tmpfsTailnetKb` | {'int': 3278} |
| `tmpfsTotalUsedKb` | {'int': 3278} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3278} |
| `boundedLogPssKb` | {'int': 3278} |
| `boxNodeOtherPssKb` | {'int': 3278} |
| `boxSystemPssKb` | {'int': 3278} |
| `cookiePersistPssKb` | {'int': 3278} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3278} |
| `desktopOtherPssKb` | {'int': 3278} |
| `egressTunnelPssKb` | {'int': 3278} |
| `execDaemonPrimaryPssKb` | {'int': 3278} |
| `execDaemonWindowProcesses` | {'int': 3278} |
| `execDaemonWindowPssKb` | {'int': 3278} |
| `exitWatchPssKb` | {'int': 3278} |
| `kind` | {'str': 3278} |
| `memoryTuning` | {'bool': 3278} |
| `memoryWatchPssKb` | {'int': 3278} |
| `picomPssKb` | {'int': 3278} |
| `playwrightServerPssKb` | {'int': 3278} |
| `playwrightWorkerPssKb` | {'int': 3278} |
| `sandHostPssKb` | {'int': 3278} |
| `sessionSyncPssKb` | {'int': 3278} |
| `storeFusePssKb` | {'int': 3278} |
| `supervisorPssKb` | {'int': 3278} |
| `systemdJournaldPssKb` | {'int': 3278} |
| `systemdOtherPssKb` | {'int': 3278} |
| `trustAnchorsPssKb` | {'int': 3278} |
| `uaGovernorPssKb` | {'int': 3278} |
| `unrecognizedNodeProcesses` | {'int': 3278} |
| `unrecognizedNodePssKb` | {'int': 3278} |
| `unrecognizedOtherPssKb` | {'int': 3278} |
| `webBotAuthPssKb` | {'int': 3278} |
| `websockifyPssKb` | {'int': 3278} |
| `windowRouterPssKb` | {'int': 3278} |
| `x11vncPssKb` | {'int': 3278} |
| `xfcePanelPssKb` | {'int': 3278} |
| `xfwm4PssKb` | {'int': 3278} |
| `xvfbPssKb` | {'int': 3278} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 677} |
| `kind` | {'str': 677} |
| `source` | {'str': 677} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3278 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
