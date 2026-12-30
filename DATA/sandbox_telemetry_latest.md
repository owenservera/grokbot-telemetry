# sandbox_telemetry_parse — 2026-12-30 05:23:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2610637 lines=3710
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1685 |
| `process_role_sample` | 1685 |
| `store_fuse_start` | 332 |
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
| `chromeBrowserPssKb` | {'int': 1685} |
| `chromeGpuPssKb` | {'int': 1685} |
| `chromeOtherPssKb` | {'int': 1685} |
| `chromeProcesses` | {'int': 1685} |
| `chromeProfiles` | {'int': 1685} |
| `chromeRendererMaxPssKb` | {'int': 1685} |
| `chromeRendererPssKb` | {'int': 1685} |
| `chromeRenderers` | {'int': 1685} |
| `chromeTabs` | {'int': 1685} |
| `chromeTabsProbedProfiles` | {'int': 1685} |
| `chromeUtilityPssKb` | {'int': 1685} |
| `desktopPssKb` | {'int': 1685} |
| `hostPssKb` | {'int': 1685} |
| `initMode` | {'str': 1685} |
| `kind` | {'str': 1685} |
| `memAvailableKb` | {'int': 1685} |
| `memTotalKb` | {'int': 1685} |
| `memoryTuning` | {'bool': 1685} |
| `otherPssKb` | {'int': 1685} |
| `processes` | {'int': 1685} |
| `pssFallbackProcesses` | {'int': 1685} |
| `pssShmemKb` | {'int': 1685} |
| `shmemKb` | {'int': 1685} |
| `systemdProcesses` | {'int': 1685} |
| `systemdPssKb` | {'int': 1685} |
| `tmpfsDevShmKb` | {'int': 1685} |
| `tmpfsOtherKb` | {'int': 1685} |
| `tmpfsRunKb` | {'int': 1685} |
| `tmpfsRunUserKb` | {'int': 1685} |
| `tmpfsTailnetKb` | {'int': 1685} |
| `tmpfsTotalUsedKb` | {'int': 1685} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1685} |
| `boundedLogPssKb` | {'int': 1685} |
| `boxNodeOtherPssKb` | {'int': 1685} |
| `boxSystemPssKb` | {'int': 1685} |
| `cookiePersistPssKb` | {'int': 1685} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1685} |
| `desktopOtherPssKb` | {'int': 1685} |
| `egressTunnelPssKb` | {'int': 1685} |
| `execDaemonPrimaryPssKb` | {'int': 1685} |
| `execDaemonWindowProcesses` | {'int': 1685} |
| `execDaemonWindowPssKb` | {'int': 1685} |
| `exitWatchPssKb` | {'int': 1685} |
| `kind` | {'str': 1685} |
| `memoryTuning` | {'bool': 1685} |
| `memoryWatchPssKb` | {'int': 1685} |
| `picomPssKb` | {'int': 1685} |
| `playwrightServerPssKb` | {'int': 1685} |
| `playwrightWorkerPssKb` | {'int': 1685} |
| `sandHostPssKb` | {'int': 1685} |
| `sessionSyncPssKb` | {'int': 1685} |
| `storeFusePssKb` | {'int': 1685} |
| `supervisorPssKb` | {'int': 1685} |
| `systemdJournaldPssKb` | {'int': 1685} |
| `systemdOtherPssKb` | {'int': 1685} |
| `trustAnchorsPssKb` | {'int': 1685} |
| `uaGovernorPssKb` | {'int': 1685} |
| `unrecognizedNodeProcesses` | {'int': 1685} |
| `unrecognizedNodePssKb` | {'int': 1685} |
| `unrecognizedOtherPssKb` | {'int': 1685} |
| `webBotAuthPssKb` | {'int': 1685} |
| `websockifyPssKb` | {'int': 1685} |
| `windowRouterPssKb` | {'int': 1685} |
| `x11vncPssKb` | {'int': 1685} |
| `xfcePanelPssKb` | {'int': 1685} |
| `xfwm4PssKb` | {'int': 1685} |
| `xvfbPssKb` | {'int': 1685} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 332} |
| `kind` | {'str': 332} |
| `source` | {'str': 332} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1685 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
