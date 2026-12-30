# sandbox_telemetry_parse — 2026-12-30 07:38:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2778803 lines=3941
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1794 |
| `process_role_sample` | 1794 |
| `store_fuse_start` | 345 |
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
| `chromeBrowserPssKb` | {'int': 1794} |
| `chromeGpuPssKb` | {'int': 1794} |
| `chromeOtherPssKb` | {'int': 1794} |
| `chromeProcesses` | {'int': 1794} |
| `chromeProfiles` | {'int': 1794} |
| `chromeRendererMaxPssKb` | {'int': 1794} |
| `chromeRendererPssKb` | {'int': 1794} |
| `chromeRenderers` | {'int': 1794} |
| `chromeTabs` | {'int': 1794} |
| `chromeTabsProbedProfiles` | {'int': 1794} |
| `chromeUtilityPssKb` | {'int': 1794} |
| `desktopPssKb` | {'int': 1794} |
| `hostPssKb` | {'int': 1794} |
| `initMode` | {'str': 1794} |
| `kind` | {'str': 1794} |
| `memAvailableKb` | {'int': 1794} |
| `memTotalKb` | {'int': 1794} |
| `memoryTuning` | {'bool': 1794} |
| `otherPssKb` | {'int': 1794} |
| `processes` | {'int': 1794} |
| `pssFallbackProcesses` | {'int': 1794} |
| `pssShmemKb` | {'int': 1794} |
| `shmemKb` | {'int': 1794} |
| `systemdProcesses` | {'int': 1794} |
| `systemdPssKb` | {'int': 1794} |
| `tmpfsDevShmKb` | {'int': 1794} |
| `tmpfsOtherKb` | {'int': 1794} |
| `tmpfsRunKb` | {'int': 1794} |
| `tmpfsRunUserKb` | {'int': 1794} |
| `tmpfsTailnetKb` | {'int': 1794} |
| `tmpfsTotalUsedKb` | {'int': 1794} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1794} |
| `boundedLogPssKb` | {'int': 1794} |
| `boxNodeOtherPssKb` | {'int': 1794} |
| `boxSystemPssKb` | {'int': 1794} |
| `cookiePersistPssKb` | {'int': 1794} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1794} |
| `desktopOtherPssKb` | {'int': 1794} |
| `egressTunnelPssKb` | {'int': 1794} |
| `execDaemonPrimaryPssKb` | {'int': 1794} |
| `execDaemonWindowProcesses` | {'int': 1794} |
| `execDaemonWindowPssKb` | {'int': 1794} |
| `exitWatchPssKb` | {'int': 1794} |
| `kind` | {'str': 1794} |
| `memoryTuning` | {'bool': 1794} |
| `memoryWatchPssKb` | {'int': 1794} |
| `picomPssKb` | {'int': 1794} |
| `playwrightServerPssKb` | {'int': 1794} |
| `playwrightWorkerPssKb` | {'int': 1794} |
| `sandHostPssKb` | {'int': 1794} |
| `sessionSyncPssKb` | {'int': 1794} |
| `storeFusePssKb` | {'int': 1794} |
| `supervisorPssKb` | {'int': 1794} |
| `systemdJournaldPssKb` | {'int': 1794} |
| `systemdOtherPssKb` | {'int': 1794} |
| `trustAnchorsPssKb` | {'int': 1794} |
| `uaGovernorPssKb` | {'int': 1794} |
| `unrecognizedNodeProcesses` | {'int': 1794} |
| `unrecognizedNodePssKb` | {'int': 1794} |
| `unrecognizedOtherPssKb` | {'int': 1794} |
| `webBotAuthPssKb` | {'int': 1794} |
| `websockifyPssKb` | {'int': 1794} |
| `windowRouterPssKb` | {'int': 1794} |
| `x11vncPssKb` | {'int': 1794} |
| `xfcePanelPssKb` | {'int': 1794} |
| `xfwm4PssKb` | {'int': 1794} |
| `xvfbPssKb` | {'int': 1794} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 345} |
| `kind` | {'str': 345} |
| `source` | {'str': 345} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1794 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
