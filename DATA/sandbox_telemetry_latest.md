# sandbox_telemetry_parse — 2026-12-31 12:19:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4648696 lines=6614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3000 |
| `process_role_sample` | 3000 |
| `store_fuse_start` | 602 |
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
| `chromeBrowserPssKb` | {'int': 3000} |
| `chromeGpuPssKb` | {'int': 3000} |
| `chromeOtherPssKb` | {'int': 3000} |
| `chromeProcesses` | {'int': 3000} |
| `chromeProfiles` | {'int': 3000} |
| `chromeRendererMaxPssKb` | {'int': 3000} |
| `chromeRendererPssKb` | {'int': 3000} |
| `chromeRenderers` | {'int': 3000} |
| `chromeTabs` | {'int': 3000} |
| `chromeTabsProbedProfiles` | {'int': 3000} |
| `chromeUtilityPssKb` | {'int': 3000} |
| `desktopPssKb` | {'int': 3000} |
| `hostPssKb` | {'int': 3000} |
| `initMode` | {'str': 3000} |
| `kind` | {'str': 3000} |
| `memAvailableKb` | {'int': 3000} |
| `memTotalKb` | {'int': 3000} |
| `memoryTuning` | {'bool': 3000} |
| `otherPssKb` | {'int': 3000} |
| `processes` | {'int': 3000} |
| `pssFallbackProcesses` | {'int': 3000} |
| `pssShmemKb` | {'int': 3000} |
| `shmemKb` | {'int': 3000} |
| `systemdProcesses` | {'int': 3000} |
| `systemdPssKb` | {'int': 3000} |
| `tmpfsDevShmKb` | {'int': 3000} |
| `tmpfsOtherKb` | {'int': 3000} |
| `tmpfsRunKb` | {'int': 3000} |
| `tmpfsRunUserKb` | {'int': 3000} |
| `tmpfsTailnetKb` | {'int': 3000} |
| `tmpfsTotalUsedKb` | {'int': 3000} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3000} |
| `boundedLogPssKb` | {'int': 3000} |
| `boxNodeOtherPssKb` | {'int': 3000} |
| `boxSystemPssKb` | {'int': 3000} |
| `cookiePersistPssKb` | {'int': 3000} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3000} |
| `desktopOtherPssKb` | {'int': 3000} |
| `egressTunnelPssKb` | {'int': 3000} |
| `execDaemonPrimaryPssKb` | {'int': 3000} |
| `execDaemonWindowProcesses` | {'int': 3000} |
| `execDaemonWindowPssKb` | {'int': 3000} |
| `exitWatchPssKb` | {'int': 3000} |
| `kind` | {'str': 3000} |
| `memoryTuning` | {'bool': 3000} |
| `memoryWatchPssKb` | {'int': 3000} |
| `picomPssKb` | {'int': 3000} |
| `playwrightServerPssKb` | {'int': 3000} |
| `playwrightWorkerPssKb` | {'int': 3000} |
| `sandHostPssKb` | {'int': 3000} |
| `sessionSyncPssKb` | {'int': 3000} |
| `storeFusePssKb` | {'int': 3000} |
| `supervisorPssKb` | {'int': 3000} |
| `systemdJournaldPssKb` | {'int': 3000} |
| `systemdOtherPssKb` | {'int': 3000} |
| `trustAnchorsPssKb` | {'int': 3000} |
| `uaGovernorPssKb` | {'int': 3000} |
| `unrecognizedNodeProcesses` | {'int': 3000} |
| `unrecognizedNodePssKb` | {'int': 3000} |
| `unrecognizedOtherPssKb` | {'int': 3000} |
| `webBotAuthPssKb` | {'int': 3000} |
| `websockifyPssKb` | {'int': 3000} |
| `windowRouterPssKb` | {'int': 3000} |
| `x11vncPssKb` | {'int': 3000} |
| `xfcePanelPssKb` | {'int': 3000} |
| `xfwm4PssKb` | {'int': 3000} |
| `xvfbPssKb` | {'int': 3000} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 602} |
| `kind` | {'str': 602} |
| `source` | {'str': 602} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3000 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
