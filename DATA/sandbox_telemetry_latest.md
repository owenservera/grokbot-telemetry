# sandbox_telemetry_parse — 2026-12-29 13:15:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1540715 lines=2197
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 994 |
| `process_role_sample` | 994 |
| `store_fuse_start` | 201 |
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
| `chromeBrowserPssKb` | {'int': 994} |
| `chromeGpuPssKb` | {'int': 994} |
| `chromeOtherPssKb` | {'int': 994} |
| `chromeProcesses` | {'int': 994} |
| `chromeProfiles` | {'int': 994} |
| `chromeRendererMaxPssKb` | {'int': 994} |
| `chromeRendererPssKb` | {'int': 994} |
| `chromeRenderers` | {'int': 994} |
| `chromeTabs` | {'int': 994} |
| `chromeTabsProbedProfiles` | {'int': 994} |
| `chromeUtilityPssKb` | {'int': 994} |
| `desktopPssKb` | {'int': 994} |
| `hostPssKb` | {'int': 994} |
| `initMode` | {'str': 994} |
| `kind` | {'str': 994} |
| `memAvailableKb` | {'int': 994} |
| `memTotalKb` | {'int': 994} |
| `memoryTuning` | {'bool': 994} |
| `otherPssKb` | {'int': 994} |
| `processes` | {'int': 994} |
| `pssFallbackProcesses` | {'int': 994} |
| `pssShmemKb` | {'int': 994} |
| `shmemKb` | {'int': 994} |
| `systemdProcesses` | {'int': 994} |
| `systemdPssKb` | {'int': 994} |
| `tmpfsDevShmKb` | {'int': 994} |
| `tmpfsOtherKb` | {'int': 994} |
| `tmpfsRunKb` | {'int': 994} |
| `tmpfsRunUserKb` | {'int': 994} |
| `tmpfsTailnetKb` | {'int': 994} |
| `tmpfsTotalUsedKb` | {'int': 994} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 994} |
| `boundedLogPssKb` | {'int': 994} |
| `boxNodeOtherPssKb` | {'int': 994} |
| `boxSystemPssKb` | {'int': 994} |
| `cookiePersistPssKb` | {'int': 994} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 994} |
| `desktopOtherPssKb` | {'int': 994} |
| `egressTunnelPssKb` | {'int': 994} |
| `execDaemonPrimaryPssKb` | {'int': 994} |
| `execDaemonWindowProcesses` | {'int': 994} |
| `execDaemonWindowPssKb` | {'int': 994} |
| `exitWatchPssKb` | {'int': 994} |
| `kind` | {'str': 994} |
| `memoryTuning` | {'bool': 994} |
| `memoryWatchPssKb` | {'int': 994} |
| `picomPssKb` | {'int': 994} |
| `playwrightServerPssKb` | {'int': 994} |
| `playwrightWorkerPssKb` | {'int': 994} |
| `sandHostPssKb` | {'int': 994} |
| `sessionSyncPssKb` | {'int': 994} |
| `storeFusePssKb` | {'int': 994} |
| `supervisorPssKb` | {'int': 994} |
| `systemdJournaldPssKb` | {'int': 994} |
| `systemdOtherPssKb` | {'int': 994} |
| `trustAnchorsPssKb` | {'int': 994} |
| `uaGovernorPssKb` | {'int': 994} |
| `unrecognizedNodeProcesses` | {'int': 994} |
| `unrecognizedNodePssKb` | {'int': 994} |
| `unrecognizedOtherPssKb` | {'int': 994} |
| `webBotAuthPssKb` | {'int': 994} |
| `websockifyPssKb` | {'int': 994} |
| `windowRouterPssKb` | {'int': 994} |
| `x11vncPssKb` | {'int': 994} |
| `xfcePanelPssKb` | {'int': 994} |
| `xfwm4PssKb` | {'int': 994} |
| `xvfbPssKb` | {'int': 994} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 201} |
| `kind` | {'str': 201} |
| `source` | {'str': 201} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=994 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
