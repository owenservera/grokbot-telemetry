# sandbox_telemetry_parse — 2026-12-29 15:42:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1685066 lines=2405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1086 |
| `process_role_sample` | 1086 |
| `store_fuse_start` | 225 |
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
| `chromeBrowserPssKb` | {'int': 1086} |
| `chromeGpuPssKb` | {'int': 1086} |
| `chromeOtherPssKb` | {'int': 1086} |
| `chromeProcesses` | {'int': 1086} |
| `chromeProfiles` | {'int': 1086} |
| `chromeRendererMaxPssKb` | {'int': 1086} |
| `chromeRendererPssKb` | {'int': 1086} |
| `chromeRenderers` | {'int': 1086} |
| `chromeTabs` | {'int': 1086} |
| `chromeTabsProbedProfiles` | {'int': 1086} |
| `chromeUtilityPssKb` | {'int': 1086} |
| `desktopPssKb` | {'int': 1086} |
| `hostPssKb` | {'int': 1086} |
| `initMode` | {'str': 1086} |
| `kind` | {'str': 1086} |
| `memAvailableKb` | {'int': 1086} |
| `memTotalKb` | {'int': 1086} |
| `memoryTuning` | {'bool': 1086} |
| `otherPssKb` | {'int': 1086} |
| `processes` | {'int': 1086} |
| `pssFallbackProcesses` | {'int': 1086} |
| `pssShmemKb` | {'int': 1086} |
| `shmemKb` | {'int': 1086} |
| `systemdProcesses` | {'int': 1086} |
| `systemdPssKb` | {'int': 1086} |
| `tmpfsDevShmKb` | {'int': 1086} |
| `tmpfsOtherKb` | {'int': 1086} |
| `tmpfsRunKb` | {'int': 1086} |
| `tmpfsRunUserKb` | {'int': 1086} |
| `tmpfsTailnetKb` | {'int': 1086} |
| `tmpfsTotalUsedKb` | {'int': 1086} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1086} |
| `boundedLogPssKb` | {'int': 1086} |
| `boxNodeOtherPssKb` | {'int': 1086} |
| `boxSystemPssKb` | {'int': 1086} |
| `cookiePersistPssKb` | {'int': 1086} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1086} |
| `desktopOtherPssKb` | {'int': 1086} |
| `egressTunnelPssKb` | {'int': 1086} |
| `execDaemonPrimaryPssKb` | {'int': 1086} |
| `execDaemonWindowProcesses` | {'int': 1086} |
| `execDaemonWindowPssKb` | {'int': 1086} |
| `exitWatchPssKb` | {'int': 1086} |
| `kind` | {'str': 1086} |
| `memoryTuning` | {'bool': 1086} |
| `memoryWatchPssKb` | {'int': 1086} |
| `picomPssKb` | {'int': 1086} |
| `playwrightServerPssKb` | {'int': 1086} |
| `playwrightWorkerPssKb` | {'int': 1086} |
| `sandHostPssKb` | {'int': 1086} |
| `sessionSyncPssKb` | {'int': 1086} |
| `storeFusePssKb` | {'int': 1086} |
| `supervisorPssKb` | {'int': 1086} |
| `systemdJournaldPssKb` | {'int': 1086} |
| `systemdOtherPssKb` | {'int': 1086} |
| `trustAnchorsPssKb` | {'int': 1086} |
| `uaGovernorPssKb` | {'int': 1086} |
| `unrecognizedNodeProcesses` | {'int': 1086} |
| `unrecognizedNodePssKb` | {'int': 1086} |
| `unrecognizedOtherPssKb` | {'int': 1086} |
| `webBotAuthPssKb` | {'int': 1086} |
| `websockifyPssKb` | {'int': 1086} |
| `windowRouterPssKb` | {'int': 1086} |
| `x11vncPssKb` | {'int': 1086} |
| `xfcePanelPssKb` | {'int': 1086} |
| `xfwm4PssKb` | {'int': 1086} |
| `xvfbPssKb` | {'int': 1086} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 225} |
| `kind` | {'str': 225} |
| `source` | {'str': 225} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1086 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
