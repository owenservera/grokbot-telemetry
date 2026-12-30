# sandbox_telemetry_parse — 2026-12-30 13:43:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3175636 lines=4507
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2050 |
| `process_role_sample` | 2050 |
| `store_fuse_start` | 399 |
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
| `chromeBrowserPssKb` | {'int': 2050} |
| `chromeGpuPssKb` | {'int': 2050} |
| `chromeOtherPssKb` | {'int': 2050} |
| `chromeProcesses` | {'int': 2050} |
| `chromeProfiles` | {'int': 2050} |
| `chromeRendererMaxPssKb` | {'int': 2050} |
| `chromeRendererPssKb` | {'int': 2050} |
| `chromeRenderers` | {'int': 2050} |
| `chromeTabs` | {'int': 2050} |
| `chromeTabsProbedProfiles` | {'int': 2050} |
| `chromeUtilityPssKb` | {'int': 2050} |
| `desktopPssKb` | {'int': 2050} |
| `hostPssKb` | {'int': 2050} |
| `initMode` | {'str': 2050} |
| `kind` | {'str': 2050} |
| `memAvailableKb` | {'int': 2050} |
| `memTotalKb` | {'int': 2050} |
| `memoryTuning` | {'bool': 2050} |
| `otherPssKb` | {'int': 2050} |
| `processes` | {'int': 2050} |
| `pssFallbackProcesses` | {'int': 2050} |
| `pssShmemKb` | {'int': 2050} |
| `shmemKb` | {'int': 2050} |
| `systemdProcesses` | {'int': 2050} |
| `systemdPssKb` | {'int': 2050} |
| `tmpfsDevShmKb` | {'int': 2050} |
| `tmpfsOtherKb` | {'int': 2050} |
| `tmpfsRunKb` | {'int': 2050} |
| `tmpfsRunUserKb` | {'int': 2050} |
| `tmpfsTailnetKb` | {'int': 2050} |
| `tmpfsTotalUsedKb` | {'int': 2050} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2050} |
| `boundedLogPssKb` | {'int': 2050} |
| `boxNodeOtherPssKb` | {'int': 2050} |
| `boxSystemPssKb` | {'int': 2050} |
| `cookiePersistPssKb` | {'int': 2050} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2050} |
| `desktopOtherPssKb` | {'int': 2050} |
| `egressTunnelPssKb` | {'int': 2050} |
| `execDaemonPrimaryPssKb` | {'int': 2050} |
| `execDaemonWindowProcesses` | {'int': 2050} |
| `execDaemonWindowPssKb` | {'int': 2050} |
| `exitWatchPssKb` | {'int': 2050} |
| `kind` | {'str': 2050} |
| `memoryTuning` | {'bool': 2050} |
| `memoryWatchPssKb` | {'int': 2050} |
| `picomPssKb` | {'int': 2050} |
| `playwrightServerPssKb` | {'int': 2050} |
| `playwrightWorkerPssKb` | {'int': 2050} |
| `sandHostPssKb` | {'int': 2050} |
| `sessionSyncPssKb` | {'int': 2050} |
| `storeFusePssKb` | {'int': 2050} |
| `supervisorPssKb` | {'int': 2050} |
| `systemdJournaldPssKb` | {'int': 2050} |
| `systemdOtherPssKb` | {'int': 2050} |
| `trustAnchorsPssKb` | {'int': 2050} |
| `uaGovernorPssKb` | {'int': 2050} |
| `unrecognizedNodeProcesses` | {'int': 2050} |
| `unrecognizedNodePssKb` | {'int': 2050} |
| `unrecognizedOtherPssKb` | {'int': 2050} |
| `webBotAuthPssKb` | {'int': 2050} |
| `websockifyPssKb` | {'int': 2050} |
| `windowRouterPssKb` | {'int': 2050} |
| `x11vncPssKb` | {'int': 2050} |
| `xfcePanelPssKb` | {'int': 2050} |
| `xfwm4PssKb` | {'int': 2050} |
| `xvfbPssKb` | {'int': 2050} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 399} |
| `kind` | {'str': 399} |
| `source` | {'str': 399} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2050 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
