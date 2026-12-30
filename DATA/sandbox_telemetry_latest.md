# sandbox_telemetry_parse — 2026-12-30 11:37:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3034734 lines=4308
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1959 |
| `process_role_sample` | 1959 |
| `store_fuse_start` | 382 |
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
| `chromeBrowserPssKb` | {'int': 1959} |
| `chromeGpuPssKb` | {'int': 1959} |
| `chromeOtherPssKb` | {'int': 1959} |
| `chromeProcesses` | {'int': 1959} |
| `chromeProfiles` | {'int': 1959} |
| `chromeRendererMaxPssKb` | {'int': 1959} |
| `chromeRendererPssKb` | {'int': 1959} |
| `chromeRenderers` | {'int': 1959} |
| `chromeTabs` | {'int': 1959} |
| `chromeTabsProbedProfiles` | {'int': 1959} |
| `chromeUtilityPssKb` | {'int': 1959} |
| `desktopPssKb` | {'int': 1959} |
| `hostPssKb` | {'int': 1959} |
| `initMode` | {'str': 1959} |
| `kind` | {'str': 1959} |
| `memAvailableKb` | {'int': 1959} |
| `memTotalKb` | {'int': 1959} |
| `memoryTuning` | {'bool': 1959} |
| `otherPssKb` | {'int': 1959} |
| `processes` | {'int': 1959} |
| `pssFallbackProcesses` | {'int': 1959} |
| `pssShmemKb` | {'int': 1959} |
| `shmemKb` | {'int': 1959} |
| `systemdProcesses` | {'int': 1959} |
| `systemdPssKb` | {'int': 1959} |
| `tmpfsDevShmKb` | {'int': 1959} |
| `tmpfsOtherKb` | {'int': 1959} |
| `tmpfsRunKb` | {'int': 1959} |
| `tmpfsRunUserKb` | {'int': 1959} |
| `tmpfsTailnetKb` | {'int': 1959} |
| `tmpfsTotalUsedKb` | {'int': 1959} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1959} |
| `boundedLogPssKb` | {'int': 1959} |
| `boxNodeOtherPssKb` | {'int': 1959} |
| `boxSystemPssKb` | {'int': 1959} |
| `cookiePersistPssKb` | {'int': 1959} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1959} |
| `desktopOtherPssKb` | {'int': 1959} |
| `egressTunnelPssKb` | {'int': 1959} |
| `execDaemonPrimaryPssKb` | {'int': 1959} |
| `execDaemonWindowProcesses` | {'int': 1959} |
| `execDaemonWindowPssKb` | {'int': 1959} |
| `exitWatchPssKb` | {'int': 1959} |
| `kind` | {'str': 1959} |
| `memoryTuning` | {'bool': 1959} |
| `memoryWatchPssKb` | {'int': 1959} |
| `picomPssKb` | {'int': 1959} |
| `playwrightServerPssKb` | {'int': 1959} |
| `playwrightWorkerPssKb` | {'int': 1959} |
| `sandHostPssKb` | {'int': 1959} |
| `sessionSyncPssKb` | {'int': 1959} |
| `storeFusePssKb` | {'int': 1959} |
| `supervisorPssKb` | {'int': 1959} |
| `systemdJournaldPssKb` | {'int': 1959} |
| `systemdOtherPssKb` | {'int': 1959} |
| `trustAnchorsPssKb` | {'int': 1959} |
| `uaGovernorPssKb` | {'int': 1959} |
| `unrecognizedNodeProcesses` | {'int': 1959} |
| `unrecognizedNodePssKb` | {'int': 1959} |
| `unrecognizedOtherPssKb` | {'int': 1959} |
| `webBotAuthPssKb` | {'int': 1959} |
| `websockifyPssKb` | {'int': 1959} |
| `windowRouterPssKb` | {'int': 1959} |
| `x11vncPssKb` | {'int': 1959} |
| `xfcePanelPssKb` | {'int': 1959} |
| `xfwm4PssKb` | {'int': 1959} |
| `xvfbPssKb` | {'int': 1959} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 382} |
| `kind` | {'str': 382} |
| `source` | {'str': 382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1959 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
