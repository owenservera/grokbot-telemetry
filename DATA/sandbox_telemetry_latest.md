# sandbox_telemetry_parse — 2027-01-02 08:55:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7495771 lines=10710
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4835 |
| `process_role_sample` | 4835 |
| `store_fuse_start` | 1028 |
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
| `chromeBrowserPssKb` | {'int': 4835} |
| `chromeGpuPssKb` | {'int': 4835} |
| `chromeOtherPssKb` | {'int': 4835} |
| `chromeProcesses` | {'int': 4835} |
| `chromeProfiles` | {'int': 4835} |
| `chromeRendererMaxPssKb` | {'int': 4835} |
| `chromeRendererPssKb` | {'int': 4835} |
| `chromeRenderers` | {'int': 4835} |
| `chromeTabs` | {'int': 4835} |
| `chromeTabsProbedProfiles` | {'int': 4835} |
| `chromeUtilityPssKb` | {'int': 4835} |
| `desktopPssKb` | {'int': 4835} |
| `hostPssKb` | {'int': 4835} |
| `initMode` | {'str': 4835} |
| `kind` | {'str': 4835} |
| `memAvailableKb` | {'int': 4835} |
| `memTotalKb` | {'int': 4835} |
| `memoryTuning` | {'bool': 4835} |
| `otherPssKb` | {'int': 4835} |
| `processes` | {'int': 4835} |
| `pssFallbackProcesses` | {'int': 4835} |
| `pssShmemKb` | {'int': 4835} |
| `shmemKb` | {'int': 4835} |
| `systemdProcesses` | {'int': 4835} |
| `systemdPssKb` | {'int': 4835} |
| `tmpfsDevShmKb` | {'int': 4835} |
| `tmpfsOtherKb` | {'int': 4835} |
| `tmpfsRunKb` | {'int': 4835} |
| `tmpfsRunUserKb` | {'int': 4835} |
| `tmpfsTailnetKb` | {'int': 4835} |
| `tmpfsTotalUsedKb` | {'int': 4835} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4835} |
| `boundedLogPssKb` | {'int': 4835} |
| `boxNodeOtherPssKb` | {'int': 4835} |
| `boxSystemPssKb` | {'int': 4835} |
| `cookiePersistPssKb` | {'int': 4835} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4835} |
| `desktopOtherPssKb` | {'int': 4835} |
| `egressTunnelPssKb` | {'int': 4835} |
| `execDaemonPrimaryPssKb` | {'int': 4835} |
| `execDaemonWindowProcesses` | {'int': 4835} |
| `execDaemonWindowPssKb` | {'int': 4835} |
| `exitWatchPssKb` | {'int': 4835} |
| `kind` | {'str': 4835} |
| `memoryTuning` | {'bool': 4835} |
| `memoryWatchPssKb` | {'int': 4835} |
| `picomPssKb` | {'int': 4835} |
| `playwrightServerPssKb` | {'int': 4835} |
| `playwrightWorkerPssKb` | {'int': 4835} |
| `sandHostPssKb` | {'int': 4835} |
| `sessionSyncPssKb` | {'int': 4835} |
| `storeFusePssKb` | {'int': 4835} |
| `supervisorPssKb` | {'int': 4835} |
| `systemdJournaldPssKb` | {'int': 4835} |
| `systemdOtherPssKb` | {'int': 4835} |
| `trustAnchorsPssKb` | {'int': 4835} |
| `uaGovernorPssKb` | {'int': 4835} |
| `unrecognizedNodeProcesses` | {'int': 4835} |
| `unrecognizedNodePssKb` | {'int': 4835} |
| `unrecognizedOtherPssKb` | {'int': 4835} |
| `webBotAuthPssKb` | {'int': 4835} |
| `websockifyPssKb` | {'int': 4835} |
| `windowRouterPssKb` | {'int': 4835} |
| `x11vncPssKb` | {'int': 4835} |
| `xfcePanelPssKb` | {'int': 4835} |
| `xfwm4PssKb` | {'int': 4835} |
| `xvfbPssKb` | {'int': 4835} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1028} |
| `kind` | {'str': 1028} |
| `source` | {'str': 1028} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4835 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
