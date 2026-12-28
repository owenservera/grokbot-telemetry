# sandbox_telemetry_parse — 2026-12-29 00:50:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=718115 lines=1028
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 463 |
| `process_role_sample` | 463 |
| `store_fuse_start` | 94 |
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
| `chromeBrowserPssKb` | {'int': 463} |
| `chromeGpuPssKb` | {'int': 463} |
| `chromeOtherPssKb` | {'int': 463} |
| `chromeProcesses` | {'int': 463} |
| `chromeProfiles` | {'int': 463} |
| `chromeRendererMaxPssKb` | {'int': 463} |
| `chromeRendererPssKb` | {'int': 463} |
| `chromeRenderers` | {'int': 463} |
| `chromeTabs` | {'int': 463} |
| `chromeTabsProbedProfiles` | {'int': 463} |
| `chromeUtilityPssKb` | {'int': 463} |
| `desktopPssKb` | {'int': 463} |
| `hostPssKb` | {'int': 463} |
| `initMode` | {'str': 463} |
| `kind` | {'str': 463} |
| `memAvailableKb` | {'int': 463} |
| `memTotalKb` | {'int': 463} |
| `memoryTuning` | {'bool': 463} |
| `otherPssKb` | {'int': 463} |
| `processes` | {'int': 463} |
| `pssFallbackProcesses` | {'int': 463} |
| `pssShmemKb` | {'int': 463} |
| `shmemKb` | {'int': 463} |
| `systemdProcesses` | {'int': 463} |
| `systemdPssKb` | {'int': 463} |
| `tmpfsDevShmKb` | {'int': 463} |
| `tmpfsOtherKb` | {'int': 463} |
| `tmpfsRunKb` | {'int': 463} |
| `tmpfsRunUserKb` | {'int': 463} |
| `tmpfsTailnetKb` | {'int': 463} |
| `tmpfsTotalUsedKb` | {'int': 463} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 463} |
| `boundedLogPssKb` | {'int': 463} |
| `boxNodeOtherPssKb` | {'int': 463} |
| `boxSystemPssKb` | {'int': 463} |
| `cookiePersistPssKb` | {'int': 463} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 463} |
| `desktopOtherPssKb` | {'int': 463} |
| `egressTunnelPssKb` | {'int': 463} |
| `execDaemonPrimaryPssKb` | {'int': 463} |
| `execDaemonWindowProcesses` | {'int': 463} |
| `execDaemonWindowPssKb` | {'int': 463} |
| `exitWatchPssKb` | {'int': 463} |
| `kind` | {'str': 463} |
| `memoryTuning` | {'bool': 463} |
| `memoryWatchPssKb` | {'int': 463} |
| `picomPssKb` | {'int': 463} |
| `playwrightServerPssKb` | {'int': 463} |
| `playwrightWorkerPssKb` | {'int': 463} |
| `sandHostPssKb` | {'int': 463} |
| `sessionSyncPssKb` | {'int': 463} |
| `storeFusePssKb` | {'int': 463} |
| `supervisorPssKb` | {'int': 463} |
| `systemdJournaldPssKb` | {'int': 463} |
| `systemdOtherPssKb` | {'int': 463} |
| `trustAnchorsPssKb` | {'int': 463} |
| `uaGovernorPssKb` | {'int': 463} |
| `unrecognizedNodeProcesses` | {'int': 463} |
| `unrecognizedNodePssKb` | {'int': 463} |
| `unrecognizedOtherPssKb` | {'int': 463} |
| `webBotAuthPssKb` | {'int': 463} |
| `websockifyPssKb` | {'int': 463} |
| `windowRouterPssKb` | {'int': 463} |
| `x11vncPssKb` | {'int': 463} |
| `xfcePanelPssKb` | {'int': 463} |
| `xfwm4PssKb` | {'int': 463} |
| `xvfbPssKb` | {'int': 463} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 94} |
| `kind` | {'str': 94} |
| `source` | {'str': 94} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=463 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
