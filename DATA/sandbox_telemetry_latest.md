# sandbox_telemetry_parse — 2026-12-28 15:37:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=85864 lines=128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 55 |
| `process_role_sample` | 55 |
| `store_fuse_start` | 10 |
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
| `chromeBrowserPssKb` | {'int': 55} |
| `chromeGpuPssKb` | {'int': 55} |
| `chromeOtherPssKb` | {'int': 55} |
| `chromeProcesses` | {'int': 55} |
| `chromeProfiles` | {'int': 55} |
| `chromeRendererMaxPssKb` | {'int': 55} |
| `chromeRendererPssKb` | {'int': 55} |
| `chromeRenderers` | {'int': 55} |
| `chromeTabs` | {'int': 55} |
| `chromeTabsProbedProfiles` | {'int': 55} |
| `chromeUtilityPssKb` | {'int': 55} |
| `desktopPssKb` | {'int': 55} |
| `hostPssKb` | {'int': 55} |
| `initMode` | {'str': 55} |
| `kind` | {'str': 55} |
| `memAvailableKb` | {'int': 55} |
| `memTotalKb` | {'int': 55} |
| `memoryTuning` | {'bool': 55} |
| `otherPssKb` | {'int': 55} |
| `processes` | {'int': 55} |
| `pssFallbackProcesses` | {'int': 55} |
| `pssShmemKb` | {'int': 55} |
| `shmemKb` | {'int': 55} |
| `systemdProcesses` | {'int': 55} |
| `systemdPssKb` | {'int': 55} |
| `tmpfsDevShmKb` | {'int': 55} |
| `tmpfsOtherKb` | {'int': 55} |
| `tmpfsRunKb` | {'int': 55} |
| `tmpfsRunUserKb` | {'int': 55} |
| `tmpfsTailnetKb` | {'int': 55} |
| `tmpfsTotalUsedKb` | {'int': 55} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 55} |
| `boundedLogPssKb` | {'int': 55} |
| `boxNodeOtherPssKb` | {'int': 55} |
| `boxSystemPssKb` | {'int': 55} |
| `cookiePersistPssKb` | {'int': 55} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 55} |
| `desktopOtherPssKb` | {'int': 55} |
| `egressTunnelPssKb` | {'int': 55} |
| `execDaemonPrimaryPssKb` | {'int': 55} |
| `execDaemonWindowProcesses` | {'int': 55} |
| `execDaemonWindowPssKb` | {'int': 55} |
| `exitWatchPssKb` | {'int': 55} |
| `kind` | {'str': 55} |
| `memoryTuning` | {'bool': 55} |
| `memoryWatchPssKb` | {'int': 55} |
| `picomPssKb` | {'int': 55} |
| `playwrightServerPssKb` | {'int': 55} |
| `playwrightWorkerPssKb` | {'int': 55} |
| `sandHostPssKb` | {'int': 55} |
| `sessionSyncPssKb` | {'int': 55} |
| `storeFusePssKb` | {'int': 55} |
| `supervisorPssKb` | {'int': 55} |
| `systemdJournaldPssKb` | {'int': 55} |
| `systemdOtherPssKb` | {'int': 55} |
| `trustAnchorsPssKb` | {'int': 55} |
| `uaGovernorPssKb` | {'int': 55} |
| `unrecognizedNodeProcesses` | {'int': 55} |
| `unrecognizedNodePssKb` | {'int': 55} |
| `unrecognizedOtherPssKb` | {'int': 55} |
| `webBotAuthPssKb` | {'int': 55} |
| `websockifyPssKb` | {'int': 55} |
| `windowRouterPssKb` | {'int': 55} |
| `x11vncPssKb` | {'int': 55} |
| `xfcePanelPssKb` | {'int': 55} |
| `xfwm4PssKb` | {'int': 55} |
| `xvfbPssKb` | {'int': 55} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 10} |
| `kind` | {'str': 10} |
| `source` | {'str': 10} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=55 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
