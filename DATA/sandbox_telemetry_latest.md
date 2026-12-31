# sandbox_telemetry_parse — 2026-12-31 01:00:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3912240 lines=5561
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2525 |
| `process_role_sample` | 2525 |
| `store_fuse_start` | 499 |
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
| `chromeBrowserPssKb` | {'int': 2525} |
| `chromeGpuPssKb` | {'int': 2525} |
| `chromeOtherPssKb` | {'int': 2525} |
| `chromeProcesses` | {'int': 2525} |
| `chromeProfiles` | {'int': 2525} |
| `chromeRendererMaxPssKb` | {'int': 2525} |
| `chromeRendererPssKb` | {'int': 2525} |
| `chromeRenderers` | {'int': 2525} |
| `chromeTabs` | {'int': 2525} |
| `chromeTabsProbedProfiles` | {'int': 2525} |
| `chromeUtilityPssKb` | {'int': 2525} |
| `desktopPssKb` | {'int': 2525} |
| `hostPssKb` | {'int': 2525} |
| `initMode` | {'str': 2525} |
| `kind` | {'str': 2525} |
| `memAvailableKb` | {'int': 2525} |
| `memTotalKb` | {'int': 2525} |
| `memoryTuning` | {'bool': 2525} |
| `otherPssKb` | {'int': 2525} |
| `processes` | {'int': 2525} |
| `pssFallbackProcesses` | {'int': 2525} |
| `pssShmemKb` | {'int': 2525} |
| `shmemKb` | {'int': 2525} |
| `systemdProcesses` | {'int': 2525} |
| `systemdPssKb` | {'int': 2525} |
| `tmpfsDevShmKb` | {'int': 2525} |
| `tmpfsOtherKb` | {'int': 2525} |
| `tmpfsRunKb` | {'int': 2525} |
| `tmpfsRunUserKb` | {'int': 2525} |
| `tmpfsTailnetKb` | {'int': 2525} |
| `tmpfsTotalUsedKb` | {'int': 2525} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2525} |
| `boundedLogPssKb` | {'int': 2525} |
| `boxNodeOtherPssKb` | {'int': 2525} |
| `boxSystemPssKb` | {'int': 2525} |
| `cookiePersistPssKb` | {'int': 2525} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2525} |
| `desktopOtherPssKb` | {'int': 2525} |
| `egressTunnelPssKb` | {'int': 2525} |
| `execDaemonPrimaryPssKb` | {'int': 2525} |
| `execDaemonWindowProcesses` | {'int': 2525} |
| `execDaemonWindowPssKb` | {'int': 2525} |
| `exitWatchPssKb` | {'int': 2525} |
| `kind` | {'str': 2525} |
| `memoryTuning` | {'bool': 2525} |
| `memoryWatchPssKb` | {'int': 2525} |
| `picomPssKb` | {'int': 2525} |
| `playwrightServerPssKb` | {'int': 2525} |
| `playwrightWorkerPssKb` | {'int': 2525} |
| `sandHostPssKb` | {'int': 2525} |
| `sessionSyncPssKb` | {'int': 2525} |
| `storeFusePssKb` | {'int': 2525} |
| `supervisorPssKb` | {'int': 2525} |
| `systemdJournaldPssKb` | {'int': 2525} |
| `systemdOtherPssKb` | {'int': 2525} |
| `trustAnchorsPssKb` | {'int': 2525} |
| `uaGovernorPssKb` | {'int': 2525} |
| `unrecognizedNodeProcesses` | {'int': 2525} |
| `unrecognizedNodePssKb` | {'int': 2525} |
| `unrecognizedOtherPssKb` | {'int': 2525} |
| `webBotAuthPssKb` | {'int': 2525} |
| `websockifyPssKb` | {'int': 2525} |
| `windowRouterPssKb` | {'int': 2525} |
| `x11vncPssKb` | {'int': 2525} |
| `xfcePanelPssKb` | {'int': 2525} |
| `xfwm4PssKb` | {'int': 2525} |
| `xvfbPssKb` | {'int': 2525} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 499} |
| `kind` | {'str': 499} |
| `source` | {'str': 499} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2525 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
