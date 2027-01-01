# sandbox_telemetry_parse — 2027-01-01 07:09:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5847224 lines=8348
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3772 |
| `process_role_sample` | 3772 |
| `store_fuse_start` | 792 |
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
| `chromeBrowserPssKb` | {'int': 3772} |
| `chromeGpuPssKb` | {'int': 3772} |
| `chromeOtherPssKb` | {'int': 3772} |
| `chromeProcesses` | {'int': 3772} |
| `chromeProfiles` | {'int': 3772} |
| `chromeRendererMaxPssKb` | {'int': 3772} |
| `chromeRendererPssKb` | {'int': 3772} |
| `chromeRenderers` | {'int': 3772} |
| `chromeTabs` | {'int': 3772} |
| `chromeTabsProbedProfiles` | {'int': 3772} |
| `chromeUtilityPssKb` | {'int': 3772} |
| `desktopPssKb` | {'int': 3772} |
| `hostPssKb` | {'int': 3772} |
| `initMode` | {'str': 3772} |
| `kind` | {'str': 3772} |
| `memAvailableKb` | {'int': 3772} |
| `memTotalKb` | {'int': 3772} |
| `memoryTuning` | {'bool': 3772} |
| `otherPssKb` | {'int': 3772} |
| `processes` | {'int': 3772} |
| `pssFallbackProcesses` | {'int': 3772} |
| `pssShmemKb` | {'int': 3772} |
| `shmemKb` | {'int': 3772} |
| `systemdProcesses` | {'int': 3772} |
| `systemdPssKb` | {'int': 3772} |
| `tmpfsDevShmKb` | {'int': 3772} |
| `tmpfsOtherKb` | {'int': 3772} |
| `tmpfsRunKb` | {'int': 3772} |
| `tmpfsRunUserKb` | {'int': 3772} |
| `tmpfsTailnetKb` | {'int': 3772} |
| `tmpfsTotalUsedKb` | {'int': 3772} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3772} |
| `boundedLogPssKb` | {'int': 3772} |
| `boxNodeOtherPssKb` | {'int': 3772} |
| `boxSystemPssKb` | {'int': 3772} |
| `cookiePersistPssKb` | {'int': 3772} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3772} |
| `desktopOtherPssKb` | {'int': 3772} |
| `egressTunnelPssKb` | {'int': 3772} |
| `execDaemonPrimaryPssKb` | {'int': 3772} |
| `execDaemonWindowProcesses` | {'int': 3772} |
| `execDaemonWindowPssKb` | {'int': 3772} |
| `exitWatchPssKb` | {'int': 3772} |
| `kind` | {'str': 3772} |
| `memoryTuning` | {'bool': 3772} |
| `memoryWatchPssKb` | {'int': 3772} |
| `picomPssKb` | {'int': 3772} |
| `playwrightServerPssKb` | {'int': 3772} |
| `playwrightWorkerPssKb` | {'int': 3772} |
| `sandHostPssKb` | {'int': 3772} |
| `sessionSyncPssKb` | {'int': 3772} |
| `storeFusePssKb` | {'int': 3772} |
| `supervisorPssKb` | {'int': 3772} |
| `systemdJournaldPssKb` | {'int': 3772} |
| `systemdOtherPssKb` | {'int': 3772} |
| `trustAnchorsPssKb` | {'int': 3772} |
| `uaGovernorPssKb` | {'int': 3772} |
| `unrecognizedNodeProcesses` | {'int': 3772} |
| `unrecognizedNodePssKb` | {'int': 3772} |
| `unrecognizedOtherPssKb` | {'int': 3772} |
| `webBotAuthPssKb` | {'int': 3772} |
| `websockifyPssKb` | {'int': 3772} |
| `windowRouterPssKb` | {'int': 3772} |
| `x11vncPssKb` | {'int': 3772} |
| `xfcePanelPssKb` | {'int': 3772} |
| `xfwm4PssKb` | {'int': 3772} |
| `xvfbPssKb` | {'int': 3772} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 792} |
| `kind` | {'str': 792} |
| `source` | {'str': 792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3772 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
