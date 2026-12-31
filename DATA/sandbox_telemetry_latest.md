# sandbox_telemetry_parse — 2026-12-31 13:02:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4686129 lines=6670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3024 |
| `process_role_sample` | 3024 |
| `store_fuse_start` | 610 |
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
| `chromeBrowserPssKb` | {'int': 3024} |
| `chromeGpuPssKb` | {'int': 3024} |
| `chromeOtherPssKb` | {'int': 3024} |
| `chromeProcesses` | {'int': 3024} |
| `chromeProfiles` | {'int': 3024} |
| `chromeRendererMaxPssKb` | {'int': 3024} |
| `chromeRendererPssKb` | {'int': 3024} |
| `chromeRenderers` | {'int': 3024} |
| `chromeTabs` | {'int': 3024} |
| `chromeTabsProbedProfiles` | {'int': 3024} |
| `chromeUtilityPssKb` | {'int': 3024} |
| `desktopPssKb` | {'int': 3024} |
| `hostPssKb` | {'int': 3024} |
| `initMode` | {'str': 3024} |
| `kind` | {'str': 3024} |
| `memAvailableKb` | {'int': 3024} |
| `memTotalKb` | {'int': 3024} |
| `memoryTuning` | {'bool': 3024} |
| `otherPssKb` | {'int': 3024} |
| `processes` | {'int': 3024} |
| `pssFallbackProcesses` | {'int': 3024} |
| `pssShmemKb` | {'int': 3024} |
| `shmemKb` | {'int': 3024} |
| `systemdProcesses` | {'int': 3024} |
| `systemdPssKb` | {'int': 3024} |
| `tmpfsDevShmKb` | {'int': 3024} |
| `tmpfsOtherKb` | {'int': 3024} |
| `tmpfsRunKb` | {'int': 3024} |
| `tmpfsRunUserKb` | {'int': 3024} |
| `tmpfsTailnetKb` | {'int': 3024} |
| `tmpfsTotalUsedKb` | {'int': 3024} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3024} |
| `boundedLogPssKb` | {'int': 3024} |
| `boxNodeOtherPssKb` | {'int': 3024} |
| `boxSystemPssKb` | {'int': 3024} |
| `cookiePersistPssKb` | {'int': 3024} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3024} |
| `desktopOtherPssKb` | {'int': 3024} |
| `egressTunnelPssKb` | {'int': 3024} |
| `execDaemonPrimaryPssKb` | {'int': 3024} |
| `execDaemonWindowProcesses` | {'int': 3024} |
| `execDaemonWindowPssKb` | {'int': 3024} |
| `exitWatchPssKb` | {'int': 3024} |
| `kind` | {'str': 3024} |
| `memoryTuning` | {'bool': 3024} |
| `memoryWatchPssKb` | {'int': 3024} |
| `picomPssKb` | {'int': 3024} |
| `playwrightServerPssKb` | {'int': 3024} |
| `playwrightWorkerPssKb` | {'int': 3024} |
| `sandHostPssKb` | {'int': 3024} |
| `sessionSyncPssKb` | {'int': 3024} |
| `storeFusePssKb` | {'int': 3024} |
| `supervisorPssKb` | {'int': 3024} |
| `systemdJournaldPssKb` | {'int': 3024} |
| `systemdOtherPssKb` | {'int': 3024} |
| `trustAnchorsPssKb` | {'int': 3024} |
| `uaGovernorPssKb` | {'int': 3024} |
| `unrecognizedNodeProcesses` | {'int': 3024} |
| `unrecognizedNodePssKb` | {'int': 3024} |
| `unrecognizedOtherPssKb` | {'int': 3024} |
| `webBotAuthPssKb` | {'int': 3024} |
| `websockifyPssKb` | {'int': 3024} |
| `windowRouterPssKb` | {'int': 3024} |
| `x11vncPssKb` | {'int': 3024} |
| `xfcePanelPssKb` | {'int': 3024} |
| `xfwm4PssKb` | {'int': 3024} |
| `xvfbPssKb` | {'int': 3024} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 610} |
| `kind` | {'str': 610} |
| `source` | {'str': 610} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3024 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
