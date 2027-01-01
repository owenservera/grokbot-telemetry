# sandbox_telemetry_parse — 2027-01-01 12:24:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6174884 lines=8823
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3983 |
| `process_role_sample` | 3983 |
| `store_fuse_start` | 845 |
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
| `chromeBrowserPssKb` | {'int': 3983} |
| `chromeGpuPssKb` | {'int': 3983} |
| `chromeOtherPssKb` | {'int': 3983} |
| `chromeProcesses` | {'int': 3983} |
| `chromeProfiles` | {'int': 3983} |
| `chromeRendererMaxPssKb` | {'int': 3983} |
| `chromeRendererPssKb` | {'int': 3983} |
| `chromeRenderers` | {'int': 3983} |
| `chromeTabs` | {'int': 3983} |
| `chromeTabsProbedProfiles` | {'int': 3983} |
| `chromeUtilityPssKb` | {'int': 3983} |
| `desktopPssKb` | {'int': 3983} |
| `hostPssKb` | {'int': 3983} |
| `initMode` | {'str': 3983} |
| `kind` | {'str': 3983} |
| `memAvailableKb` | {'int': 3983} |
| `memTotalKb` | {'int': 3983} |
| `memoryTuning` | {'bool': 3983} |
| `otherPssKb` | {'int': 3983} |
| `processes` | {'int': 3983} |
| `pssFallbackProcesses` | {'int': 3983} |
| `pssShmemKb` | {'int': 3983} |
| `shmemKb` | {'int': 3983} |
| `systemdProcesses` | {'int': 3983} |
| `systemdPssKb` | {'int': 3983} |
| `tmpfsDevShmKb` | {'int': 3983} |
| `tmpfsOtherKb` | {'int': 3983} |
| `tmpfsRunKb` | {'int': 3983} |
| `tmpfsRunUserKb` | {'int': 3983} |
| `tmpfsTailnetKb` | {'int': 3983} |
| `tmpfsTotalUsedKb` | {'int': 3983} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3983} |
| `boundedLogPssKb` | {'int': 3983} |
| `boxNodeOtherPssKb` | {'int': 3983} |
| `boxSystemPssKb` | {'int': 3983} |
| `cookiePersistPssKb` | {'int': 3983} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3983} |
| `desktopOtherPssKb` | {'int': 3983} |
| `egressTunnelPssKb` | {'int': 3983} |
| `execDaemonPrimaryPssKb` | {'int': 3983} |
| `execDaemonWindowProcesses` | {'int': 3983} |
| `execDaemonWindowPssKb` | {'int': 3983} |
| `exitWatchPssKb` | {'int': 3983} |
| `kind` | {'str': 3983} |
| `memoryTuning` | {'bool': 3983} |
| `memoryWatchPssKb` | {'int': 3983} |
| `picomPssKb` | {'int': 3983} |
| `playwrightServerPssKb` | {'int': 3983} |
| `playwrightWorkerPssKb` | {'int': 3983} |
| `sandHostPssKb` | {'int': 3983} |
| `sessionSyncPssKb` | {'int': 3983} |
| `storeFusePssKb` | {'int': 3983} |
| `supervisorPssKb` | {'int': 3983} |
| `systemdJournaldPssKb` | {'int': 3983} |
| `systemdOtherPssKb` | {'int': 3983} |
| `trustAnchorsPssKb` | {'int': 3983} |
| `uaGovernorPssKb` | {'int': 3983} |
| `unrecognizedNodeProcesses` | {'int': 3983} |
| `unrecognizedNodePssKb` | {'int': 3983} |
| `unrecognizedOtherPssKb` | {'int': 3983} |
| `webBotAuthPssKb` | {'int': 3983} |
| `websockifyPssKb` | {'int': 3983} |
| `windowRouterPssKb` | {'int': 3983} |
| `x11vncPssKb` | {'int': 3983} |
| `xfcePanelPssKb` | {'int': 3983} |
| `xfwm4PssKb` | {'int': 3983} |
| `xvfbPssKb` | {'int': 3983} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 845} |
| `kind` | {'str': 845} |
| `source` | {'str': 845} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3983 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
