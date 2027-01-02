# sandbox_telemetry_parse — 2027-01-02 11:45:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7692505 lines=10989
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4962 |
| `process_role_sample` | 4962 |
| `store_fuse_start` | 1053 |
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
| `chromeBrowserPssKb` | {'int': 4962} |
| `chromeGpuPssKb` | {'int': 4962} |
| `chromeOtherPssKb` | {'int': 4962} |
| `chromeProcesses` | {'int': 4962} |
| `chromeProfiles` | {'int': 4962} |
| `chromeRendererMaxPssKb` | {'int': 4962} |
| `chromeRendererPssKb` | {'int': 4962} |
| `chromeRenderers` | {'int': 4962} |
| `chromeTabs` | {'int': 4962} |
| `chromeTabsProbedProfiles` | {'int': 4962} |
| `chromeUtilityPssKb` | {'int': 4962} |
| `desktopPssKb` | {'int': 4962} |
| `hostPssKb` | {'int': 4962} |
| `initMode` | {'str': 4962} |
| `kind` | {'str': 4962} |
| `memAvailableKb` | {'int': 4962} |
| `memTotalKb` | {'int': 4962} |
| `memoryTuning` | {'bool': 4962} |
| `otherPssKb` | {'int': 4962} |
| `processes` | {'int': 4962} |
| `pssFallbackProcesses` | {'int': 4962} |
| `pssShmemKb` | {'int': 4962} |
| `shmemKb` | {'int': 4962} |
| `systemdProcesses` | {'int': 4962} |
| `systemdPssKb` | {'int': 4962} |
| `tmpfsDevShmKb` | {'int': 4962} |
| `tmpfsOtherKb` | {'int': 4962} |
| `tmpfsRunKb` | {'int': 4962} |
| `tmpfsRunUserKb` | {'int': 4962} |
| `tmpfsTailnetKb` | {'int': 4962} |
| `tmpfsTotalUsedKb` | {'int': 4962} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4962} |
| `boundedLogPssKb` | {'int': 4962} |
| `boxNodeOtherPssKb` | {'int': 4962} |
| `boxSystemPssKb` | {'int': 4962} |
| `cookiePersistPssKb` | {'int': 4962} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4962} |
| `desktopOtherPssKb` | {'int': 4962} |
| `egressTunnelPssKb` | {'int': 4962} |
| `execDaemonPrimaryPssKb` | {'int': 4962} |
| `execDaemonWindowProcesses` | {'int': 4962} |
| `execDaemonWindowPssKb` | {'int': 4962} |
| `exitWatchPssKb` | {'int': 4962} |
| `kind` | {'str': 4962} |
| `memoryTuning` | {'bool': 4962} |
| `memoryWatchPssKb` | {'int': 4962} |
| `picomPssKb` | {'int': 4962} |
| `playwrightServerPssKb` | {'int': 4962} |
| `playwrightWorkerPssKb` | {'int': 4962} |
| `sandHostPssKb` | {'int': 4962} |
| `sessionSyncPssKb` | {'int': 4962} |
| `storeFusePssKb` | {'int': 4962} |
| `supervisorPssKb` | {'int': 4962} |
| `systemdJournaldPssKb` | {'int': 4962} |
| `systemdOtherPssKb` | {'int': 4962} |
| `trustAnchorsPssKb` | {'int': 4962} |
| `uaGovernorPssKb` | {'int': 4962} |
| `unrecognizedNodeProcesses` | {'int': 4962} |
| `unrecognizedNodePssKb` | {'int': 4962} |
| `unrecognizedOtherPssKb` | {'int': 4962} |
| `webBotAuthPssKb` | {'int': 4962} |
| `websockifyPssKb` | {'int': 4962} |
| `windowRouterPssKb` | {'int': 4962} |
| `x11vncPssKb` | {'int': 4962} |
| `xfcePanelPssKb` | {'int': 4962} |
| `xfwm4PssKb` | {'int': 4962} |
| `xvfbPssKb` | {'int': 4962} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1053} |
| `kind` | {'str': 1053} |
| `source` | {'str': 1053} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4962 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
