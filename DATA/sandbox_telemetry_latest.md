# sandbox_telemetry_parse — 2027-01-01 08:36:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5944952 lines=8488
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3835 |
| `process_role_sample` | 3835 |
| `store_fuse_start` | 806 |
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
| `chromeBrowserPssKb` | {'int': 3835} |
| `chromeGpuPssKb` | {'int': 3835} |
| `chromeOtherPssKb` | {'int': 3835} |
| `chromeProcesses` | {'int': 3835} |
| `chromeProfiles` | {'int': 3835} |
| `chromeRendererMaxPssKb` | {'int': 3835} |
| `chromeRendererPssKb` | {'int': 3835} |
| `chromeRenderers` | {'int': 3835} |
| `chromeTabs` | {'int': 3835} |
| `chromeTabsProbedProfiles` | {'int': 3835} |
| `chromeUtilityPssKb` | {'int': 3835} |
| `desktopPssKb` | {'int': 3835} |
| `hostPssKb` | {'int': 3835} |
| `initMode` | {'str': 3835} |
| `kind` | {'str': 3835} |
| `memAvailableKb` | {'int': 3835} |
| `memTotalKb` | {'int': 3835} |
| `memoryTuning` | {'bool': 3835} |
| `otherPssKb` | {'int': 3835} |
| `processes` | {'int': 3835} |
| `pssFallbackProcesses` | {'int': 3835} |
| `pssShmemKb` | {'int': 3835} |
| `shmemKb` | {'int': 3835} |
| `systemdProcesses` | {'int': 3835} |
| `systemdPssKb` | {'int': 3835} |
| `tmpfsDevShmKb` | {'int': 3835} |
| `tmpfsOtherKb` | {'int': 3835} |
| `tmpfsRunKb` | {'int': 3835} |
| `tmpfsRunUserKb` | {'int': 3835} |
| `tmpfsTailnetKb` | {'int': 3835} |
| `tmpfsTotalUsedKb` | {'int': 3835} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3835} |
| `boundedLogPssKb` | {'int': 3835} |
| `boxNodeOtherPssKb` | {'int': 3835} |
| `boxSystemPssKb` | {'int': 3835} |
| `cookiePersistPssKb` | {'int': 3835} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3835} |
| `desktopOtherPssKb` | {'int': 3835} |
| `egressTunnelPssKb` | {'int': 3835} |
| `execDaemonPrimaryPssKb` | {'int': 3835} |
| `execDaemonWindowProcesses` | {'int': 3835} |
| `execDaemonWindowPssKb` | {'int': 3835} |
| `exitWatchPssKb` | {'int': 3835} |
| `kind` | {'str': 3835} |
| `memoryTuning` | {'bool': 3835} |
| `memoryWatchPssKb` | {'int': 3835} |
| `picomPssKb` | {'int': 3835} |
| `playwrightServerPssKb` | {'int': 3835} |
| `playwrightWorkerPssKb` | {'int': 3835} |
| `sandHostPssKb` | {'int': 3835} |
| `sessionSyncPssKb` | {'int': 3835} |
| `storeFusePssKb` | {'int': 3835} |
| `supervisorPssKb` | {'int': 3835} |
| `systemdJournaldPssKb` | {'int': 3835} |
| `systemdOtherPssKb` | {'int': 3835} |
| `trustAnchorsPssKb` | {'int': 3835} |
| `uaGovernorPssKb` | {'int': 3835} |
| `unrecognizedNodeProcesses` | {'int': 3835} |
| `unrecognizedNodePssKb` | {'int': 3835} |
| `unrecognizedOtherPssKb` | {'int': 3835} |
| `webBotAuthPssKb` | {'int': 3835} |
| `websockifyPssKb` | {'int': 3835} |
| `windowRouterPssKb` | {'int': 3835} |
| `x11vncPssKb` | {'int': 3835} |
| `xfcePanelPssKb` | {'int': 3835} |
| `xfwm4PssKb` | {'int': 3835} |
| `xvfbPssKb` | {'int': 3835} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 806} |
| `kind` | {'str': 806} |
| `source` | {'str': 806} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3835 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
