# sandbox_telemetry_parse — 2027-01-02 09:39:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7551447 lines=10788
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4871 |
| `process_role_sample` | 4871 |
| `store_fuse_start` | 1034 |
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
| `chromeBrowserPssKb` | {'int': 4871} |
| `chromeGpuPssKb` | {'int': 4871} |
| `chromeOtherPssKb` | {'int': 4871} |
| `chromeProcesses` | {'int': 4871} |
| `chromeProfiles` | {'int': 4871} |
| `chromeRendererMaxPssKb` | {'int': 4871} |
| `chromeRendererPssKb` | {'int': 4871} |
| `chromeRenderers` | {'int': 4871} |
| `chromeTabs` | {'int': 4871} |
| `chromeTabsProbedProfiles` | {'int': 4871} |
| `chromeUtilityPssKb` | {'int': 4871} |
| `desktopPssKb` | {'int': 4871} |
| `hostPssKb` | {'int': 4871} |
| `initMode` | {'str': 4871} |
| `kind` | {'str': 4871} |
| `memAvailableKb` | {'int': 4871} |
| `memTotalKb` | {'int': 4871} |
| `memoryTuning` | {'bool': 4871} |
| `otherPssKb` | {'int': 4871} |
| `processes` | {'int': 4871} |
| `pssFallbackProcesses` | {'int': 4871} |
| `pssShmemKb` | {'int': 4871} |
| `shmemKb` | {'int': 4871} |
| `systemdProcesses` | {'int': 4871} |
| `systemdPssKb` | {'int': 4871} |
| `tmpfsDevShmKb` | {'int': 4871} |
| `tmpfsOtherKb` | {'int': 4871} |
| `tmpfsRunKb` | {'int': 4871} |
| `tmpfsRunUserKb` | {'int': 4871} |
| `tmpfsTailnetKb` | {'int': 4871} |
| `tmpfsTotalUsedKb` | {'int': 4871} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4871} |
| `boundedLogPssKb` | {'int': 4871} |
| `boxNodeOtherPssKb` | {'int': 4871} |
| `boxSystemPssKb` | {'int': 4871} |
| `cookiePersistPssKb` | {'int': 4871} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4871} |
| `desktopOtherPssKb` | {'int': 4871} |
| `egressTunnelPssKb` | {'int': 4871} |
| `execDaemonPrimaryPssKb` | {'int': 4871} |
| `execDaemonWindowProcesses` | {'int': 4871} |
| `execDaemonWindowPssKb` | {'int': 4871} |
| `exitWatchPssKb` | {'int': 4871} |
| `kind` | {'str': 4871} |
| `memoryTuning` | {'bool': 4871} |
| `memoryWatchPssKb` | {'int': 4871} |
| `picomPssKb` | {'int': 4871} |
| `playwrightServerPssKb` | {'int': 4871} |
| `playwrightWorkerPssKb` | {'int': 4871} |
| `sandHostPssKb` | {'int': 4871} |
| `sessionSyncPssKb` | {'int': 4871} |
| `storeFusePssKb` | {'int': 4871} |
| `supervisorPssKb` | {'int': 4871} |
| `systemdJournaldPssKb` | {'int': 4871} |
| `systemdOtherPssKb` | {'int': 4871} |
| `trustAnchorsPssKb` | {'int': 4871} |
| `uaGovernorPssKb` | {'int': 4871} |
| `unrecognizedNodeProcesses` | {'int': 4871} |
| `unrecognizedNodePssKb` | {'int': 4871} |
| `unrecognizedOtherPssKb` | {'int': 4871} |
| `webBotAuthPssKb` | {'int': 4871} |
| `websockifyPssKb` | {'int': 4871} |
| `windowRouterPssKb` | {'int': 4871} |
| `x11vncPssKb` | {'int': 4871} |
| `xfcePanelPssKb` | {'int': 4871} |
| `xfwm4PssKb` | {'int': 4871} |
| `xvfbPssKb` | {'int': 4871} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1034} |
| `kind` | {'str': 1034} |
| `source` | {'str': 1034} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4871 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
