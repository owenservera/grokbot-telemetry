# sandbox_telemetry_parse — 2027-01-02 05:59:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7308235 lines=10443
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4714 |
| `process_role_sample` | 4714 |
| `store_fuse_start` | 1003 |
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
| `chromeBrowserPssKb` | {'int': 4714} |
| `chromeGpuPssKb` | {'int': 4714} |
| `chromeOtherPssKb` | {'int': 4714} |
| `chromeProcesses` | {'int': 4714} |
| `chromeProfiles` | {'int': 4714} |
| `chromeRendererMaxPssKb` | {'int': 4714} |
| `chromeRendererPssKb` | {'int': 4714} |
| `chromeRenderers` | {'int': 4714} |
| `chromeTabs` | {'int': 4714} |
| `chromeTabsProbedProfiles` | {'int': 4714} |
| `chromeUtilityPssKb` | {'int': 4714} |
| `desktopPssKb` | {'int': 4714} |
| `hostPssKb` | {'int': 4714} |
| `initMode` | {'str': 4714} |
| `kind` | {'str': 4714} |
| `memAvailableKb` | {'int': 4714} |
| `memTotalKb` | {'int': 4714} |
| `memoryTuning` | {'bool': 4714} |
| `otherPssKb` | {'int': 4714} |
| `processes` | {'int': 4714} |
| `pssFallbackProcesses` | {'int': 4714} |
| `pssShmemKb` | {'int': 4714} |
| `shmemKb` | {'int': 4714} |
| `systemdProcesses` | {'int': 4714} |
| `systemdPssKb` | {'int': 4714} |
| `tmpfsDevShmKb` | {'int': 4714} |
| `tmpfsOtherKb` | {'int': 4714} |
| `tmpfsRunKb` | {'int': 4714} |
| `tmpfsRunUserKb` | {'int': 4714} |
| `tmpfsTailnetKb` | {'int': 4714} |
| `tmpfsTotalUsedKb` | {'int': 4714} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4714} |
| `boundedLogPssKb` | {'int': 4714} |
| `boxNodeOtherPssKb` | {'int': 4714} |
| `boxSystemPssKb` | {'int': 4714} |
| `cookiePersistPssKb` | {'int': 4714} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4714} |
| `desktopOtherPssKb` | {'int': 4714} |
| `egressTunnelPssKb` | {'int': 4714} |
| `execDaemonPrimaryPssKb` | {'int': 4714} |
| `execDaemonWindowProcesses` | {'int': 4714} |
| `execDaemonWindowPssKb` | {'int': 4714} |
| `exitWatchPssKb` | {'int': 4714} |
| `kind` | {'str': 4714} |
| `memoryTuning` | {'bool': 4714} |
| `memoryWatchPssKb` | {'int': 4714} |
| `picomPssKb` | {'int': 4714} |
| `playwrightServerPssKb` | {'int': 4714} |
| `playwrightWorkerPssKb` | {'int': 4714} |
| `sandHostPssKb` | {'int': 4714} |
| `sessionSyncPssKb` | {'int': 4714} |
| `storeFusePssKb` | {'int': 4714} |
| `supervisorPssKb` | {'int': 4714} |
| `systemdJournaldPssKb` | {'int': 4714} |
| `systemdOtherPssKb` | {'int': 4714} |
| `trustAnchorsPssKb` | {'int': 4714} |
| `uaGovernorPssKb` | {'int': 4714} |
| `unrecognizedNodeProcesses` | {'int': 4714} |
| `unrecognizedNodePssKb` | {'int': 4714} |
| `unrecognizedOtherPssKb` | {'int': 4714} |
| `webBotAuthPssKb` | {'int': 4714} |
| `websockifyPssKb` | {'int': 4714} |
| `windowRouterPssKb` | {'int': 4714} |
| `x11vncPssKb` | {'int': 4714} |
| `xfcePanelPssKb` | {'int': 4714} |
| `xfwm4PssKb` | {'int': 4714} |
| `xvfbPssKb` | {'int': 4714} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1003} |
| `kind` | {'str': 1003} |
| `source` | {'str': 1003} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4714 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
