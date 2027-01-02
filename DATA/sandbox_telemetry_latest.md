# sandbox_telemetry_parse — 2027-01-02 04:12:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7190244 lines=10273
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4638 |
| `process_role_sample` | 4638 |
| `store_fuse_start` | 985 |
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
| `chromeBrowserPssKb` | {'int': 4638} |
| `chromeGpuPssKb` | {'int': 4638} |
| `chromeOtherPssKb` | {'int': 4638} |
| `chromeProcesses` | {'int': 4638} |
| `chromeProfiles` | {'int': 4638} |
| `chromeRendererMaxPssKb` | {'int': 4638} |
| `chromeRendererPssKb` | {'int': 4638} |
| `chromeRenderers` | {'int': 4638} |
| `chromeTabs` | {'int': 4638} |
| `chromeTabsProbedProfiles` | {'int': 4638} |
| `chromeUtilityPssKb` | {'int': 4638} |
| `desktopPssKb` | {'int': 4638} |
| `hostPssKb` | {'int': 4638} |
| `initMode` | {'str': 4638} |
| `kind` | {'str': 4638} |
| `memAvailableKb` | {'int': 4638} |
| `memTotalKb` | {'int': 4638} |
| `memoryTuning` | {'bool': 4638} |
| `otherPssKb` | {'int': 4638} |
| `processes` | {'int': 4638} |
| `pssFallbackProcesses` | {'int': 4638} |
| `pssShmemKb` | {'int': 4638} |
| `shmemKb` | {'int': 4638} |
| `systemdProcesses` | {'int': 4638} |
| `systemdPssKb` | {'int': 4638} |
| `tmpfsDevShmKb` | {'int': 4638} |
| `tmpfsOtherKb` | {'int': 4638} |
| `tmpfsRunKb` | {'int': 4638} |
| `tmpfsRunUserKb` | {'int': 4638} |
| `tmpfsTailnetKb` | {'int': 4638} |
| `tmpfsTotalUsedKb` | {'int': 4638} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4638} |
| `boundedLogPssKb` | {'int': 4638} |
| `boxNodeOtherPssKb` | {'int': 4638} |
| `boxSystemPssKb` | {'int': 4638} |
| `cookiePersistPssKb` | {'int': 4638} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4638} |
| `desktopOtherPssKb` | {'int': 4638} |
| `egressTunnelPssKb` | {'int': 4638} |
| `execDaemonPrimaryPssKb` | {'int': 4638} |
| `execDaemonWindowProcesses` | {'int': 4638} |
| `execDaemonWindowPssKb` | {'int': 4638} |
| `exitWatchPssKb` | {'int': 4638} |
| `kind` | {'str': 4638} |
| `memoryTuning` | {'bool': 4638} |
| `memoryWatchPssKb` | {'int': 4638} |
| `picomPssKb` | {'int': 4638} |
| `playwrightServerPssKb` | {'int': 4638} |
| `playwrightWorkerPssKb` | {'int': 4638} |
| `sandHostPssKb` | {'int': 4638} |
| `sessionSyncPssKb` | {'int': 4638} |
| `storeFusePssKb` | {'int': 4638} |
| `supervisorPssKb` | {'int': 4638} |
| `systemdJournaldPssKb` | {'int': 4638} |
| `systemdOtherPssKb` | {'int': 4638} |
| `trustAnchorsPssKb` | {'int': 4638} |
| `uaGovernorPssKb` | {'int': 4638} |
| `unrecognizedNodeProcesses` | {'int': 4638} |
| `unrecognizedNodePssKb` | {'int': 4638} |
| `unrecognizedOtherPssKb` | {'int': 4638} |
| `webBotAuthPssKb` | {'int': 4638} |
| `websockifyPssKb` | {'int': 4638} |
| `windowRouterPssKb` | {'int': 4638} |
| `x11vncPssKb` | {'int': 4638} |
| `xfcePanelPssKb` | {'int': 4638} |
| `xfwm4PssKb` | {'int': 4638} |
| `xvfbPssKb` | {'int': 4638} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 985} |
| `kind` | {'str': 985} |
| `source` | {'str': 985} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4638 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
