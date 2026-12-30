# sandbox_telemetry_parse — 2026-12-30 16:47:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3375739 lines=4794
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2179 |
| `process_role_sample` | 2179 |
| `store_fuse_start` | 428 |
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
| `chromeBrowserPssKb` | {'int': 2179} |
| `chromeGpuPssKb` | {'int': 2179} |
| `chromeOtherPssKb` | {'int': 2179} |
| `chromeProcesses` | {'int': 2179} |
| `chromeProfiles` | {'int': 2179} |
| `chromeRendererMaxPssKb` | {'int': 2179} |
| `chromeRendererPssKb` | {'int': 2179} |
| `chromeRenderers` | {'int': 2179} |
| `chromeTabs` | {'int': 2179} |
| `chromeTabsProbedProfiles` | {'int': 2179} |
| `chromeUtilityPssKb` | {'int': 2179} |
| `desktopPssKb` | {'int': 2179} |
| `hostPssKb` | {'int': 2179} |
| `initMode` | {'str': 2179} |
| `kind` | {'str': 2179} |
| `memAvailableKb` | {'int': 2179} |
| `memTotalKb` | {'int': 2179} |
| `memoryTuning` | {'bool': 2179} |
| `otherPssKb` | {'int': 2179} |
| `processes` | {'int': 2179} |
| `pssFallbackProcesses` | {'int': 2179} |
| `pssShmemKb` | {'int': 2179} |
| `shmemKb` | {'int': 2179} |
| `systemdProcesses` | {'int': 2179} |
| `systemdPssKb` | {'int': 2179} |
| `tmpfsDevShmKb` | {'int': 2179} |
| `tmpfsOtherKb` | {'int': 2179} |
| `tmpfsRunKb` | {'int': 2179} |
| `tmpfsRunUserKb` | {'int': 2179} |
| `tmpfsTailnetKb` | {'int': 2179} |
| `tmpfsTotalUsedKb` | {'int': 2179} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2179} |
| `boundedLogPssKb` | {'int': 2179} |
| `boxNodeOtherPssKb` | {'int': 2179} |
| `boxSystemPssKb` | {'int': 2179} |
| `cookiePersistPssKb` | {'int': 2179} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2179} |
| `desktopOtherPssKb` | {'int': 2179} |
| `egressTunnelPssKb` | {'int': 2179} |
| `execDaemonPrimaryPssKb` | {'int': 2179} |
| `execDaemonWindowProcesses` | {'int': 2179} |
| `execDaemonWindowPssKb` | {'int': 2179} |
| `exitWatchPssKb` | {'int': 2179} |
| `kind` | {'str': 2179} |
| `memoryTuning` | {'bool': 2179} |
| `memoryWatchPssKb` | {'int': 2179} |
| `picomPssKb` | {'int': 2179} |
| `playwrightServerPssKb` | {'int': 2179} |
| `playwrightWorkerPssKb` | {'int': 2179} |
| `sandHostPssKb` | {'int': 2179} |
| `sessionSyncPssKb` | {'int': 2179} |
| `storeFusePssKb` | {'int': 2179} |
| `supervisorPssKb` | {'int': 2179} |
| `systemdJournaldPssKb` | {'int': 2179} |
| `systemdOtherPssKb` | {'int': 2179} |
| `trustAnchorsPssKb` | {'int': 2179} |
| `uaGovernorPssKb` | {'int': 2179} |
| `unrecognizedNodeProcesses` | {'int': 2179} |
| `unrecognizedNodePssKb` | {'int': 2179} |
| `unrecognizedOtherPssKb` | {'int': 2179} |
| `webBotAuthPssKb` | {'int': 2179} |
| `websockifyPssKb` | {'int': 2179} |
| `windowRouterPssKb` | {'int': 2179} |
| `x11vncPssKb` | {'int': 2179} |
| `xfcePanelPssKb` | {'int': 2179} |
| `xfwm4PssKb` | {'int': 2179} |
| `xvfbPssKb` | {'int': 2179} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 428} |
| `kind` | {'str': 428} |
| `source` | {'str': 428} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2179 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
