# sandbox_telemetry_parse — 2027-01-02 10:30:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7604133 lines=10863
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4905 |
| `process_role_sample` | 4905 |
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
| `chromeBrowserPssKb` | {'int': 4905} |
| `chromeGpuPssKb` | {'int': 4905} |
| `chromeOtherPssKb` | {'int': 4905} |
| `chromeProcesses` | {'int': 4905} |
| `chromeProfiles` | {'int': 4905} |
| `chromeRendererMaxPssKb` | {'int': 4905} |
| `chromeRendererPssKb` | {'int': 4905} |
| `chromeRenderers` | {'int': 4905} |
| `chromeTabs` | {'int': 4905} |
| `chromeTabsProbedProfiles` | {'int': 4905} |
| `chromeUtilityPssKb` | {'int': 4905} |
| `desktopPssKb` | {'int': 4905} |
| `hostPssKb` | {'int': 4905} |
| `initMode` | {'str': 4905} |
| `kind` | {'str': 4905} |
| `memAvailableKb` | {'int': 4905} |
| `memTotalKb` | {'int': 4905} |
| `memoryTuning` | {'bool': 4905} |
| `otherPssKb` | {'int': 4905} |
| `processes` | {'int': 4905} |
| `pssFallbackProcesses` | {'int': 4905} |
| `pssShmemKb` | {'int': 4905} |
| `shmemKb` | {'int': 4905} |
| `systemdProcesses` | {'int': 4905} |
| `systemdPssKb` | {'int': 4905} |
| `tmpfsDevShmKb` | {'int': 4905} |
| `tmpfsOtherKb` | {'int': 4905} |
| `tmpfsRunKb` | {'int': 4905} |
| `tmpfsRunUserKb` | {'int': 4905} |
| `tmpfsTailnetKb` | {'int': 4905} |
| `tmpfsTotalUsedKb` | {'int': 4905} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4905} |
| `boundedLogPssKb` | {'int': 4905} |
| `boxNodeOtherPssKb` | {'int': 4905} |
| `boxSystemPssKb` | {'int': 4905} |
| `cookiePersistPssKb` | {'int': 4905} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4905} |
| `desktopOtherPssKb` | {'int': 4905} |
| `egressTunnelPssKb` | {'int': 4905} |
| `execDaemonPrimaryPssKb` | {'int': 4905} |
| `execDaemonWindowProcesses` | {'int': 4905} |
| `execDaemonWindowPssKb` | {'int': 4905} |
| `exitWatchPssKb` | {'int': 4905} |
| `kind` | {'str': 4905} |
| `memoryTuning` | {'bool': 4905} |
| `memoryWatchPssKb` | {'int': 4905} |
| `picomPssKb` | {'int': 4905} |
| `playwrightServerPssKb` | {'int': 4905} |
| `playwrightWorkerPssKb` | {'int': 4905} |
| `sandHostPssKb` | {'int': 4905} |
| `sessionSyncPssKb` | {'int': 4905} |
| `storeFusePssKb` | {'int': 4905} |
| `supervisorPssKb` | {'int': 4905} |
| `systemdJournaldPssKb` | {'int': 4905} |
| `systemdOtherPssKb` | {'int': 4905} |
| `trustAnchorsPssKb` | {'int': 4905} |
| `uaGovernorPssKb` | {'int': 4905} |
| `unrecognizedNodeProcesses` | {'int': 4905} |
| `unrecognizedNodePssKb` | {'int': 4905} |
| `unrecognizedOtherPssKb` | {'int': 4905} |
| `webBotAuthPssKb` | {'int': 4905} |
| `websockifyPssKb` | {'int': 4905} |
| `windowRouterPssKb` | {'int': 4905} |
| `x11vncPssKb` | {'int': 4905} |
| `xfcePanelPssKb` | {'int': 4905} |
| `xfwm4PssKb` | {'int': 4905} |
| `xvfbPssKb` | {'int': 4905} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1041} |
| `kind` | {'str': 1041} |
| `source` | {'str': 1041} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4905 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
