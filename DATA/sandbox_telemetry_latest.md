# sandbox_telemetry_parse — 2027-01-01 11:04:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6098598 lines=8710
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3934 |
| `process_role_sample` | 3934 |
| `store_fuse_start` | 830 |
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
| `chromeBrowserPssKb` | {'int': 3934} |
| `chromeGpuPssKb` | {'int': 3934} |
| `chromeOtherPssKb` | {'int': 3934} |
| `chromeProcesses` | {'int': 3934} |
| `chromeProfiles` | {'int': 3934} |
| `chromeRendererMaxPssKb` | {'int': 3934} |
| `chromeRendererPssKb` | {'int': 3934} |
| `chromeRenderers` | {'int': 3934} |
| `chromeTabs` | {'int': 3934} |
| `chromeTabsProbedProfiles` | {'int': 3934} |
| `chromeUtilityPssKb` | {'int': 3934} |
| `desktopPssKb` | {'int': 3934} |
| `hostPssKb` | {'int': 3934} |
| `initMode` | {'str': 3934} |
| `kind` | {'str': 3934} |
| `memAvailableKb` | {'int': 3934} |
| `memTotalKb` | {'int': 3934} |
| `memoryTuning` | {'bool': 3934} |
| `otherPssKb` | {'int': 3934} |
| `processes` | {'int': 3934} |
| `pssFallbackProcesses` | {'int': 3934} |
| `pssShmemKb` | {'int': 3934} |
| `shmemKb` | {'int': 3934} |
| `systemdProcesses` | {'int': 3934} |
| `systemdPssKb` | {'int': 3934} |
| `tmpfsDevShmKb` | {'int': 3934} |
| `tmpfsOtherKb` | {'int': 3934} |
| `tmpfsRunKb` | {'int': 3934} |
| `tmpfsRunUserKb` | {'int': 3934} |
| `tmpfsTailnetKb` | {'int': 3934} |
| `tmpfsTotalUsedKb` | {'int': 3934} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3934} |
| `boundedLogPssKb` | {'int': 3934} |
| `boxNodeOtherPssKb` | {'int': 3934} |
| `boxSystemPssKb` | {'int': 3934} |
| `cookiePersistPssKb` | {'int': 3934} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3934} |
| `desktopOtherPssKb` | {'int': 3934} |
| `egressTunnelPssKb` | {'int': 3934} |
| `execDaemonPrimaryPssKb` | {'int': 3934} |
| `execDaemonWindowProcesses` | {'int': 3934} |
| `execDaemonWindowPssKb` | {'int': 3934} |
| `exitWatchPssKb` | {'int': 3934} |
| `kind` | {'str': 3934} |
| `memoryTuning` | {'bool': 3934} |
| `memoryWatchPssKb` | {'int': 3934} |
| `picomPssKb` | {'int': 3934} |
| `playwrightServerPssKb` | {'int': 3934} |
| `playwrightWorkerPssKb` | {'int': 3934} |
| `sandHostPssKb` | {'int': 3934} |
| `sessionSyncPssKb` | {'int': 3934} |
| `storeFusePssKb` | {'int': 3934} |
| `supervisorPssKb` | {'int': 3934} |
| `systemdJournaldPssKb` | {'int': 3934} |
| `systemdOtherPssKb` | {'int': 3934} |
| `trustAnchorsPssKb` | {'int': 3934} |
| `uaGovernorPssKb` | {'int': 3934} |
| `unrecognizedNodeProcesses` | {'int': 3934} |
| `unrecognizedNodePssKb` | {'int': 3934} |
| `unrecognizedOtherPssKb` | {'int': 3934} |
| `webBotAuthPssKb` | {'int': 3934} |
| `websockifyPssKb` | {'int': 3934} |
| `windowRouterPssKb` | {'int': 3934} |
| `x11vncPssKb` | {'int': 3934} |
| `xfcePanelPssKb` | {'int': 3934} |
| `xfwm4PssKb` | {'int': 3934} |
| `xvfbPssKb` | {'int': 3934} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 830} |
| `kind` | {'str': 830} |
| `source` | {'str': 830} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3934 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
