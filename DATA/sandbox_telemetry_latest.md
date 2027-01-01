# sandbox_telemetry_parse — 2027-01-01 19:59:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6658857 lines=9518
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4295 |
| `process_role_sample` | 4295 |
| `store_fuse_start` | 916 |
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
| `chromeBrowserPssKb` | {'int': 4295} |
| `chromeGpuPssKb` | {'int': 4295} |
| `chromeOtherPssKb` | {'int': 4295} |
| `chromeProcesses` | {'int': 4295} |
| `chromeProfiles` | {'int': 4295} |
| `chromeRendererMaxPssKb` | {'int': 4295} |
| `chromeRendererPssKb` | {'int': 4295} |
| `chromeRenderers` | {'int': 4295} |
| `chromeTabs` | {'int': 4295} |
| `chromeTabsProbedProfiles` | {'int': 4295} |
| `chromeUtilityPssKb` | {'int': 4295} |
| `desktopPssKb` | {'int': 4295} |
| `hostPssKb` | {'int': 4295} |
| `initMode` | {'str': 4295} |
| `kind` | {'str': 4295} |
| `memAvailableKb` | {'int': 4295} |
| `memTotalKb` | {'int': 4295} |
| `memoryTuning` | {'bool': 4295} |
| `otherPssKb` | {'int': 4295} |
| `processes` | {'int': 4295} |
| `pssFallbackProcesses` | {'int': 4295} |
| `pssShmemKb` | {'int': 4295} |
| `shmemKb` | {'int': 4295} |
| `systemdProcesses` | {'int': 4295} |
| `systemdPssKb` | {'int': 4295} |
| `tmpfsDevShmKb` | {'int': 4295} |
| `tmpfsOtherKb` | {'int': 4295} |
| `tmpfsRunKb` | {'int': 4295} |
| `tmpfsRunUserKb` | {'int': 4295} |
| `tmpfsTailnetKb` | {'int': 4295} |
| `tmpfsTotalUsedKb` | {'int': 4295} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4295} |
| `boundedLogPssKb` | {'int': 4295} |
| `boxNodeOtherPssKb` | {'int': 4295} |
| `boxSystemPssKb` | {'int': 4295} |
| `cookiePersistPssKb` | {'int': 4295} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4295} |
| `desktopOtherPssKb` | {'int': 4295} |
| `egressTunnelPssKb` | {'int': 4295} |
| `execDaemonPrimaryPssKb` | {'int': 4295} |
| `execDaemonWindowProcesses` | {'int': 4295} |
| `execDaemonWindowPssKb` | {'int': 4295} |
| `exitWatchPssKb` | {'int': 4295} |
| `kind` | {'str': 4295} |
| `memoryTuning` | {'bool': 4295} |
| `memoryWatchPssKb` | {'int': 4295} |
| `picomPssKb` | {'int': 4295} |
| `playwrightServerPssKb` | {'int': 4295} |
| `playwrightWorkerPssKb` | {'int': 4295} |
| `sandHostPssKb` | {'int': 4295} |
| `sessionSyncPssKb` | {'int': 4295} |
| `storeFusePssKb` | {'int': 4295} |
| `supervisorPssKb` | {'int': 4295} |
| `systemdJournaldPssKb` | {'int': 4295} |
| `systemdOtherPssKb` | {'int': 4295} |
| `trustAnchorsPssKb` | {'int': 4295} |
| `uaGovernorPssKb` | {'int': 4295} |
| `unrecognizedNodeProcesses` | {'int': 4295} |
| `unrecognizedNodePssKb` | {'int': 4295} |
| `unrecognizedOtherPssKb` | {'int': 4295} |
| `webBotAuthPssKb` | {'int': 4295} |
| `websockifyPssKb` | {'int': 4295} |
| `windowRouterPssKb` | {'int': 4295} |
| `x11vncPssKb` | {'int': 4295} |
| `xfcePanelPssKb` | {'int': 4295} |
| `xfwm4PssKb` | {'int': 4295} |
| `xvfbPssKb` | {'int': 4295} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 916} |
| `kind` | {'str': 916} |
| `source` | {'str': 916} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4295 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
