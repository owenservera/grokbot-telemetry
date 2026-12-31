# sandbox_telemetry_parse — 2026-12-31 17:40:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4987392 lines=7107
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3218 |
| `process_role_sample` | 3218 |
| `store_fuse_start` | 659 |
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
| `chromeBrowserPssKb` | {'int': 3218} |
| `chromeGpuPssKb` | {'int': 3218} |
| `chromeOtherPssKb` | {'int': 3218} |
| `chromeProcesses` | {'int': 3218} |
| `chromeProfiles` | {'int': 3218} |
| `chromeRendererMaxPssKb` | {'int': 3218} |
| `chromeRendererPssKb` | {'int': 3218} |
| `chromeRenderers` | {'int': 3218} |
| `chromeTabs` | {'int': 3218} |
| `chromeTabsProbedProfiles` | {'int': 3218} |
| `chromeUtilityPssKb` | {'int': 3218} |
| `desktopPssKb` | {'int': 3218} |
| `hostPssKb` | {'int': 3218} |
| `initMode` | {'str': 3218} |
| `kind` | {'str': 3218} |
| `memAvailableKb` | {'int': 3218} |
| `memTotalKb` | {'int': 3218} |
| `memoryTuning` | {'bool': 3218} |
| `otherPssKb` | {'int': 3218} |
| `processes` | {'int': 3218} |
| `pssFallbackProcesses` | {'int': 3218} |
| `pssShmemKb` | {'int': 3218} |
| `shmemKb` | {'int': 3218} |
| `systemdProcesses` | {'int': 3218} |
| `systemdPssKb` | {'int': 3218} |
| `tmpfsDevShmKb` | {'int': 3218} |
| `tmpfsOtherKb` | {'int': 3218} |
| `tmpfsRunKb` | {'int': 3218} |
| `tmpfsRunUserKb` | {'int': 3218} |
| `tmpfsTailnetKb` | {'int': 3218} |
| `tmpfsTotalUsedKb` | {'int': 3218} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3218} |
| `boundedLogPssKb` | {'int': 3218} |
| `boxNodeOtherPssKb` | {'int': 3218} |
| `boxSystemPssKb` | {'int': 3218} |
| `cookiePersistPssKb` | {'int': 3218} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3218} |
| `desktopOtherPssKb` | {'int': 3218} |
| `egressTunnelPssKb` | {'int': 3218} |
| `execDaemonPrimaryPssKb` | {'int': 3218} |
| `execDaemonWindowProcesses` | {'int': 3218} |
| `execDaemonWindowPssKb` | {'int': 3218} |
| `exitWatchPssKb` | {'int': 3218} |
| `kind` | {'str': 3218} |
| `memoryTuning` | {'bool': 3218} |
| `memoryWatchPssKb` | {'int': 3218} |
| `picomPssKb` | {'int': 3218} |
| `playwrightServerPssKb` | {'int': 3218} |
| `playwrightWorkerPssKb` | {'int': 3218} |
| `sandHostPssKb` | {'int': 3218} |
| `sessionSyncPssKb` | {'int': 3218} |
| `storeFusePssKb` | {'int': 3218} |
| `supervisorPssKb` | {'int': 3218} |
| `systemdJournaldPssKb` | {'int': 3218} |
| `systemdOtherPssKb` | {'int': 3218} |
| `trustAnchorsPssKb` | {'int': 3218} |
| `uaGovernorPssKb` | {'int': 3218} |
| `unrecognizedNodeProcesses` | {'int': 3218} |
| `unrecognizedNodePssKb` | {'int': 3218} |
| `unrecognizedOtherPssKb` | {'int': 3218} |
| `webBotAuthPssKb` | {'int': 3218} |
| `websockifyPssKb` | {'int': 3218} |
| `windowRouterPssKb` | {'int': 3218} |
| `x11vncPssKb` | {'int': 3218} |
| `xfcePanelPssKb` | {'int': 3218} |
| `xfwm4PssKb` | {'int': 3218} |
| `xvfbPssKb` | {'int': 3218} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 659} |
| `kind` | {'str': 659} |
| `source` | {'str': 659} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3218 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
