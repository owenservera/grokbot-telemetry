# sandbox_telemetry_parse — 2026-12-29 06:45:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1119442 lines=1598
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 722 |
| `process_role_sample` | 722 |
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
| `chromeBrowserPssKb` | {'int': 722} |
| `chromeGpuPssKb` | {'int': 722} |
| `chromeOtherPssKb` | {'int': 722} |
| `chromeProcesses` | {'int': 722} |
| `chromeProfiles` | {'int': 722} |
| `chromeRendererMaxPssKb` | {'int': 722} |
| `chromeRendererPssKb` | {'int': 722} |
| `chromeRenderers` | {'int': 722} |
| `chromeTabs` | {'int': 722} |
| `chromeTabsProbedProfiles` | {'int': 722} |
| `chromeUtilityPssKb` | {'int': 722} |
| `desktopPssKb` | {'int': 722} |
| `hostPssKb` | {'int': 722} |
| `initMode` | {'str': 722} |
| `kind` | {'str': 722} |
| `memAvailableKb` | {'int': 722} |
| `memTotalKb` | {'int': 722} |
| `memoryTuning` | {'bool': 722} |
| `otherPssKb` | {'int': 722} |
| `processes` | {'int': 722} |
| `pssFallbackProcesses` | {'int': 722} |
| `pssShmemKb` | {'int': 722} |
| `shmemKb` | {'int': 722} |
| `systemdProcesses` | {'int': 722} |
| `systemdPssKb` | {'int': 722} |
| `tmpfsDevShmKb` | {'int': 722} |
| `tmpfsOtherKb` | {'int': 722} |
| `tmpfsRunKb` | {'int': 722} |
| `tmpfsRunUserKb` | {'int': 722} |
| `tmpfsTailnetKb` | {'int': 722} |
| `tmpfsTotalUsedKb` | {'int': 722} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 722} |
| `boundedLogPssKb` | {'int': 722} |
| `boxNodeOtherPssKb` | {'int': 722} |
| `boxSystemPssKb` | {'int': 722} |
| `cookiePersistPssKb` | {'int': 722} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 722} |
| `desktopOtherPssKb` | {'int': 722} |
| `egressTunnelPssKb` | {'int': 722} |
| `execDaemonPrimaryPssKb` | {'int': 722} |
| `execDaemonWindowProcesses` | {'int': 722} |
| `execDaemonWindowPssKb` | {'int': 722} |
| `exitWatchPssKb` | {'int': 722} |
| `kind` | {'str': 722} |
| `memoryTuning` | {'bool': 722} |
| `memoryWatchPssKb` | {'int': 722} |
| `picomPssKb` | {'int': 722} |
| `playwrightServerPssKb` | {'int': 722} |
| `playwrightWorkerPssKb` | {'int': 722} |
| `sandHostPssKb` | {'int': 722} |
| `sessionSyncPssKb` | {'int': 722} |
| `storeFusePssKb` | {'int': 722} |
| `supervisorPssKb` | {'int': 722} |
| `systemdJournaldPssKb` | {'int': 722} |
| `systemdOtherPssKb` | {'int': 722} |
| `trustAnchorsPssKb` | {'int': 722} |
| `uaGovernorPssKb` | {'int': 722} |
| `unrecognizedNodeProcesses` | {'int': 722} |
| `unrecognizedNodePssKb` | {'int': 722} |
| `unrecognizedOtherPssKb` | {'int': 722} |
| `webBotAuthPssKb` | {'int': 722} |
| `websockifyPssKb` | {'int': 722} |
| `windowRouterPssKb` | {'int': 722} |
| `x11vncPssKb` | {'int': 722} |
| `xfcePanelPssKb` | {'int': 722} |
| `xfwm4PssKb` | {'int': 722} |
| `xvfbPssKb` | {'int': 722} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 146} |
| `kind` | {'str': 146} |
| `source` | {'str': 146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=722 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
