# sandbox_telemetry_parse — 2026-12-30 10:21:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2958614 lines=4198
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1910 |
| `process_role_sample` | 1910 |
| `store_fuse_start` | 370 |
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
| `chromeBrowserPssKb` | {'int': 1910} |
| `chromeGpuPssKb` | {'int': 1910} |
| `chromeOtherPssKb` | {'int': 1910} |
| `chromeProcesses` | {'int': 1910} |
| `chromeProfiles` | {'int': 1910} |
| `chromeRendererMaxPssKb` | {'int': 1910} |
| `chromeRendererPssKb` | {'int': 1910} |
| `chromeRenderers` | {'int': 1910} |
| `chromeTabs` | {'int': 1910} |
| `chromeTabsProbedProfiles` | {'int': 1910} |
| `chromeUtilityPssKb` | {'int': 1910} |
| `desktopPssKb` | {'int': 1910} |
| `hostPssKb` | {'int': 1910} |
| `initMode` | {'str': 1910} |
| `kind` | {'str': 1910} |
| `memAvailableKb` | {'int': 1910} |
| `memTotalKb` | {'int': 1910} |
| `memoryTuning` | {'bool': 1910} |
| `otherPssKb` | {'int': 1910} |
| `processes` | {'int': 1910} |
| `pssFallbackProcesses` | {'int': 1910} |
| `pssShmemKb` | {'int': 1910} |
| `shmemKb` | {'int': 1910} |
| `systemdProcesses` | {'int': 1910} |
| `systemdPssKb` | {'int': 1910} |
| `tmpfsDevShmKb` | {'int': 1910} |
| `tmpfsOtherKb` | {'int': 1910} |
| `tmpfsRunKb` | {'int': 1910} |
| `tmpfsRunUserKb` | {'int': 1910} |
| `tmpfsTailnetKb` | {'int': 1910} |
| `tmpfsTotalUsedKb` | {'int': 1910} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1910} |
| `boundedLogPssKb` | {'int': 1910} |
| `boxNodeOtherPssKb` | {'int': 1910} |
| `boxSystemPssKb` | {'int': 1910} |
| `cookiePersistPssKb` | {'int': 1910} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1910} |
| `desktopOtherPssKb` | {'int': 1910} |
| `egressTunnelPssKb` | {'int': 1910} |
| `execDaemonPrimaryPssKb` | {'int': 1910} |
| `execDaemonWindowProcesses` | {'int': 1910} |
| `execDaemonWindowPssKb` | {'int': 1910} |
| `exitWatchPssKb` | {'int': 1910} |
| `kind` | {'str': 1910} |
| `memoryTuning` | {'bool': 1910} |
| `memoryWatchPssKb` | {'int': 1910} |
| `picomPssKb` | {'int': 1910} |
| `playwrightServerPssKb` | {'int': 1910} |
| `playwrightWorkerPssKb` | {'int': 1910} |
| `sandHostPssKb` | {'int': 1910} |
| `sessionSyncPssKb` | {'int': 1910} |
| `storeFusePssKb` | {'int': 1910} |
| `supervisorPssKb` | {'int': 1910} |
| `systemdJournaldPssKb` | {'int': 1910} |
| `systemdOtherPssKb` | {'int': 1910} |
| `trustAnchorsPssKb` | {'int': 1910} |
| `uaGovernorPssKb` | {'int': 1910} |
| `unrecognizedNodeProcesses` | {'int': 1910} |
| `unrecognizedNodePssKb` | {'int': 1910} |
| `unrecognizedOtherPssKb` | {'int': 1910} |
| `webBotAuthPssKb` | {'int': 1910} |
| `websockifyPssKb` | {'int': 1910} |
| `windowRouterPssKb` | {'int': 1910} |
| `x11vncPssKb` | {'int': 1910} |
| `xfcePanelPssKb` | {'int': 1910} |
| `xfwm4PssKb` | {'int': 1910} |
| `xvfbPssKb` | {'int': 1910} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 370} |
| `kind` | {'str': 370} |
| `source` | {'str': 370} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1910 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
