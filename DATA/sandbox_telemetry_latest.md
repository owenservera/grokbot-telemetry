# sandbox_telemetry_parse — 2026-12-30 08:44:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2850126 lines=4043
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1840 |
| `process_role_sample` | 1840 |
| `store_fuse_start` | 355 |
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
| `chromeBrowserPssKb` | {'int': 1840} |
| `chromeGpuPssKb` | {'int': 1840} |
| `chromeOtherPssKb` | {'int': 1840} |
| `chromeProcesses` | {'int': 1840} |
| `chromeProfiles` | {'int': 1840} |
| `chromeRendererMaxPssKb` | {'int': 1840} |
| `chromeRendererPssKb` | {'int': 1840} |
| `chromeRenderers` | {'int': 1840} |
| `chromeTabs` | {'int': 1840} |
| `chromeTabsProbedProfiles` | {'int': 1840} |
| `chromeUtilityPssKb` | {'int': 1840} |
| `desktopPssKb` | {'int': 1840} |
| `hostPssKb` | {'int': 1840} |
| `initMode` | {'str': 1840} |
| `kind` | {'str': 1840} |
| `memAvailableKb` | {'int': 1840} |
| `memTotalKb` | {'int': 1840} |
| `memoryTuning` | {'bool': 1840} |
| `otherPssKb` | {'int': 1840} |
| `processes` | {'int': 1840} |
| `pssFallbackProcesses` | {'int': 1840} |
| `pssShmemKb` | {'int': 1840} |
| `shmemKb` | {'int': 1840} |
| `systemdProcesses` | {'int': 1840} |
| `systemdPssKb` | {'int': 1840} |
| `tmpfsDevShmKb` | {'int': 1840} |
| `tmpfsOtherKb` | {'int': 1840} |
| `tmpfsRunKb` | {'int': 1840} |
| `tmpfsRunUserKb` | {'int': 1840} |
| `tmpfsTailnetKb` | {'int': 1840} |
| `tmpfsTotalUsedKb` | {'int': 1840} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1840} |
| `boundedLogPssKb` | {'int': 1840} |
| `boxNodeOtherPssKb` | {'int': 1840} |
| `boxSystemPssKb` | {'int': 1840} |
| `cookiePersistPssKb` | {'int': 1840} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1840} |
| `desktopOtherPssKb` | {'int': 1840} |
| `egressTunnelPssKb` | {'int': 1840} |
| `execDaemonPrimaryPssKb` | {'int': 1840} |
| `execDaemonWindowProcesses` | {'int': 1840} |
| `execDaemonWindowPssKb` | {'int': 1840} |
| `exitWatchPssKb` | {'int': 1840} |
| `kind` | {'str': 1840} |
| `memoryTuning` | {'bool': 1840} |
| `memoryWatchPssKb` | {'int': 1840} |
| `picomPssKb` | {'int': 1840} |
| `playwrightServerPssKb` | {'int': 1840} |
| `playwrightWorkerPssKb` | {'int': 1840} |
| `sandHostPssKb` | {'int': 1840} |
| `sessionSyncPssKb` | {'int': 1840} |
| `storeFusePssKb` | {'int': 1840} |
| `supervisorPssKb` | {'int': 1840} |
| `systemdJournaldPssKb` | {'int': 1840} |
| `systemdOtherPssKb` | {'int': 1840} |
| `trustAnchorsPssKb` | {'int': 1840} |
| `uaGovernorPssKb` | {'int': 1840} |
| `unrecognizedNodeProcesses` | {'int': 1840} |
| `unrecognizedNodePssKb` | {'int': 1840} |
| `unrecognizedOtherPssKb` | {'int': 1840} |
| `webBotAuthPssKb` | {'int': 1840} |
| `websockifyPssKb` | {'int': 1840} |
| `windowRouterPssKb` | {'int': 1840} |
| `x11vncPssKb` | {'int': 1840} |
| `xfcePanelPssKb` | {'int': 1840} |
| `xfwm4PssKb` | {'int': 1840} |
| `xvfbPssKb` | {'int': 1840} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 355} |
| `kind` | {'str': 355} |
| `source` | {'str': 355} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1840 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
