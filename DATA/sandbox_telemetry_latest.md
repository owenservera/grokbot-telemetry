# sandbox_telemetry_parse — 2026-12-29 01:40:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=778482 lines=1112
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 502 |
| `process_role_sample` | 502 |
| `store_fuse_start` | 100 |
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
| `chromeBrowserPssKb` | {'int': 502} |
| `chromeGpuPssKb` | {'int': 502} |
| `chromeOtherPssKb` | {'int': 502} |
| `chromeProcesses` | {'int': 502} |
| `chromeProfiles` | {'int': 502} |
| `chromeRendererMaxPssKb` | {'int': 502} |
| `chromeRendererPssKb` | {'int': 502} |
| `chromeRenderers` | {'int': 502} |
| `chromeTabs` | {'int': 502} |
| `chromeTabsProbedProfiles` | {'int': 502} |
| `chromeUtilityPssKb` | {'int': 502} |
| `desktopPssKb` | {'int': 502} |
| `hostPssKb` | {'int': 502} |
| `initMode` | {'str': 502} |
| `kind` | {'str': 502} |
| `memAvailableKb` | {'int': 502} |
| `memTotalKb` | {'int': 502} |
| `memoryTuning` | {'bool': 502} |
| `otherPssKb` | {'int': 502} |
| `processes` | {'int': 502} |
| `pssFallbackProcesses` | {'int': 502} |
| `pssShmemKb` | {'int': 502} |
| `shmemKb` | {'int': 502} |
| `systemdProcesses` | {'int': 502} |
| `systemdPssKb` | {'int': 502} |
| `tmpfsDevShmKb` | {'int': 502} |
| `tmpfsOtherKb` | {'int': 502} |
| `tmpfsRunKb` | {'int': 502} |
| `tmpfsRunUserKb` | {'int': 502} |
| `tmpfsTailnetKb` | {'int': 502} |
| `tmpfsTotalUsedKb` | {'int': 502} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 502} |
| `boundedLogPssKb` | {'int': 502} |
| `boxNodeOtherPssKb` | {'int': 502} |
| `boxSystemPssKb` | {'int': 502} |
| `cookiePersistPssKb` | {'int': 502} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 502} |
| `desktopOtherPssKb` | {'int': 502} |
| `egressTunnelPssKb` | {'int': 502} |
| `execDaemonPrimaryPssKb` | {'int': 502} |
| `execDaemonWindowProcesses` | {'int': 502} |
| `execDaemonWindowPssKb` | {'int': 502} |
| `exitWatchPssKb` | {'int': 502} |
| `kind` | {'str': 502} |
| `memoryTuning` | {'bool': 502} |
| `memoryWatchPssKb` | {'int': 502} |
| `picomPssKb` | {'int': 502} |
| `playwrightServerPssKb` | {'int': 502} |
| `playwrightWorkerPssKb` | {'int': 502} |
| `sandHostPssKb` | {'int': 502} |
| `sessionSyncPssKb` | {'int': 502} |
| `storeFusePssKb` | {'int': 502} |
| `supervisorPssKb` | {'int': 502} |
| `systemdJournaldPssKb` | {'int': 502} |
| `systemdOtherPssKb` | {'int': 502} |
| `trustAnchorsPssKb` | {'int': 502} |
| `uaGovernorPssKb` | {'int': 502} |
| `unrecognizedNodeProcesses` | {'int': 502} |
| `unrecognizedNodePssKb` | {'int': 502} |
| `unrecognizedOtherPssKb` | {'int': 502} |
| `webBotAuthPssKb` | {'int': 502} |
| `websockifyPssKb` | {'int': 502} |
| `windowRouterPssKb` | {'int': 502} |
| `x11vncPssKb` | {'int': 502} |
| `xfcePanelPssKb` | {'int': 502} |
| `xfwm4PssKb` | {'int': 502} |
| `xvfbPssKb` | {'int': 502} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 100} |
| `kind` | {'str': 100} |
| `source` | {'str': 100} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=502 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
