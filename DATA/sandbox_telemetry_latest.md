# sandbox_telemetry_parse — 2026-12-29 14:06:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1588834 lines=2267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1025 |
| `process_role_sample` | 1025 |
| `store_fuse_start` | 209 |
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
| `chromeBrowserPssKb` | {'int': 1025} |
| `chromeGpuPssKb` | {'int': 1025} |
| `chromeOtherPssKb` | {'int': 1025} |
| `chromeProcesses` | {'int': 1025} |
| `chromeProfiles` | {'int': 1025} |
| `chromeRendererMaxPssKb` | {'int': 1025} |
| `chromeRendererPssKb` | {'int': 1025} |
| `chromeRenderers` | {'int': 1025} |
| `chromeTabs` | {'int': 1025} |
| `chromeTabsProbedProfiles` | {'int': 1025} |
| `chromeUtilityPssKb` | {'int': 1025} |
| `desktopPssKb` | {'int': 1025} |
| `hostPssKb` | {'int': 1025} |
| `initMode` | {'str': 1025} |
| `kind` | {'str': 1025} |
| `memAvailableKb` | {'int': 1025} |
| `memTotalKb` | {'int': 1025} |
| `memoryTuning` | {'bool': 1025} |
| `otherPssKb` | {'int': 1025} |
| `processes` | {'int': 1025} |
| `pssFallbackProcesses` | {'int': 1025} |
| `pssShmemKb` | {'int': 1025} |
| `shmemKb` | {'int': 1025} |
| `systemdProcesses` | {'int': 1025} |
| `systemdPssKb` | {'int': 1025} |
| `tmpfsDevShmKb` | {'int': 1025} |
| `tmpfsOtherKb` | {'int': 1025} |
| `tmpfsRunKb` | {'int': 1025} |
| `tmpfsRunUserKb` | {'int': 1025} |
| `tmpfsTailnetKb` | {'int': 1025} |
| `tmpfsTotalUsedKb` | {'int': 1025} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1025} |
| `boundedLogPssKb` | {'int': 1025} |
| `boxNodeOtherPssKb` | {'int': 1025} |
| `boxSystemPssKb` | {'int': 1025} |
| `cookiePersistPssKb` | {'int': 1025} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1025} |
| `desktopOtherPssKb` | {'int': 1025} |
| `egressTunnelPssKb` | {'int': 1025} |
| `execDaemonPrimaryPssKb` | {'int': 1025} |
| `execDaemonWindowProcesses` | {'int': 1025} |
| `execDaemonWindowPssKb` | {'int': 1025} |
| `exitWatchPssKb` | {'int': 1025} |
| `kind` | {'str': 1025} |
| `memoryTuning` | {'bool': 1025} |
| `memoryWatchPssKb` | {'int': 1025} |
| `picomPssKb` | {'int': 1025} |
| `playwrightServerPssKb` | {'int': 1025} |
| `playwrightWorkerPssKb` | {'int': 1025} |
| `sandHostPssKb` | {'int': 1025} |
| `sessionSyncPssKb` | {'int': 1025} |
| `storeFusePssKb` | {'int': 1025} |
| `supervisorPssKb` | {'int': 1025} |
| `systemdJournaldPssKb` | {'int': 1025} |
| `systemdOtherPssKb` | {'int': 1025} |
| `trustAnchorsPssKb` | {'int': 1025} |
| `uaGovernorPssKb` | {'int': 1025} |
| `unrecognizedNodeProcesses` | {'int': 1025} |
| `unrecognizedNodePssKb` | {'int': 1025} |
| `unrecognizedOtherPssKb` | {'int': 1025} |
| `webBotAuthPssKb` | {'int': 1025} |
| `websockifyPssKb` | {'int': 1025} |
| `windowRouterPssKb` | {'int': 1025} |
| `x11vncPssKb` | {'int': 1025} |
| `xfcePanelPssKb` | {'int': 1025} |
| `xfwm4PssKb` | {'int': 1025} |
| `xvfbPssKb` | {'int': 1025} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 209} |
| `kind` | {'str': 209} |
| `source` | {'str': 209} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1025 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
