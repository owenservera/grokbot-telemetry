# sandbox_telemetry_parse — 2026-12-30 14:05:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3199018 lines=4542
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2065 |
| `process_role_sample` | 2065 |
| `store_fuse_start` | 404 |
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
| `chromeBrowserPssKb` | {'int': 2065} |
| `chromeGpuPssKb` | {'int': 2065} |
| `chromeOtherPssKb` | {'int': 2065} |
| `chromeProcesses` | {'int': 2065} |
| `chromeProfiles` | {'int': 2065} |
| `chromeRendererMaxPssKb` | {'int': 2065} |
| `chromeRendererPssKb` | {'int': 2065} |
| `chromeRenderers` | {'int': 2065} |
| `chromeTabs` | {'int': 2065} |
| `chromeTabsProbedProfiles` | {'int': 2065} |
| `chromeUtilityPssKb` | {'int': 2065} |
| `desktopPssKb` | {'int': 2065} |
| `hostPssKb` | {'int': 2065} |
| `initMode` | {'str': 2065} |
| `kind` | {'str': 2065} |
| `memAvailableKb` | {'int': 2065} |
| `memTotalKb` | {'int': 2065} |
| `memoryTuning` | {'bool': 2065} |
| `otherPssKb` | {'int': 2065} |
| `processes` | {'int': 2065} |
| `pssFallbackProcesses` | {'int': 2065} |
| `pssShmemKb` | {'int': 2065} |
| `shmemKb` | {'int': 2065} |
| `systemdProcesses` | {'int': 2065} |
| `systemdPssKb` | {'int': 2065} |
| `tmpfsDevShmKb` | {'int': 2065} |
| `tmpfsOtherKb` | {'int': 2065} |
| `tmpfsRunKb` | {'int': 2065} |
| `tmpfsRunUserKb` | {'int': 2065} |
| `tmpfsTailnetKb` | {'int': 2065} |
| `tmpfsTotalUsedKb` | {'int': 2065} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2065} |
| `boundedLogPssKb` | {'int': 2065} |
| `boxNodeOtherPssKb` | {'int': 2065} |
| `boxSystemPssKb` | {'int': 2065} |
| `cookiePersistPssKb` | {'int': 2065} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2065} |
| `desktopOtherPssKb` | {'int': 2065} |
| `egressTunnelPssKb` | {'int': 2065} |
| `execDaemonPrimaryPssKb` | {'int': 2065} |
| `execDaemonWindowProcesses` | {'int': 2065} |
| `execDaemonWindowPssKb` | {'int': 2065} |
| `exitWatchPssKb` | {'int': 2065} |
| `kind` | {'str': 2065} |
| `memoryTuning` | {'bool': 2065} |
| `memoryWatchPssKb` | {'int': 2065} |
| `picomPssKb` | {'int': 2065} |
| `playwrightServerPssKb` | {'int': 2065} |
| `playwrightWorkerPssKb` | {'int': 2065} |
| `sandHostPssKb` | {'int': 2065} |
| `sessionSyncPssKb` | {'int': 2065} |
| `storeFusePssKb` | {'int': 2065} |
| `supervisorPssKb` | {'int': 2065} |
| `systemdJournaldPssKb` | {'int': 2065} |
| `systemdOtherPssKb` | {'int': 2065} |
| `trustAnchorsPssKb` | {'int': 2065} |
| `uaGovernorPssKb` | {'int': 2065} |
| `unrecognizedNodeProcesses` | {'int': 2065} |
| `unrecognizedNodePssKb` | {'int': 2065} |
| `unrecognizedOtherPssKb` | {'int': 2065} |
| `webBotAuthPssKb` | {'int': 2065} |
| `websockifyPssKb` | {'int': 2065} |
| `windowRouterPssKb` | {'int': 2065} |
| `x11vncPssKb` | {'int': 2065} |
| `xfcePanelPssKb` | {'int': 2065} |
| `xfwm4PssKb` | {'int': 2065} |
| `xvfbPssKb` | {'int': 2065} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 404} |
| `kind` | {'str': 404} |
| `source` | {'str': 404} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2065 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
