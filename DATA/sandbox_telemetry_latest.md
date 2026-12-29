# sandbox_telemetry_parse — 2026-12-30 00:13:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2266780 lines=3223
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1463 |
| `process_role_sample` | 1463 |
| `store_fuse_start` | 289 |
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
| `chromeBrowserPssKb` | {'int': 1463} |
| `chromeGpuPssKb` | {'int': 1463} |
| `chromeOtherPssKb` | {'int': 1463} |
| `chromeProcesses` | {'int': 1463} |
| `chromeProfiles` | {'int': 1463} |
| `chromeRendererMaxPssKb` | {'int': 1463} |
| `chromeRendererPssKb` | {'int': 1463} |
| `chromeRenderers` | {'int': 1463} |
| `chromeTabs` | {'int': 1463} |
| `chromeTabsProbedProfiles` | {'int': 1463} |
| `chromeUtilityPssKb` | {'int': 1463} |
| `desktopPssKb` | {'int': 1463} |
| `hostPssKb` | {'int': 1463} |
| `initMode` | {'str': 1463} |
| `kind` | {'str': 1463} |
| `memAvailableKb` | {'int': 1463} |
| `memTotalKb` | {'int': 1463} |
| `memoryTuning` | {'bool': 1463} |
| `otherPssKb` | {'int': 1463} |
| `processes` | {'int': 1463} |
| `pssFallbackProcesses` | {'int': 1463} |
| `pssShmemKb` | {'int': 1463} |
| `shmemKb` | {'int': 1463} |
| `systemdProcesses` | {'int': 1463} |
| `systemdPssKb` | {'int': 1463} |
| `tmpfsDevShmKb` | {'int': 1463} |
| `tmpfsOtherKb` | {'int': 1463} |
| `tmpfsRunKb` | {'int': 1463} |
| `tmpfsRunUserKb` | {'int': 1463} |
| `tmpfsTailnetKb` | {'int': 1463} |
| `tmpfsTotalUsedKb` | {'int': 1463} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1463} |
| `boundedLogPssKb` | {'int': 1463} |
| `boxNodeOtherPssKb` | {'int': 1463} |
| `boxSystemPssKb` | {'int': 1463} |
| `cookiePersistPssKb` | {'int': 1463} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1463} |
| `desktopOtherPssKb` | {'int': 1463} |
| `egressTunnelPssKb` | {'int': 1463} |
| `execDaemonPrimaryPssKb` | {'int': 1463} |
| `execDaemonWindowProcesses` | {'int': 1463} |
| `execDaemonWindowPssKb` | {'int': 1463} |
| `exitWatchPssKb` | {'int': 1463} |
| `kind` | {'str': 1463} |
| `memoryTuning` | {'bool': 1463} |
| `memoryWatchPssKb` | {'int': 1463} |
| `picomPssKb` | {'int': 1463} |
| `playwrightServerPssKb` | {'int': 1463} |
| `playwrightWorkerPssKb` | {'int': 1463} |
| `sandHostPssKb` | {'int': 1463} |
| `sessionSyncPssKb` | {'int': 1463} |
| `storeFusePssKb` | {'int': 1463} |
| `supervisorPssKb` | {'int': 1463} |
| `systemdJournaldPssKb` | {'int': 1463} |
| `systemdOtherPssKb` | {'int': 1463} |
| `trustAnchorsPssKb` | {'int': 1463} |
| `uaGovernorPssKb` | {'int': 1463} |
| `unrecognizedNodeProcesses` | {'int': 1463} |
| `unrecognizedNodePssKb` | {'int': 1463} |
| `unrecognizedOtherPssKb` | {'int': 1463} |
| `webBotAuthPssKb` | {'int': 1463} |
| `websockifyPssKb` | {'int': 1463} |
| `windowRouterPssKb` | {'int': 1463} |
| `x11vncPssKb` | {'int': 1463} |
| `xfcePanelPssKb` | {'int': 1463} |
| `xfwm4PssKb` | {'int': 1463} |
| `xvfbPssKb` | {'int': 1463} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 289} |
| `kind` | {'str': 289} |
| `source` | {'str': 289} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1463 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
