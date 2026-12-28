# sandbox_telemetry_parse — 2026-12-28 19:22:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=338623 lines=492
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 218 |
| `process_role_sample` | 218 |
| `store_fuse_start` | 48 |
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
| `chromeBrowserPssKb` | {'int': 218} |
| `chromeGpuPssKb` | {'int': 218} |
| `chromeOtherPssKb` | {'int': 218} |
| `chromeProcesses` | {'int': 218} |
| `chromeProfiles` | {'int': 218} |
| `chromeRendererMaxPssKb` | {'int': 218} |
| `chromeRendererPssKb` | {'int': 218} |
| `chromeRenderers` | {'int': 218} |
| `chromeTabs` | {'int': 218} |
| `chromeTabsProbedProfiles` | {'int': 218} |
| `chromeUtilityPssKb` | {'int': 218} |
| `desktopPssKb` | {'int': 218} |
| `hostPssKb` | {'int': 218} |
| `initMode` | {'str': 218} |
| `kind` | {'str': 218} |
| `memAvailableKb` | {'int': 218} |
| `memTotalKb` | {'int': 218} |
| `memoryTuning` | {'bool': 218} |
| `otherPssKb` | {'int': 218} |
| `processes` | {'int': 218} |
| `pssFallbackProcesses` | {'int': 218} |
| `pssShmemKb` | {'int': 218} |
| `shmemKb` | {'int': 218} |
| `systemdProcesses` | {'int': 218} |
| `systemdPssKb` | {'int': 218} |
| `tmpfsDevShmKb` | {'int': 218} |
| `tmpfsOtherKb` | {'int': 218} |
| `tmpfsRunKb` | {'int': 218} |
| `tmpfsRunUserKb` | {'int': 218} |
| `tmpfsTailnetKb` | {'int': 218} |
| `tmpfsTotalUsedKb` | {'int': 218} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 218} |
| `boundedLogPssKb` | {'int': 218} |
| `boxNodeOtherPssKb` | {'int': 218} |
| `boxSystemPssKb` | {'int': 218} |
| `cookiePersistPssKb` | {'int': 218} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 218} |
| `desktopOtherPssKb` | {'int': 218} |
| `egressTunnelPssKb` | {'int': 218} |
| `execDaemonPrimaryPssKb` | {'int': 218} |
| `execDaemonWindowProcesses` | {'int': 218} |
| `execDaemonWindowPssKb` | {'int': 218} |
| `exitWatchPssKb` | {'int': 218} |
| `kind` | {'str': 218} |
| `memoryTuning` | {'bool': 218} |
| `memoryWatchPssKb` | {'int': 218} |
| `picomPssKb` | {'int': 218} |
| `playwrightServerPssKb` | {'int': 218} |
| `playwrightWorkerPssKb` | {'int': 218} |
| `sandHostPssKb` | {'int': 218} |
| `sessionSyncPssKb` | {'int': 218} |
| `storeFusePssKb` | {'int': 218} |
| `supervisorPssKb` | {'int': 218} |
| `systemdJournaldPssKb` | {'int': 218} |
| `systemdOtherPssKb` | {'int': 218} |
| `trustAnchorsPssKb` | {'int': 218} |
| `uaGovernorPssKb` | {'int': 218} |
| `unrecognizedNodeProcesses` | {'int': 218} |
| `unrecognizedNodePssKb` | {'int': 218} |
| `unrecognizedOtherPssKb` | {'int': 218} |
| `webBotAuthPssKb` | {'int': 218} |
| `websockifyPssKb` | {'int': 218} |
| `windowRouterPssKb` | {'int': 218} |
| `x11vncPssKb` | {'int': 218} |
| `xfcePanelPssKb` | {'int': 218} |
| `xfwm4PssKb` | {'int': 218} |
| `xvfbPssKb` | {'int': 218} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 48} |
| `kind` | {'str': 48} |
| `source` | {'str': 48} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=218 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
