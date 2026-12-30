# sandbox_telemetry_parse — 2026-12-30 01:01:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2323892 lines=3302
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1500 |
| `process_role_sample` | 1500 |
| `store_fuse_start` | 294 |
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
| `chromeBrowserPssKb` | {'int': 1500} |
| `chromeGpuPssKb` | {'int': 1500} |
| `chromeOtherPssKb` | {'int': 1500} |
| `chromeProcesses` | {'int': 1500} |
| `chromeProfiles` | {'int': 1500} |
| `chromeRendererMaxPssKb` | {'int': 1500} |
| `chromeRendererPssKb` | {'int': 1500} |
| `chromeRenderers` | {'int': 1500} |
| `chromeTabs` | {'int': 1500} |
| `chromeTabsProbedProfiles` | {'int': 1500} |
| `chromeUtilityPssKb` | {'int': 1500} |
| `desktopPssKb` | {'int': 1500} |
| `hostPssKb` | {'int': 1500} |
| `initMode` | {'str': 1500} |
| `kind` | {'str': 1500} |
| `memAvailableKb` | {'int': 1500} |
| `memTotalKb` | {'int': 1500} |
| `memoryTuning` | {'bool': 1500} |
| `otherPssKb` | {'int': 1500} |
| `processes` | {'int': 1500} |
| `pssFallbackProcesses` | {'int': 1500} |
| `pssShmemKb` | {'int': 1500} |
| `shmemKb` | {'int': 1500} |
| `systemdProcesses` | {'int': 1500} |
| `systemdPssKb` | {'int': 1500} |
| `tmpfsDevShmKb` | {'int': 1500} |
| `tmpfsOtherKb` | {'int': 1500} |
| `tmpfsRunKb` | {'int': 1500} |
| `tmpfsRunUserKb` | {'int': 1500} |
| `tmpfsTailnetKb` | {'int': 1500} |
| `tmpfsTotalUsedKb` | {'int': 1500} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1500} |
| `boundedLogPssKb` | {'int': 1500} |
| `boxNodeOtherPssKb` | {'int': 1500} |
| `boxSystemPssKb` | {'int': 1500} |
| `cookiePersistPssKb` | {'int': 1500} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1500} |
| `desktopOtherPssKb` | {'int': 1500} |
| `egressTunnelPssKb` | {'int': 1500} |
| `execDaemonPrimaryPssKb` | {'int': 1500} |
| `execDaemonWindowProcesses` | {'int': 1500} |
| `execDaemonWindowPssKb` | {'int': 1500} |
| `exitWatchPssKb` | {'int': 1500} |
| `kind` | {'str': 1500} |
| `memoryTuning` | {'bool': 1500} |
| `memoryWatchPssKb` | {'int': 1500} |
| `picomPssKb` | {'int': 1500} |
| `playwrightServerPssKb` | {'int': 1500} |
| `playwrightWorkerPssKb` | {'int': 1500} |
| `sandHostPssKb` | {'int': 1500} |
| `sessionSyncPssKb` | {'int': 1500} |
| `storeFusePssKb` | {'int': 1500} |
| `supervisorPssKb` | {'int': 1500} |
| `systemdJournaldPssKb` | {'int': 1500} |
| `systemdOtherPssKb` | {'int': 1500} |
| `trustAnchorsPssKb` | {'int': 1500} |
| `uaGovernorPssKb` | {'int': 1500} |
| `unrecognizedNodeProcesses` | {'int': 1500} |
| `unrecognizedNodePssKb` | {'int': 1500} |
| `unrecognizedOtherPssKb` | {'int': 1500} |
| `webBotAuthPssKb` | {'int': 1500} |
| `websockifyPssKb` | {'int': 1500} |
| `windowRouterPssKb` | {'int': 1500} |
| `x11vncPssKb` | {'int': 1500} |
| `xfcePanelPssKb` | {'int': 1500} |
| `xfwm4PssKb` | {'int': 1500} |
| `xvfbPssKb` | {'int': 1500} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 294} |
| `kind` | {'str': 294} |
| `source` | {'str': 294} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1500 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
