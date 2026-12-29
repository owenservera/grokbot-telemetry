# sandbox_telemetry_parse — 2026-12-29 05:59:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1060773 lines=1517
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 684 |
| `process_role_sample` | 684 |
| `store_fuse_start` | 141 |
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
| `chromeBrowserPssKb` | {'int': 684} |
| `chromeGpuPssKb` | {'int': 684} |
| `chromeOtherPssKb` | {'int': 684} |
| `chromeProcesses` | {'int': 684} |
| `chromeProfiles` | {'int': 684} |
| `chromeRendererMaxPssKb` | {'int': 684} |
| `chromeRendererPssKb` | {'int': 684} |
| `chromeRenderers` | {'int': 684} |
| `chromeTabs` | {'int': 684} |
| `chromeTabsProbedProfiles` | {'int': 684} |
| `chromeUtilityPssKb` | {'int': 684} |
| `desktopPssKb` | {'int': 684} |
| `hostPssKb` | {'int': 684} |
| `initMode` | {'str': 684} |
| `kind` | {'str': 684} |
| `memAvailableKb` | {'int': 684} |
| `memTotalKb` | {'int': 684} |
| `memoryTuning` | {'bool': 684} |
| `otherPssKb` | {'int': 684} |
| `processes` | {'int': 684} |
| `pssFallbackProcesses` | {'int': 684} |
| `pssShmemKb` | {'int': 684} |
| `shmemKb` | {'int': 684} |
| `systemdProcesses` | {'int': 684} |
| `systemdPssKb` | {'int': 684} |
| `tmpfsDevShmKb` | {'int': 684} |
| `tmpfsOtherKb` | {'int': 684} |
| `tmpfsRunKb` | {'int': 684} |
| `tmpfsRunUserKb` | {'int': 684} |
| `tmpfsTailnetKb` | {'int': 684} |
| `tmpfsTotalUsedKb` | {'int': 684} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 684} |
| `boundedLogPssKb` | {'int': 684} |
| `boxNodeOtherPssKb` | {'int': 684} |
| `boxSystemPssKb` | {'int': 684} |
| `cookiePersistPssKb` | {'int': 684} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 684} |
| `desktopOtherPssKb` | {'int': 684} |
| `egressTunnelPssKb` | {'int': 684} |
| `execDaemonPrimaryPssKb` | {'int': 684} |
| `execDaemonWindowProcesses` | {'int': 684} |
| `execDaemonWindowPssKb` | {'int': 684} |
| `exitWatchPssKb` | {'int': 684} |
| `kind` | {'str': 684} |
| `memoryTuning` | {'bool': 684} |
| `memoryWatchPssKb` | {'int': 684} |
| `picomPssKb` | {'int': 684} |
| `playwrightServerPssKb` | {'int': 684} |
| `playwrightWorkerPssKb` | {'int': 684} |
| `sandHostPssKb` | {'int': 684} |
| `sessionSyncPssKb` | {'int': 684} |
| `storeFusePssKb` | {'int': 684} |
| `supervisorPssKb` | {'int': 684} |
| `systemdJournaldPssKb` | {'int': 684} |
| `systemdOtherPssKb` | {'int': 684} |
| `trustAnchorsPssKb` | {'int': 684} |
| `uaGovernorPssKb` | {'int': 684} |
| `unrecognizedNodeProcesses` | {'int': 684} |
| `unrecognizedNodePssKb` | {'int': 684} |
| `unrecognizedOtherPssKb` | {'int': 684} |
| `webBotAuthPssKb` | {'int': 684} |
| `websockifyPssKb` | {'int': 684} |
| `windowRouterPssKb` | {'int': 684} |
| `x11vncPssKb` | {'int': 684} |
| `xfcePanelPssKb` | {'int': 684} |
| `xfwm4PssKb` | {'int': 684} |
| `xvfbPssKb` | {'int': 684} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 141} |
| `kind` | {'str': 141} |
| `source` | {'str': 141} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=684 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
