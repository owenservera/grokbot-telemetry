# sandbox_telemetry_parse — 2026-12-31 10:08:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4486253 lines=6386
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2895 |
| `process_role_sample` | 2895 |
| `store_fuse_start` | 584 |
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
| `chromeBrowserPssKb` | {'int': 2895} |
| `chromeGpuPssKb` | {'int': 2895} |
| `chromeOtherPssKb` | {'int': 2895} |
| `chromeProcesses` | {'int': 2895} |
| `chromeProfiles` | {'int': 2895} |
| `chromeRendererMaxPssKb` | {'int': 2895} |
| `chromeRendererPssKb` | {'int': 2895} |
| `chromeRenderers` | {'int': 2895} |
| `chromeTabs` | {'int': 2895} |
| `chromeTabsProbedProfiles` | {'int': 2895} |
| `chromeUtilityPssKb` | {'int': 2895} |
| `desktopPssKb` | {'int': 2895} |
| `hostPssKb` | {'int': 2895} |
| `initMode` | {'str': 2895} |
| `kind` | {'str': 2895} |
| `memAvailableKb` | {'int': 2895} |
| `memTotalKb` | {'int': 2895} |
| `memoryTuning` | {'bool': 2895} |
| `otherPssKb` | {'int': 2895} |
| `processes` | {'int': 2895} |
| `pssFallbackProcesses` | {'int': 2895} |
| `pssShmemKb` | {'int': 2895} |
| `shmemKb` | {'int': 2895} |
| `systemdProcesses` | {'int': 2895} |
| `systemdPssKb` | {'int': 2895} |
| `tmpfsDevShmKb` | {'int': 2895} |
| `tmpfsOtherKb` | {'int': 2895} |
| `tmpfsRunKb` | {'int': 2895} |
| `tmpfsRunUserKb` | {'int': 2895} |
| `tmpfsTailnetKb` | {'int': 2895} |
| `tmpfsTotalUsedKb` | {'int': 2895} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2895} |
| `boundedLogPssKb` | {'int': 2895} |
| `boxNodeOtherPssKb` | {'int': 2895} |
| `boxSystemPssKb` | {'int': 2895} |
| `cookiePersistPssKb` | {'int': 2895} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2895} |
| `desktopOtherPssKb` | {'int': 2895} |
| `egressTunnelPssKb` | {'int': 2895} |
| `execDaemonPrimaryPssKb` | {'int': 2895} |
| `execDaemonWindowProcesses` | {'int': 2895} |
| `execDaemonWindowPssKb` | {'int': 2895} |
| `exitWatchPssKb` | {'int': 2895} |
| `kind` | {'str': 2895} |
| `memoryTuning` | {'bool': 2895} |
| `memoryWatchPssKb` | {'int': 2895} |
| `picomPssKb` | {'int': 2895} |
| `playwrightServerPssKb` | {'int': 2895} |
| `playwrightWorkerPssKb` | {'int': 2895} |
| `sandHostPssKb` | {'int': 2895} |
| `sessionSyncPssKb` | {'int': 2895} |
| `storeFusePssKb` | {'int': 2895} |
| `supervisorPssKb` | {'int': 2895} |
| `systemdJournaldPssKb` | {'int': 2895} |
| `systemdOtherPssKb` | {'int': 2895} |
| `trustAnchorsPssKb` | {'int': 2895} |
| `uaGovernorPssKb` | {'int': 2895} |
| `unrecognizedNodeProcesses` | {'int': 2895} |
| `unrecognizedNodePssKb` | {'int': 2895} |
| `unrecognizedOtherPssKb` | {'int': 2895} |
| `webBotAuthPssKb` | {'int': 2895} |
| `websockifyPssKb` | {'int': 2895} |
| `windowRouterPssKb` | {'int': 2895} |
| `x11vncPssKb` | {'int': 2895} |
| `xfcePanelPssKb` | {'int': 2895} |
| `xfwm4PssKb` | {'int': 2895} |
| `xvfbPssKb` | {'int': 2895} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 584} |
| `kind` | {'str': 584} |
| `source` | {'str': 584} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2895 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
