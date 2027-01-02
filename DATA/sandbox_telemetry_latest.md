# sandbox_telemetry_parse — 2027-01-02 10:27:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7599525 lines=10857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4902 |
| `process_role_sample` | 4902 |
| `store_fuse_start` | 1041 |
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
| `chromeBrowserPssKb` | {'int': 4902} |
| `chromeGpuPssKb` | {'int': 4902} |
| `chromeOtherPssKb` | {'int': 4902} |
| `chromeProcesses` | {'int': 4902} |
| `chromeProfiles` | {'int': 4902} |
| `chromeRendererMaxPssKb` | {'int': 4902} |
| `chromeRendererPssKb` | {'int': 4902} |
| `chromeRenderers` | {'int': 4902} |
| `chromeTabs` | {'int': 4902} |
| `chromeTabsProbedProfiles` | {'int': 4902} |
| `chromeUtilityPssKb` | {'int': 4902} |
| `desktopPssKb` | {'int': 4902} |
| `hostPssKb` | {'int': 4902} |
| `initMode` | {'str': 4902} |
| `kind` | {'str': 4902} |
| `memAvailableKb` | {'int': 4902} |
| `memTotalKb` | {'int': 4902} |
| `memoryTuning` | {'bool': 4902} |
| `otherPssKb` | {'int': 4902} |
| `processes` | {'int': 4902} |
| `pssFallbackProcesses` | {'int': 4902} |
| `pssShmemKb` | {'int': 4902} |
| `shmemKb` | {'int': 4902} |
| `systemdProcesses` | {'int': 4902} |
| `systemdPssKb` | {'int': 4902} |
| `tmpfsDevShmKb` | {'int': 4902} |
| `tmpfsOtherKb` | {'int': 4902} |
| `tmpfsRunKb` | {'int': 4902} |
| `tmpfsRunUserKb` | {'int': 4902} |
| `tmpfsTailnetKb` | {'int': 4902} |
| `tmpfsTotalUsedKb` | {'int': 4902} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4902} |
| `boundedLogPssKb` | {'int': 4902} |
| `boxNodeOtherPssKb` | {'int': 4902} |
| `boxSystemPssKb` | {'int': 4902} |
| `cookiePersistPssKb` | {'int': 4902} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4902} |
| `desktopOtherPssKb` | {'int': 4902} |
| `egressTunnelPssKb` | {'int': 4902} |
| `execDaemonPrimaryPssKb` | {'int': 4902} |
| `execDaemonWindowProcesses` | {'int': 4902} |
| `execDaemonWindowPssKb` | {'int': 4902} |
| `exitWatchPssKb` | {'int': 4902} |
| `kind` | {'str': 4902} |
| `memoryTuning` | {'bool': 4902} |
| `memoryWatchPssKb` | {'int': 4902} |
| `picomPssKb` | {'int': 4902} |
| `playwrightServerPssKb` | {'int': 4902} |
| `playwrightWorkerPssKb` | {'int': 4902} |
| `sandHostPssKb` | {'int': 4902} |
| `sessionSyncPssKb` | {'int': 4902} |
| `storeFusePssKb` | {'int': 4902} |
| `supervisorPssKb` | {'int': 4902} |
| `systemdJournaldPssKb` | {'int': 4902} |
| `systemdOtherPssKb` | {'int': 4902} |
| `trustAnchorsPssKb` | {'int': 4902} |
| `uaGovernorPssKb` | {'int': 4902} |
| `unrecognizedNodeProcesses` | {'int': 4902} |
| `unrecognizedNodePssKb` | {'int': 4902} |
| `unrecognizedOtherPssKb` | {'int': 4902} |
| `webBotAuthPssKb` | {'int': 4902} |
| `websockifyPssKb` | {'int': 4902} |
| `windowRouterPssKb` | {'int': 4902} |
| `x11vncPssKb` | {'int': 4902} |
| `xfcePanelPssKb` | {'int': 4902} |
| `xfwm4PssKb` | {'int': 4902} |
| `xvfbPssKb` | {'int': 4902} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1041} |
| `kind` | {'str': 1041} |
| `source` | {'str': 1041} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4902 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
