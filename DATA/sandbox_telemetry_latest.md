# sandbox_telemetry_parse — 2026-12-29 05:46:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1046823 lines=1497
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 675 |
| `process_role_sample` | 675 |
| `store_fuse_start` | 139 |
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
| `chromeBrowserPssKb` | {'int': 675} |
| `chromeGpuPssKb` | {'int': 675} |
| `chromeOtherPssKb` | {'int': 675} |
| `chromeProcesses` | {'int': 675} |
| `chromeProfiles` | {'int': 675} |
| `chromeRendererMaxPssKb` | {'int': 675} |
| `chromeRendererPssKb` | {'int': 675} |
| `chromeRenderers` | {'int': 675} |
| `chromeTabs` | {'int': 675} |
| `chromeTabsProbedProfiles` | {'int': 675} |
| `chromeUtilityPssKb` | {'int': 675} |
| `desktopPssKb` | {'int': 675} |
| `hostPssKb` | {'int': 675} |
| `initMode` | {'str': 675} |
| `kind` | {'str': 675} |
| `memAvailableKb` | {'int': 675} |
| `memTotalKb` | {'int': 675} |
| `memoryTuning` | {'bool': 675} |
| `otherPssKb` | {'int': 675} |
| `processes` | {'int': 675} |
| `pssFallbackProcesses` | {'int': 675} |
| `pssShmemKb` | {'int': 675} |
| `shmemKb` | {'int': 675} |
| `systemdProcesses` | {'int': 675} |
| `systemdPssKb` | {'int': 675} |
| `tmpfsDevShmKb` | {'int': 675} |
| `tmpfsOtherKb` | {'int': 675} |
| `tmpfsRunKb` | {'int': 675} |
| `tmpfsRunUserKb` | {'int': 675} |
| `tmpfsTailnetKb` | {'int': 675} |
| `tmpfsTotalUsedKb` | {'int': 675} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 675} |
| `boundedLogPssKb` | {'int': 675} |
| `boxNodeOtherPssKb` | {'int': 675} |
| `boxSystemPssKb` | {'int': 675} |
| `cookiePersistPssKb` | {'int': 675} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 675} |
| `desktopOtherPssKb` | {'int': 675} |
| `egressTunnelPssKb` | {'int': 675} |
| `execDaemonPrimaryPssKb` | {'int': 675} |
| `execDaemonWindowProcesses` | {'int': 675} |
| `execDaemonWindowPssKb` | {'int': 675} |
| `exitWatchPssKb` | {'int': 675} |
| `kind` | {'str': 675} |
| `memoryTuning` | {'bool': 675} |
| `memoryWatchPssKb` | {'int': 675} |
| `picomPssKb` | {'int': 675} |
| `playwrightServerPssKb` | {'int': 675} |
| `playwrightWorkerPssKb` | {'int': 675} |
| `sandHostPssKb` | {'int': 675} |
| `sessionSyncPssKb` | {'int': 675} |
| `storeFusePssKb` | {'int': 675} |
| `supervisorPssKb` | {'int': 675} |
| `systemdJournaldPssKb` | {'int': 675} |
| `systemdOtherPssKb` | {'int': 675} |
| `trustAnchorsPssKb` | {'int': 675} |
| `uaGovernorPssKb` | {'int': 675} |
| `unrecognizedNodeProcesses` | {'int': 675} |
| `unrecognizedNodePssKb` | {'int': 675} |
| `unrecognizedOtherPssKb` | {'int': 675} |
| `webBotAuthPssKb` | {'int': 675} |
| `websockifyPssKb` | {'int': 675} |
| `windowRouterPssKb` | {'int': 675} |
| `x11vncPssKb` | {'int': 675} |
| `xfcePanelPssKb` | {'int': 675} |
| `xfwm4PssKb` | {'int': 675} |
| `xvfbPssKb` | {'int': 675} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 139} |
| `kind` | {'str': 139} |
| `source` | {'str': 139} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=675 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
