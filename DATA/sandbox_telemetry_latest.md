# sandbox_telemetry_parse — 2027-01-02 14:24:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7851083 lines=11220
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5064 |
| `process_role_sample` | 5064 |
| `store_fuse_start` | 1080 |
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
| `chromeBrowserPssKb` | {'int': 5064} |
| `chromeGpuPssKb` | {'int': 5064} |
| `chromeOtherPssKb` | {'int': 5064} |
| `chromeProcesses` | {'int': 5064} |
| `chromeProfiles` | {'int': 5064} |
| `chromeRendererMaxPssKb` | {'int': 5064} |
| `chromeRendererPssKb` | {'int': 5064} |
| `chromeRenderers` | {'int': 5064} |
| `chromeTabs` | {'int': 5064} |
| `chromeTabsProbedProfiles` | {'int': 5064} |
| `chromeUtilityPssKb` | {'int': 5064} |
| `desktopPssKb` | {'int': 5064} |
| `hostPssKb` | {'int': 5064} |
| `initMode` | {'str': 5064} |
| `kind` | {'str': 5064} |
| `memAvailableKb` | {'int': 5064} |
| `memTotalKb` | {'int': 5064} |
| `memoryTuning` | {'bool': 5064} |
| `otherPssKb` | {'int': 5064} |
| `processes` | {'int': 5064} |
| `pssFallbackProcesses` | {'int': 5064} |
| `pssShmemKb` | {'int': 5064} |
| `shmemKb` | {'int': 5064} |
| `systemdProcesses` | {'int': 5064} |
| `systemdPssKb` | {'int': 5064} |
| `tmpfsDevShmKb` | {'int': 5064} |
| `tmpfsOtherKb` | {'int': 5064} |
| `tmpfsRunKb` | {'int': 5064} |
| `tmpfsRunUserKb` | {'int': 5064} |
| `tmpfsTailnetKb` | {'int': 5064} |
| `tmpfsTotalUsedKb` | {'int': 5064} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5064} |
| `boundedLogPssKb` | {'int': 5064} |
| `boxNodeOtherPssKb` | {'int': 5064} |
| `boxSystemPssKb` | {'int': 5064} |
| `cookiePersistPssKb` | {'int': 5064} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5064} |
| `desktopOtherPssKb` | {'int': 5064} |
| `egressTunnelPssKb` | {'int': 5064} |
| `execDaemonPrimaryPssKb` | {'int': 5064} |
| `execDaemonWindowProcesses` | {'int': 5064} |
| `execDaemonWindowPssKb` | {'int': 5064} |
| `exitWatchPssKb` | {'int': 5064} |
| `kind` | {'str': 5064} |
| `memoryTuning` | {'bool': 5064} |
| `memoryWatchPssKb` | {'int': 5064} |
| `picomPssKb` | {'int': 5064} |
| `playwrightServerPssKb` | {'int': 5064} |
| `playwrightWorkerPssKb` | {'int': 5064} |
| `sandHostPssKb` | {'int': 5064} |
| `sessionSyncPssKb` | {'int': 5064} |
| `storeFusePssKb` | {'int': 5064} |
| `supervisorPssKb` | {'int': 5064} |
| `systemdJournaldPssKb` | {'int': 5064} |
| `systemdOtherPssKb` | {'int': 5064} |
| `trustAnchorsPssKb` | {'int': 5064} |
| `uaGovernorPssKb` | {'int': 5064} |
| `unrecognizedNodeProcesses` | {'int': 5064} |
| `unrecognizedNodePssKb` | {'int': 5064} |
| `unrecognizedOtherPssKb` | {'int': 5064} |
| `webBotAuthPssKb` | {'int': 5064} |
| `websockifyPssKb` | {'int': 5064} |
| `windowRouterPssKb` | {'int': 5064} |
| `x11vncPssKb` | {'int': 5064} |
| `xfcePanelPssKb` | {'int': 5064} |
| `xfwm4PssKb` | {'int': 5064} |
| `xvfbPssKb` | {'int': 5064} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1080} |
| `kind` | {'str': 1080} |
| `source` | {'str': 1080} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5064 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
