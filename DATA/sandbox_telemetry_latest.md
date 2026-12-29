# sandbox_telemetry_parse — 2026-12-29 02:20:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=818845 lines=1170
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 528 |
| `process_role_sample` | 528 |
| `store_fuse_start` | 106 |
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
| `chromeBrowserPssKb` | {'int': 528} |
| `chromeGpuPssKb` | {'int': 528} |
| `chromeOtherPssKb` | {'int': 528} |
| `chromeProcesses` | {'int': 528} |
| `chromeProfiles` | {'int': 528} |
| `chromeRendererMaxPssKb` | {'int': 528} |
| `chromeRendererPssKb` | {'int': 528} |
| `chromeRenderers` | {'int': 528} |
| `chromeTabs` | {'int': 528} |
| `chromeTabsProbedProfiles` | {'int': 528} |
| `chromeUtilityPssKb` | {'int': 528} |
| `desktopPssKb` | {'int': 528} |
| `hostPssKb` | {'int': 528} |
| `initMode` | {'str': 528} |
| `kind` | {'str': 528} |
| `memAvailableKb` | {'int': 528} |
| `memTotalKb` | {'int': 528} |
| `memoryTuning` | {'bool': 528} |
| `otherPssKb` | {'int': 528} |
| `processes` | {'int': 528} |
| `pssFallbackProcesses` | {'int': 528} |
| `pssShmemKb` | {'int': 528} |
| `shmemKb` | {'int': 528} |
| `systemdProcesses` | {'int': 528} |
| `systemdPssKb` | {'int': 528} |
| `tmpfsDevShmKb` | {'int': 528} |
| `tmpfsOtherKb` | {'int': 528} |
| `tmpfsRunKb` | {'int': 528} |
| `tmpfsRunUserKb` | {'int': 528} |
| `tmpfsTailnetKb` | {'int': 528} |
| `tmpfsTotalUsedKb` | {'int': 528} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 528} |
| `boundedLogPssKb` | {'int': 528} |
| `boxNodeOtherPssKb` | {'int': 528} |
| `boxSystemPssKb` | {'int': 528} |
| `cookiePersistPssKb` | {'int': 528} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 528} |
| `desktopOtherPssKb` | {'int': 528} |
| `egressTunnelPssKb` | {'int': 528} |
| `execDaemonPrimaryPssKb` | {'int': 528} |
| `execDaemonWindowProcesses` | {'int': 528} |
| `execDaemonWindowPssKb` | {'int': 528} |
| `exitWatchPssKb` | {'int': 528} |
| `kind` | {'str': 528} |
| `memoryTuning` | {'bool': 528} |
| `memoryWatchPssKb` | {'int': 528} |
| `picomPssKb` | {'int': 528} |
| `playwrightServerPssKb` | {'int': 528} |
| `playwrightWorkerPssKb` | {'int': 528} |
| `sandHostPssKb` | {'int': 528} |
| `sessionSyncPssKb` | {'int': 528} |
| `storeFusePssKb` | {'int': 528} |
| `supervisorPssKb` | {'int': 528} |
| `systemdJournaldPssKb` | {'int': 528} |
| `systemdOtherPssKb` | {'int': 528} |
| `trustAnchorsPssKb` | {'int': 528} |
| `uaGovernorPssKb` | {'int': 528} |
| `unrecognizedNodeProcesses` | {'int': 528} |
| `unrecognizedNodePssKb` | {'int': 528} |
| `unrecognizedOtherPssKb` | {'int': 528} |
| `webBotAuthPssKb` | {'int': 528} |
| `websockifyPssKb` | {'int': 528} |
| `windowRouterPssKb` | {'int': 528} |
| `x11vncPssKb` | {'int': 528} |
| `xfcePanelPssKb` | {'int': 528} |
| `xfwm4PssKb` | {'int': 528} |
| `xvfbPssKb` | {'int': 528} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 106} |
| `kind` | {'str': 106} |
| `source` | {'str': 106} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=528 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
