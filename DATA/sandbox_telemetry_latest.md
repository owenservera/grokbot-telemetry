# sandbox_telemetry_parse — 2027-01-01 05:53:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5752820 lines=8215
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3711 |
| `process_role_sample` | 3711 |
| `store_fuse_start` | 781 |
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
| `chromeBrowserPssKb` | {'int': 3711} |
| `chromeGpuPssKb` | {'int': 3711} |
| `chromeOtherPssKb` | {'int': 3711} |
| `chromeProcesses` | {'int': 3711} |
| `chromeProfiles` | {'int': 3711} |
| `chromeRendererMaxPssKb` | {'int': 3711} |
| `chromeRendererPssKb` | {'int': 3711} |
| `chromeRenderers` | {'int': 3711} |
| `chromeTabs` | {'int': 3711} |
| `chromeTabsProbedProfiles` | {'int': 3711} |
| `chromeUtilityPssKb` | {'int': 3711} |
| `desktopPssKb` | {'int': 3711} |
| `hostPssKb` | {'int': 3711} |
| `initMode` | {'str': 3711} |
| `kind` | {'str': 3711} |
| `memAvailableKb` | {'int': 3711} |
| `memTotalKb` | {'int': 3711} |
| `memoryTuning` | {'bool': 3711} |
| `otherPssKb` | {'int': 3711} |
| `processes` | {'int': 3711} |
| `pssFallbackProcesses` | {'int': 3711} |
| `pssShmemKb` | {'int': 3711} |
| `shmemKb` | {'int': 3711} |
| `systemdProcesses` | {'int': 3711} |
| `systemdPssKb` | {'int': 3711} |
| `tmpfsDevShmKb` | {'int': 3711} |
| `tmpfsOtherKb` | {'int': 3711} |
| `tmpfsRunKb` | {'int': 3711} |
| `tmpfsRunUserKb` | {'int': 3711} |
| `tmpfsTailnetKb` | {'int': 3711} |
| `tmpfsTotalUsedKb` | {'int': 3711} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3711} |
| `boundedLogPssKb` | {'int': 3711} |
| `boxNodeOtherPssKb` | {'int': 3711} |
| `boxSystemPssKb` | {'int': 3711} |
| `cookiePersistPssKb` | {'int': 3711} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3711} |
| `desktopOtherPssKb` | {'int': 3711} |
| `egressTunnelPssKb` | {'int': 3711} |
| `execDaemonPrimaryPssKb` | {'int': 3711} |
| `execDaemonWindowProcesses` | {'int': 3711} |
| `execDaemonWindowPssKb` | {'int': 3711} |
| `exitWatchPssKb` | {'int': 3711} |
| `kind` | {'str': 3711} |
| `memoryTuning` | {'bool': 3711} |
| `memoryWatchPssKb` | {'int': 3711} |
| `picomPssKb` | {'int': 3711} |
| `playwrightServerPssKb` | {'int': 3711} |
| `playwrightWorkerPssKb` | {'int': 3711} |
| `sandHostPssKb` | {'int': 3711} |
| `sessionSyncPssKb` | {'int': 3711} |
| `storeFusePssKb` | {'int': 3711} |
| `supervisorPssKb` | {'int': 3711} |
| `systemdJournaldPssKb` | {'int': 3711} |
| `systemdOtherPssKb` | {'int': 3711} |
| `trustAnchorsPssKb` | {'int': 3711} |
| `uaGovernorPssKb` | {'int': 3711} |
| `unrecognizedNodeProcesses` | {'int': 3711} |
| `unrecognizedNodePssKb` | {'int': 3711} |
| `unrecognizedOtherPssKb` | {'int': 3711} |
| `webBotAuthPssKb` | {'int': 3711} |
| `websockifyPssKb` | {'int': 3711} |
| `windowRouterPssKb` | {'int': 3711} |
| `x11vncPssKb` | {'int': 3711} |
| `xfcePanelPssKb` | {'int': 3711} |
| `xfwm4PssKb` | {'int': 3711} |
| `xvfbPssKb` | {'int': 3711} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 781} |
| `kind` | {'str': 781} |
| `source` | {'str': 781} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3711 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
