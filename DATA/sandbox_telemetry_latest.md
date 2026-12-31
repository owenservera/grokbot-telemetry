# sandbox_telemetry_parse — 2026-12-31 10:04:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4480117 lines=6378
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2891 |
| `process_role_sample` | 2891 |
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
| `chromeBrowserPssKb` | {'int': 2891} |
| `chromeGpuPssKb` | {'int': 2891} |
| `chromeOtherPssKb` | {'int': 2891} |
| `chromeProcesses` | {'int': 2891} |
| `chromeProfiles` | {'int': 2891} |
| `chromeRendererMaxPssKb` | {'int': 2891} |
| `chromeRendererPssKb` | {'int': 2891} |
| `chromeRenderers` | {'int': 2891} |
| `chromeTabs` | {'int': 2891} |
| `chromeTabsProbedProfiles` | {'int': 2891} |
| `chromeUtilityPssKb` | {'int': 2891} |
| `desktopPssKb` | {'int': 2891} |
| `hostPssKb` | {'int': 2891} |
| `initMode` | {'str': 2891} |
| `kind` | {'str': 2891} |
| `memAvailableKb` | {'int': 2891} |
| `memTotalKb` | {'int': 2891} |
| `memoryTuning` | {'bool': 2891} |
| `otherPssKb` | {'int': 2891} |
| `processes` | {'int': 2891} |
| `pssFallbackProcesses` | {'int': 2891} |
| `pssShmemKb` | {'int': 2891} |
| `shmemKb` | {'int': 2891} |
| `systemdProcesses` | {'int': 2891} |
| `systemdPssKb` | {'int': 2891} |
| `tmpfsDevShmKb` | {'int': 2891} |
| `tmpfsOtherKb` | {'int': 2891} |
| `tmpfsRunKb` | {'int': 2891} |
| `tmpfsRunUserKb` | {'int': 2891} |
| `tmpfsTailnetKb` | {'int': 2891} |
| `tmpfsTotalUsedKb` | {'int': 2891} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2891} |
| `boundedLogPssKb` | {'int': 2891} |
| `boxNodeOtherPssKb` | {'int': 2891} |
| `boxSystemPssKb` | {'int': 2891} |
| `cookiePersistPssKb` | {'int': 2891} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2891} |
| `desktopOtherPssKb` | {'int': 2891} |
| `egressTunnelPssKb` | {'int': 2891} |
| `execDaemonPrimaryPssKb` | {'int': 2891} |
| `execDaemonWindowProcesses` | {'int': 2891} |
| `execDaemonWindowPssKb` | {'int': 2891} |
| `exitWatchPssKb` | {'int': 2891} |
| `kind` | {'str': 2891} |
| `memoryTuning` | {'bool': 2891} |
| `memoryWatchPssKb` | {'int': 2891} |
| `picomPssKb` | {'int': 2891} |
| `playwrightServerPssKb` | {'int': 2891} |
| `playwrightWorkerPssKb` | {'int': 2891} |
| `sandHostPssKb` | {'int': 2891} |
| `sessionSyncPssKb` | {'int': 2891} |
| `storeFusePssKb` | {'int': 2891} |
| `supervisorPssKb` | {'int': 2891} |
| `systemdJournaldPssKb` | {'int': 2891} |
| `systemdOtherPssKb` | {'int': 2891} |
| `trustAnchorsPssKb` | {'int': 2891} |
| `uaGovernorPssKb` | {'int': 2891} |
| `unrecognizedNodeProcesses` | {'int': 2891} |
| `unrecognizedNodePssKb` | {'int': 2891} |
| `unrecognizedOtherPssKb` | {'int': 2891} |
| `webBotAuthPssKb` | {'int': 2891} |
| `websockifyPssKb` | {'int': 2891} |
| `windowRouterPssKb` | {'int': 2891} |
| `x11vncPssKb` | {'int': 2891} |
| `xfcePanelPssKb` | {'int': 2891} |
| `xfwm4PssKb` | {'int': 2891} |
| `xvfbPssKb` | {'int': 2891} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 584} |
| `kind` | {'str': 584} |
| `source` | {'str': 584} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2891 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
