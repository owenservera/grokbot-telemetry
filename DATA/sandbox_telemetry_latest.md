# sandbox_telemetry_parse — 2027-01-02 13:44:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7815190 lines=11166
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5041 |
| `process_role_sample` | 5041 |
| `store_fuse_start` | 1072 |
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
| `chromeBrowserPssKb` | {'int': 5041} |
| `chromeGpuPssKb` | {'int': 5041} |
| `chromeOtherPssKb` | {'int': 5041} |
| `chromeProcesses` | {'int': 5041} |
| `chromeProfiles` | {'int': 5041} |
| `chromeRendererMaxPssKb` | {'int': 5041} |
| `chromeRendererPssKb` | {'int': 5041} |
| `chromeRenderers` | {'int': 5041} |
| `chromeTabs` | {'int': 5041} |
| `chromeTabsProbedProfiles` | {'int': 5041} |
| `chromeUtilityPssKb` | {'int': 5041} |
| `desktopPssKb` | {'int': 5041} |
| `hostPssKb` | {'int': 5041} |
| `initMode` | {'str': 5041} |
| `kind` | {'str': 5041} |
| `memAvailableKb` | {'int': 5041} |
| `memTotalKb` | {'int': 5041} |
| `memoryTuning` | {'bool': 5041} |
| `otherPssKb` | {'int': 5041} |
| `processes` | {'int': 5041} |
| `pssFallbackProcesses` | {'int': 5041} |
| `pssShmemKb` | {'int': 5041} |
| `shmemKb` | {'int': 5041} |
| `systemdProcesses` | {'int': 5041} |
| `systemdPssKb` | {'int': 5041} |
| `tmpfsDevShmKb` | {'int': 5041} |
| `tmpfsOtherKb` | {'int': 5041} |
| `tmpfsRunKb` | {'int': 5041} |
| `tmpfsRunUserKb` | {'int': 5041} |
| `tmpfsTailnetKb` | {'int': 5041} |
| `tmpfsTotalUsedKb` | {'int': 5041} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5041} |
| `boundedLogPssKb` | {'int': 5041} |
| `boxNodeOtherPssKb` | {'int': 5041} |
| `boxSystemPssKb` | {'int': 5041} |
| `cookiePersistPssKb` | {'int': 5041} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5041} |
| `desktopOtherPssKb` | {'int': 5041} |
| `egressTunnelPssKb` | {'int': 5041} |
| `execDaemonPrimaryPssKb` | {'int': 5041} |
| `execDaemonWindowProcesses` | {'int': 5041} |
| `execDaemonWindowPssKb` | {'int': 5041} |
| `exitWatchPssKb` | {'int': 5041} |
| `kind` | {'str': 5041} |
| `memoryTuning` | {'bool': 5041} |
| `memoryWatchPssKb` | {'int': 5041} |
| `picomPssKb` | {'int': 5041} |
| `playwrightServerPssKb` | {'int': 5041} |
| `playwrightWorkerPssKb` | {'int': 5041} |
| `sandHostPssKb` | {'int': 5041} |
| `sessionSyncPssKb` | {'int': 5041} |
| `storeFusePssKb` | {'int': 5041} |
| `supervisorPssKb` | {'int': 5041} |
| `systemdJournaldPssKb` | {'int': 5041} |
| `systemdOtherPssKb` | {'int': 5041} |
| `trustAnchorsPssKb` | {'int': 5041} |
| `uaGovernorPssKb` | {'int': 5041} |
| `unrecognizedNodeProcesses` | {'int': 5041} |
| `unrecognizedNodePssKb` | {'int': 5041} |
| `unrecognizedOtherPssKb` | {'int': 5041} |
| `webBotAuthPssKb` | {'int': 5041} |
| `websockifyPssKb` | {'int': 5041} |
| `windowRouterPssKb` | {'int': 5041} |
| `x11vncPssKb` | {'int': 5041} |
| `xfcePanelPssKb` | {'int': 5041} |
| `xfwm4PssKb` | {'int': 5041} |
| `xvfbPssKb` | {'int': 5041} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1072} |
| `kind` | {'str': 1072} |
| `source` | {'str': 1072} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5041 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
