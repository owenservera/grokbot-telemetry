# sandbox_telemetry_parse — 2026-12-30 06:23:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2693571 lines=3820
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1739 |
| `process_role_sample` | 1739 |
| `store_fuse_start` | 334 |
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
| `chromeBrowserPssKb` | {'int': 1739} |
| `chromeGpuPssKb` | {'int': 1739} |
| `chromeOtherPssKb` | {'int': 1739} |
| `chromeProcesses` | {'int': 1739} |
| `chromeProfiles` | {'int': 1739} |
| `chromeRendererMaxPssKb` | {'int': 1739} |
| `chromeRendererPssKb` | {'int': 1739} |
| `chromeRenderers` | {'int': 1739} |
| `chromeTabs` | {'int': 1739} |
| `chromeTabsProbedProfiles` | {'int': 1739} |
| `chromeUtilityPssKb` | {'int': 1739} |
| `desktopPssKb` | {'int': 1739} |
| `hostPssKb` | {'int': 1739} |
| `initMode` | {'str': 1739} |
| `kind` | {'str': 1739} |
| `memAvailableKb` | {'int': 1739} |
| `memTotalKb` | {'int': 1739} |
| `memoryTuning` | {'bool': 1739} |
| `otherPssKb` | {'int': 1739} |
| `processes` | {'int': 1739} |
| `pssFallbackProcesses` | {'int': 1739} |
| `pssShmemKb` | {'int': 1739} |
| `shmemKb` | {'int': 1739} |
| `systemdProcesses` | {'int': 1739} |
| `systemdPssKb` | {'int': 1739} |
| `tmpfsDevShmKb` | {'int': 1739} |
| `tmpfsOtherKb` | {'int': 1739} |
| `tmpfsRunKb` | {'int': 1739} |
| `tmpfsRunUserKb` | {'int': 1739} |
| `tmpfsTailnetKb` | {'int': 1739} |
| `tmpfsTotalUsedKb` | {'int': 1739} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1739} |
| `boundedLogPssKb` | {'int': 1739} |
| `boxNodeOtherPssKb` | {'int': 1739} |
| `boxSystemPssKb` | {'int': 1739} |
| `cookiePersistPssKb` | {'int': 1739} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1739} |
| `desktopOtherPssKb` | {'int': 1739} |
| `egressTunnelPssKb` | {'int': 1739} |
| `execDaemonPrimaryPssKb` | {'int': 1739} |
| `execDaemonWindowProcesses` | {'int': 1739} |
| `execDaemonWindowPssKb` | {'int': 1739} |
| `exitWatchPssKb` | {'int': 1739} |
| `kind` | {'str': 1739} |
| `memoryTuning` | {'bool': 1739} |
| `memoryWatchPssKb` | {'int': 1739} |
| `picomPssKb` | {'int': 1739} |
| `playwrightServerPssKb` | {'int': 1739} |
| `playwrightWorkerPssKb` | {'int': 1739} |
| `sandHostPssKb` | {'int': 1739} |
| `sessionSyncPssKb` | {'int': 1739} |
| `storeFusePssKb` | {'int': 1739} |
| `supervisorPssKb` | {'int': 1739} |
| `systemdJournaldPssKb` | {'int': 1739} |
| `systemdOtherPssKb` | {'int': 1739} |
| `trustAnchorsPssKb` | {'int': 1739} |
| `uaGovernorPssKb` | {'int': 1739} |
| `unrecognizedNodeProcesses` | {'int': 1739} |
| `unrecognizedNodePssKb` | {'int': 1739} |
| `unrecognizedOtherPssKb` | {'int': 1739} |
| `webBotAuthPssKb` | {'int': 1739} |
| `websockifyPssKb` | {'int': 1739} |
| `windowRouterPssKb` | {'int': 1739} |
| `x11vncPssKb` | {'int': 1739} |
| `xfcePanelPssKb` | {'int': 1739} |
| `xfwm4PssKb` | {'int': 1739} |
| `xvfbPssKb` | {'int': 1739} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 334} |
| `kind` | {'str': 334} |
| `source` | {'str': 334} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1739 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
