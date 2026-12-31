# sandbox_telemetry_parse — 2026-12-31 01:03:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3913848 lines=5564
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2526 |
| `process_role_sample` | 2526 |
| `store_fuse_start` | 500 |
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
| `chromeBrowserPssKb` | {'int': 2526} |
| `chromeGpuPssKb` | {'int': 2526} |
| `chromeOtherPssKb` | {'int': 2526} |
| `chromeProcesses` | {'int': 2526} |
| `chromeProfiles` | {'int': 2526} |
| `chromeRendererMaxPssKb` | {'int': 2526} |
| `chromeRendererPssKb` | {'int': 2526} |
| `chromeRenderers` | {'int': 2526} |
| `chromeTabs` | {'int': 2526} |
| `chromeTabsProbedProfiles` | {'int': 2526} |
| `chromeUtilityPssKb` | {'int': 2526} |
| `desktopPssKb` | {'int': 2526} |
| `hostPssKb` | {'int': 2526} |
| `initMode` | {'str': 2526} |
| `kind` | {'str': 2526} |
| `memAvailableKb` | {'int': 2526} |
| `memTotalKb` | {'int': 2526} |
| `memoryTuning` | {'bool': 2526} |
| `otherPssKb` | {'int': 2526} |
| `processes` | {'int': 2526} |
| `pssFallbackProcesses` | {'int': 2526} |
| `pssShmemKb` | {'int': 2526} |
| `shmemKb` | {'int': 2526} |
| `systemdProcesses` | {'int': 2526} |
| `systemdPssKb` | {'int': 2526} |
| `tmpfsDevShmKb` | {'int': 2526} |
| `tmpfsOtherKb` | {'int': 2526} |
| `tmpfsRunKb` | {'int': 2526} |
| `tmpfsRunUserKb` | {'int': 2526} |
| `tmpfsTailnetKb` | {'int': 2526} |
| `tmpfsTotalUsedKb` | {'int': 2526} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2526} |
| `boundedLogPssKb` | {'int': 2526} |
| `boxNodeOtherPssKb` | {'int': 2526} |
| `boxSystemPssKb` | {'int': 2526} |
| `cookiePersistPssKb` | {'int': 2526} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2526} |
| `desktopOtherPssKb` | {'int': 2526} |
| `egressTunnelPssKb` | {'int': 2526} |
| `execDaemonPrimaryPssKb` | {'int': 2526} |
| `execDaemonWindowProcesses` | {'int': 2526} |
| `execDaemonWindowPssKb` | {'int': 2526} |
| `exitWatchPssKb` | {'int': 2526} |
| `kind` | {'str': 2526} |
| `memoryTuning` | {'bool': 2526} |
| `memoryWatchPssKb` | {'int': 2526} |
| `picomPssKb` | {'int': 2526} |
| `playwrightServerPssKb` | {'int': 2526} |
| `playwrightWorkerPssKb` | {'int': 2526} |
| `sandHostPssKb` | {'int': 2526} |
| `sessionSyncPssKb` | {'int': 2526} |
| `storeFusePssKb` | {'int': 2526} |
| `supervisorPssKb` | {'int': 2526} |
| `systemdJournaldPssKb` | {'int': 2526} |
| `systemdOtherPssKb` | {'int': 2526} |
| `trustAnchorsPssKb` | {'int': 2526} |
| `uaGovernorPssKb` | {'int': 2526} |
| `unrecognizedNodeProcesses` | {'int': 2526} |
| `unrecognizedNodePssKb` | {'int': 2526} |
| `unrecognizedOtherPssKb` | {'int': 2526} |
| `webBotAuthPssKb` | {'int': 2526} |
| `websockifyPssKb` | {'int': 2526} |
| `windowRouterPssKb` | {'int': 2526} |
| `x11vncPssKb` | {'int': 2526} |
| `xfcePanelPssKb` | {'int': 2526} |
| `xfwm4PssKb` | {'int': 2526} |
| `xvfbPssKb` | {'int': 2526} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 500} |
| `kind` | {'str': 500} |
| `source` | {'str': 500} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2526 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
