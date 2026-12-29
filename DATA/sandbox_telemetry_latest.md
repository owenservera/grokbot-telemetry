# sandbox_telemetry_parse — 2026-12-29 21:43:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2116257 lines=3006
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1366 |
| `process_role_sample` | 1366 |
| `store_fuse_start` | 266 |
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
| `chromeBrowserPssKb` | {'int': 1366} |
| `chromeGpuPssKb` | {'int': 1366} |
| `chromeOtherPssKb` | {'int': 1366} |
| `chromeProcesses` | {'int': 1366} |
| `chromeProfiles` | {'int': 1366} |
| `chromeRendererMaxPssKb` | {'int': 1366} |
| `chromeRendererPssKb` | {'int': 1366} |
| `chromeRenderers` | {'int': 1366} |
| `chromeTabs` | {'int': 1366} |
| `chromeTabsProbedProfiles` | {'int': 1366} |
| `chromeUtilityPssKb` | {'int': 1366} |
| `desktopPssKb` | {'int': 1366} |
| `hostPssKb` | {'int': 1366} |
| `initMode` | {'str': 1366} |
| `kind` | {'str': 1366} |
| `memAvailableKb` | {'int': 1366} |
| `memTotalKb` | {'int': 1366} |
| `memoryTuning` | {'bool': 1366} |
| `otherPssKb` | {'int': 1366} |
| `processes` | {'int': 1366} |
| `pssFallbackProcesses` | {'int': 1366} |
| `pssShmemKb` | {'int': 1366} |
| `shmemKb` | {'int': 1366} |
| `systemdProcesses` | {'int': 1366} |
| `systemdPssKb` | {'int': 1366} |
| `tmpfsDevShmKb` | {'int': 1366} |
| `tmpfsOtherKb` | {'int': 1366} |
| `tmpfsRunKb` | {'int': 1366} |
| `tmpfsRunUserKb` | {'int': 1366} |
| `tmpfsTailnetKb` | {'int': 1366} |
| `tmpfsTotalUsedKb` | {'int': 1366} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1366} |
| `boundedLogPssKb` | {'int': 1366} |
| `boxNodeOtherPssKb` | {'int': 1366} |
| `boxSystemPssKb` | {'int': 1366} |
| `cookiePersistPssKb` | {'int': 1366} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1366} |
| `desktopOtherPssKb` | {'int': 1366} |
| `egressTunnelPssKb` | {'int': 1366} |
| `execDaemonPrimaryPssKb` | {'int': 1366} |
| `execDaemonWindowProcesses` | {'int': 1366} |
| `execDaemonWindowPssKb` | {'int': 1366} |
| `exitWatchPssKb` | {'int': 1366} |
| `kind` | {'str': 1366} |
| `memoryTuning` | {'bool': 1366} |
| `memoryWatchPssKb` | {'int': 1366} |
| `picomPssKb` | {'int': 1366} |
| `playwrightServerPssKb` | {'int': 1366} |
| `playwrightWorkerPssKb` | {'int': 1366} |
| `sandHostPssKb` | {'int': 1366} |
| `sessionSyncPssKb` | {'int': 1366} |
| `storeFusePssKb` | {'int': 1366} |
| `supervisorPssKb` | {'int': 1366} |
| `systemdJournaldPssKb` | {'int': 1366} |
| `systemdOtherPssKb` | {'int': 1366} |
| `trustAnchorsPssKb` | {'int': 1366} |
| `uaGovernorPssKb` | {'int': 1366} |
| `unrecognizedNodeProcesses` | {'int': 1366} |
| `unrecognizedNodePssKb` | {'int': 1366} |
| `unrecognizedOtherPssKb` | {'int': 1366} |
| `webBotAuthPssKb` | {'int': 1366} |
| `websockifyPssKb` | {'int': 1366} |
| `windowRouterPssKb` | {'int': 1366} |
| `x11vncPssKb` | {'int': 1366} |
| `xfcePanelPssKb` | {'int': 1366} |
| `xfwm4PssKb` | {'int': 1366} |
| `xvfbPssKb` | {'int': 1366} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 266} |
| `kind` | {'str': 266} |
| `source` | {'str': 266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1366 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
