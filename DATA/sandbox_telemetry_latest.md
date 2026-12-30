# sandbox_telemetry_parse — 2026-12-30 07:19:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2758771 lines=3914
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1781 |
| `process_role_sample` | 1781 |
| `store_fuse_start` | 344 |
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
| `chromeBrowserPssKb` | {'int': 1781} |
| `chromeGpuPssKb` | {'int': 1781} |
| `chromeOtherPssKb` | {'int': 1781} |
| `chromeProcesses` | {'int': 1781} |
| `chromeProfiles` | {'int': 1781} |
| `chromeRendererMaxPssKb` | {'int': 1781} |
| `chromeRendererPssKb` | {'int': 1781} |
| `chromeRenderers` | {'int': 1781} |
| `chromeTabs` | {'int': 1781} |
| `chromeTabsProbedProfiles` | {'int': 1781} |
| `chromeUtilityPssKb` | {'int': 1781} |
| `desktopPssKb` | {'int': 1781} |
| `hostPssKb` | {'int': 1781} |
| `initMode` | {'str': 1781} |
| `kind` | {'str': 1781} |
| `memAvailableKb` | {'int': 1781} |
| `memTotalKb` | {'int': 1781} |
| `memoryTuning` | {'bool': 1781} |
| `otherPssKb` | {'int': 1781} |
| `processes` | {'int': 1781} |
| `pssFallbackProcesses` | {'int': 1781} |
| `pssShmemKb` | {'int': 1781} |
| `shmemKb` | {'int': 1781} |
| `systemdProcesses` | {'int': 1781} |
| `systemdPssKb` | {'int': 1781} |
| `tmpfsDevShmKb` | {'int': 1781} |
| `tmpfsOtherKb` | {'int': 1781} |
| `tmpfsRunKb` | {'int': 1781} |
| `tmpfsRunUserKb` | {'int': 1781} |
| `tmpfsTailnetKb` | {'int': 1781} |
| `tmpfsTotalUsedKb` | {'int': 1781} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1781} |
| `boundedLogPssKb` | {'int': 1781} |
| `boxNodeOtherPssKb` | {'int': 1781} |
| `boxSystemPssKb` | {'int': 1781} |
| `cookiePersistPssKb` | {'int': 1781} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1781} |
| `desktopOtherPssKb` | {'int': 1781} |
| `egressTunnelPssKb` | {'int': 1781} |
| `execDaemonPrimaryPssKb` | {'int': 1781} |
| `execDaemonWindowProcesses` | {'int': 1781} |
| `execDaemonWindowPssKb` | {'int': 1781} |
| `exitWatchPssKb` | {'int': 1781} |
| `kind` | {'str': 1781} |
| `memoryTuning` | {'bool': 1781} |
| `memoryWatchPssKb` | {'int': 1781} |
| `picomPssKb` | {'int': 1781} |
| `playwrightServerPssKb` | {'int': 1781} |
| `playwrightWorkerPssKb` | {'int': 1781} |
| `sandHostPssKb` | {'int': 1781} |
| `sessionSyncPssKb` | {'int': 1781} |
| `storeFusePssKb` | {'int': 1781} |
| `supervisorPssKb` | {'int': 1781} |
| `systemdJournaldPssKb` | {'int': 1781} |
| `systemdOtherPssKb` | {'int': 1781} |
| `trustAnchorsPssKb` | {'int': 1781} |
| `uaGovernorPssKb` | {'int': 1781} |
| `unrecognizedNodeProcesses` | {'int': 1781} |
| `unrecognizedNodePssKb` | {'int': 1781} |
| `unrecognizedOtherPssKb` | {'int': 1781} |
| `webBotAuthPssKb` | {'int': 1781} |
| `websockifyPssKb` | {'int': 1781} |
| `windowRouterPssKb` | {'int': 1781} |
| `x11vncPssKb` | {'int': 1781} |
| `xfcePanelPssKb` | {'int': 1781} |
| `xfwm4PssKb` | {'int': 1781} |
| `xvfbPssKb` | {'int': 1781} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 344} |
| `kind` | {'str': 344} |
| `source` | {'str': 344} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1781 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
