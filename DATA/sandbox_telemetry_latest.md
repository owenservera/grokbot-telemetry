# sandbox_telemetry_parse — 2027-01-01 04:21:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5656347 lines=8073
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3649 |
| `process_role_sample` | 3649 |
| `store_fuse_start` | 763 |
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
| `chromeBrowserPssKb` | {'int': 3649} |
| `chromeGpuPssKb` | {'int': 3649} |
| `chromeOtherPssKb` | {'int': 3649} |
| `chromeProcesses` | {'int': 3649} |
| `chromeProfiles` | {'int': 3649} |
| `chromeRendererMaxPssKb` | {'int': 3649} |
| `chromeRendererPssKb` | {'int': 3649} |
| `chromeRenderers` | {'int': 3649} |
| `chromeTabs` | {'int': 3649} |
| `chromeTabsProbedProfiles` | {'int': 3649} |
| `chromeUtilityPssKb` | {'int': 3649} |
| `desktopPssKb` | {'int': 3649} |
| `hostPssKb` | {'int': 3649} |
| `initMode` | {'str': 3649} |
| `kind` | {'str': 3649} |
| `memAvailableKb` | {'int': 3649} |
| `memTotalKb` | {'int': 3649} |
| `memoryTuning` | {'bool': 3649} |
| `otherPssKb` | {'int': 3649} |
| `processes` | {'int': 3649} |
| `pssFallbackProcesses` | {'int': 3649} |
| `pssShmemKb` | {'int': 3649} |
| `shmemKb` | {'int': 3649} |
| `systemdProcesses` | {'int': 3649} |
| `systemdPssKb` | {'int': 3649} |
| `tmpfsDevShmKb` | {'int': 3649} |
| `tmpfsOtherKb` | {'int': 3649} |
| `tmpfsRunKb` | {'int': 3649} |
| `tmpfsRunUserKb` | {'int': 3649} |
| `tmpfsTailnetKb` | {'int': 3649} |
| `tmpfsTotalUsedKb` | {'int': 3649} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3649} |
| `boundedLogPssKb` | {'int': 3649} |
| `boxNodeOtherPssKb` | {'int': 3649} |
| `boxSystemPssKb` | {'int': 3649} |
| `cookiePersistPssKb` | {'int': 3649} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3649} |
| `desktopOtherPssKb` | {'int': 3649} |
| `egressTunnelPssKb` | {'int': 3649} |
| `execDaemonPrimaryPssKb` | {'int': 3649} |
| `execDaemonWindowProcesses` | {'int': 3649} |
| `execDaemonWindowPssKb` | {'int': 3649} |
| `exitWatchPssKb` | {'int': 3649} |
| `kind` | {'str': 3649} |
| `memoryTuning` | {'bool': 3649} |
| `memoryWatchPssKb` | {'int': 3649} |
| `picomPssKb` | {'int': 3649} |
| `playwrightServerPssKb` | {'int': 3649} |
| `playwrightWorkerPssKb` | {'int': 3649} |
| `sandHostPssKb` | {'int': 3649} |
| `sessionSyncPssKb` | {'int': 3649} |
| `storeFusePssKb` | {'int': 3649} |
| `supervisorPssKb` | {'int': 3649} |
| `systemdJournaldPssKb` | {'int': 3649} |
| `systemdOtherPssKb` | {'int': 3649} |
| `trustAnchorsPssKb` | {'int': 3649} |
| `uaGovernorPssKb` | {'int': 3649} |
| `unrecognizedNodeProcesses` | {'int': 3649} |
| `unrecognizedNodePssKb` | {'int': 3649} |
| `unrecognizedOtherPssKb` | {'int': 3649} |
| `webBotAuthPssKb` | {'int': 3649} |
| `websockifyPssKb` | {'int': 3649} |
| `windowRouterPssKb` | {'int': 3649} |
| `x11vncPssKb` | {'int': 3649} |
| `xfcePanelPssKb` | {'int': 3649} |
| `xfwm4PssKb` | {'int': 3649} |
| `xvfbPssKb` | {'int': 3649} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 763} |
| `kind` | {'str': 763} |
| `source` | {'str': 763} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3649 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
