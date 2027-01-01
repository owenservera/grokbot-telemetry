# sandbox_telemetry_parse — 2027-01-01 09:52:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6010496 lines=8587
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3877 |
| `process_role_sample` | 3877 |
| `store_fuse_start` | 821 |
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
| `chromeBrowserPssKb` | {'int': 3877} |
| `chromeGpuPssKb` | {'int': 3877} |
| `chromeOtherPssKb` | {'int': 3877} |
| `chromeProcesses` | {'int': 3877} |
| `chromeProfiles` | {'int': 3877} |
| `chromeRendererMaxPssKb` | {'int': 3877} |
| `chromeRendererPssKb` | {'int': 3877} |
| `chromeRenderers` | {'int': 3877} |
| `chromeTabs` | {'int': 3877} |
| `chromeTabsProbedProfiles` | {'int': 3877} |
| `chromeUtilityPssKb` | {'int': 3877} |
| `desktopPssKb` | {'int': 3877} |
| `hostPssKb` | {'int': 3877} |
| `initMode` | {'str': 3877} |
| `kind` | {'str': 3877} |
| `memAvailableKb` | {'int': 3877} |
| `memTotalKb` | {'int': 3877} |
| `memoryTuning` | {'bool': 3877} |
| `otherPssKb` | {'int': 3877} |
| `processes` | {'int': 3877} |
| `pssFallbackProcesses` | {'int': 3877} |
| `pssShmemKb` | {'int': 3877} |
| `shmemKb` | {'int': 3877} |
| `systemdProcesses` | {'int': 3877} |
| `systemdPssKb` | {'int': 3877} |
| `tmpfsDevShmKb` | {'int': 3877} |
| `tmpfsOtherKb` | {'int': 3877} |
| `tmpfsRunKb` | {'int': 3877} |
| `tmpfsRunUserKb` | {'int': 3877} |
| `tmpfsTailnetKb` | {'int': 3877} |
| `tmpfsTotalUsedKb` | {'int': 3877} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3877} |
| `boundedLogPssKb` | {'int': 3877} |
| `boxNodeOtherPssKb` | {'int': 3877} |
| `boxSystemPssKb` | {'int': 3877} |
| `cookiePersistPssKb` | {'int': 3877} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3877} |
| `desktopOtherPssKb` | {'int': 3877} |
| `egressTunnelPssKb` | {'int': 3877} |
| `execDaemonPrimaryPssKb` | {'int': 3877} |
| `execDaemonWindowProcesses` | {'int': 3877} |
| `execDaemonWindowPssKb` | {'int': 3877} |
| `exitWatchPssKb` | {'int': 3877} |
| `kind` | {'str': 3877} |
| `memoryTuning` | {'bool': 3877} |
| `memoryWatchPssKb` | {'int': 3877} |
| `picomPssKb` | {'int': 3877} |
| `playwrightServerPssKb` | {'int': 3877} |
| `playwrightWorkerPssKb` | {'int': 3877} |
| `sandHostPssKb` | {'int': 3877} |
| `sessionSyncPssKb` | {'int': 3877} |
| `storeFusePssKb` | {'int': 3877} |
| `supervisorPssKb` | {'int': 3877} |
| `systemdJournaldPssKb` | {'int': 3877} |
| `systemdOtherPssKb` | {'int': 3877} |
| `trustAnchorsPssKb` | {'int': 3877} |
| `uaGovernorPssKb` | {'int': 3877} |
| `unrecognizedNodeProcesses` | {'int': 3877} |
| `unrecognizedNodePssKb` | {'int': 3877} |
| `unrecognizedOtherPssKb` | {'int': 3877} |
| `webBotAuthPssKb` | {'int': 3877} |
| `websockifyPssKb` | {'int': 3877} |
| `windowRouterPssKb` | {'int': 3877} |
| `x11vncPssKb` | {'int': 3877} |
| `xfcePanelPssKb` | {'int': 3877} |
| `xfwm4PssKb` | {'int': 3877} |
| `xvfbPssKb` | {'int': 3877} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3877 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
