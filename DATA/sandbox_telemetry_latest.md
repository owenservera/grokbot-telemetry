# sandbox_telemetry_parse — 2026-12-28 16:04:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=119763 lines=174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 77 |
| `process_role_sample` | 77 |
| `store_fuse_start` | 12 |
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
| `chromeBrowserPssKb` | {'int': 77} |
| `chromeGpuPssKb` | {'int': 77} |
| `chromeOtherPssKb` | {'int': 77} |
| `chromeProcesses` | {'int': 77} |
| `chromeProfiles` | {'int': 77} |
| `chromeRendererMaxPssKb` | {'int': 77} |
| `chromeRendererPssKb` | {'int': 77} |
| `chromeRenderers` | {'int': 77} |
| `chromeTabs` | {'int': 77} |
| `chromeTabsProbedProfiles` | {'int': 77} |
| `chromeUtilityPssKb` | {'int': 77} |
| `desktopPssKb` | {'int': 77} |
| `hostPssKb` | {'int': 77} |
| `initMode` | {'str': 77} |
| `kind` | {'str': 77} |
| `memAvailableKb` | {'int': 77} |
| `memTotalKb` | {'int': 77} |
| `memoryTuning` | {'bool': 77} |
| `otherPssKb` | {'int': 77} |
| `processes` | {'int': 77} |
| `pssFallbackProcesses` | {'int': 77} |
| `pssShmemKb` | {'int': 77} |
| `shmemKb` | {'int': 77} |
| `systemdProcesses` | {'int': 77} |
| `systemdPssKb` | {'int': 77} |
| `tmpfsDevShmKb` | {'int': 77} |
| `tmpfsOtherKb` | {'int': 77} |
| `tmpfsRunKb` | {'int': 77} |
| `tmpfsRunUserKb` | {'int': 77} |
| `tmpfsTailnetKb` | {'int': 77} |
| `tmpfsTotalUsedKb` | {'int': 77} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 77} |
| `boundedLogPssKb` | {'int': 77} |
| `boxNodeOtherPssKb` | {'int': 77} |
| `boxSystemPssKb` | {'int': 77} |
| `cookiePersistPssKb` | {'int': 77} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 77} |
| `desktopOtherPssKb` | {'int': 77} |
| `egressTunnelPssKb` | {'int': 77} |
| `execDaemonPrimaryPssKb` | {'int': 77} |
| `execDaemonWindowProcesses` | {'int': 77} |
| `execDaemonWindowPssKb` | {'int': 77} |
| `exitWatchPssKb` | {'int': 77} |
| `kind` | {'str': 77} |
| `memoryTuning` | {'bool': 77} |
| `memoryWatchPssKb` | {'int': 77} |
| `picomPssKb` | {'int': 77} |
| `playwrightServerPssKb` | {'int': 77} |
| `playwrightWorkerPssKb` | {'int': 77} |
| `sandHostPssKb` | {'int': 77} |
| `sessionSyncPssKb` | {'int': 77} |
| `storeFusePssKb` | {'int': 77} |
| `supervisorPssKb` | {'int': 77} |
| `systemdJournaldPssKb` | {'int': 77} |
| `systemdOtherPssKb` | {'int': 77} |
| `trustAnchorsPssKb` | {'int': 77} |
| `uaGovernorPssKb` | {'int': 77} |
| `unrecognizedNodeProcesses` | {'int': 77} |
| `unrecognizedNodePssKb` | {'int': 77} |
| `unrecognizedOtherPssKb` | {'int': 77} |
| `webBotAuthPssKb` | {'int': 77} |
| `websockifyPssKb` | {'int': 77} |
| `windowRouterPssKb` | {'int': 77} |
| `x11vncPssKb` | {'int': 77} |
| `xfcePanelPssKb` | {'int': 77} |
| `xfwm4PssKb` | {'int': 77} |
| `xvfbPssKb` | {'int': 77} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 12} |
| `kind` | {'str': 12} |
| `source` | {'str': 12} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=77 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
