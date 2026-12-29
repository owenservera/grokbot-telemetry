# sandbox_telemetry_parse — 2026-12-29 15:22:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1666362 lines=2379
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1075 |
| `process_role_sample` | 1075 |
| `store_fuse_start` | 221 |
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
| `chromeBrowserPssKb` | {'int': 1075} |
| `chromeGpuPssKb` | {'int': 1075} |
| `chromeOtherPssKb` | {'int': 1075} |
| `chromeProcesses` | {'int': 1075} |
| `chromeProfiles` | {'int': 1075} |
| `chromeRendererMaxPssKb` | {'int': 1075} |
| `chromeRendererPssKb` | {'int': 1075} |
| `chromeRenderers` | {'int': 1075} |
| `chromeTabs` | {'int': 1075} |
| `chromeTabsProbedProfiles` | {'int': 1075} |
| `chromeUtilityPssKb` | {'int': 1075} |
| `desktopPssKb` | {'int': 1075} |
| `hostPssKb` | {'int': 1075} |
| `initMode` | {'str': 1075} |
| `kind` | {'str': 1075} |
| `memAvailableKb` | {'int': 1075} |
| `memTotalKb` | {'int': 1075} |
| `memoryTuning` | {'bool': 1075} |
| `otherPssKb` | {'int': 1075} |
| `processes` | {'int': 1075} |
| `pssFallbackProcesses` | {'int': 1075} |
| `pssShmemKb` | {'int': 1075} |
| `shmemKb` | {'int': 1075} |
| `systemdProcesses` | {'int': 1075} |
| `systemdPssKb` | {'int': 1075} |
| `tmpfsDevShmKb` | {'int': 1075} |
| `tmpfsOtherKb` | {'int': 1075} |
| `tmpfsRunKb` | {'int': 1075} |
| `tmpfsRunUserKb` | {'int': 1075} |
| `tmpfsTailnetKb` | {'int': 1075} |
| `tmpfsTotalUsedKb` | {'int': 1075} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1075} |
| `boundedLogPssKb` | {'int': 1075} |
| `boxNodeOtherPssKb` | {'int': 1075} |
| `boxSystemPssKb` | {'int': 1075} |
| `cookiePersistPssKb` | {'int': 1075} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1075} |
| `desktopOtherPssKb` | {'int': 1075} |
| `egressTunnelPssKb` | {'int': 1075} |
| `execDaemonPrimaryPssKb` | {'int': 1075} |
| `execDaemonWindowProcesses` | {'int': 1075} |
| `execDaemonWindowPssKb` | {'int': 1075} |
| `exitWatchPssKb` | {'int': 1075} |
| `kind` | {'str': 1075} |
| `memoryTuning` | {'bool': 1075} |
| `memoryWatchPssKb` | {'int': 1075} |
| `picomPssKb` | {'int': 1075} |
| `playwrightServerPssKb` | {'int': 1075} |
| `playwrightWorkerPssKb` | {'int': 1075} |
| `sandHostPssKb` | {'int': 1075} |
| `sessionSyncPssKb` | {'int': 1075} |
| `storeFusePssKb` | {'int': 1075} |
| `supervisorPssKb` | {'int': 1075} |
| `systemdJournaldPssKb` | {'int': 1075} |
| `systemdOtherPssKb` | {'int': 1075} |
| `trustAnchorsPssKb` | {'int': 1075} |
| `uaGovernorPssKb` | {'int': 1075} |
| `unrecognizedNodeProcesses` | {'int': 1075} |
| `unrecognizedNodePssKb` | {'int': 1075} |
| `unrecognizedOtherPssKb` | {'int': 1075} |
| `webBotAuthPssKb` | {'int': 1075} |
| `websockifyPssKb` | {'int': 1075} |
| `windowRouterPssKb` | {'int': 1075} |
| `x11vncPssKb` | {'int': 1075} |
| `xfcePanelPssKb` | {'int': 1075} |
| `xfwm4PssKb` | {'int': 1075} |
| `xvfbPssKb` | {'int': 1075} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 221} |
| `kind` | {'str': 221} |
| `source` | {'str': 221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1075 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
