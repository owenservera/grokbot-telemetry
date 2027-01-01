# sandbox_telemetry_parse — 2027-01-01 07:15:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5854979 lines=8359
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3777 |
| `process_role_sample` | 3777 |
| `store_fuse_start` | 793 |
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
| `chromeBrowserPssKb` | {'int': 3777} |
| `chromeGpuPssKb` | {'int': 3777} |
| `chromeOtherPssKb` | {'int': 3777} |
| `chromeProcesses` | {'int': 3777} |
| `chromeProfiles` | {'int': 3777} |
| `chromeRendererMaxPssKb` | {'int': 3777} |
| `chromeRendererPssKb` | {'int': 3777} |
| `chromeRenderers` | {'int': 3777} |
| `chromeTabs` | {'int': 3777} |
| `chromeTabsProbedProfiles` | {'int': 3777} |
| `chromeUtilityPssKb` | {'int': 3777} |
| `desktopPssKb` | {'int': 3777} |
| `hostPssKb` | {'int': 3777} |
| `initMode` | {'str': 3777} |
| `kind` | {'str': 3777} |
| `memAvailableKb` | {'int': 3777} |
| `memTotalKb` | {'int': 3777} |
| `memoryTuning` | {'bool': 3777} |
| `otherPssKb` | {'int': 3777} |
| `processes` | {'int': 3777} |
| `pssFallbackProcesses` | {'int': 3777} |
| `pssShmemKb` | {'int': 3777} |
| `shmemKb` | {'int': 3777} |
| `systemdProcesses` | {'int': 3777} |
| `systemdPssKb` | {'int': 3777} |
| `tmpfsDevShmKb` | {'int': 3777} |
| `tmpfsOtherKb` | {'int': 3777} |
| `tmpfsRunKb` | {'int': 3777} |
| `tmpfsRunUserKb` | {'int': 3777} |
| `tmpfsTailnetKb` | {'int': 3777} |
| `tmpfsTotalUsedKb` | {'int': 3777} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3777} |
| `boundedLogPssKb` | {'int': 3777} |
| `boxNodeOtherPssKb` | {'int': 3777} |
| `boxSystemPssKb` | {'int': 3777} |
| `cookiePersistPssKb` | {'int': 3777} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3777} |
| `desktopOtherPssKb` | {'int': 3777} |
| `egressTunnelPssKb` | {'int': 3777} |
| `execDaemonPrimaryPssKb` | {'int': 3777} |
| `execDaemonWindowProcesses` | {'int': 3777} |
| `execDaemonWindowPssKb` | {'int': 3777} |
| `exitWatchPssKb` | {'int': 3777} |
| `kind` | {'str': 3777} |
| `memoryTuning` | {'bool': 3777} |
| `memoryWatchPssKb` | {'int': 3777} |
| `picomPssKb` | {'int': 3777} |
| `playwrightServerPssKb` | {'int': 3777} |
| `playwrightWorkerPssKb` | {'int': 3777} |
| `sandHostPssKb` | {'int': 3777} |
| `sessionSyncPssKb` | {'int': 3777} |
| `storeFusePssKb` | {'int': 3777} |
| `supervisorPssKb` | {'int': 3777} |
| `systemdJournaldPssKb` | {'int': 3777} |
| `systemdOtherPssKb` | {'int': 3777} |
| `trustAnchorsPssKb` | {'int': 3777} |
| `uaGovernorPssKb` | {'int': 3777} |
| `unrecognizedNodeProcesses` | {'int': 3777} |
| `unrecognizedNodePssKb` | {'int': 3777} |
| `unrecognizedOtherPssKb` | {'int': 3777} |
| `webBotAuthPssKb` | {'int': 3777} |
| `websockifyPssKb` | {'int': 3777} |
| `windowRouterPssKb` | {'int': 3777} |
| `x11vncPssKb` | {'int': 3777} |
| `xfcePanelPssKb` | {'int': 3777} |
| `xfwm4PssKb` | {'int': 3777} |
| `xvfbPssKb` | {'int': 3777} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 793} |
| `kind` | {'str': 793} |
| `source` | {'str': 793} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3777 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
