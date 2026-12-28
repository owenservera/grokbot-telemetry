# sandbox_telemetry_parse — 2026-12-28 18:31:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=285809 lines=415
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 184 |
| `process_role_sample` | 184 |
| `store_fuse_start` | 39 |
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
| `chromeBrowserPssKb` | {'int': 184} |
| `chromeGpuPssKb` | {'int': 184} |
| `chromeOtherPssKb` | {'int': 184} |
| `chromeProcesses` | {'int': 184} |
| `chromeProfiles` | {'int': 184} |
| `chromeRendererMaxPssKb` | {'int': 184} |
| `chromeRendererPssKb` | {'int': 184} |
| `chromeRenderers` | {'int': 184} |
| `chromeTabs` | {'int': 184} |
| `chromeTabsProbedProfiles` | {'int': 184} |
| `chromeUtilityPssKb` | {'int': 184} |
| `desktopPssKb` | {'int': 184} |
| `hostPssKb` | {'int': 184} |
| `initMode` | {'str': 184} |
| `kind` | {'str': 184} |
| `memAvailableKb` | {'int': 184} |
| `memTotalKb` | {'int': 184} |
| `memoryTuning` | {'bool': 184} |
| `otherPssKb` | {'int': 184} |
| `processes` | {'int': 184} |
| `pssFallbackProcesses` | {'int': 184} |
| `pssShmemKb` | {'int': 184} |
| `shmemKb` | {'int': 184} |
| `systemdProcesses` | {'int': 184} |
| `systemdPssKb` | {'int': 184} |
| `tmpfsDevShmKb` | {'int': 184} |
| `tmpfsOtherKb` | {'int': 184} |
| `tmpfsRunKb` | {'int': 184} |
| `tmpfsRunUserKb` | {'int': 184} |
| `tmpfsTailnetKb` | {'int': 184} |
| `tmpfsTotalUsedKb` | {'int': 184} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 184} |
| `boundedLogPssKb` | {'int': 184} |
| `boxNodeOtherPssKb` | {'int': 184} |
| `boxSystemPssKb` | {'int': 184} |
| `cookiePersistPssKb` | {'int': 184} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 184} |
| `desktopOtherPssKb` | {'int': 184} |
| `egressTunnelPssKb` | {'int': 184} |
| `execDaemonPrimaryPssKb` | {'int': 184} |
| `execDaemonWindowProcesses` | {'int': 184} |
| `execDaemonWindowPssKb` | {'int': 184} |
| `exitWatchPssKb` | {'int': 184} |
| `kind` | {'str': 184} |
| `memoryTuning` | {'bool': 184} |
| `memoryWatchPssKb` | {'int': 184} |
| `picomPssKb` | {'int': 184} |
| `playwrightServerPssKb` | {'int': 184} |
| `playwrightWorkerPssKb` | {'int': 184} |
| `sandHostPssKb` | {'int': 184} |
| `sessionSyncPssKb` | {'int': 184} |
| `storeFusePssKb` | {'int': 184} |
| `supervisorPssKb` | {'int': 184} |
| `systemdJournaldPssKb` | {'int': 184} |
| `systemdOtherPssKb` | {'int': 184} |
| `trustAnchorsPssKb` | {'int': 184} |
| `uaGovernorPssKb` | {'int': 184} |
| `unrecognizedNodeProcesses` | {'int': 184} |
| `unrecognizedNodePssKb` | {'int': 184} |
| `unrecognizedOtherPssKb` | {'int': 184} |
| `webBotAuthPssKb` | {'int': 184} |
| `websockifyPssKb` | {'int': 184} |
| `windowRouterPssKb` | {'int': 184} |
| `x11vncPssKb` | {'int': 184} |
| `xfcePanelPssKb` | {'int': 184} |
| `xfwm4PssKb` | {'int': 184} |
| `xvfbPssKb` | {'int': 184} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 39} |
| `kind` | {'str': 39} |
| `source` | {'str': 39} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=184 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
