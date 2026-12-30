# sandbox_telemetry_parse — 2026-12-30 04:32:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2547269 lines=3622
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1644 |
| `process_role_sample` | 1644 |
| `store_fuse_start` | 326 |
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
| `chromeBrowserPssKb` | {'int': 1644} |
| `chromeGpuPssKb` | {'int': 1644} |
| `chromeOtherPssKb` | {'int': 1644} |
| `chromeProcesses` | {'int': 1644} |
| `chromeProfiles` | {'int': 1644} |
| `chromeRendererMaxPssKb` | {'int': 1644} |
| `chromeRendererPssKb` | {'int': 1644} |
| `chromeRenderers` | {'int': 1644} |
| `chromeTabs` | {'int': 1644} |
| `chromeTabsProbedProfiles` | {'int': 1644} |
| `chromeUtilityPssKb` | {'int': 1644} |
| `desktopPssKb` | {'int': 1644} |
| `hostPssKb` | {'int': 1644} |
| `initMode` | {'str': 1644} |
| `kind` | {'str': 1644} |
| `memAvailableKb` | {'int': 1644} |
| `memTotalKb` | {'int': 1644} |
| `memoryTuning` | {'bool': 1644} |
| `otherPssKb` | {'int': 1644} |
| `processes` | {'int': 1644} |
| `pssFallbackProcesses` | {'int': 1644} |
| `pssShmemKb` | {'int': 1644} |
| `shmemKb` | {'int': 1644} |
| `systemdProcesses` | {'int': 1644} |
| `systemdPssKb` | {'int': 1644} |
| `tmpfsDevShmKb` | {'int': 1644} |
| `tmpfsOtherKb` | {'int': 1644} |
| `tmpfsRunKb` | {'int': 1644} |
| `tmpfsRunUserKb` | {'int': 1644} |
| `tmpfsTailnetKb` | {'int': 1644} |
| `tmpfsTotalUsedKb` | {'int': 1644} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1644} |
| `boundedLogPssKb` | {'int': 1644} |
| `boxNodeOtherPssKb` | {'int': 1644} |
| `boxSystemPssKb` | {'int': 1644} |
| `cookiePersistPssKb` | {'int': 1644} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1644} |
| `desktopOtherPssKb` | {'int': 1644} |
| `egressTunnelPssKb` | {'int': 1644} |
| `execDaemonPrimaryPssKb` | {'int': 1644} |
| `execDaemonWindowProcesses` | {'int': 1644} |
| `execDaemonWindowPssKb` | {'int': 1644} |
| `exitWatchPssKb` | {'int': 1644} |
| `kind` | {'str': 1644} |
| `memoryTuning` | {'bool': 1644} |
| `memoryWatchPssKb` | {'int': 1644} |
| `picomPssKb` | {'int': 1644} |
| `playwrightServerPssKb` | {'int': 1644} |
| `playwrightWorkerPssKb` | {'int': 1644} |
| `sandHostPssKb` | {'int': 1644} |
| `sessionSyncPssKb` | {'int': 1644} |
| `storeFusePssKb` | {'int': 1644} |
| `supervisorPssKb` | {'int': 1644} |
| `systemdJournaldPssKb` | {'int': 1644} |
| `systemdOtherPssKb` | {'int': 1644} |
| `trustAnchorsPssKb` | {'int': 1644} |
| `uaGovernorPssKb` | {'int': 1644} |
| `unrecognizedNodeProcesses` | {'int': 1644} |
| `unrecognizedNodePssKb` | {'int': 1644} |
| `unrecognizedOtherPssKb` | {'int': 1644} |
| `webBotAuthPssKb` | {'int': 1644} |
| `websockifyPssKb` | {'int': 1644} |
| `windowRouterPssKb` | {'int': 1644} |
| `x11vncPssKb` | {'int': 1644} |
| `xfcePanelPssKb` | {'int': 1644} |
| `xfwm4PssKb` | {'int': 1644} |
| `xvfbPssKb` | {'int': 1644} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 326} |
| `kind` | {'str': 326} |
| `source` | {'str': 326} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1644 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
