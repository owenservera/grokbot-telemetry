# sandbox_telemetry_parse — 2027-01-01 09:21:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5983957 lines=8547
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3860 |
| `process_role_sample` | 3860 |
| `store_fuse_start` | 815 |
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
| `chromeBrowserPssKb` | {'int': 3860} |
| `chromeGpuPssKb` | {'int': 3860} |
| `chromeOtherPssKb` | {'int': 3860} |
| `chromeProcesses` | {'int': 3860} |
| `chromeProfiles` | {'int': 3860} |
| `chromeRendererMaxPssKb` | {'int': 3860} |
| `chromeRendererPssKb` | {'int': 3860} |
| `chromeRenderers` | {'int': 3860} |
| `chromeTabs` | {'int': 3860} |
| `chromeTabsProbedProfiles` | {'int': 3860} |
| `chromeUtilityPssKb` | {'int': 3860} |
| `desktopPssKb` | {'int': 3860} |
| `hostPssKb` | {'int': 3860} |
| `initMode` | {'str': 3860} |
| `kind` | {'str': 3860} |
| `memAvailableKb` | {'int': 3860} |
| `memTotalKb` | {'int': 3860} |
| `memoryTuning` | {'bool': 3860} |
| `otherPssKb` | {'int': 3860} |
| `processes` | {'int': 3860} |
| `pssFallbackProcesses` | {'int': 3860} |
| `pssShmemKb` | {'int': 3860} |
| `shmemKb` | {'int': 3860} |
| `systemdProcesses` | {'int': 3860} |
| `systemdPssKb` | {'int': 3860} |
| `tmpfsDevShmKb` | {'int': 3860} |
| `tmpfsOtherKb` | {'int': 3860} |
| `tmpfsRunKb` | {'int': 3860} |
| `tmpfsRunUserKb` | {'int': 3860} |
| `tmpfsTailnetKb` | {'int': 3860} |
| `tmpfsTotalUsedKb` | {'int': 3860} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3860} |
| `boundedLogPssKb` | {'int': 3860} |
| `boxNodeOtherPssKb` | {'int': 3860} |
| `boxSystemPssKb` | {'int': 3860} |
| `cookiePersistPssKb` | {'int': 3860} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3860} |
| `desktopOtherPssKb` | {'int': 3860} |
| `egressTunnelPssKb` | {'int': 3860} |
| `execDaemonPrimaryPssKb` | {'int': 3860} |
| `execDaemonWindowProcesses` | {'int': 3860} |
| `execDaemonWindowPssKb` | {'int': 3860} |
| `exitWatchPssKb` | {'int': 3860} |
| `kind` | {'str': 3860} |
| `memoryTuning` | {'bool': 3860} |
| `memoryWatchPssKb` | {'int': 3860} |
| `picomPssKb` | {'int': 3860} |
| `playwrightServerPssKb` | {'int': 3860} |
| `playwrightWorkerPssKb` | {'int': 3860} |
| `sandHostPssKb` | {'int': 3860} |
| `sessionSyncPssKb` | {'int': 3860} |
| `storeFusePssKb` | {'int': 3860} |
| `supervisorPssKb` | {'int': 3860} |
| `systemdJournaldPssKb` | {'int': 3860} |
| `systemdOtherPssKb` | {'int': 3860} |
| `trustAnchorsPssKb` | {'int': 3860} |
| `uaGovernorPssKb` | {'int': 3860} |
| `unrecognizedNodeProcesses` | {'int': 3860} |
| `unrecognizedNodePssKb` | {'int': 3860} |
| `unrecognizedOtherPssKb` | {'int': 3860} |
| `webBotAuthPssKb` | {'int': 3860} |
| `websockifyPssKb` | {'int': 3860} |
| `windowRouterPssKb` | {'int': 3860} |
| `x11vncPssKb` | {'int': 3860} |
| `xfcePanelPssKb` | {'int': 3860} |
| `xfwm4PssKb` | {'int': 3860} |
| `xvfbPssKb` | {'int': 3860} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 815} |
| `kind` | {'str': 815} |
| `source` | {'str': 815} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3860 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
