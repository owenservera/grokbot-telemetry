# sandbox_telemetry_parse — 2026-12-29 16:35:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1754526 lines=2503
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1132 |
| `process_role_sample` | 1132 |
| `store_fuse_start` | 231 |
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
| `chromeBrowserPssKb` | {'int': 1132} |
| `chromeGpuPssKb` | {'int': 1132} |
| `chromeOtherPssKb` | {'int': 1132} |
| `chromeProcesses` | {'int': 1132} |
| `chromeProfiles` | {'int': 1132} |
| `chromeRendererMaxPssKb` | {'int': 1132} |
| `chromeRendererPssKb` | {'int': 1132} |
| `chromeRenderers` | {'int': 1132} |
| `chromeTabs` | {'int': 1132} |
| `chromeTabsProbedProfiles` | {'int': 1132} |
| `chromeUtilityPssKb` | {'int': 1132} |
| `desktopPssKb` | {'int': 1132} |
| `hostPssKb` | {'int': 1132} |
| `initMode` | {'str': 1132} |
| `kind` | {'str': 1132} |
| `memAvailableKb` | {'int': 1132} |
| `memTotalKb` | {'int': 1132} |
| `memoryTuning` | {'bool': 1132} |
| `otherPssKb` | {'int': 1132} |
| `processes` | {'int': 1132} |
| `pssFallbackProcesses` | {'int': 1132} |
| `pssShmemKb` | {'int': 1132} |
| `shmemKb` | {'int': 1132} |
| `systemdProcesses` | {'int': 1132} |
| `systemdPssKb` | {'int': 1132} |
| `tmpfsDevShmKb` | {'int': 1132} |
| `tmpfsOtherKb` | {'int': 1132} |
| `tmpfsRunKb` | {'int': 1132} |
| `tmpfsRunUserKb` | {'int': 1132} |
| `tmpfsTailnetKb` | {'int': 1132} |
| `tmpfsTotalUsedKb` | {'int': 1132} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1132} |
| `boundedLogPssKb` | {'int': 1132} |
| `boxNodeOtherPssKb` | {'int': 1132} |
| `boxSystemPssKb` | {'int': 1132} |
| `cookiePersistPssKb` | {'int': 1132} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1132} |
| `desktopOtherPssKb` | {'int': 1132} |
| `egressTunnelPssKb` | {'int': 1132} |
| `execDaemonPrimaryPssKb` | {'int': 1132} |
| `execDaemonWindowProcesses` | {'int': 1132} |
| `execDaemonWindowPssKb` | {'int': 1132} |
| `exitWatchPssKb` | {'int': 1132} |
| `kind` | {'str': 1132} |
| `memoryTuning` | {'bool': 1132} |
| `memoryWatchPssKb` | {'int': 1132} |
| `picomPssKb` | {'int': 1132} |
| `playwrightServerPssKb` | {'int': 1132} |
| `playwrightWorkerPssKb` | {'int': 1132} |
| `sandHostPssKb` | {'int': 1132} |
| `sessionSyncPssKb` | {'int': 1132} |
| `storeFusePssKb` | {'int': 1132} |
| `supervisorPssKb` | {'int': 1132} |
| `systemdJournaldPssKb` | {'int': 1132} |
| `systemdOtherPssKb` | {'int': 1132} |
| `trustAnchorsPssKb` | {'int': 1132} |
| `uaGovernorPssKb` | {'int': 1132} |
| `unrecognizedNodeProcesses` | {'int': 1132} |
| `unrecognizedNodePssKb` | {'int': 1132} |
| `unrecognizedOtherPssKb` | {'int': 1132} |
| `webBotAuthPssKb` | {'int': 1132} |
| `websockifyPssKb` | {'int': 1132} |
| `windowRouterPssKb` | {'int': 1132} |
| `x11vncPssKb` | {'int': 1132} |
| `xfcePanelPssKb` | {'int': 1132} |
| `xfwm4PssKb` | {'int': 1132} |
| `xvfbPssKb` | {'int': 1132} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 231} |
| `kind` | {'str': 231} |
| `source` | {'str': 231} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1132 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
