# sandbox_telemetry_parse — 2027-01-01 19:10:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6604546 lines=9440
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4260 |
| `process_role_sample` | 4260 |
| `store_fuse_start` | 908 |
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
| `chromeBrowserPssKb` | {'int': 4260} |
| `chromeGpuPssKb` | {'int': 4260} |
| `chromeOtherPssKb` | {'int': 4260} |
| `chromeProcesses` | {'int': 4260} |
| `chromeProfiles` | {'int': 4260} |
| `chromeRendererMaxPssKb` | {'int': 4260} |
| `chromeRendererPssKb` | {'int': 4260} |
| `chromeRenderers` | {'int': 4260} |
| `chromeTabs` | {'int': 4260} |
| `chromeTabsProbedProfiles` | {'int': 4260} |
| `chromeUtilityPssKb` | {'int': 4260} |
| `desktopPssKb` | {'int': 4260} |
| `hostPssKb` | {'int': 4260} |
| `initMode` | {'str': 4260} |
| `kind` | {'str': 4260} |
| `memAvailableKb` | {'int': 4260} |
| `memTotalKb` | {'int': 4260} |
| `memoryTuning` | {'bool': 4260} |
| `otherPssKb` | {'int': 4260} |
| `processes` | {'int': 4260} |
| `pssFallbackProcesses` | {'int': 4260} |
| `pssShmemKb` | {'int': 4260} |
| `shmemKb` | {'int': 4260} |
| `systemdProcesses` | {'int': 4260} |
| `systemdPssKb` | {'int': 4260} |
| `tmpfsDevShmKb` | {'int': 4260} |
| `tmpfsOtherKb` | {'int': 4260} |
| `tmpfsRunKb` | {'int': 4260} |
| `tmpfsRunUserKb` | {'int': 4260} |
| `tmpfsTailnetKb` | {'int': 4260} |
| `tmpfsTotalUsedKb` | {'int': 4260} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4260} |
| `boundedLogPssKb` | {'int': 4260} |
| `boxNodeOtherPssKb` | {'int': 4260} |
| `boxSystemPssKb` | {'int': 4260} |
| `cookiePersistPssKb` | {'int': 4260} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4260} |
| `desktopOtherPssKb` | {'int': 4260} |
| `egressTunnelPssKb` | {'int': 4260} |
| `execDaemonPrimaryPssKb` | {'int': 4260} |
| `execDaemonWindowProcesses` | {'int': 4260} |
| `execDaemonWindowPssKb` | {'int': 4260} |
| `exitWatchPssKb` | {'int': 4260} |
| `kind` | {'str': 4260} |
| `memoryTuning` | {'bool': 4260} |
| `memoryWatchPssKb` | {'int': 4260} |
| `picomPssKb` | {'int': 4260} |
| `playwrightServerPssKb` | {'int': 4260} |
| `playwrightWorkerPssKb` | {'int': 4260} |
| `sandHostPssKb` | {'int': 4260} |
| `sessionSyncPssKb` | {'int': 4260} |
| `storeFusePssKb` | {'int': 4260} |
| `supervisorPssKb` | {'int': 4260} |
| `systemdJournaldPssKb` | {'int': 4260} |
| `systemdOtherPssKb` | {'int': 4260} |
| `trustAnchorsPssKb` | {'int': 4260} |
| `uaGovernorPssKb` | {'int': 4260} |
| `unrecognizedNodeProcesses` | {'int': 4260} |
| `unrecognizedNodePssKb` | {'int': 4260} |
| `unrecognizedOtherPssKb` | {'int': 4260} |
| `webBotAuthPssKb` | {'int': 4260} |
| `websockifyPssKb` | {'int': 4260} |
| `windowRouterPssKb` | {'int': 4260} |
| `x11vncPssKb` | {'int': 4260} |
| `xfcePanelPssKb` | {'int': 4260} |
| `xfwm4PssKb` | {'int': 4260} |
| `xvfbPssKb` | {'int': 4260} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 908} |
| `kind` | {'str': 908} |
| `source` | {'str': 908} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4260 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
