# sandbox_telemetry_parse — 2026-12-31 17:30:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4978036 lines=7093
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3212 |
| `process_role_sample` | 3212 |
| `store_fuse_start` | 657 |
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
| `chromeBrowserPssKb` | {'int': 3212} |
| `chromeGpuPssKb` | {'int': 3212} |
| `chromeOtherPssKb` | {'int': 3212} |
| `chromeProcesses` | {'int': 3212} |
| `chromeProfiles` | {'int': 3212} |
| `chromeRendererMaxPssKb` | {'int': 3212} |
| `chromeRendererPssKb` | {'int': 3212} |
| `chromeRenderers` | {'int': 3212} |
| `chromeTabs` | {'int': 3212} |
| `chromeTabsProbedProfiles` | {'int': 3212} |
| `chromeUtilityPssKb` | {'int': 3212} |
| `desktopPssKb` | {'int': 3212} |
| `hostPssKb` | {'int': 3212} |
| `initMode` | {'str': 3212} |
| `kind` | {'str': 3212} |
| `memAvailableKb` | {'int': 3212} |
| `memTotalKb` | {'int': 3212} |
| `memoryTuning` | {'bool': 3212} |
| `otherPssKb` | {'int': 3212} |
| `processes` | {'int': 3212} |
| `pssFallbackProcesses` | {'int': 3212} |
| `pssShmemKb` | {'int': 3212} |
| `shmemKb` | {'int': 3212} |
| `systemdProcesses` | {'int': 3212} |
| `systemdPssKb` | {'int': 3212} |
| `tmpfsDevShmKb` | {'int': 3212} |
| `tmpfsOtherKb` | {'int': 3212} |
| `tmpfsRunKb` | {'int': 3212} |
| `tmpfsRunUserKb` | {'int': 3212} |
| `tmpfsTailnetKb` | {'int': 3212} |
| `tmpfsTotalUsedKb` | {'int': 3212} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3212} |
| `boundedLogPssKb` | {'int': 3212} |
| `boxNodeOtherPssKb` | {'int': 3212} |
| `boxSystemPssKb` | {'int': 3212} |
| `cookiePersistPssKb` | {'int': 3212} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3212} |
| `desktopOtherPssKb` | {'int': 3212} |
| `egressTunnelPssKb` | {'int': 3212} |
| `execDaemonPrimaryPssKb` | {'int': 3212} |
| `execDaemonWindowProcesses` | {'int': 3212} |
| `execDaemonWindowPssKb` | {'int': 3212} |
| `exitWatchPssKb` | {'int': 3212} |
| `kind` | {'str': 3212} |
| `memoryTuning` | {'bool': 3212} |
| `memoryWatchPssKb` | {'int': 3212} |
| `picomPssKb` | {'int': 3212} |
| `playwrightServerPssKb` | {'int': 3212} |
| `playwrightWorkerPssKb` | {'int': 3212} |
| `sandHostPssKb` | {'int': 3212} |
| `sessionSyncPssKb` | {'int': 3212} |
| `storeFusePssKb` | {'int': 3212} |
| `supervisorPssKb` | {'int': 3212} |
| `systemdJournaldPssKb` | {'int': 3212} |
| `systemdOtherPssKb` | {'int': 3212} |
| `trustAnchorsPssKb` | {'int': 3212} |
| `uaGovernorPssKb` | {'int': 3212} |
| `unrecognizedNodeProcesses` | {'int': 3212} |
| `unrecognizedNodePssKb` | {'int': 3212} |
| `unrecognizedOtherPssKb` | {'int': 3212} |
| `webBotAuthPssKb` | {'int': 3212} |
| `websockifyPssKb` | {'int': 3212} |
| `windowRouterPssKb` | {'int': 3212} |
| `x11vncPssKb` | {'int': 3212} |
| `xfcePanelPssKb` | {'int': 3212} |
| `xfwm4PssKb` | {'int': 3212} |
| `xvfbPssKb` | {'int': 3212} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 657} |
| `kind` | {'str': 657} |
| `source` | {'str': 657} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3212 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
