# sandbox_telemetry_parse — 2027-01-02 07:47:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7424552 lines=10609
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4789 |
| `process_role_sample` | 4789 |
| `store_fuse_start` | 1019 |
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
| `chromeBrowserPssKb` | {'int': 4789} |
| `chromeGpuPssKb` | {'int': 4789} |
| `chromeOtherPssKb` | {'int': 4789} |
| `chromeProcesses` | {'int': 4789} |
| `chromeProfiles` | {'int': 4789} |
| `chromeRendererMaxPssKb` | {'int': 4789} |
| `chromeRendererPssKb` | {'int': 4789} |
| `chromeRenderers` | {'int': 4789} |
| `chromeTabs` | {'int': 4789} |
| `chromeTabsProbedProfiles` | {'int': 4789} |
| `chromeUtilityPssKb` | {'int': 4789} |
| `desktopPssKb` | {'int': 4789} |
| `hostPssKb` | {'int': 4789} |
| `initMode` | {'str': 4789} |
| `kind` | {'str': 4789} |
| `memAvailableKb` | {'int': 4789} |
| `memTotalKb` | {'int': 4789} |
| `memoryTuning` | {'bool': 4789} |
| `otherPssKb` | {'int': 4789} |
| `processes` | {'int': 4789} |
| `pssFallbackProcesses` | {'int': 4789} |
| `pssShmemKb` | {'int': 4789} |
| `shmemKb` | {'int': 4789} |
| `systemdProcesses` | {'int': 4789} |
| `systemdPssKb` | {'int': 4789} |
| `tmpfsDevShmKb` | {'int': 4789} |
| `tmpfsOtherKb` | {'int': 4789} |
| `tmpfsRunKb` | {'int': 4789} |
| `tmpfsRunUserKb` | {'int': 4789} |
| `tmpfsTailnetKb` | {'int': 4789} |
| `tmpfsTotalUsedKb` | {'int': 4789} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4789} |
| `boundedLogPssKb` | {'int': 4789} |
| `boxNodeOtherPssKb` | {'int': 4789} |
| `boxSystemPssKb` | {'int': 4789} |
| `cookiePersistPssKb` | {'int': 4789} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4789} |
| `desktopOtherPssKb` | {'int': 4789} |
| `egressTunnelPssKb` | {'int': 4789} |
| `execDaemonPrimaryPssKb` | {'int': 4789} |
| `execDaemonWindowProcesses` | {'int': 4789} |
| `execDaemonWindowPssKb` | {'int': 4789} |
| `exitWatchPssKb` | {'int': 4789} |
| `kind` | {'str': 4789} |
| `memoryTuning` | {'bool': 4789} |
| `memoryWatchPssKb` | {'int': 4789} |
| `picomPssKb` | {'int': 4789} |
| `playwrightServerPssKb` | {'int': 4789} |
| `playwrightWorkerPssKb` | {'int': 4789} |
| `sandHostPssKb` | {'int': 4789} |
| `sessionSyncPssKb` | {'int': 4789} |
| `storeFusePssKb` | {'int': 4789} |
| `supervisorPssKb` | {'int': 4789} |
| `systemdJournaldPssKb` | {'int': 4789} |
| `systemdOtherPssKb` | {'int': 4789} |
| `trustAnchorsPssKb` | {'int': 4789} |
| `uaGovernorPssKb` | {'int': 4789} |
| `unrecognizedNodeProcesses` | {'int': 4789} |
| `unrecognizedNodePssKb` | {'int': 4789} |
| `unrecognizedOtherPssKb` | {'int': 4789} |
| `webBotAuthPssKb` | {'int': 4789} |
| `websockifyPssKb` | {'int': 4789} |
| `windowRouterPssKb` | {'int': 4789} |
| `x11vncPssKb` | {'int': 4789} |
| `xfcePanelPssKb` | {'int': 4789} |
| `xfwm4PssKb` | {'int': 4789} |
| `xvfbPssKb` | {'int': 4789} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1019} |
| `kind` | {'str': 1019} |
| `source` | {'str': 1019} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4789 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
