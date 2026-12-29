# sandbox_telemetry_parse — 2026-12-30 00:50:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2314542 lines=3288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1494 |
| `process_role_sample` | 1494 |
| `store_fuse_start` | 292 |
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
| `chromeBrowserPssKb` | {'int': 1494} |
| `chromeGpuPssKb` | {'int': 1494} |
| `chromeOtherPssKb` | {'int': 1494} |
| `chromeProcesses` | {'int': 1494} |
| `chromeProfiles` | {'int': 1494} |
| `chromeRendererMaxPssKb` | {'int': 1494} |
| `chromeRendererPssKb` | {'int': 1494} |
| `chromeRenderers` | {'int': 1494} |
| `chromeTabs` | {'int': 1494} |
| `chromeTabsProbedProfiles` | {'int': 1494} |
| `chromeUtilityPssKb` | {'int': 1494} |
| `desktopPssKb` | {'int': 1494} |
| `hostPssKb` | {'int': 1494} |
| `initMode` | {'str': 1494} |
| `kind` | {'str': 1494} |
| `memAvailableKb` | {'int': 1494} |
| `memTotalKb` | {'int': 1494} |
| `memoryTuning` | {'bool': 1494} |
| `otherPssKb` | {'int': 1494} |
| `processes` | {'int': 1494} |
| `pssFallbackProcesses` | {'int': 1494} |
| `pssShmemKb` | {'int': 1494} |
| `shmemKb` | {'int': 1494} |
| `systemdProcesses` | {'int': 1494} |
| `systemdPssKb` | {'int': 1494} |
| `tmpfsDevShmKb` | {'int': 1494} |
| `tmpfsOtherKb` | {'int': 1494} |
| `tmpfsRunKb` | {'int': 1494} |
| `tmpfsRunUserKb` | {'int': 1494} |
| `tmpfsTailnetKb` | {'int': 1494} |
| `tmpfsTotalUsedKb` | {'int': 1494} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1494} |
| `boundedLogPssKb` | {'int': 1494} |
| `boxNodeOtherPssKb` | {'int': 1494} |
| `boxSystemPssKb` | {'int': 1494} |
| `cookiePersistPssKb` | {'int': 1494} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1494} |
| `desktopOtherPssKb` | {'int': 1494} |
| `egressTunnelPssKb` | {'int': 1494} |
| `execDaemonPrimaryPssKb` | {'int': 1494} |
| `execDaemonWindowProcesses` | {'int': 1494} |
| `execDaemonWindowPssKb` | {'int': 1494} |
| `exitWatchPssKb` | {'int': 1494} |
| `kind` | {'str': 1494} |
| `memoryTuning` | {'bool': 1494} |
| `memoryWatchPssKb` | {'int': 1494} |
| `picomPssKb` | {'int': 1494} |
| `playwrightServerPssKb` | {'int': 1494} |
| `playwrightWorkerPssKb` | {'int': 1494} |
| `sandHostPssKb` | {'int': 1494} |
| `sessionSyncPssKb` | {'int': 1494} |
| `storeFusePssKb` | {'int': 1494} |
| `supervisorPssKb` | {'int': 1494} |
| `systemdJournaldPssKb` | {'int': 1494} |
| `systemdOtherPssKb` | {'int': 1494} |
| `trustAnchorsPssKb` | {'int': 1494} |
| `uaGovernorPssKb` | {'int': 1494} |
| `unrecognizedNodeProcesses` | {'int': 1494} |
| `unrecognizedNodePssKb` | {'int': 1494} |
| `unrecognizedOtherPssKb` | {'int': 1494} |
| `webBotAuthPssKb` | {'int': 1494} |
| `websockifyPssKb` | {'int': 1494} |
| `windowRouterPssKb` | {'int': 1494} |
| `x11vncPssKb` | {'int': 1494} |
| `xfcePanelPssKb` | {'int': 1494} |
| `xfwm4PssKb` | {'int': 1494} |
| `xvfbPssKb` | {'int': 1494} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 292} |
| `kind` | {'str': 292} |
| `source` | {'str': 292} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1494 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
