# sandbox_telemetry_parse — 2026-12-28 23:45:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=646837 lines=928
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 417 |
| `process_role_sample` | 417 |
| `store_fuse_start` | 86 |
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
| `chromeBrowserPssKb` | {'int': 417} |
| `chromeGpuPssKb` | {'int': 417} |
| `chromeOtherPssKb` | {'int': 417} |
| `chromeProcesses` | {'int': 417} |
| `chromeProfiles` | {'int': 417} |
| `chromeRendererMaxPssKb` | {'int': 417} |
| `chromeRendererPssKb` | {'int': 417} |
| `chromeRenderers` | {'int': 417} |
| `chromeTabs` | {'int': 417} |
| `chromeTabsProbedProfiles` | {'int': 417} |
| `chromeUtilityPssKb` | {'int': 417} |
| `desktopPssKb` | {'int': 417} |
| `hostPssKb` | {'int': 417} |
| `initMode` | {'str': 417} |
| `kind` | {'str': 417} |
| `memAvailableKb` | {'int': 417} |
| `memTotalKb` | {'int': 417} |
| `memoryTuning` | {'bool': 417} |
| `otherPssKb` | {'int': 417} |
| `processes` | {'int': 417} |
| `pssFallbackProcesses` | {'int': 417} |
| `pssShmemKb` | {'int': 417} |
| `shmemKb` | {'int': 417} |
| `systemdProcesses` | {'int': 417} |
| `systemdPssKb` | {'int': 417} |
| `tmpfsDevShmKb` | {'int': 417} |
| `tmpfsOtherKb` | {'int': 417} |
| `tmpfsRunKb` | {'int': 417} |
| `tmpfsRunUserKb` | {'int': 417} |
| `tmpfsTailnetKb` | {'int': 417} |
| `tmpfsTotalUsedKb` | {'int': 417} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 417} |
| `boundedLogPssKb` | {'int': 417} |
| `boxNodeOtherPssKb` | {'int': 417} |
| `boxSystemPssKb` | {'int': 417} |
| `cookiePersistPssKb` | {'int': 417} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 417} |
| `desktopOtherPssKb` | {'int': 417} |
| `egressTunnelPssKb` | {'int': 417} |
| `execDaemonPrimaryPssKb` | {'int': 417} |
| `execDaemonWindowProcesses` | {'int': 417} |
| `execDaemonWindowPssKb` | {'int': 417} |
| `exitWatchPssKb` | {'int': 417} |
| `kind` | {'str': 417} |
| `memoryTuning` | {'bool': 417} |
| `memoryWatchPssKb` | {'int': 417} |
| `picomPssKb` | {'int': 417} |
| `playwrightServerPssKb` | {'int': 417} |
| `playwrightWorkerPssKb` | {'int': 417} |
| `sandHostPssKb` | {'int': 417} |
| `sessionSyncPssKb` | {'int': 417} |
| `storeFusePssKb` | {'int': 417} |
| `supervisorPssKb` | {'int': 417} |
| `systemdJournaldPssKb` | {'int': 417} |
| `systemdOtherPssKb` | {'int': 417} |
| `trustAnchorsPssKb` | {'int': 417} |
| `uaGovernorPssKb` | {'int': 417} |
| `unrecognizedNodeProcesses` | {'int': 417} |
| `unrecognizedNodePssKb` | {'int': 417} |
| `unrecognizedOtherPssKb` | {'int': 417} |
| `webBotAuthPssKb` | {'int': 417} |
| `websockifyPssKb` | {'int': 417} |
| `windowRouterPssKb` | {'int': 417} |
| `x11vncPssKb` | {'int': 417} |
| `xfcePanelPssKb` | {'int': 417} |
| `xfwm4PssKb` | {'int': 417} |
| `xvfbPssKb` | {'int': 417} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 86} |
| `kind` | {'str': 86} |
| `source` | {'str': 86} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=417 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
