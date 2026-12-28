# sandbox_telemetry_parse — 2026-12-28 23:31:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=629812 lines=904
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 406 |
| `process_role_sample` | 406 |
| `store_fuse_start` | 84 |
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
| `chromeBrowserPssKb` | {'int': 406} |
| `chromeGpuPssKb` | {'int': 406} |
| `chromeOtherPssKb` | {'int': 406} |
| `chromeProcesses` | {'int': 406} |
| `chromeProfiles` | {'int': 406} |
| `chromeRendererMaxPssKb` | {'int': 406} |
| `chromeRendererPssKb` | {'int': 406} |
| `chromeRenderers` | {'int': 406} |
| `chromeTabs` | {'int': 406} |
| `chromeTabsProbedProfiles` | {'int': 406} |
| `chromeUtilityPssKb` | {'int': 406} |
| `desktopPssKb` | {'int': 406} |
| `hostPssKb` | {'int': 406} |
| `initMode` | {'str': 406} |
| `kind` | {'str': 406} |
| `memAvailableKb` | {'int': 406} |
| `memTotalKb` | {'int': 406} |
| `memoryTuning` | {'bool': 406} |
| `otherPssKb` | {'int': 406} |
| `processes` | {'int': 406} |
| `pssFallbackProcesses` | {'int': 406} |
| `pssShmemKb` | {'int': 406} |
| `shmemKb` | {'int': 406} |
| `systemdProcesses` | {'int': 406} |
| `systemdPssKb` | {'int': 406} |
| `tmpfsDevShmKb` | {'int': 406} |
| `tmpfsOtherKb` | {'int': 406} |
| `tmpfsRunKb` | {'int': 406} |
| `tmpfsRunUserKb` | {'int': 406} |
| `tmpfsTailnetKb` | {'int': 406} |
| `tmpfsTotalUsedKb` | {'int': 406} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 406} |
| `boundedLogPssKb` | {'int': 406} |
| `boxNodeOtherPssKb` | {'int': 406} |
| `boxSystemPssKb` | {'int': 406} |
| `cookiePersistPssKb` | {'int': 406} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 406} |
| `desktopOtherPssKb` | {'int': 406} |
| `egressTunnelPssKb` | {'int': 406} |
| `execDaemonPrimaryPssKb` | {'int': 406} |
| `execDaemonWindowProcesses` | {'int': 406} |
| `execDaemonWindowPssKb` | {'int': 406} |
| `exitWatchPssKb` | {'int': 406} |
| `kind` | {'str': 406} |
| `memoryTuning` | {'bool': 406} |
| `memoryWatchPssKb` | {'int': 406} |
| `picomPssKb` | {'int': 406} |
| `playwrightServerPssKb` | {'int': 406} |
| `playwrightWorkerPssKb` | {'int': 406} |
| `sandHostPssKb` | {'int': 406} |
| `sessionSyncPssKb` | {'int': 406} |
| `storeFusePssKb` | {'int': 406} |
| `supervisorPssKb` | {'int': 406} |
| `systemdJournaldPssKb` | {'int': 406} |
| `systemdOtherPssKb` | {'int': 406} |
| `trustAnchorsPssKb` | {'int': 406} |
| `uaGovernorPssKb` | {'int': 406} |
| `unrecognizedNodeProcesses` | {'int': 406} |
| `unrecognizedNodePssKb` | {'int': 406} |
| `unrecognizedOtherPssKb` | {'int': 406} |
| `webBotAuthPssKb` | {'int': 406} |
| `websockifyPssKb` | {'int': 406} |
| `windowRouterPssKb` | {'int': 406} |
| `x11vncPssKb` | {'int': 406} |
| `xfcePanelPssKb` | {'int': 406} |
| `xfwm4PssKb` | {'int': 406} |
| `xvfbPssKb` | {'int': 406} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 84} |
| `kind` | {'str': 84} |
| `source` | {'str': 84} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=406 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
