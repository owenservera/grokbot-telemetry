# sandbox_telemetry_parse — 2026-12-29 04:55:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=996995 lines=1423
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 643 |
| `process_role_sample` | 643 |
| `store_fuse_start` | 129 |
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
| `chromeBrowserPssKb` | {'int': 643} |
| `chromeGpuPssKb` | {'int': 643} |
| `chromeOtherPssKb` | {'int': 643} |
| `chromeProcesses` | {'int': 643} |
| `chromeProfiles` | {'int': 643} |
| `chromeRendererMaxPssKb` | {'int': 643} |
| `chromeRendererPssKb` | {'int': 643} |
| `chromeRenderers` | {'int': 643} |
| `chromeTabs` | {'int': 643} |
| `chromeTabsProbedProfiles` | {'int': 643} |
| `chromeUtilityPssKb` | {'int': 643} |
| `desktopPssKb` | {'int': 643} |
| `hostPssKb` | {'int': 643} |
| `initMode` | {'str': 643} |
| `kind` | {'str': 643} |
| `memAvailableKb` | {'int': 643} |
| `memTotalKb` | {'int': 643} |
| `memoryTuning` | {'bool': 643} |
| `otherPssKb` | {'int': 643} |
| `processes` | {'int': 643} |
| `pssFallbackProcesses` | {'int': 643} |
| `pssShmemKb` | {'int': 643} |
| `shmemKb` | {'int': 643} |
| `systemdProcesses` | {'int': 643} |
| `systemdPssKb` | {'int': 643} |
| `tmpfsDevShmKb` | {'int': 643} |
| `tmpfsOtherKb` | {'int': 643} |
| `tmpfsRunKb` | {'int': 643} |
| `tmpfsRunUserKb` | {'int': 643} |
| `tmpfsTailnetKb` | {'int': 643} |
| `tmpfsTotalUsedKb` | {'int': 643} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 643} |
| `boundedLogPssKb` | {'int': 643} |
| `boxNodeOtherPssKb` | {'int': 643} |
| `boxSystemPssKb` | {'int': 643} |
| `cookiePersistPssKb` | {'int': 643} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 643} |
| `desktopOtherPssKb` | {'int': 643} |
| `egressTunnelPssKb` | {'int': 643} |
| `execDaemonPrimaryPssKb` | {'int': 643} |
| `execDaemonWindowProcesses` | {'int': 643} |
| `execDaemonWindowPssKb` | {'int': 643} |
| `exitWatchPssKb` | {'int': 643} |
| `kind` | {'str': 643} |
| `memoryTuning` | {'bool': 643} |
| `memoryWatchPssKb` | {'int': 643} |
| `picomPssKb` | {'int': 643} |
| `playwrightServerPssKb` | {'int': 643} |
| `playwrightWorkerPssKb` | {'int': 643} |
| `sandHostPssKb` | {'int': 643} |
| `sessionSyncPssKb` | {'int': 643} |
| `storeFusePssKb` | {'int': 643} |
| `supervisorPssKb` | {'int': 643} |
| `systemdJournaldPssKb` | {'int': 643} |
| `systemdOtherPssKb` | {'int': 643} |
| `trustAnchorsPssKb` | {'int': 643} |
| `uaGovernorPssKb` | {'int': 643} |
| `unrecognizedNodeProcesses` | {'int': 643} |
| `unrecognizedNodePssKb` | {'int': 643} |
| `unrecognizedOtherPssKb` | {'int': 643} |
| `webBotAuthPssKb` | {'int': 643} |
| `websockifyPssKb` | {'int': 643} |
| `windowRouterPssKb` | {'int': 643} |
| `x11vncPssKb` | {'int': 643} |
| `xfcePanelPssKb` | {'int': 643} |
| `xfwm4PssKb` | {'int': 643} |
| `xvfbPssKb` | {'int': 643} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 129} |
| `kind` | {'str': 129} |
| `source` | {'str': 129} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=643 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
