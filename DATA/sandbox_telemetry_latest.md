# sandbox_telemetry_parse — 2026-12-31 00:11:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3861232 lines=5490
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2492 |
| `process_role_sample` | 2492 |
| `store_fuse_start` | 494 |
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
| `chromeBrowserPssKb` | {'int': 2492} |
| `chromeGpuPssKb` | {'int': 2492} |
| `chromeOtherPssKb` | {'int': 2492} |
| `chromeProcesses` | {'int': 2492} |
| `chromeProfiles` | {'int': 2492} |
| `chromeRendererMaxPssKb` | {'int': 2492} |
| `chromeRendererPssKb` | {'int': 2492} |
| `chromeRenderers` | {'int': 2492} |
| `chromeTabs` | {'int': 2492} |
| `chromeTabsProbedProfiles` | {'int': 2492} |
| `chromeUtilityPssKb` | {'int': 2492} |
| `desktopPssKb` | {'int': 2492} |
| `hostPssKb` | {'int': 2492} |
| `initMode` | {'str': 2492} |
| `kind` | {'str': 2492} |
| `memAvailableKb` | {'int': 2492} |
| `memTotalKb` | {'int': 2492} |
| `memoryTuning` | {'bool': 2492} |
| `otherPssKb` | {'int': 2492} |
| `processes` | {'int': 2492} |
| `pssFallbackProcesses` | {'int': 2492} |
| `pssShmemKb` | {'int': 2492} |
| `shmemKb` | {'int': 2492} |
| `systemdProcesses` | {'int': 2492} |
| `systemdPssKb` | {'int': 2492} |
| `tmpfsDevShmKb` | {'int': 2492} |
| `tmpfsOtherKb` | {'int': 2492} |
| `tmpfsRunKb` | {'int': 2492} |
| `tmpfsRunUserKb` | {'int': 2492} |
| `tmpfsTailnetKb` | {'int': 2492} |
| `tmpfsTotalUsedKb` | {'int': 2492} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2492} |
| `boundedLogPssKb` | {'int': 2492} |
| `boxNodeOtherPssKb` | {'int': 2492} |
| `boxSystemPssKb` | {'int': 2492} |
| `cookiePersistPssKb` | {'int': 2492} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2492} |
| `desktopOtherPssKb` | {'int': 2492} |
| `egressTunnelPssKb` | {'int': 2492} |
| `execDaemonPrimaryPssKb` | {'int': 2492} |
| `execDaemonWindowProcesses` | {'int': 2492} |
| `execDaemonWindowPssKb` | {'int': 2492} |
| `exitWatchPssKb` | {'int': 2492} |
| `kind` | {'str': 2492} |
| `memoryTuning` | {'bool': 2492} |
| `memoryWatchPssKb` | {'int': 2492} |
| `picomPssKb` | {'int': 2492} |
| `playwrightServerPssKb` | {'int': 2492} |
| `playwrightWorkerPssKb` | {'int': 2492} |
| `sandHostPssKb` | {'int': 2492} |
| `sessionSyncPssKb` | {'int': 2492} |
| `storeFusePssKb` | {'int': 2492} |
| `supervisorPssKb` | {'int': 2492} |
| `systemdJournaldPssKb` | {'int': 2492} |
| `systemdOtherPssKb` | {'int': 2492} |
| `trustAnchorsPssKb` | {'int': 2492} |
| `uaGovernorPssKb` | {'int': 2492} |
| `unrecognizedNodeProcesses` | {'int': 2492} |
| `unrecognizedNodePssKb` | {'int': 2492} |
| `unrecognizedOtherPssKb` | {'int': 2492} |
| `webBotAuthPssKb` | {'int': 2492} |
| `websockifyPssKb` | {'int': 2492} |
| `windowRouterPssKb` | {'int': 2492} |
| `x11vncPssKb` | {'int': 2492} |
| `xfcePanelPssKb` | {'int': 2492} |
| `xfwm4PssKb` | {'int': 2492} |
| `xvfbPssKb` | {'int': 2492} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 494} |
| `kind` | {'str': 494} |
| `source` | {'str': 494} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2492 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
