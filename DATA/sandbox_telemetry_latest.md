# sandbox_telemetry_parse — 2026-12-29 07:13:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1150346 lines=1641
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 742 |
| `process_role_sample` | 742 |
| `store_fuse_start` | 149 |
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
| `chromeBrowserPssKb` | {'int': 742} |
| `chromeGpuPssKb` | {'int': 742} |
| `chromeOtherPssKb` | {'int': 742} |
| `chromeProcesses` | {'int': 742} |
| `chromeProfiles` | {'int': 742} |
| `chromeRendererMaxPssKb` | {'int': 742} |
| `chromeRendererPssKb` | {'int': 742} |
| `chromeRenderers` | {'int': 742} |
| `chromeTabs` | {'int': 742} |
| `chromeTabsProbedProfiles` | {'int': 742} |
| `chromeUtilityPssKb` | {'int': 742} |
| `desktopPssKb` | {'int': 742} |
| `hostPssKb` | {'int': 742} |
| `initMode` | {'str': 742} |
| `kind` | {'str': 742} |
| `memAvailableKb` | {'int': 742} |
| `memTotalKb` | {'int': 742} |
| `memoryTuning` | {'bool': 742} |
| `otherPssKb` | {'int': 742} |
| `processes` | {'int': 742} |
| `pssFallbackProcesses` | {'int': 742} |
| `pssShmemKb` | {'int': 742} |
| `shmemKb` | {'int': 742} |
| `systemdProcesses` | {'int': 742} |
| `systemdPssKb` | {'int': 742} |
| `tmpfsDevShmKb` | {'int': 742} |
| `tmpfsOtherKb` | {'int': 742} |
| `tmpfsRunKb` | {'int': 742} |
| `tmpfsRunUserKb` | {'int': 742} |
| `tmpfsTailnetKb` | {'int': 742} |
| `tmpfsTotalUsedKb` | {'int': 742} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 742} |
| `boundedLogPssKb` | {'int': 742} |
| `boxNodeOtherPssKb` | {'int': 742} |
| `boxSystemPssKb` | {'int': 742} |
| `cookiePersistPssKb` | {'int': 742} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 742} |
| `desktopOtherPssKb` | {'int': 742} |
| `egressTunnelPssKb` | {'int': 742} |
| `execDaemonPrimaryPssKb` | {'int': 742} |
| `execDaemonWindowProcesses` | {'int': 742} |
| `execDaemonWindowPssKb` | {'int': 742} |
| `exitWatchPssKb` | {'int': 742} |
| `kind` | {'str': 742} |
| `memoryTuning` | {'bool': 742} |
| `memoryWatchPssKb` | {'int': 742} |
| `picomPssKb` | {'int': 742} |
| `playwrightServerPssKb` | {'int': 742} |
| `playwrightWorkerPssKb` | {'int': 742} |
| `sandHostPssKb` | {'int': 742} |
| `sessionSyncPssKb` | {'int': 742} |
| `storeFusePssKb` | {'int': 742} |
| `supervisorPssKb` | {'int': 742} |
| `systemdJournaldPssKb` | {'int': 742} |
| `systemdOtherPssKb` | {'int': 742} |
| `trustAnchorsPssKb` | {'int': 742} |
| `uaGovernorPssKb` | {'int': 742} |
| `unrecognizedNodeProcesses` | {'int': 742} |
| `unrecognizedNodePssKb` | {'int': 742} |
| `unrecognizedOtherPssKb` | {'int': 742} |
| `webBotAuthPssKb` | {'int': 742} |
| `websockifyPssKb` | {'int': 742} |
| `windowRouterPssKb` | {'int': 742} |
| `x11vncPssKb` | {'int': 742} |
| `xfcePanelPssKb` | {'int': 742} |
| `xfwm4PssKb` | {'int': 742} |
| `xvfbPssKb` | {'int': 742} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 149} |
| `kind` | {'str': 149} |
| `source` | {'str': 149} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=742 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
