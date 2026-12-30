# sandbox_telemetry_parse — 2026-12-30 03:30:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2489593 lines=3536
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1607 |
| `process_role_sample` | 1607 |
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
| `chromeBrowserPssKb` | {'int': 1607} |
| `chromeGpuPssKb` | {'int': 1607} |
| `chromeOtherPssKb` | {'int': 1607} |
| `chromeProcesses` | {'int': 1607} |
| `chromeProfiles` | {'int': 1607} |
| `chromeRendererMaxPssKb` | {'int': 1607} |
| `chromeRendererPssKb` | {'int': 1607} |
| `chromeRenderers` | {'int': 1607} |
| `chromeTabs` | {'int': 1607} |
| `chromeTabsProbedProfiles` | {'int': 1607} |
| `chromeUtilityPssKb` | {'int': 1607} |
| `desktopPssKb` | {'int': 1607} |
| `hostPssKb` | {'int': 1607} |
| `initMode` | {'str': 1607} |
| `kind` | {'str': 1607} |
| `memAvailableKb` | {'int': 1607} |
| `memTotalKb` | {'int': 1607} |
| `memoryTuning` | {'bool': 1607} |
| `otherPssKb` | {'int': 1607} |
| `processes` | {'int': 1607} |
| `pssFallbackProcesses` | {'int': 1607} |
| `pssShmemKb` | {'int': 1607} |
| `shmemKb` | {'int': 1607} |
| `systemdProcesses` | {'int': 1607} |
| `systemdPssKb` | {'int': 1607} |
| `tmpfsDevShmKb` | {'int': 1607} |
| `tmpfsOtherKb` | {'int': 1607} |
| `tmpfsRunKb` | {'int': 1607} |
| `tmpfsRunUserKb` | {'int': 1607} |
| `tmpfsTailnetKb` | {'int': 1607} |
| `tmpfsTotalUsedKb` | {'int': 1607} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1607} |
| `boundedLogPssKb` | {'int': 1607} |
| `boxNodeOtherPssKb` | {'int': 1607} |
| `boxSystemPssKb` | {'int': 1607} |
| `cookiePersistPssKb` | {'int': 1607} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1607} |
| `desktopOtherPssKb` | {'int': 1607} |
| `egressTunnelPssKb` | {'int': 1607} |
| `execDaemonPrimaryPssKb` | {'int': 1607} |
| `execDaemonWindowProcesses` | {'int': 1607} |
| `execDaemonWindowPssKb` | {'int': 1607} |
| `exitWatchPssKb` | {'int': 1607} |
| `kind` | {'str': 1607} |
| `memoryTuning` | {'bool': 1607} |
| `memoryWatchPssKb` | {'int': 1607} |
| `picomPssKb` | {'int': 1607} |
| `playwrightServerPssKb` | {'int': 1607} |
| `playwrightWorkerPssKb` | {'int': 1607} |
| `sandHostPssKb` | {'int': 1607} |
| `sessionSyncPssKb` | {'int': 1607} |
| `storeFusePssKb` | {'int': 1607} |
| `supervisorPssKb` | {'int': 1607} |
| `systemdJournaldPssKb` | {'int': 1607} |
| `systemdOtherPssKb` | {'int': 1607} |
| `trustAnchorsPssKb` | {'int': 1607} |
| `uaGovernorPssKb` | {'int': 1607} |
| `unrecognizedNodeProcesses` | {'int': 1607} |
| `unrecognizedNodePssKb` | {'int': 1607} |
| `unrecognizedOtherPssKb` | {'int': 1607} |
| `webBotAuthPssKb` | {'int': 1607} |
| `websockifyPssKb` | {'int': 1607} |
| `windowRouterPssKb` | {'int': 1607} |
| `x11vncPssKb` | {'int': 1607} |
| `xfcePanelPssKb` | {'int': 1607} |
| `xfwm4PssKb` | {'int': 1607} |
| `xvfbPssKb` | {'int': 1607} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 314} |
| `kind` | {'str': 314} |
| `source` | {'str': 314} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1607 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
