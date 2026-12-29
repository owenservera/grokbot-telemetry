# sandbox_telemetry_parse — 2026-12-29 15:12:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1651042 lines=2359
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1065 |
| `process_role_sample` | 1065 |
| `store_fuse_start` | 221 |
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
| `chromeBrowserPssKb` | {'int': 1065} |
| `chromeGpuPssKb` | {'int': 1065} |
| `chromeOtherPssKb` | {'int': 1065} |
| `chromeProcesses` | {'int': 1065} |
| `chromeProfiles` | {'int': 1065} |
| `chromeRendererMaxPssKb` | {'int': 1065} |
| `chromeRendererPssKb` | {'int': 1065} |
| `chromeRenderers` | {'int': 1065} |
| `chromeTabs` | {'int': 1065} |
| `chromeTabsProbedProfiles` | {'int': 1065} |
| `chromeUtilityPssKb` | {'int': 1065} |
| `desktopPssKb` | {'int': 1065} |
| `hostPssKb` | {'int': 1065} |
| `initMode` | {'str': 1065} |
| `kind` | {'str': 1065} |
| `memAvailableKb` | {'int': 1065} |
| `memTotalKb` | {'int': 1065} |
| `memoryTuning` | {'bool': 1065} |
| `otherPssKb` | {'int': 1065} |
| `processes` | {'int': 1065} |
| `pssFallbackProcesses` | {'int': 1065} |
| `pssShmemKb` | {'int': 1065} |
| `shmemKb` | {'int': 1065} |
| `systemdProcesses` | {'int': 1065} |
| `systemdPssKb` | {'int': 1065} |
| `tmpfsDevShmKb` | {'int': 1065} |
| `tmpfsOtherKb` | {'int': 1065} |
| `tmpfsRunKb` | {'int': 1065} |
| `tmpfsRunUserKb` | {'int': 1065} |
| `tmpfsTailnetKb` | {'int': 1065} |
| `tmpfsTotalUsedKb` | {'int': 1065} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1065} |
| `boundedLogPssKb` | {'int': 1065} |
| `boxNodeOtherPssKb` | {'int': 1065} |
| `boxSystemPssKb` | {'int': 1065} |
| `cookiePersistPssKb` | {'int': 1065} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1065} |
| `desktopOtherPssKb` | {'int': 1065} |
| `egressTunnelPssKb` | {'int': 1065} |
| `execDaemonPrimaryPssKb` | {'int': 1065} |
| `execDaemonWindowProcesses` | {'int': 1065} |
| `execDaemonWindowPssKb` | {'int': 1065} |
| `exitWatchPssKb` | {'int': 1065} |
| `kind` | {'str': 1065} |
| `memoryTuning` | {'bool': 1065} |
| `memoryWatchPssKb` | {'int': 1065} |
| `picomPssKb` | {'int': 1065} |
| `playwrightServerPssKb` | {'int': 1065} |
| `playwrightWorkerPssKb` | {'int': 1065} |
| `sandHostPssKb` | {'int': 1065} |
| `sessionSyncPssKb` | {'int': 1065} |
| `storeFusePssKb` | {'int': 1065} |
| `supervisorPssKb` | {'int': 1065} |
| `systemdJournaldPssKb` | {'int': 1065} |
| `systemdOtherPssKb` | {'int': 1065} |
| `trustAnchorsPssKb` | {'int': 1065} |
| `uaGovernorPssKb` | {'int': 1065} |
| `unrecognizedNodeProcesses` | {'int': 1065} |
| `unrecognizedNodePssKb` | {'int': 1065} |
| `unrecognizedOtherPssKb` | {'int': 1065} |
| `webBotAuthPssKb` | {'int': 1065} |
| `websockifyPssKb` | {'int': 1065} |
| `windowRouterPssKb` | {'int': 1065} |
| `x11vncPssKb` | {'int': 1065} |
| `xfcePanelPssKb` | {'int': 1065} |
| `xfwm4PssKb` | {'int': 1065} |
| `xvfbPssKb` | {'int': 1065} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 221} |
| `kind` | {'str': 221} |
| `source` | {'str': 221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1065 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
