# sandbox_telemetry_parse — 2027-01-01 07:20:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5861123 lines=8367
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3781 |
| `process_role_sample` | 3781 |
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
| `chromeBrowserPssKb` | {'int': 3781} |
| `chromeGpuPssKb` | {'int': 3781} |
| `chromeOtherPssKb` | {'int': 3781} |
| `chromeProcesses` | {'int': 3781} |
| `chromeProfiles` | {'int': 3781} |
| `chromeRendererMaxPssKb` | {'int': 3781} |
| `chromeRendererPssKb` | {'int': 3781} |
| `chromeRenderers` | {'int': 3781} |
| `chromeTabs` | {'int': 3781} |
| `chromeTabsProbedProfiles` | {'int': 3781} |
| `chromeUtilityPssKb` | {'int': 3781} |
| `desktopPssKb` | {'int': 3781} |
| `hostPssKb` | {'int': 3781} |
| `initMode` | {'str': 3781} |
| `kind` | {'str': 3781} |
| `memAvailableKb` | {'int': 3781} |
| `memTotalKb` | {'int': 3781} |
| `memoryTuning` | {'bool': 3781} |
| `otherPssKb` | {'int': 3781} |
| `processes` | {'int': 3781} |
| `pssFallbackProcesses` | {'int': 3781} |
| `pssShmemKb` | {'int': 3781} |
| `shmemKb` | {'int': 3781} |
| `systemdProcesses` | {'int': 3781} |
| `systemdPssKb` | {'int': 3781} |
| `tmpfsDevShmKb` | {'int': 3781} |
| `tmpfsOtherKb` | {'int': 3781} |
| `tmpfsRunKb` | {'int': 3781} |
| `tmpfsRunUserKb` | {'int': 3781} |
| `tmpfsTailnetKb` | {'int': 3781} |
| `tmpfsTotalUsedKb` | {'int': 3781} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3781} |
| `boundedLogPssKb` | {'int': 3781} |
| `boxNodeOtherPssKb` | {'int': 3781} |
| `boxSystemPssKb` | {'int': 3781} |
| `cookiePersistPssKb` | {'int': 3781} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3781} |
| `desktopOtherPssKb` | {'int': 3781} |
| `egressTunnelPssKb` | {'int': 3781} |
| `execDaemonPrimaryPssKb` | {'int': 3781} |
| `execDaemonWindowProcesses` | {'int': 3781} |
| `execDaemonWindowPssKb` | {'int': 3781} |
| `exitWatchPssKb` | {'int': 3781} |
| `kind` | {'str': 3781} |
| `memoryTuning` | {'bool': 3781} |
| `memoryWatchPssKb` | {'int': 3781} |
| `picomPssKb` | {'int': 3781} |
| `playwrightServerPssKb` | {'int': 3781} |
| `playwrightWorkerPssKb` | {'int': 3781} |
| `sandHostPssKb` | {'int': 3781} |
| `sessionSyncPssKb` | {'int': 3781} |
| `storeFusePssKb` | {'int': 3781} |
| `supervisorPssKb` | {'int': 3781} |
| `systemdJournaldPssKb` | {'int': 3781} |
| `systemdOtherPssKb` | {'int': 3781} |
| `trustAnchorsPssKb` | {'int': 3781} |
| `uaGovernorPssKb` | {'int': 3781} |
| `unrecognizedNodeProcesses` | {'int': 3781} |
| `unrecognizedNodePssKb` | {'int': 3781} |
| `unrecognizedOtherPssKb` | {'int': 3781} |
| `webBotAuthPssKb` | {'int': 3781} |
| `websockifyPssKb` | {'int': 3781} |
| `windowRouterPssKb` | {'int': 3781} |
| `x11vncPssKb` | {'int': 3781} |
| `xfcePanelPssKb` | {'int': 3781} |
| `xfwm4PssKb` | {'int': 3781} |
| `xvfbPssKb` | {'int': 3781} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 793} |
| `kind` | {'str': 793} |
| `source` | {'str': 793} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3781 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
