# sandbox_telemetry_parse — 2026-12-30 05:07:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2587559 lines=3679
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1670 |
| `process_role_sample` | 1670 |
| `store_fuse_start` | 331 |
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
| `chromeBrowserPssKb` | {'int': 1670} |
| `chromeGpuPssKb` | {'int': 1670} |
| `chromeOtherPssKb` | {'int': 1670} |
| `chromeProcesses` | {'int': 1670} |
| `chromeProfiles` | {'int': 1670} |
| `chromeRendererMaxPssKb` | {'int': 1670} |
| `chromeRendererPssKb` | {'int': 1670} |
| `chromeRenderers` | {'int': 1670} |
| `chromeTabs` | {'int': 1670} |
| `chromeTabsProbedProfiles` | {'int': 1670} |
| `chromeUtilityPssKb` | {'int': 1670} |
| `desktopPssKb` | {'int': 1670} |
| `hostPssKb` | {'int': 1670} |
| `initMode` | {'str': 1670} |
| `kind` | {'str': 1670} |
| `memAvailableKb` | {'int': 1670} |
| `memTotalKb` | {'int': 1670} |
| `memoryTuning` | {'bool': 1670} |
| `otherPssKb` | {'int': 1670} |
| `processes` | {'int': 1670} |
| `pssFallbackProcesses` | {'int': 1670} |
| `pssShmemKb` | {'int': 1670} |
| `shmemKb` | {'int': 1670} |
| `systemdProcesses` | {'int': 1670} |
| `systemdPssKb` | {'int': 1670} |
| `tmpfsDevShmKb` | {'int': 1670} |
| `tmpfsOtherKb` | {'int': 1670} |
| `tmpfsRunKb` | {'int': 1670} |
| `tmpfsRunUserKb` | {'int': 1670} |
| `tmpfsTailnetKb` | {'int': 1670} |
| `tmpfsTotalUsedKb` | {'int': 1670} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1670} |
| `boundedLogPssKb` | {'int': 1670} |
| `boxNodeOtherPssKb` | {'int': 1670} |
| `boxSystemPssKb` | {'int': 1670} |
| `cookiePersistPssKb` | {'int': 1670} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1670} |
| `desktopOtherPssKb` | {'int': 1670} |
| `egressTunnelPssKb` | {'int': 1670} |
| `execDaemonPrimaryPssKb` | {'int': 1670} |
| `execDaemonWindowProcesses` | {'int': 1670} |
| `execDaemonWindowPssKb` | {'int': 1670} |
| `exitWatchPssKb` | {'int': 1670} |
| `kind` | {'str': 1670} |
| `memoryTuning` | {'bool': 1670} |
| `memoryWatchPssKb` | {'int': 1670} |
| `picomPssKb` | {'int': 1670} |
| `playwrightServerPssKb` | {'int': 1670} |
| `playwrightWorkerPssKb` | {'int': 1670} |
| `sandHostPssKb` | {'int': 1670} |
| `sessionSyncPssKb` | {'int': 1670} |
| `storeFusePssKb` | {'int': 1670} |
| `supervisorPssKb` | {'int': 1670} |
| `systemdJournaldPssKb` | {'int': 1670} |
| `systemdOtherPssKb` | {'int': 1670} |
| `trustAnchorsPssKb` | {'int': 1670} |
| `uaGovernorPssKb` | {'int': 1670} |
| `unrecognizedNodeProcesses` | {'int': 1670} |
| `unrecognizedNodePssKb` | {'int': 1670} |
| `unrecognizedOtherPssKb` | {'int': 1670} |
| `webBotAuthPssKb` | {'int': 1670} |
| `websockifyPssKb` | {'int': 1670} |
| `windowRouterPssKb` | {'int': 1670} |
| `x11vncPssKb` | {'int': 1670} |
| `xfcePanelPssKb` | {'int': 1670} |
| `xfwm4PssKb` | {'int': 1670} |
| `xvfbPssKb` | {'int': 1670} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 331} |
| `kind` | {'str': 331} |
| `source` | {'str': 331} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1670 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
