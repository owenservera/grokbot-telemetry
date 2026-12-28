# sandbox_telemetry_parse — 2026-12-28 15:04:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=53203 lines=80
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 34 |
| `process_role_sample` | 34 |
| `boot_stage` | 4 |
| `store_fuse_start` | 4 |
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
| `chromeBrowserPssKb` | {'int': 34} |
| `chromeGpuPssKb` | {'int': 34} |
| `chromeOtherPssKb` | {'int': 34} |
| `chromeProcesses` | {'int': 34} |
| `chromeProfiles` | {'int': 34} |
| `chromeRendererMaxPssKb` | {'int': 34} |
| `chromeRendererPssKb` | {'int': 34} |
| `chromeRenderers` | {'int': 34} |
| `chromeTabs` | {'int': 34} |
| `chromeTabsProbedProfiles` | {'int': 34} |
| `chromeUtilityPssKb` | {'int': 34} |
| `desktopPssKb` | {'int': 34} |
| `hostPssKb` | {'int': 34} |
| `initMode` | {'str': 34} |
| `kind` | {'str': 34} |
| `memAvailableKb` | {'int': 34} |
| `memTotalKb` | {'int': 34} |
| `memoryTuning` | {'bool': 34} |
| `otherPssKb` | {'int': 34} |
| `processes` | {'int': 34} |
| `pssFallbackProcesses` | {'int': 34} |
| `pssShmemKb` | {'int': 34} |
| `shmemKb` | {'int': 34} |
| `systemdProcesses` | {'int': 34} |
| `systemdPssKb` | {'int': 34} |
| `tmpfsDevShmKb` | {'int': 34} |
| `tmpfsOtherKb` | {'int': 34} |
| `tmpfsRunKb` | {'int': 34} |
| `tmpfsRunUserKb` | {'int': 34} |
| `tmpfsTailnetKb` | {'int': 34} |
| `tmpfsTotalUsedKb` | {'int': 34} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 34} |
| `boundedLogPssKb` | {'int': 34} |
| `boxNodeOtherPssKb` | {'int': 34} |
| `boxSystemPssKb` | {'int': 34} |
| `cookiePersistPssKb` | {'int': 34} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 34} |
| `desktopOtherPssKb` | {'int': 34} |
| `egressTunnelPssKb` | {'int': 34} |
| `execDaemonPrimaryPssKb` | {'int': 34} |
| `execDaemonWindowProcesses` | {'int': 34} |
| `execDaemonWindowPssKb` | {'int': 34} |
| `exitWatchPssKb` | {'int': 34} |
| `kind` | {'str': 34} |
| `memoryTuning` | {'bool': 34} |
| `memoryWatchPssKb` | {'int': 34} |
| `picomPssKb` | {'int': 34} |
| `playwrightServerPssKb` | {'int': 34} |
| `playwrightWorkerPssKb` | {'int': 34} |
| `sandHostPssKb` | {'int': 34} |
| `sessionSyncPssKb` | {'int': 34} |
| `storeFusePssKb` | {'int': 34} |
| `supervisorPssKb` | {'int': 34} |
| `systemdJournaldPssKb` | {'int': 34} |
| `systemdOtherPssKb` | {'int': 34} |
| `trustAnchorsPssKb` | {'int': 34} |
| `uaGovernorPssKb` | {'int': 34} |
| `unrecognizedNodeProcesses` | {'int': 34} |
| `unrecognizedNodePssKb` | {'int': 34} |
| `unrecognizedOtherPssKb` | {'int': 34} |
| `webBotAuthPssKb` | {'int': 34} |
| `websockifyPssKb` | {'int': 34} |
| `windowRouterPssKb` | {'int': 34} |
| `x11vncPssKb` | {'int': 34} |
| `xfcePanelPssKb` | {'int': 34} |
| `xfwm4PssKb` | {'int': 34} |
| `xvfbPssKb` | {'int': 34} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 4} |
| `kind` | {'str': 4} |
| `source` | {'str': 4} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=34 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
