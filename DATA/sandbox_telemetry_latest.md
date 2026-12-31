# sandbox_telemetry_parse — 2026-12-31 03:13:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4044550 lines=5757
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2610 |
| `process_role_sample` | 2610 |
| `store_fuse_start` | 525 |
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
| `chromeBrowserPssKb` | {'int': 2610} |
| `chromeGpuPssKb` | {'int': 2610} |
| `chromeOtherPssKb` | {'int': 2610} |
| `chromeProcesses` | {'int': 2610} |
| `chromeProfiles` | {'int': 2610} |
| `chromeRendererMaxPssKb` | {'int': 2610} |
| `chromeRendererPssKb` | {'int': 2610} |
| `chromeRenderers` | {'int': 2610} |
| `chromeTabs` | {'int': 2610} |
| `chromeTabsProbedProfiles` | {'int': 2610} |
| `chromeUtilityPssKb` | {'int': 2610} |
| `desktopPssKb` | {'int': 2610} |
| `hostPssKb` | {'int': 2610} |
| `initMode` | {'str': 2610} |
| `kind` | {'str': 2610} |
| `memAvailableKb` | {'int': 2610} |
| `memTotalKb` | {'int': 2610} |
| `memoryTuning` | {'bool': 2610} |
| `otherPssKb` | {'int': 2610} |
| `processes` | {'int': 2610} |
| `pssFallbackProcesses` | {'int': 2610} |
| `pssShmemKb` | {'int': 2610} |
| `shmemKb` | {'int': 2610} |
| `systemdProcesses` | {'int': 2610} |
| `systemdPssKb` | {'int': 2610} |
| `tmpfsDevShmKb` | {'int': 2610} |
| `tmpfsOtherKb` | {'int': 2610} |
| `tmpfsRunKb` | {'int': 2610} |
| `tmpfsRunUserKb` | {'int': 2610} |
| `tmpfsTailnetKb` | {'int': 2610} |
| `tmpfsTotalUsedKb` | {'int': 2610} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2610} |
| `boundedLogPssKb` | {'int': 2610} |
| `boxNodeOtherPssKb` | {'int': 2610} |
| `boxSystemPssKb` | {'int': 2610} |
| `cookiePersistPssKb` | {'int': 2610} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2610} |
| `desktopOtherPssKb` | {'int': 2610} |
| `egressTunnelPssKb` | {'int': 2610} |
| `execDaemonPrimaryPssKb` | {'int': 2610} |
| `execDaemonWindowProcesses` | {'int': 2610} |
| `execDaemonWindowPssKb` | {'int': 2610} |
| `exitWatchPssKb` | {'int': 2610} |
| `kind` | {'str': 2610} |
| `memoryTuning` | {'bool': 2610} |
| `memoryWatchPssKb` | {'int': 2610} |
| `picomPssKb` | {'int': 2610} |
| `playwrightServerPssKb` | {'int': 2610} |
| `playwrightWorkerPssKb` | {'int': 2610} |
| `sandHostPssKb` | {'int': 2610} |
| `sessionSyncPssKb` | {'int': 2610} |
| `storeFusePssKb` | {'int': 2610} |
| `supervisorPssKb` | {'int': 2610} |
| `systemdJournaldPssKb` | {'int': 2610} |
| `systemdOtherPssKb` | {'int': 2610} |
| `trustAnchorsPssKb` | {'int': 2610} |
| `uaGovernorPssKb` | {'int': 2610} |
| `unrecognizedNodeProcesses` | {'int': 2610} |
| `unrecognizedNodePssKb` | {'int': 2610} |
| `unrecognizedOtherPssKb` | {'int': 2610} |
| `webBotAuthPssKb` | {'int': 2610} |
| `websockifyPssKb` | {'int': 2610} |
| `windowRouterPssKb` | {'int': 2610} |
| `x11vncPssKb` | {'int': 2610} |
| `xfcePanelPssKb` | {'int': 2610} |
| `xfwm4PssKb` | {'int': 2610} |
| `xvfbPssKb` | {'int': 2610} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 525} |
| `kind` | {'str': 525} |
| `source` | {'str': 525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2610 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
