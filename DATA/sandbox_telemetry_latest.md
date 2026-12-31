# sandbox_telemetry_parse — 2026-12-31 12:36:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4662731 lines=6635
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3009 |
| `process_role_sample` | 3009 |
| `store_fuse_start` | 605 |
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
| `chromeBrowserPssKb` | {'int': 3009} |
| `chromeGpuPssKb` | {'int': 3009} |
| `chromeOtherPssKb` | {'int': 3009} |
| `chromeProcesses` | {'int': 3009} |
| `chromeProfiles` | {'int': 3009} |
| `chromeRendererMaxPssKb` | {'int': 3009} |
| `chromeRendererPssKb` | {'int': 3009} |
| `chromeRenderers` | {'int': 3009} |
| `chromeTabs` | {'int': 3009} |
| `chromeTabsProbedProfiles` | {'int': 3009} |
| `chromeUtilityPssKb` | {'int': 3009} |
| `desktopPssKb` | {'int': 3009} |
| `hostPssKb` | {'int': 3009} |
| `initMode` | {'str': 3009} |
| `kind` | {'str': 3009} |
| `memAvailableKb` | {'int': 3009} |
| `memTotalKb` | {'int': 3009} |
| `memoryTuning` | {'bool': 3009} |
| `otherPssKb` | {'int': 3009} |
| `processes` | {'int': 3009} |
| `pssFallbackProcesses` | {'int': 3009} |
| `pssShmemKb` | {'int': 3009} |
| `shmemKb` | {'int': 3009} |
| `systemdProcesses` | {'int': 3009} |
| `systemdPssKb` | {'int': 3009} |
| `tmpfsDevShmKb` | {'int': 3009} |
| `tmpfsOtherKb` | {'int': 3009} |
| `tmpfsRunKb` | {'int': 3009} |
| `tmpfsRunUserKb` | {'int': 3009} |
| `tmpfsTailnetKb` | {'int': 3009} |
| `tmpfsTotalUsedKb` | {'int': 3009} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3009} |
| `boundedLogPssKb` | {'int': 3009} |
| `boxNodeOtherPssKb` | {'int': 3009} |
| `boxSystemPssKb` | {'int': 3009} |
| `cookiePersistPssKb` | {'int': 3009} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3009} |
| `desktopOtherPssKb` | {'int': 3009} |
| `egressTunnelPssKb` | {'int': 3009} |
| `execDaemonPrimaryPssKb` | {'int': 3009} |
| `execDaemonWindowProcesses` | {'int': 3009} |
| `execDaemonWindowPssKb` | {'int': 3009} |
| `exitWatchPssKb` | {'int': 3009} |
| `kind` | {'str': 3009} |
| `memoryTuning` | {'bool': 3009} |
| `memoryWatchPssKb` | {'int': 3009} |
| `picomPssKb` | {'int': 3009} |
| `playwrightServerPssKb` | {'int': 3009} |
| `playwrightWorkerPssKb` | {'int': 3009} |
| `sandHostPssKb` | {'int': 3009} |
| `sessionSyncPssKb` | {'int': 3009} |
| `storeFusePssKb` | {'int': 3009} |
| `supervisorPssKb` | {'int': 3009} |
| `systemdJournaldPssKb` | {'int': 3009} |
| `systemdOtherPssKb` | {'int': 3009} |
| `trustAnchorsPssKb` | {'int': 3009} |
| `uaGovernorPssKb` | {'int': 3009} |
| `unrecognizedNodeProcesses` | {'int': 3009} |
| `unrecognizedNodePssKb` | {'int': 3009} |
| `unrecognizedOtherPssKb` | {'int': 3009} |
| `webBotAuthPssKb` | {'int': 3009} |
| `websockifyPssKb` | {'int': 3009} |
| `windowRouterPssKb` | {'int': 3009} |
| `x11vncPssKb` | {'int': 3009} |
| `xfcePanelPssKb` | {'int': 3009} |
| `xfwm4PssKb` | {'int': 3009} |
| `xvfbPssKb` | {'int': 3009} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 605} |
| `kind` | {'str': 605} |
| `source` | {'str': 605} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3009 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
