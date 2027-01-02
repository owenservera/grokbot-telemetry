# sandbox_telemetry_parse — 2027-01-02 17:04:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8050456 lines=11496
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5193 |
| `process_role_sample` | 5193 |
| `store_fuse_start` | 1096 |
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
| `chromeBrowserPssKb` | {'int': 5193} |
| `chromeGpuPssKb` | {'int': 5193} |
| `chromeOtherPssKb` | {'int': 5193} |
| `chromeProcesses` | {'int': 5193} |
| `chromeProfiles` | {'int': 5193} |
| `chromeRendererMaxPssKb` | {'int': 5193} |
| `chromeRendererPssKb` | {'int': 5193} |
| `chromeRenderers` | {'int': 5193} |
| `chromeTabs` | {'int': 5193} |
| `chromeTabsProbedProfiles` | {'int': 5193} |
| `chromeUtilityPssKb` | {'int': 5193} |
| `desktopPssKb` | {'int': 5193} |
| `hostPssKb` | {'int': 5193} |
| `initMode` | {'str': 5193} |
| `kind` | {'str': 5193} |
| `memAvailableKb` | {'int': 5193} |
| `memTotalKb` | {'int': 5193} |
| `memoryTuning` | {'bool': 5193} |
| `otherPssKb` | {'int': 5193} |
| `processes` | {'int': 5193} |
| `pssFallbackProcesses` | {'int': 5193} |
| `pssShmemKb` | {'int': 5193} |
| `shmemKb` | {'int': 5193} |
| `systemdProcesses` | {'int': 5193} |
| `systemdPssKb` | {'int': 5193} |
| `tmpfsDevShmKb` | {'int': 5193} |
| `tmpfsOtherKb` | {'int': 5193} |
| `tmpfsRunKb` | {'int': 5193} |
| `tmpfsRunUserKb` | {'int': 5193} |
| `tmpfsTailnetKb` | {'int': 5193} |
| `tmpfsTotalUsedKb` | {'int': 5193} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5193} |
| `boundedLogPssKb` | {'int': 5193} |
| `boxNodeOtherPssKb` | {'int': 5193} |
| `boxSystemPssKb` | {'int': 5193} |
| `cookiePersistPssKb` | {'int': 5193} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5193} |
| `desktopOtherPssKb` | {'int': 5193} |
| `egressTunnelPssKb` | {'int': 5193} |
| `execDaemonPrimaryPssKb` | {'int': 5193} |
| `execDaemonWindowProcesses` | {'int': 5193} |
| `execDaemonWindowPssKb` | {'int': 5193} |
| `exitWatchPssKb` | {'int': 5193} |
| `kind` | {'str': 5193} |
| `memoryTuning` | {'bool': 5193} |
| `memoryWatchPssKb` | {'int': 5193} |
| `picomPssKb` | {'int': 5193} |
| `playwrightServerPssKb` | {'int': 5193} |
| `playwrightWorkerPssKb` | {'int': 5193} |
| `sandHostPssKb` | {'int': 5193} |
| `sessionSyncPssKb` | {'int': 5193} |
| `storeFusePssKb` | {'int': 5193} |
| `supervisorPssKb` | {'int': 5193} |
| `systemdJournaldPssKb` | {'int': 5193} |
| `systemdOtherPssKb` | {'int': 5193} |
| `trustAnchorsPssKb` | {'int': 5193} |
| `uaGovernorPssKb` | {'int': 5193} |
| `unrecognizedNodeProcesses` | {'int': 5193} |
| `unrecognizedNodePssKb` | {'int': 5193} |
| `unrecognizedOtherPssKb` | {'int': 5193} |
| `webBotAuthPssKb` | {'int': 5193} |
| `websockifyPssKb` | {'int': 5193} |
| `windowRouterPssKb` | {'int': 5193} |
| `x11vncPssKb` | {'int': 5193} |
| `xfcePanelPssKb` | {'int': 5193} |
| `xfwm4PssKb` | {'int': 5193} |
| `xvfbPssKb` | {'int': 5193} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1096} |
| `kind` | {'str': 1096} |
| `source` | {'str': 1096} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5193 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
