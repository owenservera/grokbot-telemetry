# sandbox_telemetry_parse — 2026-12-30 16:07:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3327667 lines=4725
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2148 |
| `process_role_sample` | 2148 |
| `store_fuse_start` | 421 |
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
| `chromeBrowserPssKb` | {'int': 2148} |
| `chromeGpuPssKb` | {'int': 2148} |
| `chromeOtherPssKb` | {'int': 2148} |
| `chromeProcesses` | {'int': 2148} |
| `chromeProfiles` | {'int': 2148} |
| `chromeRendererMaxPssKb` | {'int': 2148} |
| `chromeRendererPssKb` | {'int': 2148} |
| `chromeRenderers` | {'int': 2148} |
| `chromeTabs` | {'int': 2148} |
| `chromeTabsProbedProfiles` | {'int': 2148} |
| `chromeUtilityPssKb` | {'int': 2148} |
| `desktopPssKb` | {'int': 2148} |
| `hostPssKb` | {'int': 2148} |
| `initMode` | {'str': 2148} |
| `kind` | {'str': 2148} |
| `memAvailableKb` | {'int': 2148} |
| `memTotalKb` | {'int': 2148} |
| `memoryTuning` | {'bool': 2148} |
| `otherPssKb` | {'int': 2148} |
| `processes` | {'int': 2148} |
| `pssFallbackProcesses` | {'int': 2148} |
| `pssShmemKb` | {'int': 2148} |
| `shmemKb` | {'int': 2148} |
| `systemdProcesses` | {'int': 2148} |
| `systemdPssKb` | {'int': 2148} |
| `tmpfsDevShmKb` | {'int': 2148} |
| `tmpfsOtherKb` | {'int': 2148} |
| `tmpfsRunKb` | {'int': 2148} |
| `tmpfsRunUserKb` | {'int': 2148} |
| `tmpfsTailnetKb` | {'int': 2148} |
| `tmpfsTotalUsedKb` | {'int': 2148} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2148} |
| `boundedLogPssKb` | {'int': 2148} |
| `boxNodeOtherPssKb` | {'int': 2148} |
| `boxSystemPssKb` | {'int': 2148} |
| `cookiePersistPssKb` | {'int': 2148} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2148} |
| `desktopOtherPssKb` | {'int': 2148} |
| `egressTunnelPssKb` | {'int': 2148} |
| `execDaemonPrimaryPssKb` | {'int': 2148} |
| `execDaemonWindowProcesses` | {'int': 2148} |
| `execDaemonWindowPssKb` | {'int': 2148} |
| `exitWatchPssKb` | {'int': 2148} |
| `kind` | {'str': 2148} |
| `memoryTuning` | {'bool': 2148} |
| `memoryWatchPssKb` | {'int': 2148} |
| `picomPssKb` | {'int': 2148} |
| `playwrightServerPssKb` | {'int': 2148} |
| `playwrightWorkerPssKb` | {'int': 2148} |
| `sandHostPssKb` | {'int': 2148} |
| `sessionSyncPssKb` | {'int': 2148} |
| `storeFusePssKb` | {'int': 2148} |
| `supervisorPssKb` | {'int': 2148} |
| `systemdJournaldPssKb` | {'int': 2148} |
| `systemdOtherPssKb` | {'int': 2148} |
| `trustAnchorsPssKb` | {'int': 2148} |
| `uaGovernorPssKb` | {'int': 2148} |
| `unrecognizedNodeProcesses` | {'int': 2148} |
| `unrecognizedNodePssKb` | {'int': 2148} |
| `unrecognizedOtherPssKb` | {'int': 2148} |
| `webBotAuthPssKb` | {'int': 2148} |
| `websockifyPssKb` | {'int': 2148} |
| `windowRouterPssKb` | {'int': 2148} |
| `x11vncPssKb` | {'int': 2148} |
| `xfcePanelPssKb` | {'int': 2148} |
| `xfwm4PssKb` | {'int': 2148} |
| `xvfbPssKb` | {'int': 2148} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 421} |
| `kind` | {'str': 421} |
| `source` | {'str': 421} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2148 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
