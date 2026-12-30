# sandbox_telemetry_parse — 2026-12-30 05:56:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2656704 lines=3771
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1715 |
| `process_role_sample` | 1715 |
| `store_fuse_start` | 333 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1715} |
| `chromeGpuPssKb` | {'int': 1715} |
| `chromeOtherPssKb` | {'int': 1715} |
| `chromeProcesses` | {'int': 1715} |
| `chromeProfiles` | {'int': 1715} |
| `chromeRendererMaxPssKb` | {'int': 1715} |
| `chromeRendererPssKb` | {'int': 1715} |
| `chromeRenderers` | {'int': 1715} |
| `chromeTabs` | {'int': 1715} |
| `chromeTabsProbedProfiles` | {'int': 1715} |
| `chromeUtilityPssKb` | {'int': 1715} |
| `desktopPssKb` | {'int': 1715} |
| `hostPssKb` | {'int': 1715} |
| `initMode` | {'str': 1715} |
| `kind` | {'str': 1715} |
| `memAvailableKb` | {'int': 1715} |
| `memTotalKb` | {'int': 1715} |
| `memoryTuning` | {'bool': 1715} |
| `otherPssKb` | {'int': 1715} |
| `processes` | {'int': 1715} |
| `pssFallbackProcesses` | {'int': 1715} |
| `pssShmemKb` | {'int': 1715} |
| `shmemKb` | {'int': 1715} |
| `systemdProcesses` | {'int': 1715} |
| `systemdPssKb` | {'int': 1715} |
| `tmpfsDevShmKb` | {'int': 1715} |
| `tmpfsOtherKb` | {'int': 1715} |
| `tmpfsRunKb` | {'int': 1715} |
| `tmpfsRunUserKb` | {'int': 1715} |
| `tmpfsTailnetKb` | {'int': 1715} |
| `tmpfsTotalUsedKb` | {'int': 1715} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1715} |
| `boundedLogPssKb` | {'int': 1715} |
| `boxNodeOtherPssKb` | {'int': 1715} |
| `boxSystemPssKb` | {'int': 1715} |
| `cookiePersistPssKb` | {'int': 1715} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1715} |
| `desktopOtherPssKb` | {'int': 1715} |
| `egressTunnelPssKb` | {'int': 1715} |
| `execDaemonPrimaryPssKb` | {'int': 1715} |
| `execDaemonWindowProcesses` | {'int': 1715} |
| `execDaemonWindowPssKb` | {'int': 1715} |
| `exitWatchPssKb` | {'int': 1715} |
| `kind` | {'str': 1715} |
| `memoryTuning` | {'bool': 1715} |
| `memoryWatchPssKb` | {'int': 1715} |
| `picomPssKb` | {'int': 1715} |
| `playwrightServerPssKb` | {'int': 1715} |
| `playwrightWorkerPssKb` | {'int': 1715} |
| `sandHostPssKb` | {'int': 1715} |
| `sessionSyncPssKb` | {'int': 1715} |
| `storeFusePssKb` | {'int': 1715} |
| `supervisorPssKb` | {'int': 1715} |
| `systemdJournaldPssKb` | {'int': 1715} |
| `systemdOtherPssKb` | {'int': 1715} |
| `trustAnchorsPssKb` | {'int': 1715} |
| `uaGovernorPssKb` | {'int': 1715} |
| `unrecognizedNodeProcesses` | {'int': 1715} |
| `unrecognizedNodePssKb` | {'int': 1715} |
| `unrecognizedOtherPssKb` | {'int': 1715} |
| `webBotAuthPssKb` | {'int': 1715} |
| `websockifyPssKb` | {'int': 1715} |
| `windowRouterPssKb` | {'int': 1715} |
| `x11vncPssKb` | {'int': 1715} |
| `xfcePanelPssKb` | {'int': 1715} |
| `xfwm4PssKb` | {'int': 1715} |
| `xvfbPssKb` | {'int': 1715} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1715 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
