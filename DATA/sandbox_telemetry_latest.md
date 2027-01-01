# sandbox_telemetry_parse — 2027-01-01 14:05:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6278921 lines=8974
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4050 |
| `process_role_sample` | 4050 |
| `store_fuse_start` | 862 |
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
| `chromeBrowserPssKb` | {'int': 4050} |
| `chromeGpuPssKb` | {'int': 4050} |
| `chromeOtherPssKb` | {'int': 4050} |
| `chromeProcesses` | {'int': 4050} |
| `chromeProfiles` | {'int': 4050} |
| `chromeRendererMaxPssKb` | {'int': 4050} |
| `chromeRendererPssKb` | {'int': 4050} |
| `chromeRenderers` | {'int': 4050} |
| `chromeTabs` | {'int': 4050} |
| `chromeTabsProbedProfiles` | {'int': 4050} |
| `chromeUtilityPssKb` | {'int': 4050} |
| `desktopPssKb` | {'int': 4050} |
| `hostPssKb` | {'int': 4050} |
| `initMode` | {'str': 4050} |
| `kind` | {'str': 4050} |
| `memAvailableKb` | {'int': 4050} |
| `memTotalKb` | {'int': 4050} |
| `memoryTuning` | {'bool': 4050} |
| `otherPssKb` | {'int': 4050} |
| `processes` | {'int': 4050} |
| `pssFallbackProcesses` | {'int': 4050} |
| `pssShmemKb` | {'int': 4050} |
| `shmemKb` | {'int': 4050} |
| `systemdProcesses` | {'int': 4050} |
| `systemdPssKb` | {'int': 4050} |
| `tmpfsDevShmKb` | {'int': 4050} |
| `tmpfsOtherKb` | {'int': 4050} |
| `tmpfsRunKb` | {'int': 4050} |
| `tmpfsRunUserKb` | {'int': 4050} |
| `tmpfsTailnetKb` | {'int': 4050} |
| `tmpfsTotalUsedKb` | {'int': 4050} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4050} |
| `boundedLogPssKb` | {'int': 4050} |
| `boxNodeOtherPssKb` | {'int': 4050} |
| `boxSystemPssKb` | {'int': 4050} |
| `cookiePersistPssKb` | {'int': 4050} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4050} |
| `desktopOtherPssKb` | {'int': 4050} |
| `egressTunnelPssKb` | {'int': 4050} |
| `execDaemonPrimaryPssKb` | {'int': 4050} |
| `execDaemonWindowProcesses` | {'int': 4050} |
| `execDaemonWindowPssKb` | {'int': 4050} |
| `exitWatchPssKb` | {'int': 4050} |
| `kind` | {'str': 4050} |
| `memoryTuning` | {'bool': 4050} |
| `memoryWatchPssKb` | {'int': 4050} |
| `picomPssKb` | {'int': 4050} |
| `playwrightServerPssKb` | {'int': 4050} |
| `playwrightWorkerPssKb` | {'int': 4050} |
| `sandHostPssKb` | {'int': 4050} |
| `sessionSyncPssKb` | {'int': 4050} |
| `storeFusePssKb` | {'int': 4050} |
| `supervisorPssKb` | {'int': 4050} |
| `systemdJournaldPssKb` | {'int': 4050} |
| `systemdOtherPssKb` | {'int': 4050} |
| `trustAnchorsPssKb` | {'int': 4050} |
| `uaGovernorPssKb` | {'int': 4050} |
| `unrecognizedNodeProcesses` | {'int': 4050} |
| `unrecognizedNodePssKb` | {'int': 4050} |
| `unrecognizedOtherPssKb` | {'int': 4050} |
| `webBotAuthPssKb` | {'int': 4050} |
| `websockifyPssKb` | {'int': 4050} |
| `windowRouterPssKb` | {'int': 4050} |
| `x11vncPssKb` | {'int': 4050} |
| `xfcePanelPssKb` | {'int': 4050} |
| `xfwm4PssKb` | {'int': 4050} |
| `xvfbPssKb` | {'int': 4050} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 862} |
| `kind` | {'str': 862} |
| `source` | {'str': 862} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4050 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
