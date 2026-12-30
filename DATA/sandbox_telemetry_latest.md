# sandbox_telemetry_parse — 2026-12-30 08:23:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2831468 lines=4016
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1828 |
| `process_role_sample` | 1828 |
| `store_fuse_start` | 352 |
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
| `chromeBrowserPssKb` | {'int': 1828} |
| `chromeGpuPssKb` | {'int': 1828} |
| `chromeOtherPssKb` | {'int': 1828} |
| `chromeProcesses` | {'int': 1828} |
| `chromeProfiles` | {'int': 1828} |
| `chromeRendererMaxPssKb` | {'int': 1828} |
| `chromeRendererPssKb` | {'int': 1828} |
| `chromeRenderers` | {'int': 1828} |
| `chromeTabs` | {'int': 1828} |
| `chromeTabsProbedProfiles` | {'int': 1828} |
| `chromeUtilityPssKb` | {'int': 1828} |
| `desktopPssKb` | {'int': 1828} |
| `hostPssKb` | {'int': 1828} |
| `initMode` | {'str': 1828} |
| `kind` | {'str': 1828} |
| `memAvailableKb` | {'int': 1828} |
| `memTotalKb` | {'int': 1828} |
| `memoryTuning` | {'bool': 1828} |
| `otherPssKb` | {'int': 1828} |
| `processes` | {'int': 1828} |
| `pssFallbackProcesses` | {'int': 1828} |
| `pssShmemKb` | {'int': 1828} |
| `shmemKb` | {'int': 1828} |
| `systemdProcesses` | {'int': 1828} |
| `systemdPssKb` | {'int': 1828} |
| `tmpfsDevShmKb` | {'int': 1828} |
| `tmpfsOtherKb` | {'int': 1828} |
| `tmpfsRunKb` | {'int': 1828} |
| `tmpfsRunUserKb` | {'int': 1828} |
| `tmpfsTailnetKb` | {'int': 1828} |
| `tmpfsTotalUsedKb` | {'int': 1828} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1828} |
| `boundedLogPssKb` | {'int': 1828} |
| `boxNodeOtherPssKb` | {'int': 1828} |
| `boxSystemPssKb` | {'int': 1828} |
| `cookiePersistPssKb` | {'int': 1828} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1828} |
| `desktopOtherPssKb` | {'int': 1828} |
| `egressTunnelPssKb` | {'int': 1828} |
| `execDaemonPrimaryPssKb` | {'int': 1828} |
| `execDaemonWindowProcesses` | {'int': 1828} |
| `execDaemonWindowPssKb` | {'int': 1828} |
| `exitWatchPssKb` | {'int': 1828} |
| `kind` | {'str': 1828} |
| `memoryTuning` | {'bool': 1828} |
| `memoryWatchPssKb` | {'int': 1828} |
| `picomPssKb` | {'int': 1828} |
| `playwrightServerPssKb` | {'int': 1828} |
| `playwrightWorkerPssKb` | {'int': 1828} |
| `sandHostPssKb` | {'int': 1828} |
| `sessionSyncPssKb` | {'int': 1828} |
| `storeFusePssKb` | {'int': 1828} |
| `supervisorPssKb` | {'int': 1828} |
| `systemdJournaldPssKb` | {'int': 1828} |
| `systemdOtherPssKb` | {'int': 1828} |
| `trustAnchorsPssKb` | {'int': 1828} |
| `uaGovernorPssKb` | {'int': 1828} |
| `unrecognizedNodeProcesses` | {'int': 1828} |
| `unrecognizedNodePssKb` | {'int': 1828} |
| `unrecognizedOtherPssKb` | {'int': 1828} |
| `webBotAuthPssKb` | {'int': 1828} |
| `websockifyPssKb` | {'int': 1828} |
| `windowRouterPssKb` | {'int': 1828} |
| `x11vncPssKb` | {'int': 1828} |
| `xfcePanelPssKb` | {'int': 1828} |
| `xfwm4PssKb` | {'int': 1828} |
| `xvfbPssKb` | {'int': 1828} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 352} |
| `kind` | {'str': 352} |
| `source` | {'str': 352} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1828 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
