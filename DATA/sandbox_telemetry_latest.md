# sandbox_telemetry_parse — 2027-01-01 10:47:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6081429 lines=8684
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3923 |
| `process_role_sample` | 3923 |
| `store_fuse_start` | 826 |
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
| `chromeBrowserPssKb` | {'int': 3923} |
| `chromeGpuPssKb` | {'int': 3923} |
| `chromeOtherPssKb` | {'int': 3923} |
| `chromeProcesses` | {'int': 3923} |
| `chromeProfiles` | {'int': 3923} |
| `chromeRendererMaxPssKb` | {'int': 3923} |
| `chromeRendererPssKb` | {'int': 3923} |
| `chromeRenderers` | {'int': 3923} |
| `chromeTabs` | {'int': 3923} |
| `chromeTabsProbedProfiles` | {'int': 3923} |
| `chromeUtilityPssKb` | {'int': 3923} |
| `desktopPssKb` | {'int': 3923} |
| `hostPssKb` | {'int': 3923} |
| `initMode` | {'str': 3923} |
| `kind` | {'str': 3923} |
| `memAvailableKb` | {'int': 3923} |
| `memTotalKb` | {'int': 3923} |
| `memoryTuning` | {'bool': 3923} |
| `otherPssKb` | {'int': 3923} |
| `processes` | {'int': 3923} |
| `pssFallbackProcesses` | {'int': 3923} |
| `pssShmemKb` | {'int': 3923} |
| `shmemKb` | {'int': 3923} |
| `systemdProcesses` | {'int': 3923} |
| `systemdPssKb` | {'int': 3923} |
| `tmpfsDevShmKb` | {'int': 3923} |
| `tmpfsOtherKb` | {'int': 3923} |
| `tmpfsRunKb` | {'int': 3923} |
| `tmpfsRunUserKb` | {'int': 3923} |
| `tmpfsTailnetKb` | {'int': 3923} |
| `tmpfsTotalUsedKb` | {'int': 3923} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3923} |
| `boundedLogPssKb` | {'int': 3923} |
| `boxNodeOtherPssKb` | {'int': 3923} |
| `boxSystemPssKb` | {'int': 3923} |
| `cookiePersistPssKb` | {'int': 3923} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3923} |
| `desktopOtherPssKb` | {'int': 3923} |
| `egressTunnelPssKb` | {'int': 3923} |
| `execDaemonPrimaryPssKb` | {'int': 3923} |
| `execDaemonWindowProcesses` | {'int': 3923} |
| `execDaemonWindowPssKb` | {'int': 3923} |
| `exitWatchPssKb` | {'int': 3923} |
| `kind` | {'str': 3923} |
| `memoryTuning` | {'bool': 3923} |
| `memoryWatchPssKb` | {'int': 3923} |
| `picomPssKb` | {'int': 3923} |
| `playwrightServerPssKb` | {'int': 3923} |
| `playwrightWorkerPssKb` | {'int': 3923} |
| `sandHostPssKb` | {'int': 3923} |
| `sessionSyncPssKb` | {'int': 3923} |
| `storeFusePssKb` | {'int': 3923} |
| `supervisorPssKb` | {'int': 3923} |
| `systemdJournaldPssKb` | {'int': 3923} |
| `systemdOtherPssKb` | {'int': 3923} |
| `trustAnchorsPssKb` | {'int': 3923} |
| `uaGovernorPssKb` | {'int': 3923} |
| `unrecognizedNodeProcesses` | {'int': 3923} |
| `unrecognizedNodePssKb` | {'int': 3923} |
| `unrecognizedOtherPssKb` | {'int': 3923} |
| `webBotAuthPssKb` | {'int': 3923} |
| `websockifyPssKb` | {'int': 3923} |
| `windowRouterPssKb` | {'int': 3923} |
| `x11vncPssKb` | {'int': 3923} |
| `xfcePanelPssKb` | {'int': 3923} |
| `xfwm4PssKb` | {'int': 3923} |
| `xvfbPssKb` | {'int': 3923} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 826} |
| `kind` | {'str': 826} |
| `source` | {'str': 826} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3923 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
