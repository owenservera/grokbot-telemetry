# sandbox_telemetry_parse — 2026-12-29 13:38:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1562404 lines=2228
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1008 |
| `process_role_sample` | 1008 |
| `store_fuse_start` | 204 |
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
| `chromeBrowserPssKb` | {'int': 1008} |
| `chromeGpuPssKb` | {'int': 1008} |
| `chromeOtherPssKb` | {'int': 1008} |
| `chromeProcesses` | {'int': 1008} |
| `chromeProfiles` | {'int': 1008} |
| `chromeRendererMaxPssKb` | {'int': 1008} |
| `chromeRendererPssKb` | {'int': 1008} |
| `chromeRenderers` | {'int': 1008} |
| `chromeTabs` | {'int': 1008} |
| `chromeTabsProbedProfiles` | {'int': 1008} |
| `chromeUtilityPssKb` | {'int': 1008} |
| `desktopPssKb` | {'int': 1008} |
| `hostPssKb` | {'int': 1008} |
| `initMode` | {'str': 1008} |
| `kind` | {'str': 1008} |
| `memAvailableKb` | {'int': 1008} |
| `memTotalKb` | {'int': 1008} |
| `memoryTuning` | {'bool': 1008} |
| `otherPssKb` | {'int': 1008} |
| `processes` | {'int': 1008} |
| `pssFallbackProcesses` | {'int': 1008} |
| `pssShmemKb` | {'int': 1008} |
| `shmemKb` | {'int': 1008} |
| `systemdProcesses` | {'int': 1008} |
| `systemdPssKb` | {'int': 1008} |
| `tmpfsDevShmKb` | {'int': 1008} |
| `tmpfsOtherKb` | {'int': 1008} |
| `tmpfsRunKb` | {'int': 1008} |
| `tmpfsRunUserKb` | {'int': 1008} |
| `tmpfsTailnetKb` | {'int': 1008} |
| `tmpfsTotalUsedKb` | {'int': 1008} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1008} |
| `boundedLogPssKb` | {'int': 1008} |
| `boxNodeOtherPssKb` | {'int': 1008} |
| `boxSystemPssKb` | {'int': 1008} |
| `cookiePersistPssKb` | {'int': 1008} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1008} |
| `desktopOtherPssKb` | {'int': 1008} |
| `egressTunnelPssKb` | {'int': 1008} |
| `execDaemonPrimaryPssKb` | {'int': 1008} |
| `execDaemonWindowProcesses` | {'int': 1008} |
| `execDaemonWindowPssKb` | {'int': 1008} |
| `exitWatchPssKb` | {'int': 1008} |
| `kind` | {'str': 1008} |
| `memoryTuning` | {'bool': 1008} |
| `memoryWatchPssKb` | {'int': 1008} |
| `picomPssKb` | {'int': 1008} |
| `playwrightServerPssKb` | {'int': 1008} |
| `playwrightWorkerPssKb` | {'int': 1008} |
| `sandHostPssKb` | {'int': 1008} |
| `sessionSyncPssKb` | {'int': 1008} |
| `storeFusePssKb` | {'int': 1008} |
| `supervisorPssKb` | {'int': 1008} |
| `systemdJournaldPssKb` | {'int': 1008} |
| `systemdOtherPssKb` | {'int': 1008} |
| `trustAnchorsPssKb` | {'int': 1008} |
| `uaGovernorPssKb` | {'int': 1008} |
| `unrecognizedNodeProcesses` | {'int': 1008} |
| `unrecognizedNodePssKb` | {'int': 1008} |
| `unrecognizedOtherPssKb` | {'int': 1008} |
| `webBotAuthPssKb` | {'int': 1008} |
| `websockifyPssKb` | {'int': 1008} |
| `windowRouterPssKb` | {'int': 1008} |
| `x11vncPssKb` | {'int': 1008} |
| `xfcePanelPssKb` | {'int': 1008} |
| `xfwm4PssKb` | {'int': 1008} |
| `xvfbPssKb` | {'int': 1008} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 204} |
| `kind` | {'str': 204} |
| `source` | {'str': 204} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1008 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
