# sandbox_telemetry_parse — 2027-01-01 12:13:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6162536 lines=8806
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3975 |
| `process_role_sample` | 3975 |
| `store_fuse_start` | 844 |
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
| `chromeBrowserPssKb` | {'int': 3975} |
| `chromeGpuPssKb` | {'int': 3975} |
| `chromeOtherPssKb` | {'int': 3975} |
| `chromeProcesses` | {'int': 3975} |
| `chromeProfiles` | {'int': 3975} |
| `chromeRendererMaxPssKb` | {'int': 3975} |
| `chromeRendererPssKb` | {'int': 3975} |
| `chromeRenderers` | {'int': 3975} |
| `chromeTabs` | {'int': 3975} |
| `chromeTabsProbedProfiles` | {'int': 3975} |
| `chromeUtilityPssKb` | {'int': 3975} |
| `desktopPssKb` | {'int': 3975} |
| `hostPssKb` | {'int': 3975} |
| `initMode` | {'str': 3975} |
| `kind` | {'str': 3975} |
| `memAvailableKb` | {'int': 3975} |
| `memTotalKb` | {'int': 3975} |
| `memoryTuning` | {'bool': 3975} |
| `otherPssKb` | {'int': 3975} |
| `processes` | {'int': 3975} |
| `pssFallbackProcesses` | {'int': 3975} |
| `pssShmemKb` | {'int': 3975} |
| `shmemKb` | {'int': 3975} |
| `systemdProcesses` | {'int': 3975} |
| `systemdPssKb` | {'int': 3975} |
| `tmpfsDevShmKb` | {'int': 3975} |
| `tmpfsOtherKb` | {'int': 3975} |
| `tmpfsRunKb` | {'int': 3975} |
| `tmpfsRunUserKb` | {'int': 3975} |
| `tmpfsTailnetKb` | {'int': 3975} |
| `tmpfsTotalUsedKb` | {'int': 3975} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3975} |
| `boundedLogPssKb` | {'int': 3975} |
| `boxNodeOtherPssKb` | {'int': 3975} |
| `boxSystemPssKb` | {'int': 3975} |
| `cookiePersistPssKb` | {'int': 3975} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3975} |
| `desktopOtherPssKb` | {'int': 3975} |
| `egressTunnelPssKb` | {'int': 3975} |
| `execDaemonPrimaryPssKb` | {'int': 3975} |
| `execDaemonWindowProcesses` | {'int': 3975} |
| `execDaemonWindowPssKb` | {'int': 3975} |
| `exitWatchPssKb` | {'int': 3975} |
| `kind` | {'str': 3975} |
| `memoryTuning` | {'bool': 3975} |
| `memoryWatchPssKb` | {'int': 3975} |
| `picomPssKb` | {'int': 3975} |
| `playwrightServerPssKb` | {'int': 3975} |
| `playwrightWorkerPssKb` | {'int': 3975} |
| `sandHostPssKb` | {'int': 3975} |
| `sessionSyncPssKb` | {'int': 3975} |
| `storeFusePssKb` | {'int': 3975} |
| `supervisorPssKb` | {'int': 3975} |
| `systemdJournaldPssKb` | {'int': 3975} |
| `systemdOtherPssKb` | {'int': 3975} |
| `trustAnchorsPssKb` | {'int': 3975} |
| `uaGovernorPssKb` | {'int': 3975} |
| `unrecognizedNodeProcesses` | {'int': 3975} |
| `unrecognizedNodePssKb` | {'int': 3975} |
| `unrecognizedOtherPssKb` | {'int': 3975} |
| `webBotAuthPssKb` | {'int': 3975} |
| `websockifyPssKb` | {'int': 3975} |
| `windowRouterPssKb` | {'int': 3975} |
| `x11vncPssKb` | {'int': 3975} |
| `xfcePanelPssKb` | {'int': 3975} |
| `xfwm4PssKb` | {'int': 3975} |
| `xvfbPssKb` | {'int': 3975} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 844} |
| `kind` | {'str': 844} |
| `source` | {'str': 844} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3975 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
