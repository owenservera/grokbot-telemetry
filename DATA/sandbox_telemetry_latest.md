# sandbox_telemetry_parse — 2026-12-30 16:32:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3357119 lines=4767
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2167 |
| `process_role_sample` | 2167 |
| `store_fuse_start` | 425 |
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
| `chromeBrowserPssKb` | {'int': 2167} |
| `chromeGpuPssKb` | {'int': 2167} |
| `chromeOtherPssKb` | {'int': 2167} |
| `chromeProcesses` | {'int': 2167} |
| `chromeProfiles` | {'int': 2167} |
| `chromeRendererMaxPssKb` | {'int': 2167} |
| `chromeRendererPssKb` | {'int': 2167} |
| `chromeRenderers` | {'int': 2167} |
| `chromeTabs` | {'int': 2167} |
| `chromeTabsProbedProfiles` | {'int': 2167} |
| `chromeUtilityPssKb` | {'int': 2167} |
| `desktopPssKb` | {'int': 2167} |
| `hostPssKb` | {'int': 2167} |
| `initMode` | {'str': 2167} |
| `kind` | {'str': 2167} |
| `memAvailableKb` | {'int': 2167} |
| `memTotalKb` | {'int': 2167} |
| `memoryTuning` | {'bool': 2167} |
| `otherPssKb` | {'int': 2167} |
| `processes` | {'int': 2167} |
| `pssFallbackProcesses` | {'int': 2167} |
| `pssShmemKb` | {'int': 2167} |
| `shmemKb` | {'int': 2167} |
| `systemdProcesses` | {'int': 2167} |
| `systemdPssKb` | {'int': 2167} |
| `tmpfsDevShmKb` | {'int': 2167} |
| `tmpfsOtherKb` | {'int': 2167} |
| `tmpfsRunKb` | {'int': 2167} |
| `tmpfsRunUserKb` | {'int': 2167} |
| `tmpfsTailnetKb` | {'int': 2167} |
| `tmpfsTotalUsedKb` | {'int': 2167} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2167} |
| `boundedLogPssKb` | {'int': 2167} |
| `boxNodeOtherPssKb` | {'int': 2167} |
| `boxSystemPssKb` | {'int': 2167} |
| `cookiePersistPssKb` | {'int': 2167} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2167} |
| `desktopOtherPssKb` | {'int': 2167} |
| `egressTunnelPssKb` | {'int': 2167} |
| `execDaemonPrimaryPssKb` | {'int': 2167} |
| `execDaemonWindowProcesses` | {'int': 2167} |
| `execDaemonWindowPssKb` | {'int': 2167} |
| `exitWatchPssKb` | {'int': 2167} |
| `kind` | {'str': 2167} |
| `memoryTuning` | {'bool': 2167} |
| `memoryWatchPssKb` | {'int': 2167} |
| `picomPssKb` | {'int': 2167} |
| `playwrightServerPssKb` | {'int': 2167} |
| `playwrightWorkerPssKb` | {'int': 2167} |
| `sandHostPssKb` | {'int': 2167} |
| `sessionSyncPssKb` | {'int': 2167} |
| `storeFusePssKb` | {'int': 2167} |
| `supervisorPssKb` | {'int': 2167} |
| `systemdJournaldPssKb` | {'int': 2167} |
| `systemdOtherPssKb` | {'int': 2167} |
| `trustAnchorsPssKb` | {'int': 2167} |
| `uaGovernorPssKb` | {'int': 2167} |
| `unrecognizedNodeProcesses` | {'int': 2167} |
| `unrecognizedNodePssKb` | {'int': 2167} |
| `unrecognizedOtherPssKb` | {'int': 2167} |
| `webBotAuthPssKb` | {'int': 2167} |
| `websockifyPssKb` | {'int': 2167} |
| `windowRouterPssKb` | {'int': 2167} |
| `x11vncPssKb` | {'int': 2167} |
| `xfcePanelPssKb` | {'int': 2167} |
| `xfwm4PssKb` | {'int': 2167} |
| `xvfbPssKb` | {'int': 2167} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 425} |
| `kind` | {'str': 425} |
| `source` | {'str': 425} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2167 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
