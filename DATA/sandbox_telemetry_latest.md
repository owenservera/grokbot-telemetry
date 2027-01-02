# sandbox_telemetry_parse — 2027-01-02 17:32:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8077012 lines=11536
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5210 |
| `process_role_sample` | 5210 |
| `store_fuse_start` | 1102 |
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
| `chromeBrowserPssKb` | {'int': 5210} |
| `chromeGpuPssKb` | {'int': 5210} |
| `chromeOtherPssKb` | {'int': 5210} |
| `chromeProcesses` | {'int': 5210} |
| `chromeProfiles` | {'int': 5210} |
| `chromeRendererMaxPssKb` | {'int': 5210} |
| `chromeRendererPssKb` | {'int': 5210} |
| `chromeRenderers` | {'int': 5210} |
| `chromeTabs` | {'int': 5210} |
| `chromeTabsProbedProfiles` | {'int': 5210} |
| `chromeUtilityPssKb` | {'int': 5210} |
| `desktopPssKb` | {'int': 5210} |
| `hostPssKb` | {'int': 5210} |
| `initMode` | {'str': 5210} |
| `kind` | {'str': 5210} |
| `memAvailableKb` | {'int': 5210} |
| `memTotalKb` | {'int': 5210} |
| `memoryTuning` | {'bool': 5210} |
| `otherPssKb` | {'int': 5210} |
| `processes` | {'int': 5210} |
| `pssFallbackProcesses` | {'int': 5210} |
| `pssShmemKb` | {'int': 5210} |
| `shmemKb` | {'int': 5210} |
| `systemdProcesses` | {'int': 5210} |
| `systemdPssKb` | {'int': 5210} |
| `tmpfsDevShmKb` | {'int': 5210} |
| `tmpfsOtherKb` | {'int': 5210} |
| `tmpfsRunKb` | {'int': 5210} |
| `tmpfsRunUserKb` | {'int': 5210} |
| `tmpfsTailnetKb` | {'int': 5210} |
| `tmpfsTotalUsedKb` | {'int': 5210} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5210} |
| `boundedLogPssKb` | {'int': 5210} |
| `boxNodeOtherPssKb` | {'int': 5210} |
| `boxSystemPssKb` | {'int': 5210} |
| `cookiePersistPssKb` | {'int': 5210} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5210} |
| `desktopOtherPssKb` | {'int': 5210} |
| `egressTunnelPssKb` | {'int': 5210} |
| `execDaemonPrimaryPssKb` | {'int': 5210} |
| `execDaemonWindowProcesses` | {'int': 5210} |
| `execDaemonWindowPssKb` | {'int': 5210} |
| `exitWatchPssKb` | {'int': 5210} |
| `kind` | {'str': 5210} |
| `memoryTuning` | {'bool': 5210} |
| `memoryWatchPssKb` | {'int': 5210} |
| `picomPssKb` | {'int': 5210} |
| `playwrightServerPssKb` | {'int': 5210} |
| `playwrightWorkerPssKb` | {'int': 5210} |
| `sandHostPssKb` | {'int': 5210} |
| `sessionSyncPssKb` | {'int': 5210} |
| `storeFusePssKb` | {'int': 5210} |
| `supervisorPssKb` | {'int': 5210} |
| `systemdJournaldPssKb` | {'int': 5210} |
| `systemdOtherPssKb` | {'int': 5210} |
| `trustAnchorsPssKb` | {'int': 5210} |
| `uaGovernorPssKb` | {'int': 5210} |
| `unrecognizedNodeProcesses` | {'int': 5210} |
| `unrecognizedNodePssKb` | {'int': 5210} |
| `unrecognizedOtherPssKb` | {'int': 5210} |
| `webBotAuthPssKb` | {'int': 5210} |
| `websockifyPssKb` | {'int': 5210} |
| `windowRouterPssKb` | {'int': 5210} |
| `x11vncPssKb` | {'int': 5210} |
| `xfcePanelPssKb` | {'int': 5210} |
| `xfwm4PssKb` | {'int': 5210} |
| `xvfbPssKb` | {'int': 5210} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1102} |
| `kind` | {'str': 1102} |
| `source` | {'str': 1102} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5210 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
