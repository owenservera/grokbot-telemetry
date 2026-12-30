# sandbox_telemetry_parse — 2026-12-30 09:10:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2873350 lines=4076
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1855 |
| `process_role_sample` | 1855 |
| `store_fuse_start` | 358 |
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
| `chromeBrowserPssKb` | {'int': 1855} |
| `chromeGpuPssKb` | {'int': 1855} |
| `chromeOtherPssKb` | {'int': 1855} |
| `chromeProcesses` | {'int': 1855} |
| `chromeProfiles` | {'int': 1855} |
| `chromeRendererMaxPssKb` | {'int': 1855} |
| `chromeRendererPssKb` | {'int': 1855} |
| `chromeRenderers` | {'int': 1855} |
| `chromeTabs` | {'int': 1855} |
| `chromeTabsProbedProfiles` | {'int': 1855} |
| `chromeUtilityPssKb` | {'int': 1855} |
| `desktopPssKb` | {'int': 1855} |
| `hostPssKb` | {'int': 1855} |
| `initMode` | {'str': 1855} |
| `kind` | {'str': 1855} |
| `memAvailableKb` | {'int': 1855} |
| `memTotalKb` | {'int': 1855} |
| `memoryTuning` | {'bool': 1855} |
| `otherPssKb` | {'int': 1855} |
| `processes` | {'int': 1855} |
| `pssFallbackProcesses` | {'int': 1855} |
| `pssShmemKb` | {'int': 1855} |
| `shmemKb` | {'int': 1855} |
| `systemdProcesses` | {'int': 1855} |
| `systemdPssKb` | {'int': 1855} |
| `tmpfsDevShmKb` | {'int': 1855} |
| `tmpfsOtherKb` | {'int': 1855} |
| `tmpfsRunKb` | {'int': 1855} |
| `tmpfsRunUserKb` | {'int': 1855} |
| `tmpfsTailnetKb` | {'int': 1855} |
| `tmpfsTotalUsedKb` | {'int': 1855} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1855} |
| `boundedLogPssKb` | {'int': 1855} |
| `boxNodeOtherPssKb` | {'int': 1855} |
| `boxSystemPssKb` | {'int': 1855} |
| `cookiePersistPssKb` | {'int': 1855} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1855} |
| `desktopOtherPssKb` | {'int': 1855} |
| `egressTunnelPssKb` | {'int': 1855} |
| `execDaemonPrimaryPssKb` | {'int': 1855} |
| `execDaemonWindowProcesses` | {'int': 1855} |
| `execDaemonWindowPssKb` | {'int': 1855} |
| `exitWatchPssKb` | {'int': 1855} |
| `kind` | {'str': 1855} |
| `memoryTuning` | {'bool': 1855} |
| `memoryWatchPssKb` | {'int': 1855} |
| `picomPssKb` | {'int': 1855} |
| `playwrightServerPssKb` | {'int': 1855} |
| `playwrightWorkerPssKb` | {'int': 1855} |
| `sandHostPssKb` | {'int': 1855} |
| `sessionSyncPssKb` | {'int': 1855} |
| `storeFusePssKb` | {'int': 1855} |
| `supervisorPssKb` | {'int': 1855} |
| `systemdJournaldPssKb` | {'int': 1855} |
| `systemdOtherPssKb` | {'int': 1855} |
| `trustAnchorsPssKb` | {'int': 1855} |
| `uaGovernorPssKb` | {'int': 1855} |
| `unrecognizedNodeProcesses` | {'int': 1855} |
| `unrecognizedNodePssKb` | {'int': 1855} |
| `unrecognizedOtherPssKb` | {'int': 1855} |
| `webBotAuthPssKb` | {'int': 1855} |
| `websockifyPssKb` | {'int': 1855} |
| `windowRouterPssKb` | {'int': 1855} |
| `x11vncPssKb` | {'int': 1855} |
| `xfcePanelPssKb` | {'int': 1855} |
| `xfwm4PssKb` | {'int': 1855} |
| `xvfbPssKb` | {'int': 1855} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 358} |
| `kind` | {'str': 358} |
| `source` | {'str': 358} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1855 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
