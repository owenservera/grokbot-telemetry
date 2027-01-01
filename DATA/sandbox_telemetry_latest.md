# sandbox_telemetry_parse — 2027-01-01 10:53:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6086105 lines=8691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3926 |
| `process_role_sample` | 3926 |
| `store_fuse_start` | 827 |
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
| `chromeBrowserPssKb` | {'int': 3926} |
| `chromeGpuPssKb` | {'int': 3926} |
| `chromeOtherPssKb` | {'int': 3926} |
| `chromeProcesses` | {'int': 3926} |
| `chromeProfiles` | {'int': 3926} |
| `chromeRendererMaxPssKb` | {'int': 3926} |
| `chromeRendererPssKb` | {'int': 3926} |
| `chromeRenderers` | {'int': 3926} |
| `chromeTabs` | {'int': 3926} |
| `chromeTabsProbedProfiles` | {'int': 3926} |
| `chromeUtilityPssKb` | {'int': 3926} |
| `desktopPssKb` | {'int': 3926} |
| `hostPssKb` | {'int': 3926} |
| `initMode` | {'str': 3926} |
| `kind` | {'str': 3926} |
| `memAvailableKb` | {'int': 3926} |
| `memTotalKb` | {'int': 3926} |
| `memoryTuning` | {'bool': 3926} |
| `otherPssKb` | {'int': 3926} |
| `processes` | {'int': 3926} |
| `pssFallbackProcesses` | {'int': 3926} |
| `pssShmemKb` | {'int': 3926} |
| `shmemKb` | {'int': 3926} |
| `systemdProcesses` | {'int': 3926} |
| `systemdPssKb` | {'int': 3926} |
| `tmpfsDevShmKb` | {'int': 3926} |
| `tmpfsOtherKb` | {'int': 3926} |
| `tmpfsRunKb` | {'int': 3926} |
| `tmpfsRunUserKb` | {'int': 3926} |
| `tmpfsTailnetKb` | {'int': 3926} |
| `tmpfsTotalUsedKb` | {'int': 3926} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3926} |
| `boundedLogPssKb` | {'int': 3926} |
| `boxNodeOtherPssKb` | {'int': 3926} |
| `boxSystemPssKb` | {'int': 3926} |
| `cookiePersistPssKb` | {'int': 3926} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3926} |
| `desktopOtherPssKb` | {'int': 3926} |
| `egressTunnelPssKb` | {'int': 3926} |
| `execDaemonPrimaryPssKb` | {'int': 3926} |
| `execDaemonWindowProcesses` | {'int': 3926} |
| `execDaemonWindowPssKb` | {'int': 3926} |
| `exitWatchPssKb` | {'int': 3926} |
| `kind` | {'str': 3926} |
| `memoryTuning` | {'bool': 3926} |
| `memoryWatchPssKb` | {'int': 3926} |
| `picomPssKb` | {'int': 3926} |
| `playwrightServerPssKb` | {'int': 3926} |
| `playwrightWorkerPssKb` | {'int': 3926} |
| `sandHostPssKb` | {'int': 3926} |
| `sessionSyncPssKb` | {'int': 3926} |
| `storeFusePssKb` | {'int': 3926} |
| `supervisorPssKb` | {'int': 3926} |
| `systemdJournaldPssKb` | {'int': 3926} |
| `systemdOtherPssKb` | {'int': 3926} |
| `trustAnchorsPssKb` | {'int': 3926} |
| `uaGovernorPssKb` | {'int': 3926} |
| `unrecognizedNodeProcesses` | {'int': 3926} |
| `unrecognizedNodePssKb` | {'int': 3926} |
| `unrecognizedOtherPssKb` | {'int': 3926} |
| `webBotAuthPssKb` | {'int': 3926} |
| `websockifyPssKb` | {'int': 3926} |
| `windowRouterPssKb` | {'int': 3926} |
| `x11vncPssKb` | {'int': 3926} |
| `xfcePanelPssKb` | {'int': 3926} |
| `xfwm4PssKb` | {'int': 3926} |
| `xvfbPssKb` | {'int': 3926} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 827} |
| `kind` | {'str': 827} |
| `source` | {'str': 827} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3926 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
