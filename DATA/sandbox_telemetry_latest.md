# sandbox_telemetry_parse — 2027-01-01 05:54:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5754353 lines=8217
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3712 |
| `process_role_sample` | 3712 |
| `store_fuse_start` | 781 |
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
| `chromeBrowserPssKb` | {'int': 3712} |
| `chromeGpuPssKb` | {'int': 3712} |
| `chromeOtherPssKb` | {'int': 3712} |
| `chromeProcesses` | {'int': 3712} |
| `chromeProfiles` | {'int': 3712} |
| `chromeRendererMaxPssKb` | {'int': 3712} |
| `chromeRendererPssKb` | {'int': 3712} |
| `chromeRenderers` | {'int': 3712} |
| `chromeTabs` | {'int': 3712} |
| `chromeTabsProbedProfiles` | {'int': 3712} |
| `chromeUtilityPssKb` | {'int': 3712} |
| `desktopPssKb` | {'int': 3712} |
| `hostPssKb` | {'int': 3712} |
| `initMode` | {'str': 3712} |
| `kind` | {'str': 3712} |
| `memAvailableKb` | {'int': 3712} |
| `memTotalKb` | {'int': 3712} |
| `memoryTuning` | {'bool': 3712} |
| `otherPssKb` | {'int': 3712} |
| `processes` | {'int': 3712} |
| `pssFallbackProcesses` | {'int': 3712} |
| `pssShmemKb` | {'int': 3712} |
| `shmemKb` | {'int': 3712} |
| `systemdProcesses` | {'int': 3712} |
| `systemdPssKb` | {'int': 3712} |
| `tmpfsDevShmKb` | {'int': 3712} |
| `tmpfsOtherKb` | {'int': 3712} |
| `tmpfsRunKb` | {'int': 3712} |
| `tmpfsRunUserKb` | {'int': 3712} |
| `tmpfsTailnetKb` | {'int': 3712} |
| `tmpfsTotalUsedKb` | {'int': 3712} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3712} |
| `boundedLogPssKb` | {'int': 3712} |
| `boxNodeOtherPssKb` | {'int': 3712} |
| `boxSystemPssKb` | {'int': 3712} |
| `cookiePersistPssKb` | {'int': 3712} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3712} |
| `desktopOtherPssKb` | {'int': 3712} |
| `egressTunnelPssKb` | {'int': 3712} |
| `execDaemonPrimaryPssKb` | {'int': 3712} |
| `execDaemonWindowProcesses` | {'int': 3712} |
| `execDaemonWindowPssKb` | {'int': 3712} |
| `exitWatchPssKb` | {'int': 3712} |
| `kind` | {'str': 3712} |
| `memoryTuning` | {'bool': 3712} |
| `memoryWatchPssKb` | {'int': 3712} |
| `picomPssKb` | {'int': 3712} |
| `playwrightServerPssKb` | {'int': 3712} |
| `playwrightWorkerPssKb` | {'int': 3712} |
| `sandHostPssKb` | {'int': 3712} |
| `sessionSyncPssKb` | {'int': 3712} |
| `storeFusePssKb` | {'int': 3712} |
| `supervisorPssKb` | {'int': 3712} |
| `systemdJournaldPssKb` | {'int': 3712} |
| `systemdOtherPssKb` | {'int': 3712} |
| `trustAnchorsPssKb` | {'int': 3712} |
| `uaGovernorPssKb` | {'int': 3712} |
| `unrecognizedNodeProcesses` | {'int': 3712} |
| `unrecognizedNodePssKb` | {'int': 3712} |
| `unrecognizedOtherPssKb` | {'int': 3712} |
| `webBotAuthPssKb` | {'int': 3712} |
| `websockifyPssKb` | {'int': 3712} |
| `windowRouterPssKb` | {'int': 3712} |
| `x11vncPssKb` | {'int': 3712} |
| `xfcePanelPssKb` | {'int': 3712} |
| `xfwm4PssKb` | {'int': 3712} |
| `xvfbPssKb` | {'int': 3712} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 781} |
| `kind` | {'str': 781} |
| `source` | {'str': 781} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3712 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
