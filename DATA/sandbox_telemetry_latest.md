# sandbox_telemetry_parse — 2027-01-01 15:40:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6379542 lines=9116
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4115 |
| `process_role_sample` | 4115 |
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
| `chromeBrowserPssKb` | {'int': 4115} |
| `chromeGpuPssKb` | {'int': 4115} |
| `chromeOtherPssKb` | {'int': 4115} |
| `chromeProcesses` | {'int': 4115} |
| `chromeProfiles` | {'int': 4115} |
| `chromeRendererMaxPssKb` | {'int': 4115} |
| `chromeRendererPssKb` | {'int': 4115} |
| `chromeRenderers` | {'int': 4115} |
| `chromeTabs` | {'int': 4115} |
| `chromeTabsProbedProfiles` | {'int': 4115} |
| `chromeUtilityPssKb` | {'int': 4115} |
| `desktopPssKb` | {'int': 4115} |
| `hostPssKb` | {'int': 4115} |
| `initMode` | {'str': 4115} |
| `kind` | {'str': 4115} |
| `memAvailableKb` | {'int': 4115} |
| `memTotalKb` | {'int': 4115} |
| `memoryTuning` | {'bool': 4115} |
| `otherPssKb` | {'int': 4115} |
| `processes` | {'int': 4115} |
| `pssFallbackProcesses` | {'int': 4115} |
| `pssShmemKb` | {'int': 4115} |
| `shmemKb` | {'int': 4115} |
| `systemdProcesses` | {'int': 4115} |
| `systemdPssKb` | {'int': 4115} |
| `tmpfsDevShmKb` | {'int': 4115} |
| `tmpfsOtherKb` | {'int': 4115} |
| `tmpfsRunKb` | {'int': 4115} |
| `tmpfsRunUserKb` | {'int': 4115} |
| `tmpfsTailnetKb` | {'int': 4115} |
| `tmpfsTotalUsedKb` | {'int': 4115} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4115} |
| `boundedLogPssKb` | {'int': 4115} |
| `boxNodeOtherPssKb` | {'int': 4115} |
| `boxSystemPssKb` | {'int': 4115} |
| `cookiePersistPssKb` | {'int': 4115} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4115} |
| `desktopOtherPssKb` | {'int': 4115} |
| `egressTunnelPssKb` | {'int': 4115} |
| `execDaemonPrimaryPssKb` | {'int': 4115} |
| `execDaemonWindowProcesses` | {'int': 4115} |
| `execDaemonWindowPssKb` | {'int': 4115} |
| `exitWatchPssKb` | {'int': 4115} |
| `kind` | {'str': 4115} |
| `memoryTuning` | {'bool': 4115} |
| `memoryWatchPssKb` | {'int': 4115} |
| `picomPssKb` | {'int': 4115} |
| `playwrightServerPssKb` | {'int': 4115} |
| `playwrightWorkerPssKb` | {'int': 4115} |
| `sandHostPssKb` | {'int': 4115} |
| `sessionSyncPssKb` | {'int': 4115} |
| `storeFusePssKb` | {'int': 4115} |
| `supervisorPssKb` | {'int': 4115} |
| `systemdJournaldPssKb` | {'int': 4115} |
| `systemdOtherPssKb` | {'int': 4115} |
| `trustAnchorsPssKb` | {'int': 4115} |
| `uaGovernorPssKb` | {'int': 4115} |
| `unrecognizedNodeProcesses` | {'int': 4115} |
| `unrecognizedNodePssKb` | {'int': 4115} |
| `unrecognizedOtherPssKb` | {'int': 4115} |
| `webBotAuthPssKb` | {'int': 4115} |
| `websockifyPssKb` | {'int': 4115} |
| `windowRouterPssKb` | {'int': 4115} |
| `x11vncPssKb` | {'int': 4115} |
| `xfcePanelPssKb` | {'int': 4115} |
| `xfwm4PssKb` | {'int': 4115} |
| `xvfbPssKb` | {'int': 4115} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4115 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
