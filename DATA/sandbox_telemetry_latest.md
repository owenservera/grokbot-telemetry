# sandbox_telemetry_parse — 2026-12-29 06:30:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1094882 lines=1566
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 706 |
| `process_role_sample` | 706 |
| `store_fuse_start` | 146 |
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
| `chromeBrowserPssKb` | {'int': 706} |
| `chromeGpuPssKb` | {'int': 706} |
| `chromeOtherPssKb` | {'int': 706} |
| `chromeProcesses` | {'int': 706} |
| `chromeProfiles` | {'int': 706} |
| `chromeRendererMaxPssKb` | {'int': 706} |
| `chromeRendererPssKb` | {'int': 706} |
| `chromeRenderers` | {'int': 706} |
| `chromeTabs` | {'int': 706} |
| `chromeTabsProbedProfiles` | {'int': 706} |
| `chromeUtilityPssKb` | {'int': 706} |
| `desktopPssKb` | {'int': 706} |
| `hostPssKb` | {'int': 706} |
| `initMode` | {'str': 706} |
| `kind` | {'str': 706} |
| `memAvailableKb` | {'int': 706} |
| `memTotalKb` | {'int': 706} |
| `memoryTuning` | {'bool': 706} |
| `otherPssKb` | {'int': 706} |
| `processes` | {'int': 706} |
| `pssFallbackProcesses` | {'int': 706} |
| `pssShmemKb` | {'int': 706} |
| `shmemKb` | {'int': 706} |
| `systemdProcesses` | {'int': 706} |
| `systemdPssKb` | {'int': 706} |
| `tmpfsDevShmKb` | {'int': 706} |
| `tmpfsOtherKb` | {'int': 706} |
| `tmpfsRunKb` | {'int': 706} |
| `tmpfsRunUserKb` | {'int': 706} |
| `tmpfsTailnetKb` | {'int': 706} |
| `tmpfsTotalUsedKb` | {'int': 706} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 706} |
| `boundedLogPssKb` | {'int': 706} |
| `boxNodeOtherPssKb` | {'int': 706} |
| `boxSystemPssKb` | {'int': 706} |
| `cookiePersistPssKb` | {'int': 706} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 706} |
| `desktopOtherPssKb` | {'int': 706} |
| `egressTunnelPssKb` | {'int': 706} |
| `execDaemonPrimaryPssKb` | {'int': 706} |
| `execDaemonWindowProcesses` | {'int': 706} |
| `execDaemonWindowPssKb` | {'int': 706} |
| `exitWatchPssKb` | {'int': 706} |
| `kind` | {'str': 706} |
| `memoryTuning` | {'bool': 706} |
| `memoryWatchPssKb` | {'int': 706} |
| `picomPssKb` | {'int': 706} |
| `playwrightServerPssKb` | {'int': 706} |
| `playwrightWorkerPssKb` | {'int': 706} |
| `sandHostPssKb` | {'int': 706} |
| `sessionSyncPssKb` | {'int': 706} |
| `storeFusePssKb` | {'int': 706} |
| `supervisorPssKb` | {'int': 706} |
| `systemdJournaldPssKb` | {'int': 706} |
| `systemdOtherPssKb` | {'int': 706} |
| `trustAnchorsPssKb` | {'int': 706} |
| `uaGovernorPssKb` | {'int': 706} |
| `unrecognizedNodeProcesses` | {'int': 706} |
| `unrecognizedNodePssKb` | {'int': 706} |
| `unrecognizedOtherPssKb` | {'int': 706} |
| `webBotAuthPssKb` | {'int': 706} |
| `websockifyPssKb` | {'int': 706} |
| `windowRouterPssKb` | {'int': 706} |
| `x11vncPssKb` | {'int': 706} |
| `xfcePanelPssKb` | {'int': 706} |
| `xfwm4PssKb` | {'int': 706} |
| `xvfbPssKb` | {'int': 706} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 146} |
| `kind` | {'str': 146} |
| `source` | {'str': 146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=706 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
