# sandbox_telemetry_parse — 2027-01-01 17:15:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6492467 lines=9274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4188 |
| `process_role_sample` | 4188 |
| `store_fuse_start` | 886 |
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
| `chromeBrowserPssKb` | {'int': 4188} |
| `chromeGpuPssKb` | {'int': 4188} |
| `chromeOtherPssKb` | {'int': 4188} |
| `chromeProcesses` | {'int': 4188} |
| `chromeProfiles` | {'int': 4188} |
| `chromeRendererMaxPssKb` | {'int': 4188} |
| `chromeRendererPssKb` | {'int': 4188} |
| `chromeRenderers` | {'int': 4188} |
| `chromeTabs` | {'int': 4188} |
| `chromeTabsProbedProfiles` | {'int': 4188} |
| `chromeUtilityPssKb` | {'int': 4188} |
| `desktopPssKb` | {'int': 4188} |
| `hostPssKb` | {'int': 4188} |
| `initMode` | {'str': 4188} |
| `kind` | {'str': 4188} |
| `memAvailableKb` | {'int': 4188} |
| `memTotalKb` | {'int': 4188} |
| `memoryTuning` | {'bool': 4188} |
| `otherPssKb` | {'int': 4188} |
| `processes` | {'int': 4188} |
| `pssFallbackProcesses` | {'int': 4188} |
| `pssShmemKb` | {'int': 4188} |
| `shmemKb` | {'int': 4188} |
| `systemdProcesses` | {'int': 4188} |
| `systemdPssKb` | {'int': 4188} |
| `tmpfsDevShmKb` | {'int': 4188} |
| `tmpfsOtherKb` | {'int': 4188} |
| `tmpfsRunKb` | {'int': 4188} |
| `tmpfsRunUserKb` | {'int': 4188} |
| `tmpfsTailnetKb` | {'int': 4188} |
| `tmpfsTotalUsedKb` | {'int': 4188} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4188} |
| `boundedLogPssKb` | {'int': 4188} |
| `boxNodeOtherPssKb` | {'int': 4188} |
| `boxSystemPssKb` | {'int': 4188} |
| `cookiePersistPssKb` | {'int': 4188} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4188} |
| `desktopOtherPssKb` | {'int': 4188} |
| `egressTunnelPssKb` | {'int': 4188} |
| `execDaemonPrimaryPssKb` | {'int': 4188} |
| `execDaemonWindowProcesses` | {'int': 4188} |
| `execDaemonWindowPssKb` | {'int': 4188} |
| `exitWatchPssKb` | {'int': 4188} |
| `kind` | {'str': 4188} |
| `memoryTuning` | {'bool': 4188} |
| `memoryWatchPssKb` | {'int': 4188} |
| `picomPssKb` | {'int': 4188} |
| `playwrightServerPssKb` | {'int': 4188} |
| `playwrightWorkerPssKb` | {'int': 4188} |
| `sandHostPssKb` | {'int': 4188} |
| `sessionSyncPssKb` | {'int': 4188} |
| `storeFusePssKb` | {'int': 4188} |
| `supervisorPssKb` | {'int': 4188} |
| `systemdJournaldPssKb` | {'int': 4188} |
| `systemdOtherPssKb` | {'int': 4188} |
| `trustAnchorsPssKb` | {'int': 4188} |
| `uaGovernorPssKb` | {'int': 4188} |
| `unrecognizedNodeProcesses` | {'int': 4188} |
| `unrecognizedNodePssKb` | {'int': 4188} |
| `unrecognizedOtherPssKb` | {'int': 4188} |
| `webBotAuthPssKb` | {'int': 4188} |
| `websockifyPssKb` | {'int': 4188} |
| `windowRouterPssKb` | {'int': 4188} |
| `x11vncPssKb` | {'int': 4188} |
| `xfcePanelPssKb` | {'int': 4188} |
| `xfwm4PssKb` | {'int': 4188} |
| `xvfbPssKb` | {'int': 4188} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 886} |
| `kind` | {'str': 886} |
| `source` | {'str': 886} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4188 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
