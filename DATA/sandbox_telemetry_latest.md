# sandbox_telemetry_parse — 2026-12-30 06:01:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2664369 lines=3781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1720 |
| `process_role_sample` | 1720 |
| `store_fuse_start` | 333 |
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
| `chromeBrowserPssKb` | {'int': 1720} |
| `chromeGpuPssKb` | {'int': 1720} |
| `chromeOtherPssKb` | {'int': 1720} |
| `chromeProcesses` | {'int': 1720} |
| `chromeProfiles` | {'int': 1720} |
| `chromeRendererMaxPssKb` | {'int': 1720} |
| `chromeRendererPssKb` | {'int': 1720} |
| `chromeRenderers` | {'int': 1720} |
| `chromeTabs` | {'int': 1720} |
| `chromeTabsProbedProfiles` | {'int': 1720} |
| `chromeUtilityPssKb` | {'int': 1720} |
| `desktopPssKb` | {'int': 1720} |
| `hostPssKb` | {'int': 1720} |
| `initMode` | {'str': 1720} |
| `kind` | {'str': 1720} |
| `memAvailableKb` | {'int': 1720} |
| `memTotalKb` | {'int': 1720} |
| `memoryTuning` | {'bool': 1720} |
| `otherPssKb` | {'int': 1720} |
| `processes` | {'int': 1720} |
| `pssFallbackProcesses` | {'int': 1720} |
| `pssShmemKb` | {'int': 1720} |
| `shmemKb` | {'int': 1720} |
| `systemdProcesses` | {'int': 1720} |
| `systemdPssKb` | {'int': 1720} |
| `tmpfsDevShmKb` | {'int': 1720} |
| `tmpfsOtherKb` | {'int': 1720} |
| `tmpfsRunKb` | {'int': 1720} |
| `tmpfsRunUserKb` | {'int': 1720} |
| `tmpfsTailnetKb` | {'int': 1720} |
| `tmpfsTotalUsedKb` | {'int': 1720} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1720} |
| `boundedLogPssKb` | {'int': 1720} |
| `boxNodeOtherPssKb` | {'int': 1720} |
| `boxSystemPssKb` | {'int': 1720} |
| `cookiePersistPssKb` | {'int': 1720} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1720} |
| `desktopOtherPssKb` | {'int': 1720} |
| `egressTunnelPssKb` | {'int': 1720} |
| `execDaemonPrimaryPssKb` | {'int': 1720} |
| `execDaemonWindowProcesses` | {'int': 1720} |
| `execDaemonWindowPssKb` | {'int': 1720} |
| `exitWatchPssKb` | {'int': 1720} |
| `kind` | {'str': 1720} |
| `memoryTuning` | {'bool': 1720} |
| `memoryWatchPssKb` | {'int': 1720} |
| `picomPssKb` | {'int': 1720} |
| `playwrightServerPssKb` | {'int': 1720} |
| `playwrightWorkerPssKb` | {'int': 1720} |
| `sandHostPssKb` | {'int': 1720} |
| `sessionSyncPssKb` | {'int': 1720} |
| `storeFusePssKb` | {'int': 1720} |
| `supervisorPssKb` | {'int': 1720} |
| `systemdJournaldPssKb` | {'int': 1720} |
| `systemdOtherPssKb` | {'int': 1720} |
| `trustAnchorsPssKb` | {'int': 1720} |
| `uaGovernorPssKb` | {'int': 1720} |
| `unrecognizedNodeProcesses` | {'int': 1720} |
| `unrecognizedNodePssKb` | {'int': 1720} |
| `unrecognizedOtherPssKb` | {'int': 1720} |
| `webBotAuthPssKb` | {'int': 1720} |
| `websockifyPssKb` | {'int': 1720} |
| `windowRouterPssKb` | {'int': 1720} |
| `x11vncPssKb` | {'int': 1720} |
| `xfcePanelPssKb` | {'int': 1720} |
| `xfwm4PssKb` | {'int': 1720} |
| `xvfbPssKb` | {'int': 1720} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1720 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
