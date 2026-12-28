# sandbox_telemetry_parse — 2026-12-28 15:32:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=82723 lines=123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 53 |
| `process_role_sample` | 53 |
| `store_fuse_start` | 9 |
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
| `chromeBrowserPssKb` | {'int': 53} |
| `chromeGpuPssKb` | {'int': 53} |
| `chromeOtherPssKb` | {'int': 53} |
| `chromeProcesses` | {'int': 53} |
| `chromeProfiles` | {'int': 53} |
| `chromeRendererMaxPssKb` | {'int': 53} |
| `chromeRendererPssKb` | {'int': 53} |
| `chromeRenderers` | {'int': 53} |
| `chromeTabs` | {'int': 53} |
| `chromeTabsProbedProfiles` | {'int': 53} |
| `chromeUtilityPssKb` | {'int': 53} |
| `desktopPssKb` | {'int': 53} |
| `hostPssKb` | {'int': 53} |
| `initMode` | {'str': 53} |
| `kind` | {'str': 53} |
| `memAvailableKb` | {'int': 53} |
| `memTotalKb` | {'int': 53} |
| `memoryTuning` | {'bool': 53} |
| `otherPssKb` | {'int': 53} |
| `processes` | {'int': 53} |
| `pssFallbackProcesses` | {'int': 53} |
| `pssShmemKb` | {'int': 53} |
| `shmemKb` | {'int': 53} |
| `systemdProcesses` | {'int': 53} |
| `systemdPssKb` | {'int': 53} |
| `tmpfsDevShmKb` | {'int': 53} |
| `tmpfsOtherKb` | {'int': 53} |
| `tmpfsRunKb` | {'int': 53} |
| `tmpfsRunUserKb` | {'int': 53} |
| `tmpfsTailnetKb` | {'int': 53} |
| `tmpfsTotalUsedKb` | {'int': 53} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 53} |
| `boundedLogPssKb` | {'int': 53} |
| `boxNodeOtherPssKb` | {'int': 53} |
| `boxSystemPssKb` | {'int': 53} |
| `cookiePersistPssKb` | {'int': 53} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 53} |
| `desktopOtherPssKb` | {'int': 53} |
| `egressTunnelPssKb` | {'int': 53} |
| `execDaemonPrimaryPssKb` | {'int': 53} |
| `execDaemonWindowProcesses` | {'int': 53} |
| `execDaemonWindowPssKb` | {'int': 53} |
| `exitWatchPssKb` | {'int': 53} |
| `kind` | {'str': 53} |
| `memoryTuning` | {'bool': 53} |
| `memoryWatchPssKb` | {'int': 53} |
| `picomPssKb` | {'int': 53} |
| `playwrightServerPssKb` | {'int': 53} |
| `playwrightWorkerPssKb` | {'int': 53} |
| `sandHostPssKb` | {'int': 53} |
| `sessionSyncPssKb` | {'int': 53} |
| `storeFusePssKb` | {'int': 53} |
| `supervisorPssKb` | {'int': 53} |
| `systemdJournaldPssKb` | {'int': 53} |
| `systemdOtherPssKb` | {'int': 53} |
| `trustAnchorsPssKb` | {'int': 53} |
| `uaGovernorPssKb` | {'int': 53} |
| `unrecognizedNodeProcesses` | {'int': 53} |
| `unrecognizedNodePssKb` | {'int': 53} |
| `unrecognizedOtherPssKb` | {'int': 53} |
| `webBotAuthPssKb` | {'int': 53} |
| `websockifyPssKb` | {'int': 53} |
| `windowRouterPssKb` | {'int': 53} |
| `x11vncPssKb` | {'int': 53} |
| `xfcePanelPssKb` | {'int': 53} |
| `xfwm4PssKb` | {'int': 53} |
| `xvfbPssKb` | {'int': 53} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 9} |
| `kind` | {'str': 9} |
| `source` | {'str': 9} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=53 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
