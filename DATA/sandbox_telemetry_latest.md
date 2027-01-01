# sandbox_telemetry_parse — 2027-01-01 07:05:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5841080 lines=8340
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3768 |
| `process_role_sample` | 3768 |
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
| `chromeBrowserPssKb` | {'int': 3768} |
| `chromeGpuPssKb` | {'int': 3768} |
| `chromeOtherPssKb` | {'int': 3768} |
| `chromeProcesses` | {'int': 3768} |
| `chromeProfiles` | {'int': 3768} |
| `chromeRendererMaxPssKb` | {'int': 3768} |
| `chromeRendererPssKb` | {'int': 3768} |
| `chromeRenderers` | {'int': 3768} |
| `chromeTabs` | {'int': 3768} |
| `chromeTabsProbedProfiles` | {'int': 3768} |
| `chromeUtilityPssKb` | {'int': 3768} |
| `desktopPssKb` | {'int': 3768} |
| `hostPssKb` | {'int': 3768} |
| `initMode` | {'str': 3768} |
| `kind` | {'str': 3768} |
| `memAvailableKb` | {'int': 3768} |
| `memTotalKb` | {'int': 3768} |
| `memoryTuning` | {'bool': 3768} |
| `otherPssKb` | {'int': 3768} |
| `processes` | {'int': 3768} |
| `pssFallbackProcesses` | {'int': 3768} |
| `pssShmemKb` | {'int': 3768} |
| `shmemKb` | {'int': 3768} |
| `systemdProcesses` | {'int': 3768} |
| `systemdPssKb` | {'int': 3768} |
| `tmpfsDevShmKb` | {'int': 3768} |
| `tmpfsOtherKb` | {'int': 3768} |
| `tmpfsRunKb` | {'int': 3768} |
| `tmpfsRunUserKb` | {'int': 3768} |
| `tmpfsTailnetKb` | {'int': 3768} |
| `tmpfsTotalUsedKb` | {'int': 3768} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3768} |
| `boundedLogPssKb` | {'int': 3768} |
| `boxNodeOtherPssKb` | {'int': 3768} |
| `boxSystemPssKb` | {'int': 3768} |
| `cookiePersistPssKb` | {'int': 3768} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3768} |
| `desktopOtherPssKb` | {'int': 3768} |
| `egressTunnelPssKb` | {'int': 3768} |
| `execDaemonPrimaryPssKb` | {'int': 3768} |
| `execDaemonWindowProcesses` | {'int': 3768} |
| `execDaemonWindowPssKb` | {'int': 3768} |
| `exitWatchPssKb` | {'int': 3768} |
| `kind` | {'str': 3768} |
| `memoryTuning` | {'bool': 3768} |
| `memoryWatchPssKb` | {'int': 3768} |
| `picomPssKb` | {'int': 3768} |
| `playwrightServerPssKb` | {'int': 3768} |
| `playwrightWorkerPssKb` | {'int': 3768} |
| `sandHostPssKb` | {'int': 3768} |
| `sessionSyncPssKb` | {'int': 3768} |
| `storeFusePssKb` | {'int': 3768} |
| `supervisorPssKb` | {'int': 3768} |
| `systemdJournaldPssKb` | {'int': 3768} |
| `systemdOtherPssKb` | {'int': 3768} |
| `trustAnchorsPssKb` | {'int': 3768} |
| `uaGovernorPssKb` | {'int': 3768} |
| `unrecognizedNodeProcesses` | {'int': 3768} |
| `unrecognizedNodePssKb` | {'int': 3768} |
| `unrecognizedOtherPssKb` | {'int': 3768} |
| `webBotAuthPssKb` | {'int': 3768} |
| `websockifyPssKb` | {'int': 3768} |
| `windowRouterPssKb` | {'int': 3768} |
| `x11vncPssKb` | {'int': 3768} |
| `xfcePanelPssKb` | {'int': 3768} |
| `xfwm4PssKb` | {'int': 3768} |
| `xvfbPssKb` | {'int': 3768} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 792} |
| `kind` | {'str': 792} |
| `source` | {'str': 792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3768 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
