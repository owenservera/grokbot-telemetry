# sandbox_telemetry_parse — 2027-01-02 16:19:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7990045 lines=11411
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5154 |
| `process_role_sample` | 5154 |
| `store_fuse_start` | 1091 |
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
| `chromeBrowserPssKb` | {'int': 5154} |
| `chromeGpuPssKb` | {'int': 5154} |
| `chromeOtherPssKb` | {'int': 5154} |
| `chromeProcesses` | {'int': 5154} |
| `chromeProfiles` | {'int': 5154} |
| `chromeRendererMaxPssKb` | {'int': 5154} |
| `chromeRendererPssKb` | {'int': 5154} |
| `chromeRenderers` | {'int': 5154} |
| `chromeTabs` | {'int': 5154} |
| `chromeTabsProbedProfiles` | {'int': 5154} |
| `chromeUtilityPssKb` | {'int': 5154} |
| `desktopPssKb` | {'int': 5154} |
| `hostPssKb` | {'int': 5154} |
| `initMode` | {'str': 5154} |
| `kind` | {'str': 5154} |
| `memAvailableKb` | {'int': 5154} |
| `memTotalKb` | {'int': 5154} |
| `memoryTuning` | {'bool': 5154} |
| `otherPssKb` | {'int': 5154} |
| `processes` | {'int': 5154} |
| `pssFallbackProcesses` | {'int': 5154} |
| `pssShmemKb` | {'int': 5154} |
| `shmemKb` | {'int': 5154} |
| `systemdProcesses` | {'int': 5154} |
| `systemdPssKb` | {'int': 5154} |
| `tmpfsDevShmKb` | {'int': 5154} |
| `tmpfsOtherKb` | {'int': 5154} |
| `tmpfsRunKb` | {'int': 5154} |
| `tmpfsRunUserKb` | {'int': 5154} |
| `tmpfsTailnetKb` | {'int': 5154} |
| `tmpfsTotalUsedKb` | {'int': 5154} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5154} |
| `boundedLogPssKb` | {'int': 5154} |
| `boxNodeOtherPssKb` | {'int': 5154} |
| `boxSystemPssKb` | {'int': 5154} |
| `cookiePersistPssKb` | {'int': 5154} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5154} |
| `desktopOtherPssKb` | {'int': 5154} |
| `egressTunnelPssKb` | {'int': 5154} |
| `execDaemonPrimaryPssKb` | {'int': 5154} |
| `execDaemonWindowProcesses` | {'int': 5154} |
| `execDaemonWindowPssKb` | {'int': 5154} |
| `exitWatchPssKb` | {'int': 5154} |
| `kind` | {'str': 5154} |
| `memoryTuning` | {'bool': 5154} |
| `memoryWatchPssKb` | {'int': 5154} |
| `picomPssKb` | {'int': 5154} |
| `playwrightServerPssKb` | {'int': 5154} |
| `playwrightWorkerPssKb` | {'int': 5154} |
| `sandHostPssKb` | {'int': 5154} |
| `sessionSyncPssKb` | {'int': 5154} |
| `storeFusePssKb` | {'int': 5154} |
| `supervisorPssKb` | {'int': 5154} |
| `systemdJournaldPssKb` | {'int': 5154} |
| `systemdOtherPssKb` | {'int': 5154} |
| `trustAnchorsPssKb` | {'int': 5154} |
| `uaGovernorPssKb` | {'int': 5154} |
| `unrecognizedNodeProcesses` | {'int': 5154} |
| `unrecognizedNodePssKb` | {'int': 5154} |
| `unrecognizedOtherPssKb` | {'int': 5154} |
| `webBotAuthPssKb` | {'int': 5154} |
| `websockifyPssKb` | {'int': 5154} |
| `windowRouterPssKb` | {'int': 5154} |
| `x11vncPssKb` | {'int': 5154} |
| `xfcePanelPssKb` | {'int': 5154} |
| `xfwm4PssKb` | {'int': 5154} |
| `xvfbPssKb` | {'int': 5154} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1091} |
| `kind` | {'str': 1091} |
| `source` | {'str': 1091} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5154 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
