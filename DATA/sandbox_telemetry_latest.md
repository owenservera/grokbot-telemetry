# sandbox_telemetry_parse — 2026-12-29 11:01:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1398088 lines=1992
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 902 |
| `process_role_sample` | 902 |
| `store_fuse_start` | 180 |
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
| `chromeBrowserPssKb` | {'int': 902} |
| `chromeGpuPssKb` | {'int': 902} |
| `chromeOtherPssKb` | {'int': 902} |
| `chromeProcesses` | {'int': 902} |
| `chromeProfiles` | {'int': 902} |
| `chromeRendererMaxPssKb` | {'int': 902} |
| `chromeRendererPssKb` | {'int': 902} |
| `chromeRenderers` | {'int': 902} |
| `chromeTabs` | {'int': 902} |
| `chromeTabsProbedProfiles` | {'int': 902} |
| `chromeUtilityPssKb` | {'int': 902} |
| `desktopPssKb` | {'int': 902} |
| `hostPssKb` | {'int': 902} |
| `initMode` | {'str': 902} |
| `kind` | {'str': 902} |
| `memAvailableKb` | {'int': 902} |
| `memTotalKb` | {'int': 902} |
| `memoryTuning` | {'bool': 902} |
| `otherPssKb` | {'int': 902} |
| `processes` | {'int': 902} |
| `pssFallbackProcesses` | {'int': 902} |
| `pssShmemKb` | {'int': 902} |
| `shmemKb` | {'int': 902} |
| `systemdProcesses` | {'int': 902} |
| `systemdPssKb` | {'int': 902} |
| `tmpfsDevShmKb` | {'int': 902} |
| `tmpfsOtherKb` | {'int': 902} |
| `tmpfsRunKb` | {'int': 902} |
| `tmpfsRunUserKb` | {'int': 902} |
| `tmpfsTailnetKb` | {'int': 902} |
| `tmpfsTotalUsedKb` | {'int': 902} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 902} |
| `boundedLogPssKb` | {'int': 902} |
| `boxNodeOtherPssKb` | {'int': 902} |
| `boxSystemPssKb` | {'int': 902} |
| `cookiePersistPssKb` | {'int': 902} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 902} |
| `desktopOtherPssKb` | {'int': 902} |
| `egressTunnelPssKb` | {'int': 902} |
| `execDaemonPrimaryPssKb` | {'int': 902} |
| `execDaemonWindowProcesses` | {'int': 902} |
| `execDaemonWindowPssKb` | {'int': 902} |
| `exitWatchPssKb` | {'int': 902} |
| `kind` | {'str': 902} |
| `memoryTuning` | {'bool': 902} |
| `memoryWatchPssKb` | {'int': 902} |
| `picomPssKb` | {'int': 902} |
| `playwrightServerPssKb` | {'int': 902} |
| `playwrightWorkerPssKb` | {'int': 902} |
| `sandHostPssKb` | {'int': 902} |
| `sessionSyncPssKb` | {'int': 902} |
| `storeFusePssKb` | {'int': 902} |
| `supervisorPssKb` | {'int': 902} |
| `systemdJournaldPssKb` | {'int': 902} |
| `systemdOtherPssKb` | {'int': 902} |
| `trustAnchorsPssKb` | {'int': 902} |
| `uaGovernorPssKb` | {'int': 902} |
| `unrecognizedNodeProcesses` | {'int': 902} |
| `unrecognizedNodePssKb` | {'int': 902} |
| `unrecognizedOtherPssKb` | {'int': 902} |
| `webBotAuthPssKb` | {'int': 902} |
| `websockifyPssKb` | {'int': 902} |
| `windowRouterPssKb` | {'int': 902} |
| `x11vncPssKb` | {'int': 902} |
| `xfcePanelPssKb` | {'int': 902} |
| `xfwm4PssKb` | {'int': 902} |
| `xvfbPssKb` | {'int': 902} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 180} |
| `kind` | {'str': 180} |
| `source` | {'str': 180} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=902 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
