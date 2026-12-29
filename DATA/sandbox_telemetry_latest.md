# sandbox_telemetry_parse — 2026-12-29 14:40:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1623001 lines=2317
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1047 |
| `process_role_sample` | 1047 |
| `store_fuse_start` | 215 |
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
| `chromeBrowserPssKb` | {'int': 1047} |
| `chromeGpuPssKb` | {'int': 1047} |
| `chromeOtherPssKb` | {'int': 1047} |
| `chromeProcesses` | {'int': 1047} |
| `chromeProfiles` | {'int': 1047} |
| `chromeRendererMaxPssKb` | {'int': 1047} |
| `chromeRendererPssKb` | {'int': 1047} |
| `chromeRenderers` | {'int': 1047} |
| `chromeTabs` | {'int': 1047} |
| `chromeTabsProbedProfiles` | {'int': 1047} |
| `chromeUtilityPssKb` | {'int': 1047} |
| `desktopPssKb` | {'int': 1047} |
| `hostPssKb` | {'int': 1047} |
| `initMode` | {'str': 1047} |
| `kind` | {'str': 1047} |
| `memAvailableKb` | {'int': 1047} |
| `memTotalKb` | {'int': 1047} |
| `memoryTuning` | {'bool': 1047} |
| `otherPssKb` | {'int': 1047} |
| `processes` | {'int': 1047} |
| `pssFallbackProcesses` | {'int': 1047} |
| `pssShmemKb` | {'int': 1047} |
| `shmemKb` | {'int': 1047} |
| `systemdProcesses` | {'int': 1047} |
| `systemdPssKb` | {'int': 1047} |
| `tmpfsDevShmKb` | {'int': 1047} |
| `tmpfsOtherKb` | {'int': 1047} |
| `tmpfsRunKb` | {'int': 1047} |
| `tmpfsRunUserKb` | {'int': 1047} |
| `tmpfsTailnetKb` | {'int': 1047} |
| `tmpfsTotalUsedKb` | {'int': 1047} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1047} |
| `boundedLogPssKb` | {'int': 1047} |
| `boxNodeOtherPssKb` | {'int': 1047} |
| `boxSystemPssKb` | {'int': 1047} |
| `cookiePersistPssKb` | {'int': 1047} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1047} |
| `desktopOtherPssKb` | {'int': 1047} |
| `egressTunnelPssKb` | {'int': 1047} |
| `execDaemonPrimaryPssKb` | {'int': 1047} |
| `execDaemonWindowProcesses` | {'int': 1047} |
| `execDaemonWindowPssKb` | {'int': 1047} |
| `exitWatchPssKb` | {'int': 1047} |
| `kind` | {'str': 1047} |
| `memoryTuning` | {'bool': 1047} |
| `memoryWatchPssKb` | {'int': 1047} |
| `picomPssKb` | {'int': 1047} |
| `playwrightServerPssKb` | {'int': 1047} |
| `playwrightWorkerPssKb` | {'int': 1047} |
| `sandHostPssKb` | {'int': 1047} |
| `sessionSyncPssKb` | {'int': 1047} |
| `storeFusePssKb` | {'int': 1047} |
| `supervisorPssKb` | {'int': 1047} |
| `systemdJournaldPssKb` | {'int': 1047} |
| `systemdOtherPssKb` | {'int': 1047} |
| `trustAnchorsPssKb` | {'int': 1047} |
| `uaGovernorPssKb` | {'int': 1047} |
| `unrecognizedNodeProcesses` | {'int': 1047} |
| `unrecognizedNodePssKb` | {'int': 1047} |
| `unrecognizedOtherPssKb` | {'int': 1047} |
| `webBotAuthPssKb` | {'int': 1047} |
| `websockifyPssKb` | {'int': 1047} |
| `windowRouterPssKb` | {'int': 1047} |
| `x11vncPssKb` | {'int': 1047} |
| `xfcePanelPssKb` | {'int': 1047} |
| `xfwm4PssKb` | {'int': 1047} |
| `xvfbPssKb` | {'int': 1047} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 215} |
| `kind` | {'str': 215} |
| `source` | {'str': 215} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1047 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
