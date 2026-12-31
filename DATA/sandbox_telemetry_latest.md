# sandbox_telemetry_parse — 2026-12-31 14:51:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4805691 lines=6843
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3101 |
| `process_role_sample` | 3101 |
| `store_fuse_start` | 629 |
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
| `chromeBrowserPssKb` | {'int': 3101} |
| `chromeGpuPssKb` | {'int': 3101} |
| `chromeOtherPssKb` | {'int': 3101} |
| `chromeProcesses` | {'int': 3101} |
| `chromeProfiles` | {'int': 3101} |
| `chromeRendererMaxPssKb` | {'int': 3101} |
| `chromeRendererPssKb` | {'int': 3101} |
| `chromeRenderers` | {'int': 3101} |
| `chromeTabs` | {'int': 3101} |
| `chromeTabsProbedProfiles` | {'int': 3101} |
| `chromeUtilityPssKb` | {'int': 3101} |
| `desktopPssKb` | {'int': 3101} |
| `hostPssKb` | {'int': 3101} |
| `initMode` | {'str': 3101} |
| `kind` | {'str': 3101} |
| `memAvailableKb` | {'int': 3101} |
| `memTotalKb` | {'int': 3101} |
| `memoryTuning` | {'bool': 3101} |
| `otherPssKb` | {'int': 3101} |
| `processes` | {'int': 3101} |
| `pssFallbackProcesses` | {'int': 3101} |
| `pssShmemKb` | {'int': 3101} |
| `shmemKb` | {'int': 3101} |
| `systemdProcesses` | {'int': 3101} |
| `systemdPssKb` | {'int': 3101} |
| `tmpfsDevShmKb` | {'int': 3101} |
| `tmpfsOtherKb` | {'int': 3101} |
| `tmpfsRunKb` | {'int': 3101} |
| `tmpfsRunUserKb` | {'int': 3101} |
| `tmpfsTailnetKb` | {'int': 3101} |
| `tmpfsTotalUsedKb` | {'int': 3101} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3101} |
| `boundedLogPssKb` | {'int': 3101} |
| `boxNodeOtherPssKb` | {'int': 3101} |
| `boxSystemPssKb` | {'int': 3101} |
| `cookiePersistPssKb` | {'int': 3101} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3101} |
| `desktopOtherPssKb` | {'int': 3101} |
| `egressTunnelPssKb` | {'int': 3101} |
| `execDaemonPrimaryPssKb` | {'int': 3101} |
| `execDaemonWindowProcesses` | {'int': 3101} |
| `execDaemonWindowPssKb` | {'int': 3101} |
| `exitWatchPssKb` | {'int': 3101} |
| `kind` | {'str': 3101} |
| `memoryTuning` | {'bool': 3101} |
| `memoryWatchPssKb` | {'int': 3101} |
| `picomPssKb` | {'int': 3101} |
| `playwrightServerPssKb` | {'int': 3101} |
| `playwrightWorkerPssKb` | {'int': 3101} |
| `sandHostPssKb` | {'int': 3101} |
| `sessionSyncPssKb` | {'int': 3101} |
| `storeFusePssKb` | {'int': 3101} |
| `supervisorPssKb` | {'int': 3101} |
| `systemdJournaldPssKb` | {'int': 3101} |
| `systemdOtherPssKb` | {'int': 3101} |
| `trustAnchorsPssKb` | {'int': 3101} |
| `uaGovernorPssKb` | {'int': 3101} |
| `unrecognizedNodeProcesses` | {'int': 3101} |
| `unrecognizedNodePssKb` | {'int': 3101} |
| `unrecognizedOtherPssKb` | {'int': 3101} |
| `webBotAuthPssKb` | {'int': 3101} |
| `websockifyPssKb` | {'int': 3101} |
| `windowRouterPssKb` | {'int': 3101} |
| `x11vncPssKb` | {'int': 3101} |
| `xfcePanelPssKb` | {'int': 3101} |
| `xfwm4PssKb` | {'int': 3101} |
| `xvfbPssKb` | {'int': 3101} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 629} |
| `kind` | {'str': 629} |
| `source` | {'str': 629} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3101 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
