# sandbox_telemetry_parse — 2026-12-29 07:38:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1176734 lines=1679
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 759 |
| `process_role_sample` | 759 |
| `store_fuse_start` | 153 |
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
| `chromeBrowserPssKb` | {'int': 759} |
| `chromeGpuPssKb` | {'int': 759} |
| `chromeOtherPssKb` | {'int': 759} |
| `chromeProcesses` | {'int': 759} |
| `chromeProfiles` | {'int': 759} |
| `chromeRendererMaxPssKb` | {'int': 759} |
| `chromeRendererPssKb` | {'int': 759} |
| `chromeRenderers` | {'int': 759} |
| `chromeTabs` | {'int': 759} |
| `chromeTabsProbedProfiles` | {'int': 759} |
| `chromeUtilityPssKb` | {'int': 759} |
| `desktopPssKb` | {'int': 759} |
| `hostPssKb` | {'int': 759} |
| `initMode` | {'str': 759} |
| `kind` | {'str': 759} |
| `memAvailableKb` | {'int': 759} |
| `memTotalKb` | {'int': 759} |
| `memoryTuning` | {'bool': 759} |
| `otherPssKb` | {'int': 759} |
| `processes` | {'int': 759} |
| `pssFallbackProcesses` | {'int': 759} |
| `pssShmemKb` | {'int': 759} |
| `shmemKb` | {'int': 759} |
| `systemdProcesses` | {'int': 759} |
| `systemdPssKb` | {'int': 759} |
| `tmpfsDevShmKb` | {'int': 759} |
| `tmpfsOtherKb` | {'int': 759} |
| `tmpfsRunKb` | {'int': 759} |
| `tmpfsRunUserKb` | {'int': 759} |
| `tmpfsTailnetKb` | {'int': 759} |
| `tmpfsTotalUsedKb` | {'int': 759} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 759} |
| `boundedLogPssKb` | {'int': 759} |
| `boxNodeOtherPssKb` | {'int': 759} |
| `boxSystemPssKb` | {'int': 759} |
| `cookiePersistPssKb` | {'int': 759} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 759} |
| `desktopOtherPssKb` | {'int': 759} |
| `egressTunnelPssKb` | {'int': 759} |
| `execDaemonPrimaryPssKb` | {'int': 759} |
| `execDaemonWindowProcesses` | {'int': 759} |
| `execDaemonWindowPssKb` | {'int': 759} |
| `exitWatchPssKb` | {'int': 759} |
| `kind` | {'str': 759} |
| `memoryTuning` | {'bool': 759} |
| `memoryWatchPssKb` | {'int': 759} |
| `picomPssKb` | {'int': 759} |
| `playwrightServerPssKb` | {'int': 759} |
| `playwrightWorkerPssKb` | {'int': 759} |
| `sandHostPssKb` | {'int': 759} |
| `sessionSyncPssKb` | {'int': 759} |
| `storeFusePssKb` | {'int': 759} |
| `supervisorPssKb` | {'int': 759} |
| `systemdJournaldPssKb` | {'int': 759} |
| `systemdOtherPssKb` | {'int': 759} |
| `trustAnchorsPssKb` | {'int': 759} |
| `uaGovernorPssKb` | {'int': 759} |
| `unrecognizedNodeProcesses` | {'int': 759} |
| `unrecognizedNodePssKb` | {'int': 759} |
| `unrecognizedOtherPssKb` | {'int': 759} |
| `webBotAuthPssKb` | {'int': 759} |
| `websockifyPssKb` | {'int': 759} |
| `windowRouterPssKb` | {'int': 759} |
| `x11vncPssKb` | {'int': 759} |
| `xfcePanelPssKb` | {'int': 759} |
| `xfwm4PssKb` | {'int': 759} |
| `xvfbPssKb` | {'int': 759} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 153} |
| `kind` | {'str': 153} |
| `source` | {'str': 153} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=759 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
