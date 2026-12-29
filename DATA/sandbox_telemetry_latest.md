# sandbox_telemetry_parse — 2026-12-29 23:07:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2196890 lines=3122
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1418 |
| `process_role_sample` | 1418 |
| `store_fuse_start` | 278 |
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
| `chromeBrowserPssKb` | {'int': 1418} |
| `chromeGpuPssKb` | {'int': 1418} |
| `chromeOtherPssKb` | {'int': 1418} |
| `chromeProcesses` | {'int': 1418} |
| `chromeProfiles` | {'int': 1418} |
| `chromeRendererMaxPssKb` | {'int': 1418} |
| `chromeRendererPssKb` | {'int': 1418} |
| `chromeRenderers` | {'int': 1418} |
| `chromeTabs` | {'int': 1418} |
| `chromeTabsProbedProfiles` | {'int': 1418} |
| `chromeUtilityPssKb` | {'int': 1418} |
| `desktopPssKb` | {'int': 1418} |
| `hostPssKb` | {'int': 1418} |
| `initMode` | {'str': 1418} |
| `kind` | {'str': 1418} |
| `memAvailableKb` | {'int': 1418} |
| `memTotalKb` | {'int': 1418} |
| `memoryTuning` | {'bool': 1418} |
| `otherPssKb` | {'int': 1418} |
| `processes` | {'int': 1418} |
| `pssFallbackProcesses` | {'int': 1418} |
| `pssShmemKb` | {'int': 1418} |
| `shmemKb` | {'int': 1418} |
| `systemdProcesses` | {'int': 1418} |
| `systemdPssKb` | {'int': 1418} |
| `tmpfsDevShmKb` | {'int': 1418} |
| `tmpfsOtherKb` | {'int': 1418} |
| `tmpfsRunKb` | {'int': 1418} |
| `tmpfsRunUserKb` | {'int': 1418} |
| `tmpfsTailnetKb` | {'int': 1418} |
| `tmpfsTotalUsedKb` | {'int': 1418} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1418} |
| `boundedLogPssKb` | {'int': 1418} |
| `boxNodeOtherPssKb` | {'int': 1418} |
| `boxSystemPssKb` | {'int': 1418} |
| `cookiePersistPssKb` | {'int': 1418} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1418} |
| `desktopOtherPssKb` | {'int': 1418} |
| `egressTunnelPssKb` | {'int': 1418} |
| `execDaemonPrimaryPssKb` | {'int': 1418} |
| `execDaemonWindowProcesses` | {'int': 1418} |
| `execDaemonWindowPssKb` | {'int': 1418} |
| `exitWatchPssKb` | {'int': 1418} |
| `kind` | {'str': 1418} |
| `memoryTuning` | {'bool': 1418} |
| `memoryWatchPssKb` | {'int': 1418} |
| `picomPssKb` | {'int': 1418} |
| `playwrightServerPssKb` | {'int': 1418} |
| `playwrightWorkerPssKb` | {'int': 1418} |
| `sandHostPssKb` | {'int': 1418} |
| `sessionSyncPssKb` | {'int': 1418} |
| `storeFusePssKb` | {'int': 1418} |
| `supervisorPssKb` | {'int': 1418} |
| `systemdJournaldPssKb` | {'int': 1418} |
| `systemdOtherPssKb` | {'int': 1418} |
| `trustAnchorsPssKb` | {'int': 1418} |
| `uaGovernorPssKb` | {'int': 1418} |
| `unrecognizedNodeProcesses` | {'int': 1418} |
| `unrecognizedNodePssKb` | {'int': 1418} |
| `unrecognizedOtherPssKb` | {'int': 1418} |
| `webBotAuthPssKb` | {'int': 1418} |
| `websockifyPssKb` | {'int': 1418} |
| `windowRouterPssKb` | {'int': 1418} |
| `x11vncPssKb` | {'int': 1418} |
| `xfcePanelPssKb` | {'int': 1418} |
| `xfwm4PssKb` | {'int': 1418} |
| `xvfbPssKb` | {'int': 1418} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 278} |
| `kind` | {'str': 278} |
| `source` | {'str': 278} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1418 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
