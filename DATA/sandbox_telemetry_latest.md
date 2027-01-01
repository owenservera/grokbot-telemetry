# sandbox_telemetry_parse — 2027-01-01 11:28:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6126589 lines=8751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3952 |
| `process_role_sample` | 3952 |
| `store_fuse_start` | 835 |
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
| `chromeBrowserPssKb` | {'int': 3952} |
| `chromeGpuPssKb` | {'int': 3952} |
| `chromeOtherPssKb` | {'int': 3952} |
| `chromeProcesses` | {'int': 3952} |
| `chromeProfiles` | {'int': 3952} |
| `chromeRendererMaxPssKb` | {'int': 3952} |
| `chromeRendererPssKb` | {'int': 3952} |
| `chromeRenderers` | {'int': 3952} |
| `chromeTabs` | {'int': 3952} |
| `chromeTabsProbedProfiles` | {'int': 3952} |
| `chromeUtilityPssKb` | {'int': 3952} |
| `desktopPssKb` | {'int': 3952} |
| `hostPssKb` | {'int': 3952} |
| `initMode` | {'str': 3952} |
| `kind` | {'str': 3952} |
| `memAvailableKb` | {'int': 3952} |
| `memTotalKb` | {'int': 3952} |
| `memoryTuning` | {'bool': 3952} |
| `otherPssKb` | {'int': 3952} |
| `processes` | {'int': 3952} |
| `pssFallbackProcesses` | {'int': 3952} |
| `pssShmemKb` | {'int': 3952} |
| `shmemKb` | {'int': 3952} |
| `systemdProcesses` | {'int': 3952} |
| `systemdPssKb` | {'int': 3952} |
| `tmpfsDevShmKb` | {'int': 3952} |
| `tmpfsOtherKb` | {'int': 3952} |
| `tmpfsRunKb` | {'int': 3952} |
| `tmpfsRunUserKb` | {'int': 3952} |
| `tmpfsTailnetKb` | {'int': 3952} |
| `tmpfsTotalUsedKb` | {'int': 3952} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3952} |
| `boundedLogPssKb` | {'int': 3952} |
| `boxNodeOtherPssKb` | {'int': 3952} |
| `boxSystemPssKb` | {'int': 3952} |
| `cookiePersistPssKb` | {'int': 3952} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3952} |
| `desktopOtherPssKb` | {'int': 3952} |
| `egressTunnelPssKb` | {'int': 3952} |
| `execDaemonPrimaryPssKb` | {'int': 3952} |
| `execDaemonWindowProcesses` | {'int': 3952} |
| `execDaemonWindowPssKb` | {'int': 3952} |
| `exitWatchPssKb` | {'int': 3952} |
| `kind` | {'str': 3952} |
| `memoryTuning` | {'bool': 3952} |
| `memoryWatchPssKb` | {'int': 3952} |
| `picomPssKb` | {'int': 3952} |
| `playwrightServerPssKb` | {'int': 3952} |
| `playwrightWorkerPssKb` | {'int': 3952} |
| `sandHostPssKb` | {'int': 3952} |
| `sessionSyncPssKb` | {'int': 3952} |
| `storeFusePssKb` | {'int': 3952} |
| `supervisorPssKb` | {'int': 3952} |
| `systemdJournaldPssKb` | {'int': 3952} |
| `systemdOtherPssKb` | {'int': 3952} |
| `trustAnchorsPssKb` | {'int': 3952} |
| `uaGovernorPssKb` | {'int': 3952} |
| `unrecognizedNodeProcesses` | {'int': 3952} |
| `unrecognizedNodePssKb` | {'int': 3952} |
| `unrecognizedOtherPssKb` | {'int': 3952} |
| `webBotAuthPssKb` | {'int': 3952} |
| `websockifyPssKb` | {'int': 3952} |
| `windowRouterPssKb` | {'int': 3952} |
| `x11vncPssKb` | {'int': 3952} |
| `xfcePanelPssKb` | {'int': 3952} |
| `xfwm4PssKb` | {'int': 3952} |
| `xvfbPssKb` | {'int': 3952} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 835} |
| `kind` | {'str': 835} |
| `source` | {'str': 835} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3952 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
