# sandbox_telemetry_parse — 2026-12-29 03:29:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=890538 lines=1277
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 574 |
| `process_role_sample` | 574 |
| `store_fuse_start` | 121 |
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
| `chromeBrowserPssKb` | {'int': 574} |
| `chromeGpuPssKb` | {'int': 574} |
| `chromeOtherPssKb` | {'int': 574} |
| `chromeProcesses` | {'int': 574} |
| `chromeProfiles` | {'int': 574} |
| `chromeRendererMaxPssKb` | {'int': 574} |
| `chromeRendererPssKb` | {'int': 574} |
| `chromeRenderers` | {'int': 574} |
| `chromeTabs` | {'int': 574} |
| `chromeTabsProbedProfiles` | {'int': 574} |
| `chromeUtilityPssKb` | {'int': 574} |
| `desktopPssKb` | {'int': 574} |
| `hostPssKb` | {'int': 574} |
| `initMode` | {'str': 574} |
| `kind` | {'str': 574} |
| `memAvailableKb` | {'int': 574} |
| `memTotalKb` | {'int': 574} |
| `memoryTuning` | {'bool': 574} |
| `otherPssKb` | {'int': 574} |
| `processes` | {'int': 574} |
| `pssFallbackProcesses` | {'int': 574} |
| `pssShmemKb` | {'int': 574} |
| `shmemKb` | {'int': 574} |
| `systemdProcesses` | {'int': 574} |
| `systemdPssKb` | {'int': 574} |
| `tmpfsDevShmKb` | {'int': 574} |
| `tmpfsOtherKb` | {'int': 574} |
| `tmpfsRunKb` | {'int': 574} |
| `tmpfsRunUserKb` | {'int': 574} |
| `tmpfsTailnetKb` | {'int': 574} |
| `tmpfsTotalUsedKb` | {'int': 574} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 574} |
| `boundedLogPssKb` | {'int': 574} |
| `boxNodeOtherPssKb` | {'int': 574} |
| `boxSystemPssKb` | {'int': 574} |
| `cookiePersistPssKb` | {'int': 574} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 574} |
| `desktopOtherPssKb` | {'int': 574} |
| `egressTunnelPssKb` | {'int': 574} |
| `execDaemonPrimaryPssKb` | {'int': 574} |
| `execDaemonWindowProcesses` | {'int': 574} |
| `execDaemonWindowPssKb` | {'int': 574} |
| `exitWatchPssKb` | {'int': 574} |
| `kind` | {'str': 574} |
| `memoryTuning` | {'bool': 574} |
| `memoryWatchPssKb` | {'int': 574} |
| `picomPssKb` | {'int': 574} |
| `playwrightServerPssKb` | {'int': 574} |
| `playwrightWorkerPssKb` | {'int': 574} |
| `sandHostPssKb` | {'int': 574} |
| `sessionSyncPssKb` | {'int': 574} |
| `storeFusePssKb` | {'int': 574} |
| `supervisorPssKb` | {'int': 574} |
| `systemdJournaldPssKb` | {'int': 574} |
| `systemdOtherPssKb` | {'int': 574} |
| `trustAnchorsPssKb` | {'int': 574} |
| `uaGovernorPssKb` | {'int': 574} |
| `unrecognizedNodeProcesses` | {'int': 574} |
| `unrecognizedNodePssKb` | {'int': 574} |
| `unrecognizedOtherPssKb` | {'int': 574} |
| `webBotAuthPssKb` | {'int': 574} |
| `websockifyPssKb` | {'int': 574} |
| `windowRouterPssKb` | {'int': 574} |
| `x11vncPssKb` | {'int': 574} |
| `xfcePanelPssKb` | {'int': 574} |
| `xfwm4PssKb` | {'int': 574} |
| `xvfbPssKb` | {'int': 574} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 121} |
| `kind` | {'str': 121} |
| `source` | {'str': 121} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=574 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
