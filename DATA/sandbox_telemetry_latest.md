# sandbox_telemetry_parse — 2026-12-30 15:37:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3299614 lines=4683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2130 |
| `process_role_sample` | 2130 |
| `store_fuse_start` | 415 |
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
| `chromeBrowserPssKb` | {'int': 2130} |
| `chromeGpuPssKb` | {'int': 2130} |
| `chromeOtherPssKb` | {'int': 2130} |
| `chromeProcesses` | {'int': 2130} |
| `chromeProfiles` | {'int': 2130} |
| `chromeRendererMaxPssKb` | {'int': 2130} |
| `chromeRendererPssKb` | {'int': 2130} |
| `chromeRenderers` | {'int': 2130} |
| `chromeTabs` | {'int': 2130} |
| `chromeTabsProbedProfiles` | {'int': 2130} |
| `chromeUtilityPssKb` | {'int': 2130} |
| `desktopPssKb` | {'int': 2130} |
| `hostPssKb` | {'int': 2130} |
| `initMode` | {'str': 2130} |
| `kind` | {'str': 2130} |
| `memAvailableKb` | {'int': 2130} |
| `memTotalKb` | {'int': 2130} |
| `memoryTuning` | {'bool': 2130} |
| `otherPssKb` | {'int': 2130} |
| `processes` | {'int': 2130} |
| `pssFallbackProcesses` | {'int': 2130} |
| `pssShmemKb` | {'int': 2130} |
| `shmemKb` | {'int': 2130} |
| `systemdProcesses` | {'int': 2130} |
| `systemdPssKb` | {'int': 2130} |
| `tmpfsDevShmKb` | {'int': 2130} |
| `tmpfsOtherKb` | {'int': 2130} |
| `tmpfsRunKb` | {'int': 2130} |
| `tmpfsRunUserKb` | {'int': 2130} |
| `tmpfsTailnetKb` | {'int': 2130} |
| `tmpfsTotalUsedKb` | {'int': 2130} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2130} |
| `boundedLogPssKb` | {'int': 2130} |
| `boxNodeOtherPssKb` | {'int': 2130} |
| `boxSystemPssKb` | {'int': 2130} |
| `cookiePersistPssKb` | {'int': 2130} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2130} |
| `desktopOtherPssKb` | {'int': 2130} |
| `egressTunnelPssKb` | {'int': 2130} |
| `execDaemonPrimaryPssKb` | {'int': 2130} |
| `execDaemonWindowProcesses` | {'int': 2130} |
| `execDaemonWindowPssKb` | {'int': 2130} |
| `exitWatchPssKb` | {'int': 2130} |
| `kind` | {'str': 2130} |
| `memoryTuning` | {'bool': 2130} |
| `memoryWatchPssKb` | {'int': 2130} |
| `picomPssKb` | {'int': 2130} |
| `playwrightServerPssKb` | {'int': 2130} |
| `playwrightWorkerPssKb` | {'int': 2130} |
| `sandHostPssKb` | {'int': 2130} |
| `sessionSyncPssKb` | {'int': 2130} |
| `storeFusePssKb` | {'int': 2130} |
| `supervisorPssKb` | {'int': 2130} |
| `systemdJournaldPssKb` | {'int': 2130} |
| `systemdOtherPssKb` | {'int': 2130} |
| `trustAnchorsPssKb` | {'int': 2130} |
| `uaGovernorPssKb` | {'int': 2130} |
| `unrecognizedNodeProcesses` | {'int': 2130} |
| `unrecognizedNodePssKb` | {'int': 2130} |
| `unrecognizedOtherPssKb` | {'int': 2130} |
| `webBotAuthPssKb` | {'int': 2130} |
| `websockifyPssKb` | {'int': 2130} |
| `windowRouterPssKb` | {'int': 2130} |
| `x11vncPssKb` | {'int': 2130} |
| `xfcePanelPssKb` | {'int': 2130} |
| `xfwm4PssKb` | {'int': 2130} |
| `xvfbPssKb` | {'int': 2130} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 415} |
| `kind` | {'str': 415} |
| `source` | {'str': 415} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2130 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
