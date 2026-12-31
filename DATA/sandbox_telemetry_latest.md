# sandbox_telemetry_parse — 2026-12-31 11:28:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4585204 lines=6524
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2959 |
| `process_role_sample` | 2959 |
| `store_fuse_start` | 594 |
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
| `chromeBrowserPssKb` | {'int': 2959} |
| `chromeGpuPssKb` | {'int': 2959} |
| `chromeOtherPssKb` | {'int': 2959} |
| `chromeProcesses` | {'int': 2959} |
| `chromeProfiles` | {'int': 2959} |
| `chromeRendererMaxPssKb` | {'int': 2959} |
| `chromeRendererPssKb` | {'int': 2959} |
| `chromeRenderers` | {'int': 2959} |
| `chromeTabs` | {'int': 2959} |
| `chromeTabsProbedProfiles` | {'int': 2959} |
| `chromeUtilityPssKb` | {'int': 2959} |
| `desktopPssKb` | {'int': 2959} |
| `hostPssKb` | {'int': 2959} |
| `initMode` | {'str': 2959} |
| `kind` | {'str': 2959} |
| `memAvailableKb` | {'int': 2959} |
| `memTotalKb` | {'int': 2959} |
| `memoryTuning` | {'bool': 2959} |
| `otherPssKb` | {'int': 2959} |
| `processes` | {'int': 2959} |
| `pssFallbackProcesses` | {'int': 2959} |
| `pssShmemKb` | {'int': 2959} |
| `shmemKb` | {'int': 2959} |
| `systemdProcesses` | {'int': 2959} |
| `systemdPssKb` | {'int': 2959} |
| `tmpfsDevShmKb` | {'int': 2959} |
| `tmpfsOtherKb` | {'int': 2959} |
| `tmpfsRunKb` | {'int': 2959} |
| `tmpfsRunUserKb` | {'int': 2959} |
| `tmpfsTailnetKb` | {'int': 2959} |
| `tmpfsTotalUsedKb` | {'int': 2959} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2959} |
| `boundedLogPssKb` | {'int': 2959} |
| `boxNodeOtherPssKb` | {'int': 2959} |
| `boxSystemPssKb` | {'int': 2959} |
| `cookiePersistPssKb` | {'int': 2959} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2959} |
| `desktopOtherPssKb` | {'int': 2959} |
| `egressTunnelPssKb` | {'int': 2959} |
| `execDaemonPrimaryPssKb` | {'int': 2959} |
| `execDaemonWindowProcesses` | {'int': 2959} |
| `execDaemonWindowPssKb` | {'int': 2959} |
| `exitWatchPssKb` | {'int': 2959} |
| `kind` | {'str': 2959} |
| `memoryTuning` | {'bool': 2959} |
| `memoryWatchPssKb` | {'int': 2959} |
| `picomPssKb` | {'int': 2959} |
| `playwrightServerPssKb` | {'int': 2959} |
| `playwrightWorkerPssKb` | {'int': 2959} |
| `sandHostPssKb` | {'int': 2959} |
| `sessionSyncPssKb` | {'int': 2959} |
| `storeFusePssKb` | {'int': 2959} |
| `supervisorPssKb` | {'int': 2959} |
| `systemdJournaldPssKb` | {'int': 2959} |
| `systemdOtherPssKb` | {'int': 2959} |
| `trustAnchorsPssKb` | {'int': 2959} |
| `uaGovernorPssKb` | {'int': 2959} |
| `unrecognizedNodeProcesses` | {'int': 2959} |
| `unrecognizedNodePssKb` | {'int': 2959} |
| `unrecognizedOtherPssKb` | {'int': 2959} |
| `webBotAuthPssKb` | {'int': 2959} |
| `websockifyPssKb` | {'int': 2959} |
| `windowRouterPssKb` | {'int': 2959} |
| `x11vncPssKb` | {'int': 2959} |
| `xfcePanelPssKb` | {'int': 2959} |
| `xfwm4PssKb` | {'int': 2959} |
| `xvfbPssKb` | {'int': 2959} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 594} |
| `kind` | {'str': 594} |
| `source` | {'str': 594} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2959 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
