# sandbox_telemetry_parse — 2026-12-28 23:41:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=640625 lines=919
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 413 |
| `process_role_sample` | 413 |
| `store_fuse_start` | 85 |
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
| `chromeBrowserPssKb` | {'int': 413} |
| `chromeGpuPssKb` | {'int': 413} |
| `chromeOtherPssKb` | {'int': 413} |
| `chromeProcesses` | {'int': 413} |
| `chromeProfiles` | {'int': 413} |
| `chromeRendererMaxPssKb` | {'int': 413} |
| `chromeRendererPssKb` | {'int': 413} |
| `chromeRenderers` | {'int': 413} |
| `chromeTabs` | {'int': 413} |
| `chromeTabsProbedProfiles` | {'int': 413} |
| `chromeUtilityPssKb` | {'int': 413} |
| `desktopPssKb` | {'int': 413} |
| `hostPssKb` | {'int': 413} |
| `initMode` | {'str': 413} |
| `kind` | {'str': 413} |
| `memAvailableKb` | {'int': 413} |
| `memTotalKb` | {'int': 413} |
| `memoryTuning` | {'bool': 413} |
| `otherPssKb` | {'int': 413} |
| `processes` | {'int': 413} |
| `pssFallbackProcesses` | {'int': 413} |
| `pssShmemKb` | {'int': 413} |
| `shmemKb` | {'int': 413} |
| `systemdProcesses` | {'int': 413} |
| `systemdPssKb` | {'int': 413} |
| `tmpfsDevShmKb` | {'int': 413} |
| `tmpfsOtherKb` | {'int': 413} |
| `tmpfsRunKb` | {'int': 413} |
| `tmpfsRunUserKb` | {'int': 413} |
| `tmpfsTailnetKb` | {'int': 413} |
| `tmpfsTotalUsedKb` | {'int': 413} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 413} |
| `boundedLogPssKb` | {'int': 413} |
| `boxNodeOtherPssKb` | {'int': 413} |
| `boxSystemPssKb` | {'int': 413} |
| `cookiePersistPssKb` | {'int': 413} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 413} |
| `desktopOtherPssKb` | {'int': 413} |
| `egressTunnelPssKb` | {'int': 413} |
| `execDaemonPrimaryPssKb` | {'int': 413} |
| `execDaemonWindowProcesses` | {'int': 413} |
| `execDaemonWindowPssKb` | {'int': 413} |
| `exitWatchPssKb` | {'int': 413} |
| `kind` | {'str': 413} |
| `memoryTuning` | {'bool': 413} |
| `memoryWatchPssKb` | {'int': 413} |
| `picomPssKb` | {'int': 413} |
| `playwrightServerPssKb` | {'int': 413} |
| `playwrightWorkerPssKb` | {'int': 413} |
| `sandHostPssKb` | {'int': 413} |
| `sessionSyncPssKb` | {'int': 413} |
| `storeFusePssKb` | {'int': 413} |
| `supervisorPssKb` | {'int': 413} |
| `systemdJournaldPssKb` | {'int': 413} |
| `systemdOtherPssKb` | {'int': 413} |
| `trustAnchorsPssKb` | {'int': 413} |
| `uaGovernorPssKb` | {'int': 413} |
| `unrecognizedNodeProcesses` | {'int': 413} |
| `unrecognizedNodePssKb` | {'int': 413} |
| `unrecognizedOtherPssKb` | {'int': 413} |
| `webBotAuthPssKb` | {'int': 413} |
| `websockifyPssKb` | {'int': 413} |
| `windowRouterPssKb` | {'int': 413} |
| `x11vncPssKb` | {'int': 413} |
| `xfcePanelPssKb` | {'int': 413} |
| `xfwm4PssKb` | {'int': 413} |
| `xvfbPssKb` | {'int': 413} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 85} |
| `kind` | {'str': 85} |
| `source` | {'str': 85} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=413 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
