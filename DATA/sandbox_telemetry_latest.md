# sandbox_telemetry_parse — 2027-01-02 16:50:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8031727 lines=11468
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5181 |
| `process_role_sample` | 5181 |
| `store_fuse_start` | 1094 |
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
| `chromeBrowserPssKb` | {'int': 5181} |
| `chromeGpuPssKb` | {'int': 5181} |
| `chromeOtherPssKb` | {'int': 5181} |
| `chromeProcesses` | {'int': 5181} |
| `chromeProfiles` | {'int': 5181} |
| `chromeRendererMaxPssKb` | {'int': 5181} |
| `chromeRendererPssKb` | {'int': 5181} |
| `chromeRenderers` | {'int': 5181} |
| `chromeTabs` | {'int': 5181} |
| `chromeTabsProbedProfiles` | {'int': 5181} |
| `chromeUtilityPssKb` | {'int': 5181} |
| `desktopPssKb` | {'int': 5181} |
| `hostPssKb` | {'int': 5181} |
| `initMode` | {'str': 5181} |
| `kind` | {'str': 5181} |
| `memAvailableKb` | {'int': 5181} |
| `memTotalKb` | {'int': 5181} |
| `memoryTuning` | {'bool': 5181} |
| `otherPssKb` | {'int': 5181} |
| `processes` | {'int': 5181} |
| `pssFallbackProcesses` | {'int': 5181} |
| `pssShmemKb` | {'int': 5181} |
| `shmemKb` | {'int': 5181} |
| `systemdProcesses` | {'int': 5181} |
| `systemdPssKb` | {'int': 5181} |
| `tmpfsDevShmKb` | {'int': 5181} |
| `tmpfsOtherKb` | {'int': 5181} |
| `tmpfsRunKb` | {'int': 5181} |
| `tmpfsRunUserKb` | {'int': 5181} |
| `tmpfsTailnetKb` | {'int': 5181} |
| `tmpfsTotalUsedKb` | {'int': 5181} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5181} |
| `boundedLogPssKb` | {'int': 5181} |
| `boxNodeOtherPssKb` | {'int': 5181} |
| `boxSystemPssKb` | {'int': 5181} |
| `cookiePersistPssKb` | {'int': 5181} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5181} |
| `desktopOtherPssKb` | {'int': 5181} |
| `egressTunnelPssKb` | {'int': 5181} |
| `execDaemonPrimaryPssKb` | {'int': 5181} |
| `execDaemonWindowProcesses` | {'int': 5181} |
| `execDaemonWindowPssKb` | {'int': 5181} |
| `exitWatchPssKb` | {'int': 5181} |
| `kind` | {'str': 5181} |
| `memoryTuning` | {'bool': 5181} |
| `memoryWatchPssKb` | {'int': 5181} |
| `picomPssKb` | {'int': 5181} |
| `playwrightServerPssKb` | {'int': 5181} |
| `playwrightWorkerPssKb` | {'int': 5181} |
| `sandHostPssKb` | {'int': 5181} |
| `sessionSyncPssKb` | {'int': 5181} |
| `storeFusePssKb` | {'int': 5181} |
| `supervisorPssKb` | {'int': 5181} |
| `systemdJournaldPssKb` | {'int': 5181} |
| `systemdOtherPssKb` | {'int': 5181} |
| `trustAnchorsPssKb` | {'int': 5181} |
| `uaGovernorPssKb` | {'int': 5181} |
| `unrecognizedNodeProcesses` | {'int': 5181} |
| `unrecognizedNodePssKb` | {'int': 5181} |
| `unrecognizedOtherPssKb` | {'int': 5181} |
| `webBotAuthPssKb` | {'int': 5181} |
| `websockifyPssKb` | {'int': 5181} |
| `windowRouterPssKb` | {'int': 5181} |
| `x11vncPssKb` | {'int': 5181} |
| `xfcePanelPssKb` | {'int': 5181} |
| `xfwm4PssKb` | {'int': 5181} |
| `xvfbPssKb` | {'int': 5181} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1094} |
| `kind` | {'str': 1094} |
| `source` | {'str': 1094} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5181 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
