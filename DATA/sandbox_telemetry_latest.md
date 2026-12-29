# sandbox_telemetry_parse — 2026-12-29 21:50:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2120935 lines=3013
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1369 |
| `process_role_sample` | 1369 |
| `store_fuse_start` | 267 |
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
| `chromeBrowserPssKb` | {'int': 1369} |
| `chromeGpuPssKb` | {'int': 1369} |
| `chromeOtherPssKb` | {'int': 1369} |
| `chromeProcesses` | {'int': 1369} |
| `chromeProfiles` | {'int': 1369} |
| `chromeRendererMaxPssKb` | {'int': 1369} |
| `chromeRendererPssKb` | {'int': 1369} |
| `chromeRenderers` | {'int': 1369} |
| `chromeTabs` | {'int': 1369} |
| `chromeTabsProbedProfiles` | {'int': 1369} |
| `chromeUtilityPssKb` | {'int': 1369} |
| `desktopPssKb` | {'int': 1369} |
| `hostPssKb` | {'int': 1369} |
| `initMode` | {'str': 1369} |
| `kind` | {'str': 1369} |
| `memAvailableKb` | {'int': 1369} |
| `memTotalKb` | {'int': 1369} |
| `memoryTuning` | {'bool': 1369} |
| `otherPssKb` | {'int': 1369} |
| `processes` | {'int': 1369} |
| `pssFallbackProcesses` | {'int': 1369} |
| `pssShmemKb` | {'int': 1369} |
| `shmemKb` | {'int': 1369} |
| `systemdProcesses` | {'int': 1369} |
| `systemdPssKb` | {'int': 1369} |
| `tmpfsDevShmKb` | {'int': 1369} |
| `tmpfsOtherKb` | {'int': 1369} |
| `tmpfsRunKb` | {'int': 1369} |
| `tmpfsRunUserKb` | {'int': 1369} |
| `tmpfsTailnetKb` | {'int': 1369} |
| `tmpfsTotalUsedKb` | {'int': 1369} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1369} |
| `boundedLogPssKb` | {'int': 1369} |
| `boxNodeOtherPssKb` | {'int': 1369} |
| `boxSystemPssKb` | {'int': 1369} |
| `cookiePersistPssKb` | {'int': 1369} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1369} |
| `desktopOtherPssKb` | {'int': 1369} |
| `egressTunnelPssKb` | {'int': 1369} |
| `execDaemonPrimaryPssKb` | {'int': 1369} |
| `execDaemonWindowProcesses` | {'int': 1369} |
| `execDaemonWindowPssKb` | {'int': 1369} |
| `exitWatchPssKb` | {'int': 1369} |
| `kind` | {'str': 1369} |
| `memoryTuning` | {'bool': 1369} |
| `memoryWatchPssKb` | {'int': 1369} |
| `picomPssKb` | {'int': 1369} |
| `playwrightServerPssKb` | {'int': 1369} |
| `playwrightWorkerPssKb` | {'int': 1369} |
| `sandHostPssKb` | {'int': 1369} |
| `sessionSyncPssKb` | {'int': 1369} |
| `storeFusePssKb` | {'int': 1369} |
| `supervisorPssKb` | {'int': 1369} |
| `systemdJournaldPssKb` | {'int': 1369} |
| `systemdOtherPssKb` | {'int': 1369} |
| `trustAnchorsPssKb` | {'int': 1369} |
| `uaGovernorPssKb` | {'int': 1369} |
| `unrecognizedNodeProcesses` | {'int': 1369} |
| `unrecognizedNodePssKb` | {'int': 1369} |
| `unrecognizedOtherPssKb` | {'int': 1369} |
| `webBotAuthPssKb` | {'int': 1369} |
| `websockifyPssKb` | {'int': 1369} |
| `windowRouterPssKb` | {'int': 1369} |
| `x11vncPssKb` | {'int': 1369} |
| `xfcePanelPssKb` | {'int': 1369} |
| `xfwm4PssKb` | {'int': 1369} |
| `xvfbPssKb` | {'int': 1369} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 267} |
| `kind` | {'str': 267} |
| `source` | {'str': 267} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1369 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
