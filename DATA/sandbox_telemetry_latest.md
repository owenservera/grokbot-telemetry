# sandbox_telemetry_parse — 2027-01-02 04:54:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7244449 lines=10349
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4673 |
| `process_role_sample` | 4673 |
| `store_fuse_start` | 991 |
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
| `chromeBrowserPssKb` | {'int': 4673} |
| `chromeGpuPssKb` | {'int': 4673} |
| `chromeOtherPssKb` | {'int': 4673} |
| `chromeProcesses` | {'int': 4673} |
| `chromeProfiles` | {'int': 4673} |
| `chromeRendererMaxPssKb` | {'int': 4673} |
| `chromeRendererPssKb` | {'int': 4673} |
| `chromeRenderers` | {'int': 4673} |
| `chromeTabs` | {'int': 4673} |
| `chromeTabsProbedProfiles` | {'int': 4673} |
| `chromeUtilityPssKb` | {'int': 4673} |
| `desktopPssKb` | {'int': 4673} |
| `hostPssKb` | {'int': 4673} |
| `initMode` | {'str': 4673} |
| `kind` | {'str': 4673} |
| `memAvailableKb` | {'int': 4673} |
| `memTotalKb` | {'int': 4673} |
| `memoryTuning` | {'bool': 4673} |
| `otherPssKb` | {'int': 4673} |
| `processes` | {'int': 4673} |
| `pssFallbackProcesses` | {'int': 4673} |
| `pssShmemKb` | {'int': 4673} |
| `shmemKb` | {'int': 4673} |
| `systemdProcesses` | {'int': 4673} |
| `systemdPssKb` | {'int': 4673} |
| `tmpfsDevShmKb` | {'int': 4673} |
| `tmpfsOtherKb` | {'int': 4673} |
| `tmpfsRunKb` | {'int': 4673} |
| `tmpfsRunUserKb` | {'int': 4673} |
| `tmpfsTailnetKb` | {'int': 4673} |
| `tmpfsTotalUsedKb` | {'int': 4673} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4673} |
| `boundedLogPssKb` | {'int': 4673} |
| `boxNodeOtherPssKb` | {'int': 4673} |
| `boxSystemPssKb` | {'int': 4673} |
| `cookiePersistPssKb` | {'int': 4673} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4673} |
| `desktopOtherPssKb` | {'int': 4673} |
| `egressTunnelPssKb` | {'int': 4673} |
| `execDaemonPrimaryPssKb` | {'int': 4673} |
| `execDaemonWindowProcesses` | {'int': 4673} |
| `execDaemonWindowPssKb` | {'int': 4673} |
| `exitWatchPssKb` | {'int': 4673} |
| `kind` | {'str': 4673} |
| `memoryTuning` | {'bool': 4673} |
| `memoryWatchPssKb` | {'int': 4673} |
| `picomPssKb` | {'int': 4673} |
| `playwrightServerPssKb` | {'int': 4673} |
| `playwrightWorkerPssKb` | {'int': 4673} |
| `sandHostPssKb` | {'int': 4673} |
| `sessionSyncPssKb` | {'int': 4673} |
| `storeFusePssKb` | {'int': 4673} |
| `supervisorPssKb` | {'int': 4673} |
| `systemdJournaldPssKb` | {'int': 4673} |
| `systemdOtherPssKb` | {'int': 4673} |
| `trustAnchorsPssKb` | {'int': 4673} |
| `uaGovernorPssKb` | {'int': 4673} |
| `unrecognizedNodeProcesses` | {'int': 4673} |
| `unrecognizedNodePssKb` | {'int': 4673} |
| `unrecognizedOtherPssKb` | {'int': 4673} |
| `webBotAuthPssKb` | {'int': 4673} |
| `websockifyPssKb` | {'int': 4673} |
| `windowRouterPssKb` | {'int': 4673} |
| `x11vncPssKb` | {'int': 4673} |
| `xfcePanelPssKb` | {'int': 4673} |
| `xfwm4PssKb` | {'int': 4673} |
| `xvfbPssKb` | {'int': 4673} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 991} |
| `kind` | {'str': 991} |
| `source` | {'str': 991} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4673 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
