# sandbox_telemetry_parse — 2027-01-01 07:00:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5833402 lines=8330
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3763 |
| `process_role_sample` | 3763 |
| `store_fuse_start` | 792 |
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
| `chromeBrowserPssKb` | {'int': 3763} |
| `chromeGpuPssKb` | {'int': 3763} |
| `chromeOtherPssKb` | {'int': 3763} |
| `chromeProcesses` | {'int': 3763} |
| `chromeProfiles` | {'int': 3763} |
| `chromeRendererMaxPssKb` | {'int': 3763} |
| `chromeRendererPssKb` | {'int': 3763} |
| `chromeRenderers` | {'int': 3763} |
| `chromeTabs` | {'int': 3763} |
| `chromeTabsProbedProfiles` | {'int': 3763} |
| `chromeUtilityPssKb` | {'int': 3763} |
| `desktopPssKb` | {'int': 3763} |
| `hostPssKb` | {'int': 3763} |
| `initMode` | {'str': 3763} |
| `kind` | {'str': 3763} |
| `memAvailableKb` | {'int': 3763} |
| `memTotalKb` | {'int': 3763} |
| `memoryTuning` | {'bool': 3763} |
| `otherPssKb` | {'int': 3763} |
| `processes` | {'int': 3763} |
| `pssFallbackProcesses` | {'int': 3763} |
| `pssShmemKb` | {'int': 3763} |
| `shmemKb` | {'int': 3763} |
| `systemdProcesses` | {'int': 3763} |
| `systemdPssKb` | {'int': 3763} |
| `tmpfsDevShmKb` | {'int': 3763} |
| `tmpfsOtherKb` | {'int': 3763} |
| `tmpfsRunKb` | {'int': 3763} |
| `tmpfsRunUserKb` | {'int': 3763} |
| `tmpfsTailnetKb` | {'int': 3763} |
| `tmpfsTotalUsedKb` | {'int': 3763} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3763} |
| `boundedLogPssKb` | {'int': 3763} |
| `boxNodeOtherPssKb` | {'int': 3763} |
| `boxSystemPssKb` | {'int': 3763} |
| `cookiePersistPssKb` | {'int': 3763} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3763} |
| `desktopOtherPssKb` | {'int': 3763} |
| `egressTunnelPssKb` | {'int': 3763} |
| `execDaemonPrimaryPssKb` | {'int': 3763} |
| `execDaemonWindowProcesses` | {'int': 3763} |
| `execDaemonWindowPssKb` | {'int': 3763} |
| `exitWatchPssKb` | {'int': 3763} |
| `kind` | {'str': 3763} |
| `memoryTuning` | {'bool': 3763} |
| `memoryWatchPssKb` | {'int': 3763} |
| `picomPssKb` | {'int': 3763} |
| `playwrightServerPssKb` | {'int': 3763} |
| `playwrightWorkerPssKb` | {'int': 3763} |
| `sandHostPssKb` | {'int': 3763} |
| `sessionSyncPssKb` | {'int': 3763} |
| `storeFusePssKb` | {'int': 3763} |
| `supervisorPssKb` | {'int': 3763} |
| `systemdJournaldPssKb` | {'int': 3763} |
| `systemdOtherPssKb` | {'int': 3763} |
| `trustAnchorsPssKb` | {'int': 3763} |
| `uaGovernorPssKb` | {'int': 3763} |
| `unrecognizedNodeProcesses` | {'int': 3763} |
| `unrecognizedNodePssKb` | {'int': 3763} |
| `unrecognizedOtherPssKb` | {'int': 3763} |
| `webBotAuthPssKb` | {'int': 3763} |
| `websockifyPssKb` | {'int': 3763} |
| `windowRouterPssKb` | {'int': 3763} |
| `x11vncPssKb` | {'int': 3763} |
| `xfcePanelPssKb` | {'int': 3763} |
| `xfwm4PssKb` | {'int': 3763} |
| `xvfbPssKb` | {'int': 3763} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 792} |
| `kind` | {'str': 792} |
| `source` | {'str': 792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3763 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
