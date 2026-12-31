# sandbox_telemetry_parse — 2026-12-31 22:59:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5310438 lines=7576
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3426 |
| `process_role_sample` | 3426 |
| `store_fuse_start` | 712 |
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
| `chromeBrowserPssKb` | {'int': 3426} |
| `chromeGpuPssKb` | {'int': 3426} |
| `chromeOtherPssKb` | {'int': 3426} |
| `chromeProcesses` | {'int': 3426} |
| `chromeProfiles` | {'int': 3426} |
| `chromeRendererMaxPssKb` | {'int': 3426} |
| `chromeRendererPssKb` | {'int': 3426} |
| `chromeRenderers` | {'int': 3426} |
| `chromeTabs` | {'int': 3426} |
| `chromeTabsProbedProfiles` | {'int': 3426} |
| `chromeUtilityPssKb` | {'int': 3426} |
| `desktopPssKb` | {'int': 3426} |
| `hostPssKb` | {'int': 3426} |
| `initMode` | {'str': 3426} |
| `kind` | {'str': 3426} |
| `memAvailableKb` | {'int': 3426} |
| `memTotalKb` | {'int': 3426} |
| `memoryTuning` | {'bool': 3426} |
| `otherPssKb` | {'int': 3426} |
| `processes` | {'int': 3426} |
| `pssFallbackProcesses` | {'int': 3426} |
| `pssShmemKb` | {'int': 3426} |
| `shmemKb` | {'int': 3426} |
| `systemdProcesses` | {'int': 3426} |
| `systemdPssKb` | {'int': 3426} |
| `tmpfsDevShmKb` | {'int': 3426} |
| `tmpfsOtherKb` | {'int': 3426} |
| `tmpfsRunKb` | {'int': 3426} |
| `tmpfsRunUserKb` | {'int': 3426} |
| `tmpfsTailnetKb` | {'int': 3426} |
| `tmpfsTotalUsedKb` | {'int': 3426} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3426} |
| `boundedLogPssKb` | {'int': 3426} |
| `boxNodeOtherPssKb` | {'int': 3426} |
| `boxSystemPssKb` | {'int': 3426} |
| `cookiePersistPssKb` | {'int': 3426} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3426} |
| `desktopOtherPssKb` | {'int': 3426} |
| `egressTunnelPssKb` | {'int': 3426} |
| `execDaemonPrimaryPssKb` | {'int': 3426} |
| `execDaemonWindowProcesses` | {'int': 3426} |
| `execDaemonWindowPssKb` | {'int': 3426} |
| `exitWatchPssKb` | {'int': 3426} |
| `kind` | {'str': 3426} |
| `memoryTuning` | {'bool': 3426} |
| `memoryWatchPssKb` | {'int': 3426} |
| `picomPssKb` | {'int': 3426} |
| `playwrightServerPssKb` | {'int': 3426} |
| `playwrightWorkerPssKb` | {'int': 3426} |
| `sandHostPssKb` | {'int': 3426} |
| `sessionSyncPssKb` | {'int': 3426} |
| `storeFusePssKb` | {'int': 3426} |
| `supervisorPssKb` | {'int': 3426} |
| `systemdJournaldPssKb` | {'int': 3426} |
| `systemdOtherPssKb` | {'int': 3426} |
| `trustAnchorsPssKb` | {'int': 3426} |
| `uaGovernorPssKb` | {'int': 3426} |
| `unrecognizedNodeProcesses` | {'int': 3426} |
| `unrecognizedNodePssKb` | {'int': 3426} |
| `unrecognizedOtherPssKb` | {'int': 3426} |
| `webBotAuthPssKb` | {'int': 3426} |
| `websockifyPssKb` | {'int': 3426} |
| `windowRouterPssKb` | {'int': 3426} |
| `x11vncPssKb` | {'int': 3426} |
| `xfcePanelPssKb` | {'int': 3426} |
| `xfwm4PssKb` | {'int': 3426} |
| `xvfbPssKb` | {'int': 3426} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 712} |
| `kind` | {'str': 712} |
| `source` | {'str': 712} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3426 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
