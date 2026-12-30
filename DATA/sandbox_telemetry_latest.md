# sandbox_telemetry_parse — 2026-12-30 09:32:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2901337 lines=4117
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1873 |
| `process_role_sample` | 1873 |
| `store_fuse_start` | 363 |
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
| `chromeBrowserPssKb` | {'int': 1873} |
| `chromeGpuPssKb` | {'int': 1873} |
| `chromeOtherPssKb` | {'int': 1873} |
| `chromeProcesses` | {'int': 1873} |
| `chromeProfiles` | {'int': 1873} |
| `chromeRendererMaxPssKb` | {'int': 1873} |
| `chromeRendererPssKb` | {'int': 1873} |
| `chromeRenderers` | {'int': 1873} |
| `chromeTabs` | {'int': 1873} |
| `chromeTabsProbedProfiles` | {'int': 1873} |
| `chromeUtilityPssKb` | {'int': 1873} |
| `desktopPssKb` | {'int': 1873} |
| `hostPssKb` | {'int': 1873} |
| `initMode` | {'str': 1873} |
| `kind` | {'str': 1873} |
| `memAvailableKb` | {'int': 1873} |
| `memTotalKb` | {'int': 1873} |
| `memoryTuning` | {'bool': 1873} |
| `otherPssKb` | {'int': 1873} |
| `processes` | {'int': 1873} |
| `pssFallbackProcesses` | {'int': 1873} |
| `pssShmemKb` | {'int': 1873} |
| `shmemKb` | {'int': 1873} |
| `systemdProcesses` | {'int': 1873} |
| `systemdPssKb` | {'int': 1873} |
| `tmpfsDevShmKb` | {'int': 1873} |
| `tmpfsOtherKb` | {'int': 1873} |
| `tmpfsRunKb` | {'int': 1873} |
| `tmpfsRunUserKb` | {'int': 1873} |
| `tmpfsTailnetKb` | {'int': 1873} |
| `tmpfsTotalUsedKb` | {'int': 1873} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1873} |
| `boundedLogPssKb` | {'int': 1873} |
| `boxNodeOtherPssKb` | {'int': 1873} |
| `boxSystemPssKb` | {'int': 1873} |
| `cookiePersistPssKb` | {'int': 1873} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1873} |
| `desktopOtherPssKb` | {'int': 1873} |
| `egressTunnelPssKb` | {'int': 1873} |
| `execDaemonPrimaryPssKb` | {'int': 1873} |
| `execDaemonWindowProcesses` | {'int': 1873} |
| `execDaemonWindowPssKb` | {'int': 1873} |
| `exitWatchPssKb` | {'int': 1873} |
| `kind` | {'str': 1873} |
| `memoryTuning` | {'bool': 1873} |
| `memoryWatchPssKb` | {'int': 1873} |
| `picomPssKb` | {'int': 1873} |
| `playwrightServerPssKb` | {'int': 1873} |
| `playwrightWorkerPssKb` | {'int': 1873} |
| `sandHostPssKb` | {'int': 1873} |
| `sessionSyncPssKb` | {'int': 1873} |
| `storeFusePssKb` | {'int': 1873} |
| `supervisorPssKb` | {'int': 1873} |
| `systemdJournaldPssKb` | {'int': 1873} |
| `systemdOtherPssKb` | {'int': 1873} |
| `trustAnchorsPssKb` | {'int': 1873} |
| `uaGovernorPssKb` | {'int': 1873} |
| `unrecognizedNodeProcesses` | {'int': 1873} |
| `unrecognizedNodePssKb` | {'int': 1873} |
| `unrecognizedOtherPssKb` | {'int': 1873} |
| `webBotAuthPssKb` | {'int': 1873} |
| `websockifyPssKb` | {'int': 1873} |
| `windowRouterPssKb` | {'int': 1873} |
| `x11vncPssKb` | {'int': 1873} |
| `xfcePanelPssKb` | {'int': 1873} |
| `xfwm4PssKb` | {'int': 1873} |
| `xvfbPssKb` | {'int': 1873} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 363} |
| `kind` | {'str': 363} |
| `source` | {'str': 363} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1873 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
