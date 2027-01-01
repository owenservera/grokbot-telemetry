# sandbox_telemetry_parse — 2027-01-01 06:58:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5830332 lines=8326
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3761 |
| `process_role_sample` | 3761 |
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
| `chromeBrowserPssKb` | {'int': 3761} |
| `chromeGpuPssKb` | {'int': 3761} |
| `chromeOtherPssKb` | {'int': 3761} |
| `chromeProcesses` | {'int': 3761} |
| `chromeProfiles` | {'int': 3761} |
| `chromeRendererMaxPssKb` | {'int': 3761} |
| `chromeRendererPssKb` | {'int': 3761} |
| `chromeRenderers` | {'int': 3761} |
| `chromeTabs` | {'int': 3761} |
| `chromeTabsProbedProfiles` | {'int': 3761} |
| `chromeUtilityPssKb` | {'int': 3761} |
| `desktopPssKb` | {'int': 3761} |
| `hostPssKb` | {'int': 3761} |
| `initMode` | {'str': 3761} |
| `kind` | {'str': 3761} |
| `memAvailableKb` | {'int': 3761} |
| `memTotalKb` | {'int': 3761} |
| `memoryTuning` | {'bool': 3761} |
| `otherPssKb` | {'int': 3761} |
| `processes` | {'int': 3761} |
| `pssFallbackProcesses` | {'int': 3761} |
| `pssShmemKb` | {'int': 3761} |
| `shmemKb` | {'int': 3761} |
| `systemdProcesses` | {'int': 3761} |
| `systemdPssKb` | {'int': 3761} |
| `tmpfsDevShmKb` | {'int': 3761} |
| `tmpfsOtherKb` | {'int': 3761} |
| `tmpfsRunKb` | {'int': 3761} |
| `tmpfsRunUserKb` | {'int': 3761} |
| `tmpfsTailnetKb` | {'int': 3761} |
| `tmpfsTotalUsedKb` | {'int': 3761} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3761} |
| `boundedLogPssKb` | {'int': 3761} |
| `boxNodeOtherPssKb` | {'int': 3761} |
| `boxSystemPssKb` | {'int': 3761} |
| `cookiePersistPssKb` | {'int': 3761} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3761} |
| `desktopOtherPssKb` | {'int': 3761} |
| `egressTunnelPssKb` | {'int': 3761} |
| `execDaemonPrimaryPssKb` | {'int': 3761} |
| `execDaemonWindowProcesses` | {'int': 3761} |
| `execDaemonWindowPssKb` | {'int': 3761} |
| `exitWatchPssKb` | {'int': 3761} |
| `kind` | {'str': 3761} |
| `memoryTuning` | {'bool': 3761} |
| `memoryWatchPssKb` | {'int': 3761} |
| `picomPssKb` | {'int': 3761} |
| `playwrightServerPssKb` | {'int': 3761} |
| `playwrightWorkerPssKb` | {'int': 3761} |
| `sandHostPssKb` | {'int': 3761} |
| `sessionSyncPssKb` | {'int': 3761} |
| `storeFusePssKb` | {'int': 3761} |
| `supervisorPssKb` | {'int': 3761} |
| `systemdJournaldPssKb` | {'int': 3761} |
| `systemdOtherPssKb` | {'int': 3761} |
| `trustAnchorsPssKb` | {'int': 3761} |
| `uaGovernorPssKb` | {'int': 3761} |
| `unrecognizedNodeProcesses` | {'int': 3761} |
| `unrecognizedNodePssKb` | {'int': 3761} |
| `unrecognizedOtherPssKb` | {'int': 3761} |
| `webBotAuthPssKb` | {'int': 3761} |
| `websockifyPssKb` | {'int': 3761} |
| `windowRouterPssKb` | {'int': 3761} |
| `x11vncPssKb` | {'int': 3761} |
| `xfcePanelPssKb` | {'int': 3761} |
| `xfwm4PssKb` | {'int': 3761} |
| `xvfbPssKb` | {'int': 3761} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 792} |
| `kind` | {'str': 792} |
| `source` | {'str': 792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3761 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
