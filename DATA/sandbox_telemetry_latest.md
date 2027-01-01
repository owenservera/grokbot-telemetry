# sandbox_telemetry_parse — 2027-01-01 02:36:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5544679 lines=7913
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3577 |
| `process_role_sample` | 3577 |
| `store_fuse_start` | 747 |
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
| `chromeBrowserPssKb` | {'int': 3577} |
| `chromeGpuPssKb` | {'int': 3577} |
| `chromeOtherPssKb` | {'int': 3577} |
| `chromeProcesses` | {'int': 3577} |
| `chromeProfiles` | {'int': 3577} |
| `chromeRendererMaxPssKb` | {'int': 3577} |
| `chromeRendererPssKb` | {'int': 3577} |
| `chromeRenderers` | {'int': 3577} |
| `chromeTabs` | {'int': 3577} |
| `chromeTabsProbedProfiles` | {'int': 3577} |
| `chromeUtilityPssKb` | {'int': 3577} |
| `desktopPssKb` | {'int': 3577} |
| `hostPssKb` | {'int': 3577} |
| `initMode` | {'str': 3577} |
| `kind` | {'str': 3577} |
| `memAvailableKb` | {'int': 3577} |
| `memTotalKb` | {'int': 3577} |
| `memoryTuning` | {'bool': 3577} |
| `otherPssKb` | {'int': 3577} |
| `processes` | {'int': 3577} |
| `pssFallbackProcesses` | {'int': 3577} |
| `pssShmemKb` | {'int': 3577} |
| `shmemKb` | {'int': 3577} |
| `systemdProcesses` | {'int': 3577} |
| `systemdPssKb` | {'int': 3577} |
| `tmpfsDevShmKb` | {'int': 3577} |
| `tmpfsOtherKb` | {'int': 3577} |
| `tmpfsRunKb` | {'int': 3577} |
| `tmpfsRunUserKb` | {'int': 3577} |
| `tmpfsTailnetKb` | {'int': 3577} |
| `tmpfsTotalUsedKb` | {'int': 3577} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3577} |
| `boundedLogPssKb` | {'int': 3577} |
| `boxNodeOtherPssKb` | {'int': 3577} |
| `boxSystemPssKb` | {'int': 3577} |
| `cookiePersistPssKb` | {'int': 3577} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3577} |
| `desktopOtherPssKb` | {'int': 3577} |
| `egressTunnelPssKb` | {'int': 3577} |
| `execDaemonPrimaryPssKb` | {'int': 3577} |
| `execDaemonWindowProcesses` | {'int': 3577} |
| `execDaemonWindowPssKb` | {'int': 3577} |
| `exitWatchPssKb` | {'int': 3577} |
| `kind` | {'str': 3577} |
| `memoryTuning` | {'bool': 3577} |
| `memoryWatchPssKb` | {'int': 3577} |
| `picomPssKb` | {'int': 3577} |
| `playwrightServerPssKb` | {'int': 3577} |
| `playwrightWorkerPssKb` | {'int': 3577} |
| `sandHostPssKb` | {'int': 3577} |
| `sessionSyncPssKb` | {'int': 3577} |
| `storeFusePssKb` | {'int': 3577} |
| `supervisorPssKb` | {'int': 3577} |
| `systemdJournaldPssKb` | {'int': 3577} |
| `systemdOtherPssKb` | {'int': 3577} |
| `trustAnchorsPssKb` | {'int': 3577} |
| `uaGovernorPssKb` | {'int': 3577} |
| `unrecognizedNodeProcesses` | {'int': 3577} |
| `unrecognizedNodePssKb` | {'int': 3577} |
| `unrecognizedOtherPssKb` | {'int': 3577} |
| `webBotAuthPssKb` | {'int': 3577} |
| `websockifyPssKb` | {'int': 3577} |
| `windowRouterPssKb` | {'int': 3577} |
| `x11vncPssKb` | {'int': 3577} |
| `xfcePanelPssKb` | {'int': 3577} |
| `xfwm4PssKb` | {'int': 3577} |
| `xvfbPssKb` | {'int': 3577} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 747} |
| `kind` | {'str': 747} |
| `source` | {'str': 747} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3577 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
