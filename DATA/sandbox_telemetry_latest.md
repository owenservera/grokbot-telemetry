# sandbox_telemetry_parse — 2026-12-29 05:50:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1051502 lines=1504
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 678 |
| `process_role_sample` | 678 |
| `store_fuse_start` | 140 |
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
| `chromeBrowserPssKb` | {'int': 678} |
| `chromeGpuPssKb` | {'int': 678} |
| `chromeOtherPssKb` | {'int': 678} |
| `chromeProcesses` | {'int': 678} |
| `chromeProfiles` | {'int': 678} |
| `chromeRendererMaxPssKb` | {'int': 678} |
| `chromeRendererPssKb` | {'int': 678} |
| `chromeRenderers` | {'int': 678} |
| `chromeTabs` | {'int': 678} |
| `chromeTabsProbedProfiles` | {'int': 678} |
| `chromeUtilityPssKb` | {'int': 678} |
| `desktopPssKb` | {'int': 678} |
| `hostPssKb` | {'int': 678} |
| `initMode` | {'str': 678} |
| `kind` | {'str': 678} |
| `memAvailableKb` | {'int': 678} |
| `memTotalKb` | {'int': 678} |
| `memoryTuning` | {'bool': 678} |
| `otherPssKb` | {'int': 678} |
| `processes` | {'int': 678} |
| `pssFallbackProcesses` | {'int': 678} |
| `pssShmemKb` | {'int': 678} |
| `shmemKb` | {'int': 678} |
| `systemdProcesses` | {'int': 678} |
| `systemdPssKb` | {'int': 678} |
| `tmpfsDevShmKb` | {'int': 678} |
| `tmpfsOtherKb` | {'int': 678} |
| `tmpfsRunKb` | {'int': 678} |
| `tmpfsRunUserKb` | {'int': 678} |
| `tmpfsTailnetKb` | {'int': 678} |
| `tmpfsTotalUsedKb` | {'int': 678} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 678} |
| `boundedLogPssKb` | {'int': 678} |
| `boxNodeOtherPssKb` | {'int': 678} |
| `boxSystemPssKb` | {'int': 678} |
| `cookiePersistPssKb` | {'int': 678} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 678} |
| `desktopOtherPssKb` | {'int': 678} |
| `egressTunnelPssKb` | {'int': 678} |
| `execDaemonPrimaryPssKb` | {'int': 678} |
| `execDaemonWindowProcesses` | {'int': 678} |
| `execDaemonWindowPssKb` | {'int': 678} |
| `exitWatchPssKb` | {'int': 678} |
| `kind` | {'str': 678} |
| `memoryTuning` | {'bool': 678} |
| `memoryWatchPssKb` | {'int': 678} |
| `picomPssKb` | {'int': 678} |
| `playwrightServerPssKb` | {'int': 678} |
| `playwrightWorkerPssKb` | {'int': 678} |
| `sandHostPssKb` | {'int': 678} |
| `sessionSyncPssKb` | {'int': 678} |
| `storeFusePssKb` | {'int': 678} |
| `supervisorPssKb` | {'int': 678} |
| `systemdJournaldPssKb` | {'int': 678} |
| `systemdOtherPssKb` | {'int': 678} |
| `trustAnchorsPssKb` | {'int': 678} |
| `uaGovernorPssKb` | {'int': 678} |
| `unrecognizedNodeProcesses` | {'int': 678} |
| `unrecognizedNodePssKb` | {'int': 678} |
| `unrecognizedOtherPssKb` | {'int': 678} |
| `webBotAuthPssKb` | {'int': 678} |
| `websockifyPssKb` | {'int': 678} |
| `windowRouterPssKb` | {'int': 678} |
| `x11vncPssKb` | {'int': 678} |
| `xfcePanelPssKb` | {'int': 678} |
| `xfwm4PssKb` | {'int': 678} |
| `xvfbPssKb` | {'int': 678} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 140} |
| `kind` | {'str': 140} |
| `source` | {'str': 140} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=678 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
