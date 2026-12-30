# sandbox_telemetry_parse — 2026-12-30 23:00:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3782233 lines=5378
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2441 |
| `process_role_sample` | 2441 |
| `store_fuse_start` | 484 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2441} |
| `chromeGpuPssKb` | {'int': 2441} |
| `chromeOtherPssKb` | {'int': 2441} |
| `chromeProcesses` | {'int': 2441} |
| `chromeProfiles` | {'int': 2441} |
| `chromeRendererMaxPssKb` | {'int': 2441} |
| `chromeRendererPssKb` | {'int': 2441} |
| `chromeRenderers` | {'int': 2441} |
| `chromeTabs` | {'int': 2441} |
| `chromeTabsProbedProfiles` | {'int': 2441} |
| `chromeUtilityPssKb` | {'int': 2441} |
| `desktopPssKb` | {'int': 2441} |
| `hostPssKb` | {'int': 2441} |
| `initMode` | {'str': 2441} |
| `kind` | {'str': 2441} |
| `memAvailableKb` | {'int': 2441} |
| `memTotalKb` | {'int': 2441} |
| `memoryTuning` | {'bool': 2441} |
| `otherPssKb` | {'int': 2441} |
| `processes` | {'int': 2441} |
| `pssFallbackProcesses` | {'int': 2441} |
| `pssShmemKb` | {'int': 2441} |
| `shmemKb` | {'int': 2441} |
| `systemdProcesses` | {'int': 2441} |
| `systemdPssKb` | {'int': 2441} |
| `tmpfsDevShmKb` | {'int': 2441} |
| `tmpfsOtherKb` | {'int': 2441} |
| `tmpfsRunKb` | {'int': 2441} |
| `tmpfsRunUserKb` | {'int': 2441} |
| `tmpfsTailnetKb` | {'int': 2441} |
| `tmpfsTotalUsedKb` | {'int': 2441} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2441} |
| `boundedLogPssKb` | {'int': 2441} |
| `boxNodeOtherPssKb` | {'int': 2441} |
| `boxSystemPssKb` | {'int': 2441} |
| `cookiePersistPssKb` | {'int': 2441} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2441} |
| `desktopOtherPssKb` | {'int': 2441} |
| `egressTunnelPssKb` | {'int': 2441} |
| `execDaemonPrimaryPssKb` | {'int': 2441} |
| `execDaemonWindowProcesses` | {'int': 2441} |
| `execDaemonWindowPssKb` | {'int': 2441} |
| `exitWatchPssKb` | {'int': 2441} |
| `kind` | {'str': 2441} |
| `memoryTuning` | {'bool': 2441} |
| `memoryWatchPssKb` | {'int': 2441} |
| `picomPssKb` | {'int': 2441} |
| `playwrightServerPssKb` | {'int': 2441} |
| `playwrightWorkerPssKb` | {'int': 2441} |
| `sandHostPssKb` | {'int': 2441} |
| `sessionSyncPssKb` | {'int': 2441} |
| `storeFusePssKb` | {'int': 2441} |
| `supervisorPssKb` | {'int': 2441} |
| `systemdJournaldPssKb` | {'int': 2441} |
| `systemdOtherPssKb` | {'int': 2441} |
| `trustAnchorsPssKb` | {'int': 2441} |
| `uaGovernorPssKb` | {'int': 2441} |
| `unrecognizedNodeProcesses` | {'int': 2441} |
| `unrecognizedNodePssKb` | {'int': 2441} |
| `unrecognizedOtherPssKb` | {'int': 2441} |
| `webBotAuthPssKb` | {'int': 2441} |
| `websockifyPssKb` | {'int': 2441} |
| `windowRouterPssKb` | {'int': 2441} |
| `x11vncPssKb` | {'int': 2441} |
| `xfcePanelPssKb` | {'int': 2441} |
| `xfwm4PssKb` | {'int': 2441} |
| `xvfbPssKb` | {'int': 2441} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 484} |
| `kind` | {'str': 484} |
| `source` | {'str': 484} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2441 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
