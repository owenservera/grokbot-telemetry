# sandbox_telemetry_parse — 2027-01-02 07:18:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7398078 lines=10570
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4772 |
| `process_role_sample` | 4772 |
| `store_fuse_start` | 1014 |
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
| `chromeBrowserPssKb` | {'int': 4772} |
| `chromeGpuPssKb` | {'int': 4772} |
| `chromeOtherPssKb` | {'int': 4772} |
| `chromeProcesses` | {'int': 4772} |
| `chromeProfiles` | {'int': 4772} |
| `chromeRendererMaxPssKb` | {'int': 4772} |
| `chromeRendererPssKb` | {'int': 4772} |
| `chromeRenderers` | {'int': 4772} |
| `chromeTabs` | {'int': 4772} |
| `chromeTabsProbedProfiles` | {'int': 4772} |
| `chromeUtilityPssKb` | {'int': 4772} |
| `desktopPssKb` | {'int': 4772} |
| `hostPssKb` | {'int': 4772} |
| `initMode` | {'str': 4772} |
| `kind` | {'str': 4772} |
| `memAvailableKb` | {'int': 4772} |
| `memTotalKb` | {'int': 4772} |
| `memoryTuning` | {'bool': 4772} |
| `otherPssKb` | {'int': 4772} |
| `processes` | {'int': 4772} |
| `pssFallbackProcesses` | {'int': 4772} |
| `pssShmemKb` | {'int': 4772} |
| `shmemKb` | {'int': 4772} |
| `systemdProcesses` | {'int': 4772} |
| `systemdPssKb` | {'int': 4772} |
| `tmpfsDevShmKb` | {'int': 4772} |
| `tmpfsOtherKb` | {'int': 4772} |
| `tmpfsRunKb` | {'int': 4772} |
| `tmpfsRunUserKb` | {'int': 4772} |
| `tmpfsTailnetKb` | {'int': 4772} |
| `tmpfsTotalUsedKb` | {'int': 4772} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4772} |
| `boundedLogPssKb` | {'int': 4772} |
| `boxNodeOtherPssKb` | {'int': 4772} |
| `boxSystemPssKb` | {'int': 4772} |
| `cookiePersistPssKb` | {'int': 4772} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4772} |
| `desktopOtherPssKb` | {'int': 4772} |
| `egressTunnelPssKb` | {'int': 4772} |
| `execDaemonPrimaryPssKb` | {'int': 4772} |
| `execDaemonWindowProcesses` | {'int': 4772} |
| `execDaemonWindowPssKb` | {'int': 4772} |
| `exitWatchPssKb` | {'int': 4772} |
| `kind` | {'str': 4772} |
| `memoryTuning` | {'bool': 4772} |
| `memoryWatchPssKb` | {'int': 4772} |
| `picomPssKb` | {'int': 4772} |
| `playwrightServerPssKb` | {'int': 4772} |
| `playwrightWorkerPssKb` | {'int': 4772} |
| `sandHostPssKb` | {'int': 4772} |
| `sessionSyncPssKb` | {'int': 4772} |
| `storeFusePssKb` | {'int': 4772} |
| `supervisorPssKb` | {'int': 4772} |
| `systemdJournaldPssKb` | {'int': 4772} |
| `systemdOtherPssKb` | {'int': 4772} |
| `trustAnchorsPssKb` | {'int': 4772} |
| `uaGovernorPssKb` | {'int': 4772} |
| `unrecognizedNodeProcesses` | {'int': 4772} |
| `unrecognizedNodePssKb` | {'int': 4772} |
| `unrecognizedOtherPssKb` | {'int': 4772} |
| `webBotAuthPssKb` | {'int': 4772} |
| `websockifyPssKb` | {'int': 4772} |
| `windowRouterPssKb` | {'int': 4772} |
| `x11vncPssKb` | {'int': 4772} |
| `xfcePanelPssKb` | {'int': 4772} |
| `xfwm4PssKb` | {'int': 4772} |
| `xvfbPssKb` | {'int': 4772} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1014} |
| `kind` | {'str': 1014} |
| `source` | {'str': 1014} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4772 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
