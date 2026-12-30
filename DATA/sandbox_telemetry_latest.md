# sandbox_telemetry_parse — 2026-12-30 11:55:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3053319 lines=4334
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1971 |
| `process_role_sample` | 1971 |
| `store_fuse_start` | 384 |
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
| `chromeBrowserPssKb` | {'int': 1971} |
| `chromeGpuPssKb` | {'int': 1971} |
| `chromeOtherPssKb` | {'int': 1971} |
| `chromeProcesses` | {'int': 1971} |
| `chromeProfiles` | {'int': 1971} |
| `chromeRendererMaxPssKb` | {'int': 1971} |
| `chromeRendererPssKb` | {'int': 1971} |
| `chromeRenderers` | {'int': 1971} |
| `chromeTabs` | {'int': 1971} |
| `chromeTabsProbedProfiles` | {'int': 1971} |
| `chromeUtilityPssKb` | {'int': 1971} |
| `desktopPssKb` | {'int': 1971} |
| `hostPssKb` | {'int': 1971} |
| `initMode` | {'str': 1971} |
| `kind` | {'str': 1971} |
| `memAvailableKb` | {'int': 1971} |
| `memTotalKb` | {'int': 1971} |
| `memoryTuning` | {'bool': 1971} |
| `otherPssKb` | {'int': 1971} |
| `processes` | {'int': 1971} |
| `pssFallbackProcesses` | {'int': 1971} |
| `pssShmemKb` | {'int': 1971} |
| `shmemKb` | {'int': 1971} |
| `systemdProcesses` | {'int': 1971} |
| `systemdPssKb` | {'int': 1971} |
| `tmpfsDevShmKb` | {'int': 1971} |
| `tmpfsOtherKb` | {'int': 1971} |
| `tmpfsRunKb` | {'int': 1971} |
| `tmpfsRunUserKb` | {'int': 1971} |
| `tmpfsTailnetKb` | {'int': 1971} |
| `tmpfsTotalUsedKb` | {'int': 1971} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1971} |
| `boundedLogPssKb` | {'int': 1971} |
| `boxNodeOtherPssKb` | {'int': 1971} |
| `boxSystemPssKb` | {'int': 1971} |
| `cookiePersistPssKb` | {'int': 1971} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1971} |
| `desktopOtherPssKb` | {'int': 1971} |
| `egressTunnelPssKb` | {'int': 1971} |
| `execDaemonPrimaryPssKb` | {'int': 1971} |
| `execDaemonWindowProcesses` | {'int': 1971} |
| `execDaemonWindowPssKb` | {'int': 1971} |
| `exitWatchPssKb` | {'int': 1971} |
| `kind` | {'str': 1971} |
| `memoryTuning` | {'bool': 1971} |
| `memoryWatchPssKb` | {'int': 1971} |
| `picomPssKb` | {'int': 1971} |
| `playwrightServerPssKb` | {'int': 1971} |
| `playwrightWorkerPssKb` | {'int': 1971} |
| `sandHostPssKb` | {'int': 1971} |
| `sessionSyncPssKb` | {'int': 1971} |
| `storeFusePssKb` | {'int': 1971} |
| `supervisorPssKb` | {'int': 1971} |
| `systemdJournaldPssKb` | {'int': 1971} |
| `systemdOtherPssKb` | {'int': 1971} |
| `trustAnchorsPssKb` | {'int': 1971} |
| `uaGovernorPssKb` | {'int': 1971} |
| `unrecognizedNodeProcesses` | {'int': 1971} |
| `unrecognizedNodePssKb` | {'int': 1971} |
| `unrecognizedOtherPssKb` | {'int': 1971} |
| `webBotAuthPssKb` | {'int': 1971} |
| `websockifyPssKb` | {'int': 1971} |
| `windowRouterPssKb` | {'int': 1971} |
| `x11vncPssKb` | {'int': 1971} |
| `xfcePanelPssKb` | {'int': 1971} |
| `xfwm4PssKb` | {'int': 1971} |
| `xvfbPssKb` | {'int': 1971} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 384} |
| `kind` | {'str': 384} |
| `source` | {'str': 384} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1971 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
