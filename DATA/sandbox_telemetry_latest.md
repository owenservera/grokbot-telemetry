# sandbox_telemetry_parse — 2027-01-01 13:40:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6252558 lines=8936
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4033 |
| `process_role_sample` | 4033 |
| `store_fuse_start` | 858 |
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
| `chromeBrowserPssKb` | {'int': 4033} |
| `chromeGpuPssKb` | {'int': 4033} |
| `chromeOtherPssKb` | {'int': 4033} |
| `chromeProcesses` | {'int': 4033} |
| `chromeProfiles` | {'int': 4033} |
| `chromeRendererMaxPssKb` | {'int': 4033} |
| `chromeRendererPssKb` | {'int': 4033} |
| `chromeRenderers` | {'int': 4033} |
| `chromeTabs` | {'int': 4033} |
| `chromeTabsProbedProfiles` | {'int': 4033} |
| `chromeUtilityPssKb` | {'int': 4033} |
| `desktopPssKb` | {'int': 4033} |
| `hostPssKb` | {'int': 4033} |
| `initMode` | {'str': 4033} |
| `kind` | {'str': 4033} |
| `memAvailableKb` | {'int': 4033} |
| `memTotalKb` | {'int': 4033} |
| `memoryTuning` | {'bool': 4033} |
| `otherPssKb` | {'int': 4033} |
| `processes` | {'int': 4033} |
| `pssFallbackProcesses` | {'int': 4033} |
| `pssShmemKb` | {'int': 4033} |
| `shmemKb` | {'int': 4033} |
| `systemdProcesses` | {'int': 4033} |
| `systemdPssKb` | {'int': 4033} |
| `tmpfsDevShmKb` | {'int': 4033} |
| `tmpfsOtherKb` | {'int': 4033} |
| `tmpfsRunKb` | {'int': 4033} |
| `tmpfsRunUserKb` | {'int': 4033} |
| `tmpfsTailnetKb` | {'int': 4033} |
| `tmpfsTotalUsedKb` | {'int': 4033} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4033} |
| `boundedLogPssKb` | {'int': 4033} |
| `boxNodeOtherPssKb` | {'int': 4033} |
| `boxSystemPssKb` | {'int': 4033} |
| `cookiePersistPssKb` | {'int': 4033} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4033} |
| `desktopOtherPssKb` | {'int': 4033} |
| `egressTunnelPssKb` | {'int': 4033} |
| `execDaemonPrimaryPssKb` | {'int': 4033} |
| `execDaemonWindowProcesses` | {'int': 4033} |
| `execDaemonWindowPssKb` | {'int': 4033} |
| `exitWatchPssKb` | {'int': 4033} |
| `kind` | {'str': 4033} |
| `memoryTuning` | {'bool': 4033} |
| `memoryWatchPssKb` | {'int': 4033} |
| `picomPssKb` | {'int': 4033} |
| `playwrightServerPssKb` | {'int': 4033} |
| `playwrightWorkerPssKb` | {'int': 4033} |
| `sandHostPssKb` | {'int': 4033} |
| `sessionSyncPssKb` | {'int': 4033} |
| `storeFusePssKb` | {'int': 4033} |
| `supervisorPssKb` | {'int': 4033} |
| `systemdJournaldPssKb` | {'int': 4033} |
| `systemdOtherPssKb` | {'int': 4033} |
| `trustAnchorsPssKb` | {'int': 4033} |
| `uaGovernorPssKb` | {'int': 4033} |
| `unrecognizedNodeProcesses` | {'int': 4033} |
| `unrecognizedNodePssKb` | {'int': 4033} |
| `unrecognizedOtherPssKb` | {'int': 4033} |
| `webBotAuthPssKb` | {'int': 4033} |
| `websockifyPssKb` | {'int': 4033} |
| `windowRouterPssKb` | {'int': 4033} |
| `x11vncPssKb` | {'int': 4033} |
| `xfcePanelPssKb` | {'int': 4033} |
| `xfwm4PssKb` | {'int': 4033} |
| `xvfbPssKb` | {'int': 4033} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 858} |
| `kind` | {'str': 858} |
| `source` | {'str': 858} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4033 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
