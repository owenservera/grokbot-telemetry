# sandbox_telemetry_parse — 2026-12-30 04:23:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2539448 lines=3610
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1639 |
| `process_role_sample` | 1639 |
| `store_fuse_start` | 324 |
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
| `chromeBrowserPssKb` | {'int': 1639} |
| `chromeGpuPssKb` | {'int': 1639} |
| `chromeOtherPssKb` | {'int': 1639} |
| `chromeProcesses` | {'int': 1639} |
| `chromeProfiles` | {'int': 1639} |
| `chromeRendererMaxPssKb` | {'int': 1639} |
| `chromeRendererPssKb` | {'int': 1639} |
| `chromeRenderers` | {'int': 1639} |
| `chromeTabs` | {'int': 1639} |
| `chromeTabsProbedProfiles` | {'int': 1639} |
| `chromeUtilityPssKb` | {'int': 1639} |
| `desktopPssKb` | {'int': 1639} |
| `hostPssKb` | {'int': 1639} |
| `initMode` | {'str': 1639} |
| `kind` | {'str': 1639} |
| `memAvailableKb` | {'int': 1639} |
| `memTotalKb` | {'int': 1639} |
| `memoryTuning` | {'bool': 1639} |
| `otherPssKb` | {'int': 1639} |
| `processes` | {'int': 1639} |
| `pssFallbackProcesses` | {'int': 1639} |
| `pssShmemKb` | {'int': 1639} |
| `shmemKb` | {'int': 1639} |
| `systemdProcesses` | {'int': 1639} |
| `systemdPssKb` | {'int': 1639} |
| `tmpfsDevShmKb` | {'int': 1639} |
| `tmpfsOtherKb` | {'int': 1639} |
| `tmpfsRunKb` | {'int': 1639} |
| `tmpfsRunUserKb` | {'int': 1639} |
| `tmpfsTailnetKb` | {'int': 1639} |
| `tmpfsTotalUsedKb` | {'int': 1639} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1639} |
| `boundedLogPssKb` | {'int': 1639} |
| `boxNodeOtherPssKb` | {'int': 1639} |
| `boxSystemPssKb` | {'int': 1639} |
| `cookiePersistPssKb` | {'int': 1639} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1639} |
| `desktopOtherPssKb` | {'int': 1639} |
| `egressTunnelPssKb` | {'int': 1639} |
| `execDaemonPrimaryPssKb` | {'int': 1639} |
| `execDaemonWindowProcesses` | {'int': 1639} |
| `execDaemonWindowPssKb` | {'int': 1639} |
| `exitWatchPssKb` | {'int': 1639} |
| `kind` | {'str': 1639} |
| `memoryTuning` | {'bool': 1639} |
| `memoryWatchPssKb` | {'int': 1639} |
| `picomPssKb` | {'int': 1639} |
| `playwrightServerPssKb` | {'int': 1639} |
| `playwrightWorkerPssKb` | {'int': 1639} |
| `sandHostPssKb` | {'int': 1639} |
| `sessionSyncPssKb` | {'int': 1639} |
| `storeFusePssKb` | {'int': 1639} |
| `supervisorPssKb` | {'int': 1639} |
| `systemdJournaldPssKb` | {'int': 1639} |
| `systemdOtherPssKb` | {'int': 1639} |
| `trustAnchorsPssKb` | {'int': 1639} |
| `uaGovernorPssKb` | {'int': 1639} |
| `unrecognizedNodeProcesses` | {'int': 1639} |
| `unrecognizedNodePssKb` | {'int': 1639} |
| `unrecognizedOtherPssKb` | {'int': 1639} |
| `webBotAuthPssKb` | {'int': 1639} |
| `websockifyPssKb` | {'int': 1639} |
| `windowRouterPssKb` | {'int': 1639} |
| `x11vncPssKb` | {'int': 1639} |
| `xfcePanelPssKb` | {'int': 1639} |
| `xfwm4PssKb` | {'int': 1639} |
| `xvfbPssKb` | {'int': 1639} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 324} |
| `kind` | {'str': 324} |
| `source` | {'str': 324} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1639 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
