# sandbox_telemetry_parse — 2027-01-01 02:21:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5529026 lines=7889
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3567 |
| `process_role_sample` | 3567 |
| `store_fuse_start` | 743 |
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
| `chromeBrowserPssKb` | {'int': 3567} |
| `chromeGpuPssKb` | {'int': 3567} |
| `chromeOtherPssKb` | {'int': 3567} |
| `chromeProcesses` | {'int': 3567} |
| `chromeProfiles` | {'int': 3567} |
| `chromeRendererMaxPssKb` | {'int': 3567} |
| `chromeRendererPssKb` | {'int': 3567} |
| `chromeRenderers` | {'int': 3567} |
| `chromeTabs` | {'int': 3567} |
| `chromeTabsProbedProfiles` | {'int': 3567} |
| `chromeUtilityPssKb` | {'int': 3567} |
| `desktopPssKb` | {'int': 3567} |
| `hostPssKb` | {'int': 3567} |
| `initMode` | {'str': 3567} |
| `kind` | {'str': 3567} |
| `memAvailableKb` | {'int': 3567} |
| `memTotalKb` | {'int': 3567} |
| `memoryTuning` | {'bool': 3567} |
| `otherPssKb` | {'int': 3567} |
| `processes` | {'int': 3567} |
| `pssFallbackProcesses` | {'int': 3567} |
| `pssShmemKb` | {'int': 3567} |
| `shmemKb` | {'int': 3567} |
| `systemdProcesses` | {'int': 3567} |
| `systemdPssKb` | {'int': 3567} |
| `tmpfsDevShmKb` | {'int': 3567} |
| `tmpfsOtherKb` | {'int': 3567} |
| `tmpfsRunKb` | {'int': 3567} |
| `tmpfsRunUserKb` | {'int': 3567} |
| `tmpfsTailnetKb` | {'int': 3567} |
| `tmpfsTotalUsedKb` | {'int': 3567} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3567} |
| `boundedLogPssKb` | {'int': 3567} |
| `boxNodeOtherPssKb` | {'int': 3567} |
| `boxSystemPssKb` | {'int': 3567} |
| `cookiePersistPssKb` | {'int': 3567} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3567} |
| `desktopOtherPssKb` | {'int': 3567} |
| `egressTunnelPssKb` | {'int': 3567} |
| `execDaemonPrimaryPssKb` | {'int': 3567} |
| `execDaemonWindowProcesses` | {'int': 3567} |
| `execDaemonWindowPssKb` | {'int': 3567} |
| `exitWatchPssKb` | {'int': 3567} |
| `kind` | {'str': 3567} |
| `memoryTuning` | {'bool': 3567} |
| `memoryWatchPssKb` | {'int': 3567} |
| `picomPssKb` | {'int': 3567} |
| `playwrightServerPssKb` | {'int': 3567} |
| `playwrightWorkerPssKb` | {'int': 3567} |
| `sandHostPssKb` | {'int': 3567} |
| `sessionSyncPssKb` | {'int': 3567} |
| `storeFusePssKb` | {'int': 3567} |
| `supervisorPssKb` | {'int': 3567} |
| `systemdJournaldPssKb` | {'int': 3567} |
| `systemdOtherPssKb` | {'int': 3567} |
| `trustAnchorsPssKb` | {'int': 3567} |
| `uaGovernorPssKb` | {'int': 3567} |
| `unrecognizedNodeProcesses` | {'int': 3567} |
| `unrecognizedNodePssKb` | {'int': 3567} |
| `unrecognizedOtherPssKb` | {'int': 3567} |
| `webBotAuthPssKb` | {'int': 3567} |
| `websockifyPssKb` | {'int': 3567} |
| `windowRouterPssKb` | {'int': 3567} |
| `x11vncPssKb` | {'int': 3567} |
| `xfcePanelPssKb` | {'int': 3567} |
| `xfwm4PssKb` | {'int': 3567} |
| `xvfbPssKb` | {'int': 3567} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 743} |
| `kind` | {'str': 743} |
| `source` | {'str': 743} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3567 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
