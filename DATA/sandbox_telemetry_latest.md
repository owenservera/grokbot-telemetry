# sandbox_telemetry_parse — 2026-12-31 11:08:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4563495 lines=6493
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2945 |
| `process_role_sample` | 2945 |
| `store_fuse_start` | 591 |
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
| `chromeBrowserPssKb` | {'int': 2945} |
| `chromeGpuPssKb` | {'int': 2945} |
| `chromeOtherPssKb` | {'int': 2945} |
| `chromeProcesses` | {'int': 2945} |
| `chromeProfiles` | {'int': 2945} |
| `chromeRendererMaxPssKb` | {'int': 2945} |
| `chromeRendererPssKb` | {'int': 2945} |
| `chromeRenderers` | {'int': 2945} |
| `chromeTabs` | {'int': 2945} |
| `chromeTabsProbedProfiles` | {'int': 2945} |
| `chromeUtilityPssKb` | {'int': 2945} |
| `desktopPssKb` | {'int': 2945} |
| `hostPssKb` | {'int': 2945} |
| `initMode` | {'str': 2945} |
| `kind` | {'str': 2945} |
| `memAvailableKb` | {'int': 2945} |
| `memTotalKb` | {'int': 2945} |
| `memoryTuning` | {'bool': 2945} |
| `otherPssKb` | {'int': 2945} |
| `processes` | {'int': 2945} |
| `pssFallbackProcesses` | {'int': 2945} |
| `pssShmemKb` | {'int': 2945} |
| `shmemKb` | {'int': 2945} |
| `systemdProcesses` | {'int': 2945} |
| `systemdPssKb` | {'int': 2945} |
| `tmpfsDevShmKb` | {'int': 2945} |
| `tmpfsOtherKb` | {'int': 2945} |
| `tmpfsRunKb` | {'int': 2945} |
| `tmpfsRunUserKb` | {'int': 2945} |
| `tmpfsTailnetKb` | {'int': 2945} |
| `tmpfsTotalUsedKb` | {'int': 2945} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2945} |
| `boundedLogPssKb` | {'int': 2945} |
| `boxNodeOtherPssKb` | {'int': 2945} |
| `boxSystemPssKb` | {'int': 2945} |
| `cookiePersistPssKb` | {'int': 2945} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2945} |
| `desktopOtherPssKb` | {'int': 2945} |
| `egressTunnelPssKb` | {'int': 2945} |
| `execDaemonPrimaryPssKb` | {'int': 2945} |
| `execDaemonWindowProcesses` | {'int': 2945} |
| `execDaemonWindowPssKb` | {'int': 2945} |
| `exitWatchPssKb` | {'int': 2945} |
| `kind` | {'str': 2945} |
| `memoryTuning` | {'bool': 2945} |
| `memoryWatchPssKb` | {'int': 2945} |
| `picomPssKb` | {'int': 2945} |
| `playwrightServerPssKb` | {'int': 2945} |
| `playwrightWorkerPssKb` | {'int': 2945} |
| `sandHostPssKb` | {'int': 2945} |
| `sessionSyncPssKb` | {'int': 2945} |
| `storeFusePssKb` | {'int': 2945} |
| `supervisorPssKb` | {'int': 2945} |
| `systemdJournaldPssKb` | {'int': 2945} |
| `systemdOtherPssKb` | {'int': 2945} |
| `trustAnchorsPssKb` | {'int': 2945} |
| `uaGovernorPssKb` | {'int': 2945} |
| `unrecognizedNodeProcesses` | {'int': 2945} |
| `unrecognizedNodePssKb` | {'int': 2945} |
| `unrecognizedOtherPssKb` | {'int': 2945} |
| `webBotAuthPssKb` | {'int': 2945} |
| `websockifyPssKb` | {'int': 2945} |
| `windowRouterPssKb` | {'int': 2945} |
| `x11vncPssKb` | {'int': 2945} |
| `xfcePanelPssKb` | {'int': 2945} |
| `xfwm4PssKb` | {'int': 2945} |
| `xvfbPssKb` | {'int': 2945} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 591} |
| `kind` | {'str': 591} |
| `source` | {'str': 591} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2945 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
