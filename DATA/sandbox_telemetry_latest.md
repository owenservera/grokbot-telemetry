# sandbox_telemetry_parse — 2026-12-31 03:18:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4052215 lines=5767
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2615 |
| `process_role_sample` | 2615 |
| `store_fuse_start` | 525 |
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
| `chromeBrowserPssKb` | {'int': 2615} |
| `chromeGpuPssKb` | {'int': 2615} |
| `chromeOtherPssKb` | {'int': 2615} |
| `chromeProcesses` | {'int': 2615} |
| `chromeProfiles` | {'int': 2615} |
| `chromeRendererMaxPssKb` | {'int': 2615} |
| `chromeRendererPssKb` | {'int': 2615} |
| `chromeRenderers` | {'int': 2615} |
| `chromeTabs` | {'int': 2615} |
| `chromeTabsProbedProfiles` | {'int': 2615} |
| `chromeUtilityPssKb` | {'int': 2615} |
| `desktopPssKb` | {'int': 2615} |
| `hostPssKb` | {'int': 2615} |
| `initMode` | {'str': 2615} |
| `kind` | {'str': 2615} |
| `memAvailableKb` | {'int': 2615} |
| `memTotalKb` | {'int': 2615} |
| `memoryTuning` | {'bool': 2615} |
| `otherPssKb` | {'int': 2615} |
| `processes` | {'int': 2615} |
| `pssFallbackProcesses` | {'int': 2615} |
| `pssShmemKb` | {'int': 2615} |
| `shmemKb` | {'int': 2615} |
| `systemdProcesses` | {'int': 2615} |
| `systemdPssKb` | {'int': 2615} |
| `tmpfsDevShmKb` | {'int': 2615} |
| `tmpfsOtherKb` | {'int': 2615} |
| `tmpfsRunKb` | {'int': 2615} |
| `tmpfsRunUserKb` | {'int': 2615} |
| `tmpfsTailnetKb` | {'int': 2615} |
| `tmpfsTotalUsedKb` | {'int': 2615} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2615} |
| `boundedLogPssKb` | {'int': 2615} |
| `boxNodeOtherPssKb` | {'int': 2615} |
| `boxSystemPssKb` | {'int': 2615} |
| `cookiePersistPssKb` | {'int': 2615} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2615} |
| `desktopOtherPssKb` | {'int': 2615} |
| `egressTunnelPssKb` | {'int': 2615} |
| `execDaemonPrimaryPssKb` | {'int': 2615} |
| `execDaemonWindowProcesses` | {'int': 2615} |
| `execDaemonWindowPssKb` | {'int': 2615} |
| `exitWatchPssKb` | {'int': 2615} |
| `kind` | {'str': 2615} |
| `memoryTuning` | {'bool': 2615} |
| `memoryWatchPssKb` | {'int': 2615} |
| `picomPssKb` | {'int': 2615} |
| `playwrightServerPssKb` | {'int': 2615} |
| `playwrightWorkerPssKb` | {'int': 2615} |
| `sandHostPssKb` | {'int': 2615} |
| `sessionSyncPssKb` | {'int': 2615} |
| `storeFusePssKb` | {'int': 2615} |
| `supervisorPssKb` | {'int': 2615} |
| `systemdJournaldPssKb` | {'int': 2615} |
| `systemdOtherPssKb` | {'int': 2615} |
| `trustAnchorsPssKb` | {'int': 2615} |
| `uaGovernorPssKb` | {'int': 2615} |
| `unrecognizedNodeProcesses` | {'int': 2615} |
| `unrecognizedNodePssKb` | {'int': 2615} |
| `unrecognizedOtherPssKb` | {'int': 2615} |
| `webBotAuthPssKb` | {'int': 2615} |
| `websockifyPssKb` | {'int': 2615} |
| `windowRouterPssKb` | {'int': 2615} |
| `x11vncPssKb` | {'int': 2615} |
| `xfcePanelPssKb` | {'int': 2615} |
| `xfwm4PssKb` | {'int': 2615} |
| `xvfbPssKb` | {'int': 2615} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 525} |
| `kind` | {'str': 525} |
| `source` | {'str': 525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2615 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
