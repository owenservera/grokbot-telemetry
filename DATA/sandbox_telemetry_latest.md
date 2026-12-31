# sandbox_telemetry_parse — 2026-12-31 20:13:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5129103 lines=7317
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3309 |
| `process_role_sample` | 3309 |
| `store_fuse_start` | 687 |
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
| `chromeBrowserPssKb` | {'int': 3309} |
| `chromeGpuPssKb` | {'int': 3309} |
| `chromeOtherPssKb` | {'int': 3309} |
| `chromeProcesses` | {'int': 3309} |
| `chromeProfiles` | {'int': 3309} |
| `chromeRendererMaxPssKb` | {'int': 3309} |
| `chromeRendererPssKb` | {'int': 3309} |
| `chromeRenderers` | {'int': 3309} |
| `chromeTabs` | {'int': 3309} |
| `chromeTabsProbedProfiles` | {'int': 3309} |
| `chromeUtilityPssKb` | {'int': 3309} |
| `desktopPssKb` | {'int': 3309} |
| `hostPssKb` | {'int': 3309} |
| `initMode` | {'str': 3309} |
| `kind` | {'str': 3309} |
| `memAvailableKb` | {'int': 3309} |
| `memTotalKb` | {'int': 3309} |
| `memoryTuning` | {'bool': 3309} |
| `otherPssKb` | {'int': 3309} |
| `processes` | {'int': 3309} |
| `pssFallbackProcesses` | {'int': 3309} |
| `pssShmemKb` | {'int': 3309} |
| `shmemKb` | {'int': 3309} |
| `systemdProcesses` | {'int': 3309} |
| `systemdPssKb` | {'int': 3309} |
| `tmpfsDevShmKb` | {'int': 3309} |
| `tmpfsOtherKb` | {'int': 3309} |
| `tmpfsRunKb` | {'int': 3309} |
| `tmpfsRunUserKb` | {'int': 3309} |
| `tmpfsTailnetKb` | {'int': 3309} |
| `tmpfsTotalUsedKb` | {'int': 3309} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3309} |
| `boundedLogPssKb` | {'int': 3309} |
| `boxNodeOtherPssKb` | {'int': 3309} |
| `boxSystemPssKb` | {'int': 3309} |
| `cookiePersistPssKb` | {'int': 3309} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3309} |
| `desktopOtherPssKb` | {'int': 3309} |
| `egressTunnelPssKb` | {'int': 3309} |
| `execDaemonPrimaryPssKb` | {'int': 3309} |
| `execDaemonWindowProcesses` | {'int': 3309} |
| `execDaemonWindowPssKb` | {'int': 3309} |
| `exitWatchPssKb` | {'int': 3309} |
| `kind` | {'str': 3309} |
| `memoryTuning` | {'bool': 3309} |
| `memoryWatchPssKb` | {'int': 3309} |
| `picomPssKb` | {'int': 3309} |
| `playwrightServerPssKb` | {'int': 3309} |
| `playwrightWorkerPssKb` | {'int': 3309} |
| `sandHostPssKb` | {'int': 3309} |
| `sessionSyncPssKb` | {'int': 3309} |
| `storeFusePssKb` | {'int': 3309} |
| `supervisorPssKb` | {'int': 3309} |
| `systemdJournaldPssKb` | {'int': 3309} |
| `systemdOtherPssKb` | {'int': 3309} |
| `trustAnchorsPssKb` | {'int': 3309} |
| `uaGovernorPssKb` | {'int': 3309} |
| `unrecognizedNodeProcesses` | {'int': 3309} |
| `unrecognizedNodePssKb` | {'int': 3309} |
| `unrecognizedOtherPssKb` | {'int': 3309} |
| `webBotAuthPssKb` | {'int': 3309} |
| `websockifyPssKb` | {'int': 3309} |
| `windowRouterPssKb` | {'int': 3309} |
| `x11vncPssKb` | {'int': 3309} |
| `xfcePanelPssKb` | {'int': 3309} |
| `xfwm4PssKb` | {'int': 3309} |
| `xvfbPssKb` | {'int': 3309} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 687} |
| `kind` | {'str': 687} |
| `source` | {'str': 687} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3309 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
