# sandbox_telemetry_parse — 2026-12-29 13:38:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1563939 lines=2230
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1009 |
| `process_role_sample` | 1009 |
| `store_fuse_start` | 204 |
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
| `chromeBrowserPssKb` | {'int': 1009} |
| `chromeGpuPssKb` | {'int': 1009} |
| `chromeOtherPssKb` | {'int': 1009} |
| `chromeProcesses` | {'int': 1009} |
| `chromeProfiles` | {'int': 1009} |
| `chromeRendererMaxPssKb` | {'int': 1009} |
| `chromeRendererPssKb` | {'int': 1009} |
| `chromeRenderers` | {'int': 1009} |
| `chromeTabs` | {'int': 1009} |
| `chromeTabsProbedProfiles` | {'int': 1009} |
| `chromeUtilityPssKb` | {'int': 1009} |
| `desktopPssKb` | {'int': 1009} |
| `hostPssKb` | {'int': 1009} |
| `initMode` | {'str': 1009} |
| `kind` | {'str': 1009} |
| `memAvailableKb` | {'int': 1009} |
| `memTotalKb` | {'int': 1009} |
| `memoryTuning` | {'bool': 1009} |
| `otherPssKb` | {'int': 1009} |
| `processes` | {'int': 1009} |
| `pssFallbackProcesses` | {'int': 1009} |
| `pssShmemKb` | {'int': 1009} |
| `shmemKb` | {'int': 1009} |
| `systemdProcesses` | {'int': 1009} |
| `systemdPssKb` | {'int': 1009} |
| `tmpfsDevShmKb` | {'int': 1009} |
| `tmpfsOtherKb` | {'int': 1009} |
| `tmpfsRunKb` | {'int': 1009} |
| `tmpfsRunUserKb` | {'int': 1009} |
| `tmpfsTailnetKb` | {'int': 1009} |
| `tmpfsTotalUsedKb` | {'int': 1009} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1009} |
| `boundedLogPssKb` | {'int': 1009} |
| `boxNodeOtherPssKb` | {'int': 1009} |
| `boxSystemPssKb` | {'int': 1009} |
| `cookiePersistPssKb` | {'int': 1009} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1009} |
| `desktopOtherPssKb` | {'int': 1009} |
| `egressTunnelPssKb` | {'int': 1009} |
| `execDaemonPrimaryPssKb` | {'int': 1009} |
| `execDaemonWindowProcesses` | {'int': 1009} |
| `execDaemonWindowPssKb` | {'int': 1009} |
| `exitWatchPssKb` | {'int': 1009} |
| `kind` | {'str': 1009} |
| `memoryTuning` | {'bool': 1009} |
| `memoryWatchPssKb` | {'int': 1009} |
| `picomPssKb` | {'int': 1009} |
| `playwrightServerPssKb` | {'int': 1009} |
| `playwrightWorkerPssKb` | {'int': 1009} |
| `sandHostPssKb` | {'int': 1009} |
| `sessionSyncPssKb` | {'int': 1009} |
| `storeFusePssKb` | {'int': 1009} |
| `supervisorPssKb` | {'int': 1009} |
| `systemdJournaldPssKb` | {'int': 1009} |
| `systemdOtherPssKb` | {'int': 1009} |
| `trustAnchorsPssKb` | {'int': 1009} |
| `uaGovernorPssKb` | {'int': 1009} |
| `unrecognizedNodeProcesses` | {'int': 1009} |
| `unrecognizedNodePssKb` | {'int': 1009} |
| `unrecognizedOtherPssKb` | {'int': 1009} |
| `webBotAuthPssKb` | {'int': 1009} |
| `websockifyPssKb` | {'int': 1009} |
| `windowRouterPssKb` | {'int': 1009} |
| `x11vncPssKb` | {'int': 1009} |
| `xfcePanelPssKb` | {'int': 1009} |
| `xfwm4PssKb` | {'int': 1009} |
| `xvfbPssKb` | {'int': 1009} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 204} |
| `kind` | {'str': 204} |
| `source` | {'str': 204} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1009 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
