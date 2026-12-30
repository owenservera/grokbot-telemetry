# sandbox_telemetry_parse — 2026-12-30 17:02:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3394284 lines=4820
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2191 |
| `process_role_sample` | 2191 |
| `store_fuse_start` | 430 |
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
| `chromeBrowserPssKb` | {'int': 2191} |
| `chromeGpuPssKb` | {'int': 2191} |
| `chromeOtherPssKb` | {'int': 2191} |
| `chromeProcesses` | {'int': 2191} |
| `chromeProfiles` | {'int': 2191} |
| `chromeRendererMaxPssKb` | {'int': 2191} |
| `chromeRendererPssKb` | {'int': 2191} |
| `chromeRenderers` | {'int': 2191} |
| `chromeTabs` | {'int': 2191} |
| `chromeTabsProbedProfiles` | {'int': 2191} |
| `chromeUtilityPssKb` | {'int': 2191} |
| `desktopPssKb` | {'int': 2191} |
| `hostPssKb` | {'int': 2191} |
| `initMode` | {'str': 2191} |
| `kind` | {'str': 2191} |
| `memAvailableKb` | {'int': 2191} |
| `memTotalKb` | {'int': 2191} |
| `memoryTuning` | {'bool': 2191} |
| `otherPssKb` | {'int': 2191} |
| `processes` | {'int': 2191} |
| `pssFallbackProcesses` | {'int': 2191} |
| `pssShmemKb` | {'int': 2191} |
| `shmemKb` | {'int': 2191} |
| `systemdProcesses` | {'int': 2191} |
| `systemdPssKb` | {'int': 2191} |
| `tmpfsDevShmKb` | {'int': 2191} |
| `tmpfsOtherKb` | {'int': 2191} |
| `tmpfsRunKb` | {'int': 2191} |
| `tmpfsRunUserKb` | {'int': 2191} |
| `tmpfsTailnetKb` | {'int': 2191} |
| `tmpfsTotalUsedKb` | {'int': 2191} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2191} |
| `boundedLogPssKb` | {'int': 2191} |
| `boxNodeOtherPssKb` | {'int': 2191} |
| `boxSystemPssKb` | {'int': 2191} |
| `cookiePersistPssKb` | {'int': 2191} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2191} |
| `desktopOtherPssKb` | {'int': 2191} |
| `egressTunnelPssKb` | {'int': 2191} |
| `execDaemonPrimaryPssKb` | {'int': 2191} |
| `execDaemonWindowProcesses` | {'int': 2191} |
| `execDaemonWindowPssKb` | {'int': 2191} |
| `exitWatchPssKb` | {'int': 2191} |
| `kind` | {'str': 2191} |
| `memoryTuning` | {'bool': 2191} |
| `memoryWatchPssKb` | {'int': 2191} |
| `picomPssKb` | {'int': 2191} |
| `playwrightServerPssKb` | {'int': 2191} |
| `playwrightWorkerPssKb` | {'int': 2191} |
| `sandHostPssKb` | {'int': 2191} |
| `sessionSyncPssKb` | {'int': 2191} |
| `storeFusePssKb` | {'int': 2191} |
| `supervisorPssKb` | {'int': 2191} |
| `systemdJournaldPssKb` | {'int': 2191} |
| `systemdOtherPssKb` | {'int': 2191} |
| `trustAnchorsPssKb` | {'int': 2191} |
| `uaGovernorPssKb` | {'int': 2191} |
| `unrecognizedNodeProcesses` | {'int': 2191} |
| `unrecognizedNodePssKb` | {'int': 2191} |
| `unrecognizedOtherPssKb` | {'int': 2191} |
| `webBotAuthPssKb` | {'int': 2191} |
| `websockifyPssKb` | {'int': 2191} |
| `windowRouterPssKb` | {'int': 2191} |
| `x11vncPssKb` | {'int': 2191} |
| `xfcePanelPssKb` | {'int': 2191} |
| `xfwm4PssKb` | {'int': 2191} |
| `xvfbPssKb` | {'int': 2191} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 430} |
| `kind` | {'str': 430} |
| `source` | {'str': 430} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2191 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
