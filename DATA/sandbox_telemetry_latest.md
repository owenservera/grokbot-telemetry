# sandbox_telemetry_parse — 2026-12-28 14:31:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=16055 lines=29
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10 |
| `process_role_sample` | 10 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |
| `store_fuse_start` | 1 |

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
| `chromeBrowserPssKb` | {'int': 10} |
| `chromeGpuPssKb` | {'int': 10} |
| `chromeOtherPssKb` | {'int': 10} |
| `chromeProcesses` | {'int': 10} |
| `chromeProfiles` | {'int': 10} |
| `chromeRendererMaxPssKb` | {'int': 10} |
| `chromeRendererPssKb` | {'int': 10} |
| `chromeRenderers` | {'int': 10} |
| `chromeTabs` | {'int': 10} |
| `chromeTabsProbedProfiles` | {'int': 10} |
| `chromeUtilityPssKb` | {'int': 10} |
| `desktopPssKb` | {'int': 10} |
| `hostPssKb` | {'int': 10} |
| `initMode` | {'str': 10} |
| `kind` | {'str': 10} |
| `memAvailableKb` | {'int': 10} |
| `memTotalKb` | {'int': 10} |
| `memoryTuning` | {'bool': 10} |
| `otherPssKb` | {'int': 10} |
| `processes` | {'int': 10} |
| `pssFallbackProcesses` | {'int': 10} |
| `pssShmemKb` | {'int': 10} |
| `shmemKb` | {'int': 10} |
| `systemdProcesses` | {'int': 10} |
| `systemdPssKb` | {'int': 10} |
| `tmpfsDevShmKb` | {'int': 10} |
| `tmpfsOtherKb` | {'int': 10} |
| `tmpfsRunKb` | {'int': 10} |
| `tmpfsRunUserKb` | {'int': 10} |
| `tmpfsTailnetKb` | {'int': 10} |
| `tmpfsTotalUsedKb` | {'int': 10} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 10} |
| `boundedLogPssKb` | {'int': 10} |
| `boxNodeOtherPssKb` | {'int': 10} |
| `boxSystemPssKb` | {'int': 10} |
| `cookiePersistPssKb` | {'int': 10} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 10} |
| `desktopOtherPssKb` | {'int': 10} |
| `egressTunnelPssKb` | {'int': 10} |
| `execDaemonPrimaryPssKb` | {'int': 10} |
| `execDaemonWindowProcesses` | {'int': 10} |
| `execDaemonWindowPssKb` | {'int': 10} |
| `exitWatchPssKb` | {'int': 10} |
| `kind` | {'str': 10} |
| `memoryTuning` | {'bool': 10} |
| `memoryWatchPssKb` | {'int': 10} |
| `picomPssKb` | {'int': 10} |
| `playwrightServerPssKb` | {'int': 10} |
| `playwrightWorkerPssKb` | {'int': 10} |
| `sandHostPssKb` | {'int': 10} |
| `sessionSyncPssKb` | {'int': 10} |
| `storeFusePssKb` | {'int': 10} |
| `supervisorPssKb` | {'int': 10} |
| `systemdJournaldPssKb` | {'int': 10} |
| `systemdOtherPssKb` | {'int': 10} |
| `trustAnchorsPssKb` | {'int': 10} |
| `uaGovernorPssKb` | {'int': 10} |
| `unrecognizedNodeProcesses` | {'int': 10} |
| `unrecognizedNodePssKb` | {'int': 10} |
| `unrecognizedOtherPssKb` | {'int': 10} |
| `webBotAuthPssKb` | {'int': 10} |
| `websockifyPssKb` | {'int': 10} |
| `windowRouterPssKb` | {'int': 10} |
| `x11vncPssKb` | {'int': 10} |
| `xfcePanelPssKb` | {'int': 10} |
| `xfwm4PssKb` | {'int': 10} |
| `xvfbPssKb` | {'int': 10} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=10 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
