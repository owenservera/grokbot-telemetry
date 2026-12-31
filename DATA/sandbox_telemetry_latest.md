# sandbox_telemetry_parse — 2026-12-31 15:24:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4845846 lines=6899
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3127 |
| `process_role_sample` | 3127 |
| `store_fuse_start` | 633 |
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
| `chromeBrowserPssKb` | {'int': 3127} |
| `chromeGpuPssKb` | {'int': 3127} |
| `chromeOtherPssKb` | {'int': 3127} |
| `chromeProcesses` | {'int': 3127} |
| `chromeProfiles` | {'int': 3127} |
| `chromeRendererMaxPssKb` | {'int': 3127} |
| `chromeRendererPssKb` | {'int': 3127} |
| `chromeRenderers` | {'int': 3127} |
| `chromeTabs` | {'int': 3127} |
| `chromeTabsProbedProfiles` | {'int': 3127} |
| `chromeUtilityPssKb` | {'int': 3127} |
| `desktopPssKb` | {'int': 3127} |
| `hostPssKb` | {'int': 3127} |
| `initMode` | {'str': 3127} |
| `kind` | {'str': 3127} |
| `memAvailableKb` | {'int': 3127} |
| `memTotalKb` | {'int': 3127} |
| `memoryTuning` | {'bool': 3127} |
| `otherPssKb` | {'int': 3127} |
| `processes` | {'int': 3127} |
| `pssFallbackProcesses` | {'int': 3127} |
| `pssShmemKb` | {'int': 3127} |
| `shmemKb` | {'int': 3127} |
| `systemdProcesses` | {'int': 3127} |
| `systemdPssKb` | {'int': 3127} |
| `tmpfsDevShmKb` | {'int': 3127} |
| `tmpfsOtherKb` | {'int': 3127} |
| `tmpfsRunKb` | {'int': 3127} |
| `tmpfsRunUserKb` | {'int': 3127} |
| `tmpfsTailnetKb` | {'int': 3127} |
| `tmpfsTotalUsedKb` | {'int': 3127} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3127} |
| `boundedLogPssKb` | {'int': 3127} |
| `boxNodeOtherPssKb` | {'int': 3127} |
| `boxSystemPssKb` | {'int': 3127} |
| `cookiePersistPssKb` | {'int': 3127} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3127} |
| `desktopOtherPssKb` | {'int': 3127} |
| `egressTunnelPssKb` | {'int': 3127} |
| `execDaemonPrimaryPssKb` | {'int': 3127} |
| `execDaemonWindowProcesses` | {'int': 3127} |
| `execDaemonWindowPssKb` | {'int': 3127} |
| `exitWatchPssKb` | {'int': 3127} |
| `kind` | {'str': 3127} |
| `memoryTuning` | {'bool': 3127} |
| `memoryWatchPssKb` | {'int': 3127} |
| `picomPssKb` | {'int': 3127} |
| `playwrightServerPssKb` | {'int': 3127} |
| `playwrightWorkerPssKb` | {'int': 3127} |
| `sandHostPssKb` | {'int': 3127} |
| `sessionSyncPssKb` | {'int': 3127} |
| `storeFusePssKb` | {'int': 3127} |
| `supervisorPssKb` | {'int': 3127} |
| `systemdJournaldPssKb` | {'int': 3127} |
| `systemdOtherPssKb` | {'int': 3127} |
| `trustAnchorsPssKb` | {'int': 3127} |
| `uaGovernorPssKb` | {'int': 3127} |
| `unrecognizedNodeProcesses` | {'int': 3127} |
| `unrecognizedNodePssKb` | {'int': 3127} |
| `unrecognizedOtherPssKb` | {'int': 3127} |
| `webBotAuthPssKb` | {'int': 3127} |
| `websockifyPssKb` | {'int': 3127} |
| `windowRouterPssKb` | {'int': 3127} |
| `x11vncPssKb` | {'int': 3127} |
| `xfcePanelPssKb` | {'int': 3127} |
| `xfwm4PssKb` | {'int': 3127} |
| `xvfbPssKb` | {'int': 3127} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 633} |
| `kind` | {'str': 633} |
| `source` | {'str': 633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3127 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
