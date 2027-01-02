# sandbox_telemetry_parse — 2027-01-02 17:23:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8066114 lines=11520
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5203 |
| `process_role_sample` | 5203 |
| `store_fuse_start` | 1100 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5203} |
| `chromeGpuPssKb` | {'int': 5203} |
| `chromeOtherPssKb` | {'int': 5203} |
| `chromeProcesses` | {'int': 5203} |
| `chromeProfiles` | {'int': 5203} |
| `chromeRendererMaxPssKb` | {'int': 5203} |
| `chromeRendererPssKb` | {'int': 5203} |
| `chromeRenderers` | {'int': 5203} |
| `chromeTabs` | {'int': 5203} |
| `chromeTabsProbedProfiles` | {'int': 5203} |
| `chromeUtilityPssKb` | {'int': 5203} |
| `desktopPssKb` | {'int': 5203} |
| `hostPssKb` | {'int': 5203} |
| `initMode` | {'str': 5203} |
| `kind` | {'str': 5203} |
| `memAvailableKb` | {'int': 5203} |
| `memTotalKb` | {'int': 5203} |
| `memoryTuning` | {'bool': 5203} |
| `otherPssKb` | {'int': 5203} |
| `processes` | {'int': 5203} |
| `pssFallbackProcesses` | {'int': 5203} |
| `pssShmemKb` | {'int': 5203} |
| `shmemKb` | {'int': 5203} |
| `systemdProcesses` | {'int': 5203} |
| `systemdPssKb` | {'int': 5203} |
| `tmpfsDevShmKb` | {'int': 5203} |
| `tmpfsOtherKb` | {'int': 5203} |
| `tmpfsRunKb` | {'int': 5203} |
| `tmpfsRunUserKb` | {'int': 5203} |
| `tmpfsTailnetKb` | {'int': 5203} |
| `tmpfsTotalUsedKb` | {'int': 5203} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5203} |
| `boundedLogPssKb` | {'int': 5203} |
| `boxNodeOtherPssKb` | {'int': 5203} |
| `boxSystemPssKb` | {'int': 5203} |
| `cookiePersistPssKb` | {'int': 5203} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5203} |
| `desktopOtherPssKb` | {'int': 5203} |
| `egressTunnelPssKb` | {'int': 5203} |
| `execDaemonPrimaryPssKb` | {'int': 5203} |
| `execDaemonWindowProcesses` | {'int': 5203} |
| `execDaemonWindowPssKb` | {'int': 5203} |
| `exitWatchPssKb` | {'int': 5203} |
| `kind` | {'str': 5203} |
| `memoryTuning` | {'bool': 5203} |
| `memoryWatchPssKb` | {'int': 5203} |
| `picomPssKb` | {'int': 5203} |
| `playwrightServerPssKb` | {'int': 5203} |
| `playwrightWorkerPssKb` | {'int': 5203} |
| `sandHostPssKb` | {'int': 5203} |
| `sessionSyncPssKb` | {'int': 5203} |
| `storeFusePssKb` | {'int': 5203} |
| `supervisorPssKb` | {'int': 5203} |
| `systemdJournaldPssKb` | {'int': 5203} |
| `systemdOtherPssKb` | {'int': 5203} |
| `trustAnchorsPssKb` | {'int': 5203} |
| `uaGovernorPssKb` | {'int': 5203} |
| `unrecognizedNodeProcesses` | {'int': 5203} |
| `unrecognizedNodePssKb` | {'int': 5203} |
| `unrecognizedOtherPssKb` | {'int': 5203} |
| `webBotAuthPssKb` | {'int': 5203} |
| `websockifyPssKb` | {'int': 5203} |
| `windowRouterPssKb` | {'int': 5203} |
| `x11vncPssKb` | {'int': 5203} |
| `xfcePanelPssKb` | {'int': 5203} |
| `xfwm4PssKb` | {'int': 5203} |
| `xvfbPssKb` | {'int': 5203} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1100} |
| `kind` | {'str': 1100} |
| `source` | {'str': 1100} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5203 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
