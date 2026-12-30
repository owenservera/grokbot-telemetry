# sandbox_telemetry_parse — 2026-12-30 03:32:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2491129 lines=3538
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1608 |
| `process_role_sample` | 1608 |
| `store_fuse_start` | 314 |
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
| `chromeBrowserPssKb` | {'int': 1608} |
| `chromeGpuPssKb` | {'int': 1608} |
| `chromeOtherPssKb` | {'int': 1608} |
| `chromeProcesses` | {'int': 1608} |
| `chromeProfiles` | {'int': 1608} |
| `chromeRendererMaxPssKb` | {'int': 1608} |
| `chromeRendererPssKb` | {'int': 1608} |
| `chromeRenderers` | {'int': 1608} |
| `chromeTabs` | {'int': 1608} |
| `chromeTabsProbedProfiles` | {'int': 1608} |
| `chromeUtilityPssKb` | {'int': 1608} |
| `desktopPssKb` | {'int': 1608} |
| `hostPssKb` | {'int': 1608} |
| `initMode` | {'str': 1608} |
| `kind` | {'str': 1608} |
| `memAvailableKb` | {'int': 1608} |
| `memTotalKb` | {'int': 1608} |
| `memoryTuning` | {'bool': 1608} |
| `otherPssKb` | {'int': 1608} |
| `processes` | {'int': 1608} |
| `pssFallbackProcesses` | {'int': 1608} |
| `pssShmemKb` | {'int': 1608} |
| `shmemKb` | {'int': 1608} |
| `systemdProcesses` | {'int': 1608} |
| `systemdPssKb` | {'int': 1608} |
| `tmpfsDevShmKb` | {'int': 1608} |
| `tmpfsOtherKb` | {'int': 1608} |
| `tmpfsRunKb` | {'int': 1608} |
| `tmpfsRunUserKb` | {'int': 1608} |
| `tmpfsTailnetKb` | {'int': 1608} |
| `tmpfsTotalUsedKb` | {'int': 1608} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1608} |
| `boundedLogPssKb` | {'int': 1608} |
| `boxNodeOtherPssKb` | {'int': 1608} |
| `boxSystemPssKb` | {'int': 1608} |
| `cookiePersistPssKb` | {'int': 1608} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1608} |
| `desktopOtherPssKb` | {'int': 1608} |
| `egressTunnelPssKb` | {'int': 1608} |
| `execDaemonPrimaryPssKb` | {'int': 1608} |
| `execDaemonWindowProcesses` | {'int': 1608} |
| `execDaemonWindowPssKb` | {'int': 1608} |
| `exitWatchPssKb` | {'int': 1608} |
| `kind` | {'str': 1608} |
| `memoryTuning` | {'bool': 1608} |
| `memoryWatchPssKb` | {'int': 1608} |
| `picomPssKb` | {'int': 1608} |
| `playwrightServerPssKb` | {'int': 1608} |
| `playwrightWorkerPssKb` | {'int': 1608} |
| `sandHostPssKb` | {'int': 1608} |
| `sessionSyncPssKb` | {'int': 1608} |
| `storeFusePssKb` | {'int': 1608} |
| `supervisorPssKb` | {'int': 1608} |
| `systemdJournaldPssKb` | {'int': 1608} |
| `systemdOtherPssKb` | {'int': 1608} |
| `trustAnchorsPssKb` | {'int': 1608} |
| `uaGovernorPssKb` | {'int': 1608} |
| `unrecognizedNodeProcesses` | {'int': 1608} |
| `unrecognizedNodePssKb` | {'int': 1608} |
| `unrecognizedOtherPssKb` | {'int': 1608} |
| `webBotAuthPssKb` | {'int': 1608} |
| `websockifyPssKb` | {'int': 1608} |
| `windowRouterPssKb` | {'int': 1608} |
| `x11vncPssKb` | {'int': 1608} |
| `xfcePanelPssKb` | {'int': 1608} |
| `xfwm4PssKb` | {'int': 1608} |
| `xvfbPssKb` | {'int': 1608} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 314} |
| `kind` | {'str': 314} |
| `source` | {'str': 314} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1608 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
