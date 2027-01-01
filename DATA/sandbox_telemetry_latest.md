# sandbox_telemetry_parse — 2027-01-01 11:56:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6148513 lines=8785
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3966 |
| `process_role_sample` | 3966 |
| `store_fuse_start` | 841 |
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
| `chromeBrowserPssKb` | {'int': 3966} |
| `chromeGpuPssKb` | {'int': 3966} |
| `chromeOtherPssKb` | {'int': 3966} |
| `chromeProcesses` | {'int': 3966} |
| `chromeProfiles` | {'int': 3966} |
| `chromeRendererMaxPssKb` | {'int': 3966} |
| `chromeRendererPssKb` | {'int': 3966} |
| `chromeRenderers` | {'int': 3966} |
| `chromeTabs` | {'int': 3966} |
| `chromeTabsProbedProfiles` | {'int': 3966} |
| `chromeUtilityPssKb` | {'int': 3966} |
| `desktopPssKb` | {'int': 3966} |
| `hostPssKb` | {'int': 3966} |
| `initMode` | {'str': 3966} |
| `kind` | {'str': 3966} |
| `memAvailableKb` | {'int': 3966} |
| `memTotalKb` | {'int': 3966} |
| `memoryTuning` | {'bool': 3966} |
| `otherPssKb` | {'int': 3966} |
| `processes` | {'int': 3966} |
| `pssFallbackProcesses` | {'int': 3966} |
| `pssShmemKb` | {'int': 3966} |
| `shmemKb` | {'int': 3966} |
| `systemdProcesses` | {'int': 3966} |
| `systemdPssKb` | {'int': 3966} |
| `tmpfsDevShmKb` | {'int': 3966} |
| `tmpfsOtherKb` | {'int': 3966} |
| `tmpfsRunKb` | {'int': 3966} |
| `tmpfsRunUserKb` | {'int': 3966} |
| `tmpfsTailnetKb` | {'int': 3966} |
| `tmpfsTotalUsedKb` | {'int': 3966} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3966} |
| `boundedLogPssKb` | {'int': 3966} |
| `boxNodeOtherPssKb` | {'int': 3966} |
| `boxSystemPssKb` | {'int': 3966} |
| `cookiePersistPssKb` | {'int': 3966} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3966} |
| `desktopOtherPssKb` | {'int': 3966} |
| `egressTunnelPssKb` | {'int': 3966} |
| `execDaemonPrimaryPssKb` | {'int': 3966} |
| `execDaemonWindowProcesses` | {'int': 3966} |
| `execDaemonWindowPssKb` | {'int': 3966} |
| `exitWatchPssKb` | {'int': 3966} |
| `kind` | {'str': 3966} |
| `memoryTuning` | {'bool': 3966} |
| `memoryWatchPssKb` | {'int': 3966} |
| `picomPssKb` | {'int': 3966} |
| `playwrightServerPssKb` | {'int': 3966} |
| `playwrightWorkerPssKb` | {'int': 3966} |
| `sandHostPssKb` | {'int': 3966} |
| `sessionSyncPssKb` | {'int': 3966} |
| `storeFusePssKb` | {'int': 3966} |
| `supervisorPssKb` | {'int': 3966} |
| `systemdJournaldPssKb` | {'int': 3966} |
| `systemdOtherPssKb` | {'int': 3966} |
| `trustAnchorsPssKb` | {'int': 3966} |
| `uaGovernorPssKb` | {'int': 3966} |
| `unrecognizedNodeProcesses` | {'int': 3966} |
| `unrecognizedNodePssKb` | {'int': 3966} |
| `unrecognizedOtherPssKb` | {'int': 3966} |
| `webBotAuthPssKb` | {'int': 3966} |
| `websockifyPssKb` | {'int': 3966} |
| `windowRouterPssKb` | {'int': 3966} |
| `x11vncPssKb` | {'int': 3966} |
| `xfcePanelPssKb` | {'int': 3966} |
| `xfwm4PssKb` | {'int': 3966} |
| `xvfbPssKb` | {'int': 3966} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 841} |
| `kind` | {'str': 841} |
| `source` | {'str': 841} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3966 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
