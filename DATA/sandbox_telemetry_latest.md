# sandbox_telemetry_parse — 2027-01-01 23:27:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6880491 lines=9834
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4438 |
| `process_role_sample` | 4438 |
| `store_fuse_start` | 946 |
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
| `chromeBrowserPssKb` | {'int': 4438} |
| `chromeGpuPssKb` | {'int': 4438} |
| `chromeOtherPssKb` | {'int': 4438} |
| `chromeProcesses` | {'int': 4438} |
| `chromeProfiles` | {'int': 4438} |
| `chromeRendererMaxPssKb` | {'int': 4438} |
| `chromeRendererPssKb` | {'int': 4438} |
| `chromeRenderers` | {'int': 4438} |
| `chromeTabs` | {'int': 4438} |
| `chromeTabsProbedProfiles` | {'int': 4438} |
| `chromeUtilityPssKb` | {'int': 4438} |
| `desktopPssKb` | {'int': 4438} |
| `hostPssKb` | {'int': 4438} |
| `initMode` | {'str': 4438} |
| `kind` | {'str': 4438} |
| `memAvailableKb` | {'int': 4438} |
| `memTotalKb` | {'int': 4438} |
| `memoryTuning` | {'bool': 4438} |
| `otherPssKb` | {'int': 4438} |
| `processes` | {'int': 4438} |
| `pssFallbackProcesses` | {'int': 4438} |
| `pssShmemKb` | {'int': 4438} |
| `shmemKb` | {'int': 4438} |
| `systemdProcesses` | {'int': 4438} |
| `systemdPssKb` | {'int': 4438} |
| `tmpfsDevShmKb` | {'int': 4438} |
| `tmpfsOtherKb` | {'int': 4438} |
| `tmpfsRunKb` | {'int': 4438} |
| `tmpfsRunUserKb` | {'int': 4438} |
| `tmpfsTailnetKb` | {'int': 4438} |
| `tmpfsTotalUsedKb` | {'int': 4438} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4438} |
| `boundedLogPssKb` | {'int': 4438} |
| `boxNodeOtherPssKb` | {'int': 4438} |
| `boxSystemPssKb` | {'int': 4438} |
| `cookiePersistPssKb` | {'int': 4438} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4438} |
| `desktopOtherPssKb` | {'int': 4438} |
| `egressTunnelPssKb` | {'int': 4438} |
| `execDaemonPrimaryPssKb` | {'int': 4438} |
| `execDaemonWindowProcesses` | {'int': 4438} |
| `execDaemonWindowPssKb` | {'int': 4438} |
| `exitWatchPssKb` | {'int': 4438} |
| `kind` | {'str': 4438} |
| `memoryTuning` | {'bool': 4438} |
| `memoryWatchPssKb` | {'int': 4438} |
| `picomPssKb` | {'int': 4438} |
| `playwrightServerPssKb` | {'int': 4438} |
| `playwrightWorkerPssKb` | {'int': 4438} |
| `sandHostPssKb` | {'int': 4438} |
| `sessionSyncPssKb` | {'int': 4438} |
| `storeFusePssKb` | {'int': 4438} |
| `supervisorPssKb` | {'int': 4438} |
| `systemdJournaldPssKb` | {'int': 4438} |
| `systemdOtherPssKb` | {'int': 4438} |
| `trustAnchorsPssKb` | {'int': 4438} |
| `uaGovernorPssKb` | {'int': 4438} |
| `unrecognizedNodeProcesses` | {'int': 4438} |
| `unrecognizedNodePssKb` | {'int': 4438} |
| `unrecognizedOtherPssKb` | {'int': 4438} |
| `webBotAuthPssKb` | {'int': 4438} |
| `websockifyPssKb` | {'int': 4438} |
| `windowRouterPssKb` | {'int': 4438} |
| `x11vncPssKb` | {'int': 4438} |
| `xfcePanelPssKb` | {'int': 4438} |
| `xfwm4PssKb` | {'int': 4438} |
| `xvfbPssKb` | {'int': 4438} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 946} |
| `kind` | {'str': 946} |
| `source` | {'str': 946} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4438 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
