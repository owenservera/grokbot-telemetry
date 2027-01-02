# sandbox_telemetry_parse — 2027-01-02 13:50:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7821476 lines=11176
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5045 |
| `process_role_sample` | 5045 |
| `store_fuse_start` | 1074 |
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
| `chromeBrowserPssKb` | {'int': 5045} |
| `chromeGpuPssKb` | {'int': 5045} |
| `chromeOtherPssKb` | {'int': 5045} |
| `chromeProcesses` | {'int': 5045} |
| `chromeProfiles` | {'int': 5045} |
| `chromeRendererMaxPssKb` | {'int': 5045} |
| `chromeRendererPssKb` | {'int': 5045} |
| `chromeRenderers` | {'int': 5045} |
| `chromeTabs` | {'int': 5045} |
| `chromeTabsProbedProfiles` | {'int': 5045} |
| `chromeUtilityPssKb` | {'int': 5045} |
| `desktopPssKb` | {'int': 5045} |
| `hostPssKb` | {'int': 5045} |
| `initMode` | {'str': 5045} |
| `kind` | {'str': 5045} |
| `memAvailableKb` | {'int': 5045} |
| `memTotalKb` | {'int': 5045} |
| `memoryTuning` | {'bool': 5045} |
| `otherPssKb` | {'int': 5045} |
| `processes` | {'int': 5045} |
| `pssFallbackProcesses` | {'int': 5045} |
| `pssShmemKb` | {'int': 5045} |
| `shmemKb` | {'int': 5045} |
| `systemdProcesses` | {'int': 5045} |
| `systemdPssKb` | {'int': 5045} |
| `tmpfsDevShmKb` | {'int': 5045} |
| `tmpfsOtherKb` | {'int': 5045} |
| `tmpfsRunKb` | {'int': 5045} |
| `tmpfsRunUserKb` | {'int': 5045} |
| `tmpfsTailnetKb` | {'int': 5045} |
| `tmpfsTotalUsedKb` | {'int': 5045} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5045} |
| `boundedLogPssKb` | {'int': 5045} |
| `boxNodeOtherPssKb` | {'int': 5045} |
| `boxSystemPssKb` | {'int': 5045} |
| `cookiePersistPssKb` | {'int': 5045} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5045} |
| `desktopOtherPssKb` | {'int': 5045} |
| `egressTunnelPssKb` | {'int': 5045} |
| `execDaemonPrimaryPssKb` | {'int': 5045} |
| `execDaemonWindowProcesses` | {'int': 5045} |
| `execDaemonWindowPssKb` | {'int': 5045} |
| `exitWatchPssKb` | {'int': 5045} |
| `kind` | {'str': 5045} |
| `memoryTuning` | {'bool': 5045} |
| `memoryWatchPssKb` | {'int': 5045} |
| `picomPssKb` | {'int': 5045} |
| `playwrightServerPssKb` | {'int': 5045} |
| `playwrightWorkerPssKb` | {'int': 5045} |
| `sandHostPssKb` | {'int': 5045} |
| `sessionSyncPssKb` | {'int': 5045} |
| `storeFusePssKb` | {'int': 5045} |
| `supervisorPssKb` | {'int': 5045} |
| `systemdJournaldPssKb` | {'int': 5045} |
| `systemdOtherPssKb` | {'int': 5045} |
| `trustAnchorsPssKb` | {'int': 5045} |
| `uaGovernorPssKb` | {'int': 5045} |
| `unrecognizedNodeProcesses` | {'int': 5045} |
| `unrecognizedNodePssKb` | {'int': 5045} |
| `unrecognizedOtherPssKb` | {'int': 5045} |
| `webBotAuthPssKb` | {'int': 5045} |
| `websockifyPssKb` | {'int': 5045} |
| `windowRouterPssKb` | {'int': 5045} |
| `x11vncPssKb` | {'int': 5045} |
| `xfcePanelPssKb` | {'int': 5045} |
| `xfwm4PssKb` | {'int': 5045} |
| `xvfbPssKb` | {'int': 5045} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1074} |
| `kind` | {'str': 1074} |
| `source` | {'str': 1074} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5045 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
