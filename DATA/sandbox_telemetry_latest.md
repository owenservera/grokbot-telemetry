# sandbox_telemetry_parse — 2026-12-28 15:05:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=54816 lines=83
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 35 |
| `process_role_sample` | 35 |
| `store_fuse_start` | 5 |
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
| `chromeBrowserPssKb` | {'int': 35} |
| `chromeGpuPssKb` | {'int': 35} |
| `chromeOtherPssKb` | {'int': 35} |
| `chromeProcesses` | {'int': 35} |
| `chromeProfiles` | {'int': 35} |
| `chromeRendererMaxPssKb` | {'int': 35} |
| `chromeRendererPssKb` | {'int': 35} |
| `chromeRenderers` | {'int': 35} |
| `chromeTabs` | {'int': 35} |
| `chromeTabsProbedProfiles` | {'int': 35} |
| `chromeUtilityPssKb` | {'int': 35} |
| `desktopPssKb` | {'int': 35} |
| `hostPssKb` | {'int': 35} |
| `initMode` | {'str': 35} |
| `kind` | {'str': 35} |
| `memAvailableKb` | {'int': 35} |
| `memTotalKb` | {'int': 35} |
| `memoryTuning` | {'bool': 35} |
| `otherPssKb` | {'int': 35} |
| `processes` | {'int': 35} |
| `pssFallbackProcesses` | {'int': 35} |
| `pssShmemKb` | {'int': 35} |
| `shmemKb` | {'int': 35} |
| `systemdProcesses` | {'int': 35} |
| `systemdPssKb` | {'int': 35} |
| `tmpfsDevShmKb` | {'int': 35} |
| `tmpfsOtherKb` | {'int': 35} |
| `tmpfsRunKb` | {'int': 35} |
| `tmpfsRunUserKb` | {'int': 35} |
| `tmpfsTailnetKb` | {'int': 35} |
| `tmpfsTotalUsedKb` | {'int': 35} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 35} |
| `boundedLogPssKb` | {'int': 35} |
| `boxNodeOtherPssKb` | {'int': 35} |
| `boxSystemPssKb` | {'int': 35} |
| `cookiePersistPssKb` | {'int': 35} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 35} |
| `desktopOtherPssKb` | {'int': 35} |
| `egressTunnelPssKb` | {'int': 35} |
| `execDaemonPrimaryPssKb` | {'int': 35} |
| `execDaemonWindowProcesses` | {'int': 35} |
| `execDaemonWindowPssKb` | {'int': 35} |
| `exitWatchPssKb` | {'int': 35} |
| `kind` | {'str': 35} |
| `memoryTuning` | {'bool': 35} |
| `memoryWatchPssKb` | {'int': 35} |
| `picomPssKb` | {'int': 35} |
| `playwrightServerPssKb` | {'int': 35} |
| `playwrightWorkerPssKb` | {'int': 35} |
| `sandHostPssKb` | {'int': 35} |
| `sessionSyncPssKb` | {'int': 35} |
| `storeFusePssKb` | {'int': 35} |
| `supervisorPssKb` | {'int': 35} |
| `systemdJournaldPssKb` | {'int': 35} |
| `systemdOtherPssKb` | {'int': 35} |
| `trustAnchorsPssKb` | {'int': 35} |
| `uaGovernorPssKb` | {'int': 35} |
| `unrecognizedNodeProcesses` | {'int': 35} |
| `unrecognizedNodePssKb` | {'int': 35} |
| `unrecognizedOtherPssKb` | {'int': 35} |
| `webBotAuthPssKb` | {'int': 35} |
| `websockifyPssKb` | {'int': 35} |
| `windowRouterPssKb` | {'int': 35} |
| `x11vncPssKb` | {'int': 35} |
| `xfcePanelPssKb` | {'int': 35} |
| `xfwm4PssKb` | {'int': 35} |
| `xvfbPssKb` | {'int': 35} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 5} |
| `kind` | {'str': 5} |
| `source` | {'str': 5} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=35 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
