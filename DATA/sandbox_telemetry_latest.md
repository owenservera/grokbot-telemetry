# sandbox_telemetry_parse — 2027-01-01 14:50:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6325411 lines=9040
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4080 |
| `process_role_sample` | 4080 |
| `store_fuse_start` | 868 |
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
| `chromeBrowserPssKb` | {'int': 4080} |
| `chromeGpuPssKb` | {'int': 4080} |
| `chromeOtherPssKb` | {'int': 4080} |
| `chromeProcesses` | {'int': 4080} |
| `chromeProfiles` | {'int': 4080} |
| `chromeRendererMaxPssKb` | {'int': 4080} |
| `chromeRendererPssKb` | {'int': 4080} |
| `chromeRenderers` | {'int': 4080} |
| `chromeTabs` | {'int': 4080} |
| `chromeTabsProbedProfiles` | {'int': 4080} |
| `chromeUtilityPssKb` | {'int': 4080} |
| `desktopPssKb` | {'int': 4080} |
| `hostPssKb` | {'int': 4080} |
| `initMode` | {'str': 4080} |
| `kind` | {'str': 4080} |
| `memAvailableKb` | {'int': 4080} |
| `memTotalKb` | {'int': 4080} |
| `memoryTuning` | {'bool': 4080} |
| `otherPssKb` | {'int': 4080} |
| `processes` | {'int': 4080} |
| `pssFallbackProcesses` | {'int': 4080} |
| `pssShmemKb` | {'int': 4080} |
| `shmemKb` | {'int': 4080} |
| `systemdProcesses` | {'int': 4080} |
| `systemdPssKb` | {'int': 4080} |
| `tmpfsDevShmKb` | {'int': 4080} |
| `tmpfsOtherKb` | {'int': 4080} |
| `tmpfsRunKb` | {'int': 4080} |
| `tmpfsRunUserKb` | {'int': 4080} |
| `tmpfsTailnetKb` | {'int': 4080} |
| `tmpfsTotalUsedKb` | {'int': 4080} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4080} |
| `boundedLogPssKb` | {'int': 4080} |
| `boxNodeOtherPssKb` | {'int': 4080} |
| `boxSystemPssKb` | {'int': 4080} |
| `cookiePersistPssKb` | {'int': 4080} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4080} |
| `desktopOtherPssKb` | {'int': 4080} |
| `egressTunnelPssKb` | {'int': 4080} |
| `execDaemonPrimaryPssKb` | {'int': 4080} |
| `execDaemonWindowProcesses` | {'int': 4080} |
| `execDaemonWindowPssKb` | {'int': 4080} |
| `exitWatchPssKb` | {'int': 4080} |
| `kind` | {'str': 4080} |
| `memoryTuning` | {'bool': 4080} |
| `memoryWatchPssKb` | {'int': 4080} |
| `picomPssKb` | {'int': 4080} |
| `playwrightServerPssKb` | {'int': 4080} |
| `playwrightWorkerPssKb` | {'int': 4080} |
| `sandHostPssKb` | {'int': 4080} |
| `sessionSyncPssKb` | {'int': 4080} |
| `storeFusePssKb` | {'int': 4080} |
| `supervisorPssKb` | {'int': 4080} |
| `systemdJournaldPssKb` | {'int': 4080} |
| `systemdOtherPssKb` | {'int': 4080} |
| `trustAnchorsPssKb` | {'int': 4080} |
| `uaGovernorPssKb` | {'int': 4080} |
| `unrecognizedNodeProcesses` | {'int': 4080} |
| `unrecognizedNodePssKb` | {'int': 4080} |
| `unrecognizedOtherPssKb` | {'int': 4080} |
| `webBotAuthPssKb` | {'int': 4080} |
| `websockifyPssKb` | {'int': 4080} |
| `windowRouterPssKb` | {'int': 4080} |
| `x11vncPssKb` | {'int': 4080} |
| `xfcePanelPssKb` | {'int': 4080} |
| `xfwm4PssKb` | {'int': 4080} |
| `xvfbPssKb` | {'int': 4080} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 868} |
| `kind` | {'str': 868} |
| `source` | {'str': 868} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4080 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
