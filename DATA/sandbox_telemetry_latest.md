# sandbox_telemetry_parse — 2026-12-31 04:17:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4112713 lines=5854
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2654 |
| `process_role_sample` | 2654 |
| `store_fuse_start` | 534 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2654} |
| `chromeGpuPssKb` | {'int': 2654} |
| `chromeOtherPssKb` | {'int': 2654} |
| `chromeProcesses` | {'int': 2654} |
| `chromeProfiles` | {'int': 2654} |
| `chromeRendererMaxPssKb` | {'int': 2654} |
| `chromeRendererPssKb` | {'int': 2654} |
| `chromeRenderers` | {'int': 2654} |
| `chromeTabs` | {'int': 2654} |
| `chromeTabsProbedProfiles` | {'int': 2654} |
| `chromeUtilityPssKb` | {'int': 2654} |
| `desktopPssKb` | {'int': 2654} |
| `hostPssKb` | {'int': 2654} |
| `initMode` | {'str': 2654} |
| `kind` | {'str': 2654} |
| `memAvailableKb` | {'int': 2654} |
| `memTotalKb` | {'int': 2654} |
| `memoryTuning` | {'bool': 2654} |
| `otherPssKb` | {'int': 2654} |
| `processes` | {'int': 2654} |
| `pssFallbackProcesses` | {'int': 2654} |
| `pssShmemKb` | {'int': 2654} |
| `shmemKb` | {'int': 2654} |
| `systemdProcesses` | {'int': 2654} |
| `systemdPssKb` | {'int': 2654} |
| `tmpfsDevShmKb` | {'int': 2654} |
| `tmpfsOtherKb` | {'int': 2654} |
| `tmpfsRunKb` | {'int': 2654} |
| `tmpfsRunUserKb` | {'int': 2654} |
| `tmpfsTailnetKb` | {'int': 2654} |
| `tmpfsTotalUsedKb` | {'int': 2654} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2654} |
| `boundedLogPssKb` | {'int': 2654} |
| `boxNodeOtherPssKb` | {'int': 2654} |
| `boxSystemPssKb` | {'int': 2654} |
| `cookiePersistPssKb` | {'int': 2654} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2654} |
| `desktopOtherPssKb` | {'int': 2654} |
| `egressTunnelPssKb` | {'int': 2654} |
| `execDaemonPrimaryPssKb` | {'int': 2654} |
| `execDaemonWindowProcesses` | {'int': 2654} |
| `execDaemonWindowPssKb` | {'int': 2654} |
| `exitWatchPssKb` | {'int': 2654} |
| `kind` | {'str': 2654} |
| `memoryTuning` | {'bool': 2654} |
| `memoryWatchPssKb` | {'int': 2654} |
| `picomPssKb` | {'int': 2654} |
| `playwrightServerPssKb` | {'int': 2654} |
| `playwrightWorkerPssKb` | {'int': 2654} |
| `sandHostPssKb` | {'int': 2654} |
| `sessionSyncPssKb` | {'int': 2654} |
| `storeFusePssKb` | {'int': 2654} |
| `supervisorPssKb` | {'int': 2654} |
| `systemdJournaldPssKb` | {'int': 2654} |
| `systemdOtherPssKb` | {'int': 2654} |
| `trustAnchorsPssKb` | {'int': 2654} |
| `uaGovernorPssKb` | {'int': 2654} |
| `unrecognizedNodeProcesses` | {'int': 2654} |
| `unrecognizedNodePssKb` | {'int': 2654} |
| `unrecognizedOtherPssKb` | {'int': 2654} |
| `webBotAuthPssKb` | {'int': 2654} |
| `websockifyPssKb` | {'int': 2654} |
| `windowRouterPssKb` | {'int': 2654} |
| `x11vncPssKb` | {'int': 2654} |
| `xfcePanelPssKb` | {'int': 2654} |
| `xfwm4PssKb` | {'int': 2654} |
| `xvfbPssKb` | {'int': 2654} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 534} |
| `kind` | {'str': 534} |
| `source` | {'str': 534} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2654 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
