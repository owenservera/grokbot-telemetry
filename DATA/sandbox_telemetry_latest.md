# sandbox_telemetry_parse — 2027-01-01 05:44:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5748146 lines=8208
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3708 |
| `process_role_sample` | 3708 |
| `store_fuse_start` | 780 |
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
| `chromeBrowserPssKb` | {'int': 3708} |
| `chromeGpuPssKb` | {'int': 3708} |
| `chromeOtherPssKb` | {'int': 3708} |
| `chromeProcesses` | {'int': 3708} |
| `chromeProfiles` | {'int': 3708} |
| `chromeRendererMaxPssKb` | {'int': 3708} |
| `chromeRendererPssKb` | {'int': 3708} |
| `chromeRenderers` | {'int': 3708} |
| `chromeTabs` | {'int': 3708} |
| `chromeTabsProbedProfiles` | {'int': 3708} |
| `chromeUtilityPssKb` | {'int': 3708} |
| `desktopPssKb` | {'int': 3708} |
| `hostPssKb` | {'int': 3708} |
| `initMode` | {'str': 3708} |
| `kind` | {'str': 3708} |
| `memAvailableKb` | {'int': 3708} |
| `memTotalKb` | {'int': 3708} |
| `memoryTuning` | {'bool': 3708} |
| `otherPssKb` | {'int': 3708} |
| `processes` | {'int': 3708} |
| `pssFallbackProcesses` | {'int': 3708} |
| `pssShmemKb` | {'int': 3708} |
| `shmemKb` | {'int': 3708} |
| `systemdProcesses` | {'int': 3708} |
| `systemdPssKb` | {'int': 3708} |
| `tmpfsDevShmKb` | {'int': 3708} |
| `tmpfsOtherKb` | {'int': 3708} |
| `tmpfsRunKb` | {'int': 3708} |
| `tmpfsRunUserKb` | {'int': 3708} |
| `tmpfsTailnetKb` | {'int': 3708} |
| `tmpfsTotalUsedKb` | {'int': 3708} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3708} |
| `boundedLogPssKb` | {'int': 3708} |
| `boxNodeOtherPssKb` | {'int': 3708} |
| `boxSystemPssKb` | {'int': 3708} |
| `cookiePersistPssKb` | {'int': 3708} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3708} |
| `desktopOtherPssKb` | {'int': 3708} |
| `egressTunnelPssKb` | {'int': 3708} |
| `execDaemonPrimaryPssKb` | {'int': 3708} |
| `execDaemonWindowProcesses` | {'int': 3708} |
| `execDaemonWindowPssKb` | {'int': 3708} |
| `exitWatchPssKb` | {'int': 3708} |
| `kind` | {'str': 3708} |
| `memoryTuning` | {'bool': 3708} |
| `memoryWatchPssKb` | {'int': 3708} |
| `picomPssKb` | {'int': 3708} |
| `playwrightServerPssKb` | {'int': 3708} |
| `playwrightWorkerPssKb` | {'int': 3708} |
| `sandHostPssKb` | {'int': 3708} |
| `sessionSyncPssKb` | {'int': 3708} |
| `storeFusePssKb` | {'int': 3708} |
| `supervisorPssKb` | {'int': 3708} |
| `systemdJournaldPssKb` | {'int': 3708} |
| `systemdOtherPssKb` | {'int': 3708} |
| `trustAnchorsPssKb` | {'int': 3708} |
| `uaGovernorPssKb` | {'int': 3708} |
| `unrecognizedNodeProcesses` | {'int': 3708} |
| `unrecognizedNodePssKb` | {'int': 3708} |
| `unrecognizedOtherPssKb` | {'int': 3708} |
| `webBotAuthPssKb` | {'int': 3708} |
| `websockifyPssKb` | {'int': 3708} |
| `windowRouterPssKb` | {'int': 3708} |
| `x11vncPssKb` | {'int': 3708} |
| `xfcePanelPssKb` | {'int': 3708} |
| `xfwm4PssKb` | {'int': 3708} |
| `xvfbPssKb` | {'int': 3708} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 780} |
| `kind` | {'str': 780} |
| `source` | {'str': 780} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3708 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
