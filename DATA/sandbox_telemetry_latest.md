# sandbox_telemetry_parse — 2026-12-30 09:57:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2930698 lines=4158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1892 |
| `process_role_sample` | 1892 |
| `store_fuse_start` | 366 |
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
| `chromeBrowserPssKb` | {'int': 1892} |
| `chromeGpuPssKb` | {'int': 1892} |
| `chromeOtherPssKb` | {'int': 1892} |
| `chromeProcesses` | {'int': 1892} |
| `chromeProfiles` | {'int': 1892} |
| `chromeRendererMaxPssKb` | {'int': 1892} |
| `chromeRendererPssKb` | {'int': 1892} |
| `chromeRenderers` | {'int': 1892} |
| `chromeTabs` | {'int': 1892} |
| `chromeTabsProbedProfiles` | {'int': 1892} |
| `chromeUtilityPssKb` | {'int': 1892} |
| `desktopPssKb` | {'int': 1892} |
| `hostPssKb` | {'int': 1892} |
| `initMode` | {'str': 1892} |
| `kind` | {'str': 1892} |
| `memAvailableKb` | {'int': 1892} |
| `memTotalKb` | {'int': 1892} |
| `memoryTuning` | {'bool': 1892} |
| `otherPssKb` | {'int': 1892} |
| `processes` | {'int': 1892} |
| `pssFallbackProcesses` | {'int': 1892} |
| `pssShmemKb` | {'int': 1892} |
| `shmemKb` | {'int': 1892} |
| `systemdProcesses` | {'int': 1892} |
| `systemdPssKb` | {'int': 1892} |
| `tmpfsDevShmKb` | {'int': 1892} |
| `tmpfsOtherKb` | {'int': 1892} |
| `tmpfsRunKb` | {'int': 1892} |
| `tmpfsRunUserKb` | {'int': 1892} |
| `tmpfsTailnetKb` | {'int': 1892} |
| `tmpfsTotalUsedKb` | {'int': 1892} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1892} |
| `boundedLogPssKb` | {'int': 1892} |
| `boxNodeOtherPssKb` | {'int': 1892} |
| `boxSystemPssKb` | {'int': 1892} |
| `cookiePersistPssKb` | {'int': 1892} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1892} |
| `desktopOtherPssKb` | {'int': 1892} |
| `egressTunnelPssKb` | {'int': 1892} |
| `execDaemonPrimaryPssKb` | {'int': 1892} |
| `execDaemonWindowProcesses` | {'int': 1892} |
| `execDaemonWindowPssKb` | {'int': 1892} |
| `exitWatchPssKb` | {'int': 1892} |
| `kind` | {'str': 1892} |
| `memoryTuning` | {'bool': 1892} |
| `memoryWatchPssKb` | {'int': 1892} |
| `picomPssKb` | {'int': 1892} |
| `playwrightServerPssKb` | {'int': 1892} |
| `playwrightWorkerPssKb` | {'int': 1892} |
| `sandHostPssKb` | {'int': 1892} |
| `sessionSyncPssKb` | {'int': 1892} |
| `storeFusePssKb` | {'int': 1892} |
| `supervisorPssKb` | {'int': 1892} |
| `systemdJournaldPssKb` | {'int': 1892} |
| `systemdOtherPssKb` | {'int': 1892} |
| `trustAnchorsPssKb` | {'int': 1892} |
| `uaGovernorPssKb` | {'int': 1892} |
| `unrecognizedNodeProcesses` | {'int': 1892} |
| `unrecognizedNodePssKb` | {'int': 1892} |
| `unrecognizedOtherPssKb` | {'int': 1892} |
| `webBotAuthPssKb` | {'int': 1892} |
| `websockifyPssKb` | {'int': 1892} |
| `windowRouterPssKb` | {'int': 1892} |
| `x11vncPssKb` | {'int': 1892} |
| `xfcePanelPssKb` | {'int': 1892} |
| `xfwm4PssKb` | {'int': 1892} |
| `xvfbPssKb` | {'int': 1892} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 366} |
| `kind` | {'str': 366} |
| `source` | {'str': 366} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1892 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
