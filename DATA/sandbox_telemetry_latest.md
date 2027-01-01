# sandbox_telemetry_parse — 2027-01-01 05:59:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5762018 lines=8227
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3717 |
| `process_role_sample` | 3717 |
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
| `chromeBrowserPssKb` | {'int': 3717} |
| `chromeGpuPssKb` | {'int': 3717} |
| `chromeOtherPssKb` | {'int': 3717} |
| `chromeProcesses` | {'int': 3717} |
| `chromeProfiles` | {'int': 3717} |
| `chromeRendererMaxPssKb` | {'int': 3717} |
| `chromeRendererPssKb` | {'int': 3717} |
| `chromeRenderers` | {'int': 3717} |
| `chromeTabs` | {'int': 3717} |
| `chromeTabsProbedProfiles` | {'int': 3717} |
| `chromeUtilityPssKb` | {'int': 3717} |
| `desktopPssKb` | {'int': 3717} |
| `hostPssKb` | {'int': 3717} |
| `initMode` | {'str': 3717} |
| `kind` | {'str': 3717} |
| `memAvailableKb` | {'int': 3717} |
| `memTotalKb` | {'int': 3717} |
| `memoryTuning` | {'bool': 3717} |
| `otherPssKb` | {'int': 3717} |
| `processes` | {'int': 3717} |
| `pssFallbackProcesses` | {'int': 3717} |
| `pssShmemKb` | {'int': 3717} |
| `shmemKb` | {'int': 3717} |
| `systemdProcesses` | {'int': 3717} |
| `systemdPssKb` | {'int': 3717} |
| `tmpfsDevShmKb` | {'int': 3717} |
| `tmpfsOtherKb` | {'int': 3717} |
| `tmpfsRunKb` | {'int': 3717} |
| `tmpfsRunUserKb` | {'int': 3717} |
| `tmpfsTailnetKb` | {'int': 3717} |
| `tmpfsTotalUsedKb` | {'int': 3717} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3717} |
| `boundedLogPssKb` | {'int': 3717} |
| `boxNodeOtherPssKb` | {'int': 3717} |
| `boxSystemPssKb` | {'int': 3717} |
| `cookiePersistPssKb` | {'int': 3717} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3717} |
| `desktopOtherPssKb` | {'int': 3717} |
| `egressTunnelPssKb` | {'int': 3717} |
| `execDaemonPrimaryPssKb` | {'int': 3717} |
| `execDaemonWindowProcesses` | {'int': 3717} |
| `execDaemonWindowPssKb` | {'int': 3717} |
| `exitWatchPssKb` | {'int': 3717} |
| `kind` | {'str': 3717} |
| `memoryTuning` | {'bool': 3717} |
| `memoryWatchPssKb` | {'int': 3717} |
| `picomPssKb` | {'int': 3717} |
| `playwrightServerPssKb` | {'int': 3717} |
| `playwrightWorkerPssKb` | {'int': 3717} |
| `sandHostPssKb` | {'int': 3717} |
| `sessionSyncPssKb` | {'int': 3717} |
| `storeFusePssKb` | {'int': 3717} |
| `supervisorPssKb` | {'int': 3717} |
| `systemdJournaldPssKb` | {'int': 3717} |
| `systemdOtherPssKb` | {'int': 3717} |
| `trustAnchorsPssKb` | {'int': 3717} |
| `uaGovernorPssKb` | {'int': 3717} |
| `unrecognizedNodeProcesses` | {'int': 3717} |
| `unrecognizedNodePssKb` | {'int': 3717} |
| `unrecognizedOtherPssKb` | {'int': 3717} |
| `webBotAuthPssKb` | {'int': 3717} |
| `websockifyPssKb` | {'int': 3717} |
| `windowRouterPssKb` | {'int': 3717} |
| `x11vncPssKb` | {'int': 3717} |
| `xfcePanelPssKb` | {'int': 3717} |
| `xfwm4PssKb` | {'int': 3717} |
| `xvfbPssKb` | {'int': 3717} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 781} |
| `kind` | {'str': 781} |
| `source` | {'str': 781} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3717 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
