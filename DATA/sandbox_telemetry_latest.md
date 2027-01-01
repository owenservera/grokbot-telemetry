# sandbox_telemetry_parse — 2027-01-01 12:15:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6165602 lines=8810
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3977 |
| `process_role_sample` | 3977 |
| `store_fuse_start` | 844 |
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
| `chromeBrowserPssKb` | {'int': 3977} |
| `chromeGpuPssKb` | {'int': 3977} |
| `chromeOtherPssKb` | {'int': 3977} |
| `chromeProcesses` | {'int': 3977} |
| `chromeProfiles` | {'int': 3977} |
| `chromeRendererMaxPssKb` | {'int': 3977} |
| `chromeRendererPssKb` | {'int': 3977} |
| `chromeRenderers` | {'int': 3977} |
| `chromeTabs` | {'int': 3977} |
| `chromeTabsProbedProfiles` | {'int': 3977} |
| `chromeUtilityPssKb` | {'int': 3977} |
| `desktopPssKb` | {'int': 3977} |
| `hostPssKb` | {'int': 3977} |
| `initMode` | {'str': 3977} |
| `kind` | {'str': 3977} |
| `memAvailableKb` | {'int': 3977} |
| `memTotalKb` | {'int': 3977} |
| `memoryTuning` | {'bool': 3977} |
| `otherPssKb` | {'int': 3977} |
| `processes` | {'int': 3977} |
| `pssFallbackProcesses` | {'int': 3977} |
| `pssShmemKb` | {'int': 3977} |
| `shmemKb` | {'int': 3977} |
| `systemdProcesses` | {'int': 3977} |
| `systemdPssKb` | {'int': 3977} |
| `tmpfsDevShmKb` | {'int': 3977} |
| `tmpfsOtherKb` | {'int': 3977} |
| `tmpfsRunKb` | {'int': 3977} |
| `tmpfsRunUserKb` | {'int': 3977} |
| `tmpfsTailnetKb` | {'int': 3977} |
| `tmpfsTotalUsedKb` | {'int': 3977} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3977} |
| `boundedLogPssKb` | {'int': 3977} |
| `boxNodeOtherPssKb` | {'int': 3977} |
| `boxSystemPssKb` | {'int': 3977} |
| `cookiePersistPssKb` | {'int': 3977} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3977} |
| `desktopOtherPssKb` | {'int': 3977} |
| `egressTunnelPssKb` | {'int': 3977} |
| `execDaemonPrimaryPssKb` | {'int': 3977} |
| `execDaemonWindowProcesses` | {'int': 3977} |
| `execDaemonWindowPssKb` | {'int': 3977} |
| `exitWatchPssKb` | {'int': 3977} |
| `kind` | {'str': 3977} |
| `memoryTuning` | {'bool': 3977} |
| `memoryWatchPssKb` | {'int': 3977} |
| `picomPssKb` | {'int': 3977} |
| `playwrightServerPssKb` | {'int': 3977} |
| `playwrightWorkerPssKb` | {'int': 3977} |
| `sandHostPssKb` | {'int': 3977} |
| `sessionSyncPssKb` | {'int': 3977} |
| `storeFusePssKb` | {'int': 3977} |
| `supervisorPssKb` | {'int': 3977} |
| `systemdJournaldPssKb` | {'int': 3977} |
| `systemdOtherPssKb` | {'int': 3977} |
| `trustAnchorsPssKb` | {'int': 3977} |
| `uaGovernorPssKb` | {'int': 3977} |
| `unrecognizedNodeProcesses` | {'int': 3977} |
| `unrecognizedNodePssKb` | {'int': 3977} |
| `unrecognizedOtherPssKb` | {'int': 3977} |
| `webBotAuthPssKb` | {'int': 3977} |
| `websockifyPssKb` | {'int': 3977} |
| `windowRouterPssKb` | {'int': 3977} |
| `x11vncPssKb` | {'int': 3977} |
| `xfcePanelPssKb` | {'int': 3977} |
| `xfwm4PssKb` | {'int': 3977} |
| `xvfbPssKb` | {'int': 3977} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 844} |
| `kind` | {'str': 844} |
| `source` | {'str': 844} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3977 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
