# sandbox_telemetry_parse — 2027-01-02 12:00:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7706463 lines=11009
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4971 |
| `process_role_sample` | 4971 |
| `store_fuse_start` | 1055 |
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
| `chromeBrowserPssKb` | {'int': 4971} |
| `chromeGpuPssKb` | {'int': 4971} |
| `chromeOtherPssKb` | {'int': 4971} |
| `chromeProcesses` | {'int': 4971} |
| `chromeProfiles` | {'int': 4971} |
| `chromeRendererMaxPssKb` | {'int': 4971} |
| `chromeRendererPssKb` | {'int': 4971} |
| `chromeRenderers` | {'int': 4971} |
| `chromeTabs` | {'int': 4971} |
| `chromeTabsProbedProfiles` | {'int': 4971} |
| `chromeUtilityPssKb` | {'int': 4971} |
| `desktopPssKb` | {'int': 4971} |
| `hostPssKb` | {'int': 4971} |
| `initMode` | {'str': 4971} |
| `kind` | {'str': 4971} |
| `memAvailableKb` | {'int': 4971} |
| `memTotalKb` | {'int': 4971} |
| `memoryTuning` | {'bool': 4971} |
| `otherPssKb` | {'int': 4971} |
| `processes` | {'int': 4971} |
| `pssFallbackProcesses` | {'int': 4971} |
| `pssShmemKb` | {'int': 4971} |
| `shmemKb` | {'int': 4971} |
| `systemdProcesses` | {'int': 4971} |
| `systemdPssKb` | {'int': 4971} |
| `tmpfsDevShmKb` | {'int': 4971} |
| `tmpfsOtherKb` | {'int': 4971} |
| `tmpfsRunKb` | {'int': 4971} |
| `tmpfsRunUserKb` | {'int': 4971} |
| `tmpfsTailnetKb` | {'int': 4971} |
| `tmpfsTotalUsedKb` | {'int': 4971} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4971} |
| `boundedLogPssKb` | {'int': 4971} |
| `boxNodeOtherPssKb` | {'int': 4971} |
| `boxSystemPssKb` | {'int': 4971} |
| `cookiePersistPssKb` | {'int': 4971} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4971} |
| `desktopOtherPssKb` | {'int': 4971} |
| `egressTunnelPssKb` | {'int': 4971} |
| `execDaemonPrimaryPssKb` | {'int': 4971} |
| `execDaemonWindowProcesses` | {'int': 4971} |
| `execDaemonWindowPssKb` | {'int': 4971} |
| `exitWatchPssKb` | {'int': 4971} |
| `kind` | {'str': 4971} |
| `memoryTuning` | {'bool': 4971} |
| `memoryWatchPssKb` | {'int': 4971} |
| `picomPssKb` | {'int': 4971} |
| `playwrightServerPssKb` | {'int': 4971} |
| `playwrightWorkerPssKb` | {'int': 4971} |
| `sandHostPssKb` | {'int': 4971} |
| `sessionSyncPssKb` | {'int': 4971} |
| `storeFusePssKb` | {'int': 4971} |
| `supervisorPssKb` | {'int': 4971} |
| `systemdJournaldPssKb` | {'int': 4971} |
| `systemdOtherPssKb` | {'int': 4971} |
| `trustAnchorsPssKb` | {'int': 4971} |
| `uaGovernorPssKb` | {'int': 4971} |
| `unrecognizedNodeProcesses` | {'int': 4971} |
| `unrecognizedNodePssKb` | {'int': 4971} |
| `unrecognizedOtherPssKb` | {'int': 4971} |
| `webBotAuthPssKb` | {'int': 4971} |
| `websockifyPssKb` | {'int': 4971} |
| `windowRouterPssKb` | {'int': 4971} |
| `x11vncPssKb` | {'int': 4971} |
| `xfcePanelPssKb` | {'int': 4971} |
| `xfwm4PssKb` | {'int': 4971} |
| `xvfbPssKb` | {'int': 4971} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1055} |
| `kind` | {'str': 1055} |
| `source` | {'str': 1055} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4971 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
