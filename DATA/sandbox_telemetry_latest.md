# sandbox_telemetry_parse — 2027-01-02 17:03:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8048921 lines=11494
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5192 |
| `process_role_sample` | 5192 |
| `store_fuse_start` | 1096 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5192} |
| `chromeGpuPssKb` | {'int': 5192} |
| `chromeOtherPssKb` | {'int': 5192} |
| `chromeProcesses` | {'int': 5192} |
| `chromeProfiles` | {'int': 5192} |
| `chromeRendererMaxPssKb` | {'int': 5192} |
| `chromeRendererPssKb` | {'int': 5192} |
| `chromeRenderers` | {'int': 5192} |
| `chromeTabs` | {'int': 5192} |
| `chromeTabsProbedProfiles` | {'int': 5192} |
| `chromeUtilityPssKb` | {'int': 5192} |
| `desktopPssKb` | {'int': 5192} |
| `hostPssKb` | {'int': 5192} |
| `initMode` | {'str': 5192} |
| `kind` | {'str': 5192} |
| `memAvailableKb` | {'int': 5192} |
| `memTotalKb` | {'int': 5192} |
| `memoryTuning` | {'bool': 5192} |
| `otherPssKb` | {'int': 5192} |
| `processes` | {'int': 5192} |
| `pssFallbackProcesses` | {'int': 5192} |
| `pssShmemKb` | {'int': 5192} |
| `shmemKb` | {'int': 5192} |
| `systemdProcesses` | {'int': 5192} |
| `systemdPssKb` | {'int': 5192} |
| `tmpfsDevShmKb` | {'int': 5192} |
| `tmpfsOtherKb` | {'int': 5192} |
| `tmpfsRunKb` | {'int': 5192} |
| `tmpfsRunUserKb` | {'int': 5192} |
| `tmpfsTailnetKb` | {'int': 5192} |
| `tmpfsTotalUsedKb` | {'int': 5192} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5192} |
| `boundedLogPssKb` | {'int': 5192} |
| `boxNodeOtherPssKb` | {'int': 5192} |
| `boxSystemPssKb` | {'int': 5192} |
| `cookiePersistPssKb` | {'int': 5192} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5192} |
| `desktopOtherPssKb` | {'int': 5192} |
| `egressTunnelPssKb` | {'int': 5192} |
| `execDaemonPrimaryPssKb` | {'int': 5192} |
| `execDaemonWindowProcesses` | {'int': 5192} |
| `execDaemonWindowPssKb` | {'int': 5192} |
| `exitWatchPssKb` | {'int': 5192} |
| `kind` | {'str': 5192} |
| `memoryTuning` | {'bool': 5192} |
| `memoryWatchPssKb` | {'int': 5192} |
| `picomPssKb` | {'int': 5192} |
| `playwrightServerPssKb` | {'int': 5192} |
| `playwrightWorkerPssKb` | {'int': 5192} |
| `sandHostPssKb` | {'int': 5192} |
| `sessionSyncPssKb` | {'int': 5192} |
| `storeFusePssKb` | {'int': 5192} |
| `supervisorPssKb` | {'int': 5192} |
| `systemdJournaldPssKb` | {'int': 5192} |
| `systemdOtherPssKb` | {'int': 5192} |
| `trustAnchorsPssKb` | {'int': 5192} |
| `uaGovernorPssKb` | {'int': 5192} |
| `unrecognizedNodeProcesses` | {'int': 5192} |
| `unrecognizedNodePssKb` | {'int': 5192} |
| `unrecognizedOtherPssKb` | {'int': 5192} |
| `webBotAuthPssKb` | {'int': 5192} |
| `websockifyPssKb` | {'int': 5192} |
| `windowRouterPssKb` | {'int': 5192} |
| `x11vncPssKb` | {'int': 5192} |
| `xfcePanelPssKb` | {'int': 5192} |
| `xfwm4PssKb` | {'int': 5192} |
| `xvfbPssKb` | {'int': 5192} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1096} |
| `kind` | {'str': 1096} |
| `source` | {'str': 1096} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5192 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
