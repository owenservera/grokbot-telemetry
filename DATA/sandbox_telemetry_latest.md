# sandbox_telemetry_parse — 2026-12-31 21:47:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5235996 lines=7469
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3378 |
| `process_role_sample` | 3378 |
| `store_fuse_start` | 701 |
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
| `chromeBrowserPssKb` | {'int': 3378} |
| `chromeGpuPssKb` | {'int': 3378} |
| `chromeOtherPssKb` | {'int': 3378} |
| `chromeProcesses` | {'int': 3378} |
| `chromeProfiles` | {'int': 3378} |
| `chromeRendererMaxPssKb` | {'int': 3378} |
| `chromeRendererPssKb` | {'int': 3378} |
| `chromeRenderers` | {'int': 3378} |
| `chromeTabs` | {'int': 3378} |
| `chromeTabsProbedProfiles` | {'int': 3378} |
| `chromeUtilityPssKb` | {'int': 3378} |
| `desktopPssKb` | {'int': 3378} |
| `hostPssKb` | {'int': 3378} |
| `initMode` | {'str': 3378} |
| `kind` | {'str': 3378} |
| `memAvailableKb` | {'int': 3378} |
| `memTotalKb` | {'int': 3378} |
| `memoryTuning` | {'bool': 3378} |
| `otherPssKb` | {'int': 3378} |
| `processes` | {'int': 3378} |
| `pssFallbackProcesses` | {'int': 3378} |
| `pssShmemKb` | {'int': 3378} |
| `shmemKb` | {'int': 3378} |
| `systemdProcesses` | {'int': 3378} |
| `systemdPssKb` | {'int': 3378} |
| `tmpfsDevShmKb` | {'int': 3378} |
| `tmpfsOtherKb` | {'int': 3378} |
| `tmpfsRunKb` | {'int': 3378} |
| `tmpfsRunUserKb` | {'int': 3378} |
| `tmpfsTailnetKb` | {'int': 3378} |
| `tmpfsTotalUsedKb` | {'int': 3378} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3378} |
| `boundedLogPssKb` | {'int': 3378} |
| `boxNodeOtherPssKb` | {'int': 3378} |
| `boxSystemPssKb` | {'int': 3378} |
| `cookiePersistPssKb` | {'int': 3378} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3378} |
| `desktopOtherPssKb` | {'int': 3378} |
| `egressTunnelPssKb` | {'int': 3378} |
| `execDaemonPrimaryPssKb` | {'int': 3378} |
| `execDaemonWindowProcesses` | {'int': 3378} |
| `execDaemonWindowPssKb` | {'int': 3378} |
| `exitWatchPssKb` | {'int': 3378} |
| `kind` | {'str': 3378} |
| `memoryTuning` | {'bool': 3378} |
| `memoryWatchPssKb` | {'int': 3378} |
| `picomPssKb` | {'int': 3378} |
| `playwrightServerPssKb` | {'int': 3378} |
| `playwrightWorkerPssKb` | {'int': 3378} |
| `sandHostPssKb` | {'int': 3378} |
| `sessionSyncPssKb` | {'int': 3378} |
| `storeFusePssKb` | {'int': 3378} |
| `supervisorPssKb` | {'int': 3378} |
| `systemdJournaldPssKb` | {'int': 3378} |
| `systemdOtherPssKb` | {'int': 3378} |
| `trustAnchorsPssKb` | {'int': 3378} |
| `uaGovernorPssKb` | {'int': 3378} |
| `unrecognizedNodeProcesses` | {'int': 3378} |
| `unrecognizedNodePssKb` | {'int': 3378} |
| `unrecognizedOtherPssKb` | {'int': 3378} |
| `webBotAuthPssKb` | {'int': 3378} |
| `websockifyPssKb` | {'int': 3378} |
| `windowRouterPssKb` | {'int': 3378} |
| `x11vncPssKb` | {'int': 3378} |
| `xfcePanelPssKb` | {'int': 3378} |
| `xfwm4PssKb` | {'int': 3378} |
| `xvfbPssKb` | {'int': 3378} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 701} |
| `kind` | {'str': 701} |
| `source` | {'str': 701} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3378 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
