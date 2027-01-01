# sandbox_telemetry_parse — 2027-01-01 08:31:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5938743 lines=8478
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3831 |
| `process_role_sample` | 3831 |
| `store_fuse_start` | 804 |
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
| `chromeBrowserPssKb` | {'int': 3831} |
| `chromeGpuPssKb` | {'int': 3831} |
| `chromeOtherPssKb` | {'int': 3831} |
| `chromeProcesses` | {'int': 3831} |
| `chromeProfiles` | {'int': 3831} |
| `chromeRendererMaxPssKb` | {'int': 3831} |
| `chromeRendererPssKb` | {'int': 3831} |
| `chromeRenderers` | {'int': 3831} |
| `chromeTabs` | {'int': 3831} |
| `chromeTabsProbedProfiles` | {'int': 3831} |
| `chromeUtilityPssKb` | {'int': 3831} |
| `desktopPssKb` | {'int': 3831} |
| `hostPssKb` | {'int': 3831} |
| `initMode` | {'str': 3831} |
| `kind` | {'str': 3831} |
| `memAvailableKb` | {'int': 3831} |
| `memTotalKb` | {'int': 3831} |
| `memoryTuning` | {'bool': 3831} |
| `otherPssKb` | {'int': 3831} |
| `processes` | {'int': 3831} |
| `pssFallbackProcesses` | {'int': 3831} |
| `pssShmemKb` | {'int': 3831} |
| `shmemKb` | {'int': 3831} |
| `systemdProcesses` | {'int': 3831} |
| `systemdPssKb` | {'int': 3831} |
| `tmpfsDevShmKb` | {'int': 3831} |
| `tmpfsOtherKb` | {'int': 3831} |
| `tmpfsRunKb` | {'int': 3831} |
| `tmpfsRunUserKb` | {'int': 3831} |
| `tmpfsTailnetKb` | {'int': 3831} |
| `tmpfsTotalUsedKb` | {'int': 3831} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3831} |
| `boundedLogPssKb` | {'int': 3831} |
| `boxNodeOtherPssKb` | {'int': 3831} |
| `boxSystemPssKb` | {'int': 3831} |
| `cookiePersistPssKb` | {'int': 3831} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3831} |
| `desktopOtherPssKb` | {'int': 3831} |
| `egressTunnelPssKb` | {'int': 3831} |
| `execDaemonPrimaryPssKb` | {'int': 3831} |
| `execDaemonWindowProcesses` | {'int': 3831} |
| `execDaemonWindowPssKb` | {'int': 3831} |
| `exitWatchPssKb` | {'int': 3831} |
| `kind` | {'str': 3831} |
| `memoryTuning` | {'bool': 3831} |
| `memoryWatchPssKb` | {'int': 3831} |
| `picomPssKb` | {'int': 3831} |
| `playwrightServerPssKb` | {'int': 3831} |
| `playwrightWorkerPssKb` | {'int': 3831} |
| `sandHostPssKb` | {'int': 3831} |
| `sessionSyncPssKb` | {'int': 3831} |
| `storeFusePssKb` | {'int': 3831} |
| `supervisorPssKb` | {'int': 3831} |
| `systemdJournaldPssKb` | {'int': 3831} |
| `systemdOtherPssKb` | {'int': 3831} |
| `trustAnchorsPssKb` | {'int': 3831} |
| `uaGovernorPssKb` | {'int': 3831} |
| `unrecognizedNodeProcesses` | {'int': 3831} |
| `unrecognizedNodePssKb` | {'int': 3831} |
| `unrecognizedOtherPssKb` | {'int': 3831} |
| `webBotAuthPssKb` | {'int': 3831} |
| `websockifyPssKb` | {'int': 3831} |
| `windowRouterPssKb` | {'int': 3831} |
| `x11vncPssKb` | {'int': 3831} |
| `xfcePanelPssKb` | {'int': 3831} |
| `xfwm4PssKb` | {'int': 3831} |
| `xvfbPssKb` | {'int': 3831} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 804} |
| `kind` | {'str': 804} |
| `source` | {'str': 804} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3831 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
