# sandbox_telemetry_parse — 2026-12-31 11:28:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4586739 lines=6526
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2960 |
| `process_role_sample` | 2960 |
| `store_fuse_start` | 594 |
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
| `chromeBrowserPssKb` | {'int': 2960} |
| `chromeGpuPssKb` | {'int': 2960} |
| `chromeOtherPssKb` | {'int': 2960} |
| `chromeProcesses` | {'int': 2960} |
| `chromeProfiles` | {'int': 2960} |
| `chromeRendererMaxPssKb` | {'int': 2960} |
| `chromeRendererPssKb` | {'int': 2960} |
| `chromeRenderers` | {'int': 2960} |
| `chromeTabs` | {'int': 2960} |
| `chromeTabsProbedProfiles` | {'int': 2960} |
| `chromeUtilityPssKb` | {'int': 2960} |
| `desktopPssKb` | {'int': 2960} |
| `hostPssKb` | {'int': 2960} |
| `initMode` | {'str': 2960} |
| `kind` | {'str': 2960} |
| `memAvailableKb` | {'int': 2960} |
| `memTotalKb` | {'int': 2960} |
| `memoryTuning` | {'bool': 2960} |
| `otherPssKb` | {'int': 2960} |
| `processes` | {'int': 2960} |
| `pssFallbackProcesses` | {'int': 2960} |
| `pssShmemKb` | {'int': 2960} |
| `shmemKb` | {'int': 2960} |
| `systemdProcesses` | {'int': 2960} |
| `systemdPssKb` | {'int': 2960} |
| `tmpfsDevShmKb` | {'int': 2960} |
| `tmpfsOtherKb` | {'int': 2960} |
| `tmpfsRunKb` | {'int': 2960} |
| `tmpfsRunUserKb` | {'int': 2960} |
| `tmpfsTailnetKb` | {'int': 2960} |
| `tmpfsTotalUsedKb` | {'int': 2960} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2960} |
| `boundedLogPssKb` | {'int': 2960} |
| `boxNodeOtherPssKb` | {'int': 2960} |
| `boxSystemPssKb` | {'int': 2960} |
| `cookiePersistPssKb` | {'int': 2960} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2960} |
| `desktopOtherPssKb` | {'int': 2960} |
| `egressTunnelPssKb` | {'int': 2960} |
| `execDaemonPrimaryPssKb` | {'int': 2960} |
| `execDaemonWindowProcesses` | {'int': 2960} |
| `execDaemonWindowPssKb` | {'int': 2960} |
| `exitWatchPssKb` | {'int': 2960} |
| `kind` | {'str': 2960} |
| `memoryTuning` | {'bool': 2960} |
| `memoryWatchPssKb` | {'int': 2960} |
| `picomPssKb` | {'int': 2960} |
| `playwrightServerPssKb` | {'int': 2960} |
| `playwrightWorkerPssKb` | {'int': 2960} |
| `sandHostPssKb` | {'int': 2960} |
| `sessionSyncPssKb` | {'int': 2960} |
| `storeFusePssKb` | {'int': 2960} |
| `supervisorPssKb` | {'int': 2960} |
| `systemdJournaldPssKb` | {'int': 2960} |
| `systemdOtherPssKb` | {'int': 2960} |
| `trustAnchorsPssKb` | {'int': 2960} |
| `uaGovernorPssKb` | {'int': 2960} |
| `unrecognizedNodeProcesses` | {'int': 2960} |
| `unrecognizedNodePssKb` | {'int': 2960} |
| `unrecognizedOtherPssKb` | {'int': 2960} |
| `webBotAuthPssKb` | {'int': 2960} |
| `websockifyPssKb` | {'int': 2960} |
| `windowRouterPssKb` | {'int': 2960} |
| `x11vncPssKb` | {'int': 2960} |
| `xfcePanelPssKb` | {'int': 2960} |
| `xfwm4PssKb` | {'int': 2960} |
| `xvfbPssKb` | {'int': 2960} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 594} |
| `kind` | {'str': 594} |
| `source` | {'str': 594} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2960 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
