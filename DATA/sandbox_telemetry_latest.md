# sandbox_telemetry_parse — 2027-01-01 15:36:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6371867 lines=9106
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4110 |
| `process_role_sample` | 4110 |
| `store_fuse_start` | 874 |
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
| `chromeBrowserPssKb` | {'int': 4110} |
| `chromeGpuPssKb` | {'int': 4110} |
| `chromeOtherPssKb` | {'int': 4110} |
| `chromeProcesses` | {'int': 4110} |
| `chromeProfiles` | {'int': 4110} |
| `chromeRendererMaxPssKb` | {'int': 4110} |
| `chromeRendererPssKb` | {'int': 4110} |
| `chromeRenderers` | {'int': 4110} |
| `chromeTabs` | {'int': 4110} |
| `chromeTabsProbedProfiles` | {'int': 4110} |
| `chromeUtilityPssKb` | {'int': 4110} |
| `desktopPssKb` | {'int': 4110} |
| `hostPssKb` | {'int': 4110} |
| `initMode` | {'str': 4110} |
| `kind` | {'str': 4110} |
| `memAvailableKb` | {'int': 4110} |
| `memTotalKb` | {'int': 4110} |
| `memoryTuning` | {'bool': 4110} |
| `otherPssKb` | {'int': 4110} |
| `processes` | {'int': 4110} |
| `pssFallbackProcesses` | {'int': 4110} |
| `pssShmemKb` | {'int': 4110} |
| `shmemKb` | {'int': 4110} |
| `systemdProcesses` | {'int': 4110} |
| `systemdPssKb` | {'int': 4110} |
| `tmpfsDevShmKb` | {'int': 4110} |
| `tmpfsOtherKb` | {'int': 4110} |
| `tmpfsRunKb` | {'int': 4110} |
| `tmpfsRunUserKb` | {'int': 4110} |
| `tmpfsTailnetKb` | {'int': 4110} |
| `tmpfsTotalUsedKb` | {'int': 4110} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4110} |
| `boundedLogPssKb` | {'int': 4110} |
| `boxNodeOtherPssKb` | {'int': 4110} |
| `boxSystemPssKb` | {'int': 4110} |
| `cookiePersistPssKb` | {'int': 4110} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4110} |
| `desktopOtherPssKb` | {'int': 4110} |
| `egressTunnelPssKb` | {'int': 4110} |
| `execDaemonPrimaryPssKb` | {'int': 4110} |
| `execDaemonWindowProcesses` | {'int': 4110} |
| `execDaemonWindowPssKb` | {'int': 4110} |
| `exitWatchPssKb` | {'int': 4110} |
| `kind` | {'str': 4110} |
| `memoryTuning` | {'bool': 4110} |
| `memoryWatchPssKb` | {'int': 4110} |
| `picomPssKb` | {'int': 4110} |
| `playwrightServerPssKb` | {'int': 4110} |
| `playwrightWorkerPssKb` | {'int': 4110} |
| `sandHostPssKb` | {'int': 4110} |
| `sessionSyncPssKb` | {'int': 4110} |
| `storeFusePssKb` | {'int': 4110} |
| `supervisorPssKb` | {'int': 4110} |
| `systemdJournaldPssKb` | {'int': 4110} |
| `systemdOtherPssKb` | {'int': 4110} |
| `trustAnchorsPssKb` | {'int': 4110} |
| `uaGovernorPssKb` | {'int': 4110} |
| `unrecognizedNodeProcesses` | {'int': 4110} |
| `unrecognizedNodePssKb` | {'int': 4110} |
| `unrecognizedOtherPssKb` | {'int': 4110} |
| `webBotAuthPssKb` | {'int': 4110} |
| `websockifyPssKb` | {'int': 4110} |
| `windowRouterPssKb` | {'int': 4110} |
| `x11vncPssKb` | {'int': 4110} |
| `xfcePanelPssKb` | {'int': 4110} |
| `xfwm4PssKb` | {'int': 4110} |
| `xvfbPssKb` | {'int': 4110} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4110 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
