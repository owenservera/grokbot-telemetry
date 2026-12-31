# sandbox_telemetry_parse — 2026-12-31 13:04:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4689199 lines=6674
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3026 |
| `process_role_sample` | 3026 |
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
| `chromeBrowserPssKb` | {'int': 3026} |
| `chromeGpuPssKb` | {'int': 3026} |
| `chromeOtherPssKb` | {'int': 3026} |
| `chromeProcesses` | {'int': 3026} |
| `chromeProfiles` | {'int': 3026} |
| `chromeRendererMaxPssKb` | {'int': 3026} |
| `chromeRendererPssKb` | {'int': 3026} |
| `chromeRenderers` | {'int': 3026} |
| `chromeTabs` | {'int': 3026} |
| `chromeTabsProbedProfiles` | {'int': 3026} |
| `chromeUtilityPssKb` | {'int': 3026} |
| `desktopPssKb` | {'int': 3026} |
| `hostPssKb` | {'int': 3026} |
| `initMode` | {'str': 3026} |
| `kind` | {'str': 3026} |
| `memAvailableKb` | {'int': 3026} |
| `memTotalKb` | {'int': 3026} |
| `memoryTuning` | {'bool': 3026} |
| `otherPssKb` | {'int': 3026} |
| `processes` | {'int': 3026} |
| `pssFallbackProcesses` | {'int': 3026} |
| `pssShmemKb` | {'int': 3026} |
| `shmemKb` | {'int': 3026} |
| `systemdProcesses` | {'int': 3026} |
| `systemdPssKb` | {'int': 3026} |
| `tmpfsDevShmKb` | {'int': 3026} |
| `tmpfsOtherKb` | {'int': 3026} |
| `tmpfsRunKb` | {'int': 3026} |
| `tmpfsRunUserKb` | {'int': 3026} |
| `tmpfsTailnetKb` | {'int': 3026} |
| `tmpfsTotalUsedKb` | {'int': 3026} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3026} |
| `boundedLogPssKb` | {'int': 3026} |
| `boxNodeOtherPssKb` | {'int': 3026} |
| `boxSystemPssKb` | {'int': 3026} |
| `cookiePersistPssKb` | {'int': 3026} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3026} |
| `desktopOtherPssKb` | {'int': 3026} |
| `egressTunnelPssKb` | {'int': 3026} |
| `execDaemonPrimaryPssKb` | {'int': 3026} |
| `execDaemonWindowProcesses` | {'int': 3026} |
| `execDaemonWindowPssKb` | {'int': 3026} |
| `exitWatchPssKb` | {'int': 3026} |
| `kind` | {'str': 3026} |
| `memoryTuning` | {'bool': 3026} |
| `memoryWatchPssKb` | {'int': 3026} |
| `picomPssKb` | {'int': 3026} |
| `playwrightServerPssKb` | {'int': 3026} |
| `playwrightWorkerPssKb` | {'int': 3026} |
| `sandHostPssKb` | {'int': 3026} |
| `sessionSyncPssKb` | {'int': 3026} |
| `storeFusePssKb` | {'int': 3026} |
| `supervisorPssKb` | {'int': 3026} |
| `systemdJournaldPssKb` | {'int': 3026} |
| `systemdOtherPssKb` | {'int': 3026} |
| `trustAnchorsPssKb` | {'int': 3026} |
| `uaGovernorPssKb` | {'int': 3026} |
| `unrecognizedNodeProcesses` | {'int': 3026} |
| `unrecognizedNodePssKb` | {'int': 3026} |
| `unrecognizedOtherPssKb` | {'int': 3026} |
| `webBotAuthPssKb` | {'int': 3026} |
| `websockifyPssKb` | {'int': 3026} |
| `windowRouterPssKb` | {'int': 3026} |
| `x11vncPssKb` | {'int': 3026} |
| `xfcePanelPssKb` | {'int': 3026} |
| `xfwm4PssKb` | {'int': 3026} |
| `xvfbPssKb` | {'int': 3026} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 610} |
| `kind` | {'str': 610} |
| `source` | {'str': 610} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3026 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
