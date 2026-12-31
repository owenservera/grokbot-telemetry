# sandbox_telemetry_parse — 2026-12-31 14:17:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4769798 lines=6789
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3078 |
| `process_role_sample` | 3078 |
| `store_fuse_start` | 621 |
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
| `chromeBrowserPssKb` | {'int': 3078} |
| `chromeGpuPssKb` | {'int': 3078} |
| `chromeOtherPssKb` | {'int': 3078} |
| `chromeProcesses` | {'int': 3078} |
| `chromeProfiles` | {'int': 3078} |
| `chromeRendererMaxPssKb` | {'int': 3078} |
| `chromeRendererPssKb` | {'int': 3078} |
| `chromeRenderers` | {'int': 3078} |
| `chromeTabs` | {'int': 3078} |
| `chromeTabsProbedProfiles` | {'int': 3078} |
| `chromeUtilityPssKb` | {'int': 3078} |
| `desktopPssKb` | {'int': 3078} |
| `hostPssKb` | {'int': 3078} |
| `initMode` | {'str': 3078} |
| `kind` | {'str': 3078} |
| `memAvailableKb` | {'int': 3078} |
| `memTotalKb` | {'int': 3078} |
| `memoryTuning` | {'bool': 3078} |
| `otherPssKb` | {'int': 3078} |
| `processes` | {'int': 3078} |
| `pssFallbackProcesses` | {'int': 3078} |
| `pssShmemKb` | {'int': 3078} |
| `shmemKb` | {'int': 3078} |
| `systemdProcesses` | {'int': 3078} |
| `systemdPssKb` | {'int': 3078} |
| `tmpfsDevShmKb` | {'int': 3078} |
| `tmpfsOtherKb` | {'int': 3078} |
| `tmpfsRunKb` | {'int': 3078} |
| `tmpfsRunUserKb` | {'int': 3078} |
| `tmpfsTailnetKb` | {'int': 3078} |
| `tmpfsTotalUsedKb` | {'int': 3078} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3078} |
| `boundedLogPssKb` | {'int': 3078} |
| `boxNodeOtherPssKb` | {'int': 3078} |
| `boxSystemPssKb` | {'int': 3078} |
| `cookiePersistPssKb` | {'int': 3078} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3078} |
| `desktopOtherPssKb` | {'int': 3078} |
| `egressTunnelPssKb` | {'int': 3078} |
| `execDaemonPrimaryPssKb` | {'int': 3078} |
| `execDaemonWindowProcesses` | {'int': 3078} |
| `execDaemonWindowPssKb` | {'int': 3078} |
| `exitWatchPssKb` | {'int': 3078} |
| `kind` | {'str': 3078} |
| `memoryTuning` | {'bool': 3078} |
| `memoryWatchPssKb` | {'int': 3078} |
| `picomPssKb` | {'int': 3078} |
| `playwrightServerPssKb` | {'int': 3078} |
| `playwrightWorkerPssKb` | {'int': 3078} |
| `sandHostPssKb` | {'int': 3078} |
| `sessionSyncPssKb` | {'int': 3078} |
| `storeFusePssKb` | {'int': 3078} |
| `supervisorPssKb` | {'int': 3078} |
| `systemdJournaldPssKb` | {'int': 3078} |
| `systemdOtherPssKb` | {'int': 3078} |
| `trustAnchorsPssKb` | {'int': 3078} |
| `uaGovernorPssKb` | {'int': 3078} |
| `unrecognizedNodeProcesses` | {'int': 3078} |
| `unrecognizedNodePssKb` | {'int': 3078} |
| `unrecognizedOtherPssKb` | {'int': 3078} |
| `webBotAuthPssKb` | {'int': 3078} |
| `websockifyPssKb` | {'int': 3078} |
| `windowRouterPssKb` | {'int': 3078} |
| `x11vncPssKb` | {'int': 3078} |
| `xfcePanelPssKb` | {'int': 3078} |
| `xfwm4PssKb` | {'int': 3078} |
| `xvfbPssKb` | {'int': 3078} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 621} |
| `kind` | {'str': 621} |
| `source` | {'str': 621} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3078 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
