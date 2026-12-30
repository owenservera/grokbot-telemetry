# sandbox_telemetry_parse — 2026-12-30 21:39:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3687570 lines=5242
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2380 |
| `process_role_sample` | 2380 |
| `store_fuse_start` | 472 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2380} |
| `chromeGpuPssKb` | {'int': 2380} |
| `chromeOtherPssKb` | {'int': 2380} |
| `chromeProcesses` | {'int': 2380} |
| `chromeProfiles` | {'int': 2380} |
| `chromeRendererMaxPssKb` | {'int': 2380} |
| `chromeRendererPssKb` | {'int': 2380} |
| `chromeRenderers` | {'int': 2380} |
| `chromeTabs` | {'int': 2380} |
| `chromeTabsProbedProfiles` | {'int': 2380} |
| `chromeUtilityPssKb` | {'int': 2380} |
| `desktopPssKb` | {'int': 2380} |
| `hostPssKb` | {'int': 2380} |
| `initMode` | {'str': 2380} |
| `kind` | {'str': 2380} |
| `memAvailableKb` | {'int': 2380} |
| `memTotalKb` | {'int': 2380} |
| `memoryTuning` | {'bool': 2380} |
| `otherPssKb` | {'int': 2380} |
| `processes` | {'int': 2380} |
| `pssFallbackProcesses` | {'int': 2380} |
| `pssShmemKb` | {'int': 2380} |
| `shmemKb` | {'int': 2380} |
| `systemdProcesses` | {'int': 2380} |
| `systemdPssKb` | {'int': 2380} |
| `tmpfsDevShmKb` | {'int': 2380} |
| `tmpfsOtherKb` | {'int': 2380} |
| `tmpfsRunKb` | {'int': 2380} |
| `tmpfsRunUserKb` | {'int': 2380} |
| `tmpfsTailnetKb` | {'int': 2380} |
| `tmpfsTotalUsedKb` | {'int': 2380} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2380} |
| `boundedLogPssKb` | {'int': 2380} |
| `boxNodeOtherPssKb` | {'int': 2380} |
| `boxSystemPssKb` | {'int': 2380} |
| `cookiePersistPssKb` | {'int': 2380} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2380} |
| `desktopOtherPssKb` | {'int': 2380} |
| `egressTunnelPssKb` | {'int': 2380} |
| `execDaemonPrimaryPssKb` | {'int': 2380} |
| `execDaemonWindowProcesses` | {'int': 2380} |
| `execDaemonWindowPssKb` | {'int': 2380} |
| `exitWatchPssKb` | {'int': 2380} |
| `kind` | {'str': 2380} |
| `memoryTuning` | {'bool': 2380} |
| `memoryWatchPssKb` | {'int': 2380} |
| `picomPssKb` | {'int': 2380} |
| `playwrightServerPssKb` | {'int': 2380} |
| `playwrightWorkerPssKb` | {'int': 2380} |
| `sandHostPssKb` | {'int': 2380} |
| `sessionSyncPssKb` | {'int': 2380} |
| `storeFusePssKb` | {'int': 2380} |
| `supervisorPssKb` | {'int': 2380} |
| `systemdJournaldPssKb` | {'int': 2380} |
| `systemdOtherPssKb` | {'int': 2380} |
| `trustAnchorsPssKb` | {'int': 2380} |
| `uaGovernorPssKb` | {'int': 2380} |
| `unrecognizedNodeProcesses` | {'int': 2380} |
| `unrecognizedNodePssKb` | {'int': 2380} |
| `unrecognizedOtherPssKb` | {'int': 2380} |
| `webBotAuthPssKb` | {'int': 2380} |
| `websockifyPssKb` | {'int': 2380} |
| `windowRouterPssKb` | {'int': 2380} |
| `x11vncPssKb` | {'int': 2380} |
| `xfcePanelPssKb` | {'int': 2380} |
| `xfwm4PssKb` | {'int': 2380} |
| `xvfbPssKb` | {'int': 2380} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2380 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
