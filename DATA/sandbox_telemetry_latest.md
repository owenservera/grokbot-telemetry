# sandbox_telemetry_parse — 2026-12-29 16:02:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1709743 lines=2441
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1103 |
| `process_role_sample` | 1103 |
| `store_fuse_start` | 227 |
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
| `chromeBrowserPssKb` | {'int': 1103} |
| `chromeGpuPssKb` | {'int': 1103} |
| `chromeOtherPssKb` | {'int': 1103} |
| `chromeProcesses` | {'int': 1103} |
| `chromeProfiles` | {'int': 1103} |
| `chromeRendererMaxPssKb` | {'int': 1103} |
| `chromeRendererPssKb` | {'int': 1103} |
| `chromeRenderers` | {'int': 1103} |
| `chromeTabs` | {'int': 1103} |
| `chromeTabsProbedProfiles` | {'int': 1103} |
| `chromeUtilityPssKb` | {'int': 1103} |
| `desktopPssKb` | {'int': 1103} |
| `hostPssKb` | {'int': 1103} |
| `initMode` | {'str': 1103} |
| `kind` | {'str': 1103} |
| `memAvailableKb` | {'int': 1103} |
| `memTotalKb` | {'int': 1103} |
| `memoryTuning` | {'bool': 1103} |
| `otherPssKb` | {'int': 1103} |
| `processes` | {'int': 1103} |
| `pssFallbackProcesses` | {'int': 1103} |
| `pssShmemKb` | {'int': 1103} |
| `shmemKb` | {'int': 1103} |
| `systemdProcesses` | {'int': 1103} |
| `systemdPssKb` | {'int': 1103} |
| `tmpfsDevShmKb` | {'int': 1103} |
| `tmpfsOtherKb` | {'int': 1103} |
| `tmpfsRunKb` | {'int': 1103} |
| `tmpfsRunUserKb` | {'int': 1103} |
| `tmpfsTailnetKb` | {'int': 1103} |
| `tmpfsTotalUsedKb` | {'int': 1103} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1103} |
| `boundedLogPssKb` | {'int': 1103} |
| `boxNodeOtherPssKb` | {'int': 1103} |
| `boxSystemPssKb` | {'int': 1103} |
| `cookiePersistPssKb` | {'int': 1103} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1103} |
| `desktopOtherPssKb` | {'int': 1103} |
| `egressTunnelPssKb` | {'int': 1103} |
| `execDaemonPrimaryPssKb` | {'int': 1103} |
| `execDaemonWindowProcesses` | {'int': 1103} |
| `execDaemonWindowPssKb` | {'int': 1103} |
| `exitWatchPssKb` | {'int': 1103} |
| `kind` | {'str': 1103} |
| `memoryTuning` | {'bool': 1103} |
| `memoryWatchPssKb` | {'int': 1103} |
| `picomPssKb` | {'int': 1103} |
| `playwrightServerPssKb` | {'int': 1103} |
| `playwrightWorkerPssKb` | {'int': 1103} |
| `sandHostPssKb` | {'int': 1103} |
| `sessionSyncPssKb` | {'int': 1103} |
| `storeFusePssKb` | {'int': 1103} |
| `supervisorPssKb` | {'int': 1103} |
| `systemdJournaldPssKb` | {'int': 1103} |
| `systemdOtherPssKb` | {'int': 1103} |
| `trustAnchorsPssKb` | {'int': 1103} |
| `uaGovernorPssKb` | {'int': 1103} |
| `unrecognizedNodeProcesses` | {'int': 1103} |
| `unrecognizedNodePssKb` | {'int': 1103} |
| `unrecognizedOtherPssKb` | {'int': 1103} |
| `webBotAuthPssKb` | {'int': 1103} |
| `websockifyPssKb` | {'int': 1103} |
| `windowRouterPssKb` | {'int': 1103} |
| `x11vncPssKb` | {'int': 1103} |
| `xfcePanelPssKb` | {'int': 1103} |
| `xfwm4PssKb` | {'int': 1103} |
| `xvfbPssKb` | {'int': 1103} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 227} |
| `kind` | {'str': 227} |
| `source` | {'str': 227} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1103 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
