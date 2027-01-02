# sandbox_telemetry_parse — 2027-01-02 08:19:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7461657 lines=10661
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4813 |
| `process_role_sample` | 4813 |
| `store_fuse_start` | 1023 |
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
| `chromeBrowserPssKb` | {'int': 4813} |
| `chromeGpuPssKb` | {'int': 4813} |
| `chromeOtherPssKb` | {'int': 4813} |
| `chromeProcesses` | {'int': 4813} |
| `chromeProfiles` | {'int': 4813} |
| `chromeRendererMaxPssKb` | {'int': 4813} |
| `chromeRendererPssKb` | {'int': 4813} |
| `chromeRenderers` | {'int': 4813} |
| `chromeTabs` | {'int': 4813} |
| `chromeTabsProbedProfiles` | {'int': 4813} |
| `chromeUtilityPssKb` | {'int': 4813} |
| `desktopPssKb` | {'int': 4813} |
| `hostPssKb` | {'int': 4813} |
| `initMode` | {'str': 4813} |
| `kind` | {'str': 4813} |
| `memAvailableKb` | {'int': 4813} |
| `memTotalKb` | {'int': 4813} |
| `memoryTuning` | {'bool': 4813} |
| `otherPssKb` | {'int': 4813} |
| `processes` | {'int': 4813} |
| `pssFallbackProcesses` | {'int': 4813} |
| `pssShmemKb` | {'int': 4813} |
| `shmemKb` | {'int': 4813} |
| `systemdProcesses` | {'int': 4813} |
| `systemdPssKb` | {'int': 4813} |
| `tmpfsDevShmKb` | {'int': 4813} |
| `tmpfsOtherKb` | {'int': 4813} |
| `tmpfsRunKb` | {'int': 4813} |
| `tmpfsRunUserKb` | {'int': 4813} |
| `tmpfsTailnetKb` | {'int': 4813} |
| `tmpfsTotalUsedKb` | {'int': 4813} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4813} |
| `boundedLogPssKb` | {'int': 4813} |
| `boxNodeOtherPssKb` | {'int': 4813} |
| `boxSystemPssKb` | {'int': 4813} |
| `cookiePersistPssKb` | {'int': 4813} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4813} |
| `desktopOtherPssKb` | {'int': 4813} |
| `egressTunnelPssKb` | {'int': 4813} |
| `execDaemonPrimaryPssKb` | {'int': 4813} |
| `execDaemonWindowProcesses` | {'int': 4813} |
| `execDaemonWindowPssKb` | {'int': 4813} |
| `exitWatchPssKb` | {'int': 4813} |
| `kind` | {'str': 4813} |
| `memoryTuning` | {'bool': 4813} |
| `memoryWatchPssKb` | {'int': 4813} |
| `picomPssKb` | {'int': 4813} |
| `playwrightServerPssKb` | {'int': 4813} |
| `playwrightWorkerPssKb` | {'int': 4813} |
| `sandHostPssKb` | {'int': 4813} |
| `sessionSyncPssKb` | {'int': 4813} |
| `storeFusePssKb` | {'int': 4813} |
| `supervisorPssKb` | {'int': 4813} |
| `systemdJournaldPssKb` | {'int': 4813} |
| `systemdOtherPssKb` | {'int': 4813} |
| `trustAnchorsPssKb` | {'int': 4813} |
| `uaGovernorPssKb` | {'int': 4813} |
| `unrecognizedNodeProcesses` | {'int': 4813} |
| `unrecognizedNodePssKb` | {'int': 4813} |
| `unrecognizedOtherPssKb` | {'int': 4813} |
| `webBotAuthPssKb` | {'int': 4813} |
| `websockifyPssKb` | {'int': 4813} |
| `windowRouterPssKb` | {'int': 4813} |
| `x11vncPssKb` | {'int': 4813} |
| `xfcePanelPssKb` | {'int': 4813} |
| `xfwm4PssKb` | {'int': 4813} |
| `xvfbPssKb` | {'int': 4813} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1023} |
| `kind` | {'str': 1023} |
| `source` | {'str': 1023} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4813 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
