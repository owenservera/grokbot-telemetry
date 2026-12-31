# sandbox_telemetry_parse — 2026-12-31 21:41:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5229787 lines=7460
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3374 |
| `process_role_sample` | 3374 |
| `store_fuse_start` | 700 |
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
| `chromeBrowserPssKb` | {'int': 3374} |
| `chromeGpuPssKb` | {'int': 3374} |
| `chromeOtherPssKb` | {'int': 3374} |
| `chromeProcesses` | {'int': 3374} |
| `chromeProfiles` | {'int': 3374} |
| `chromeRendererMaxPssKb` | {'int': 3374} |
| `chromeRendererPssKb` | {'int': 3374} |
| `chromeRenderers` | {'int': 3374} |
| `chromeTabs` | {'int': 3374} |
| `chromeTabsProbedProfiles` | {'int': 3374} |
| `chromeUtilityPssKb` | {'int': 3374} |
| `desktopPssKb` | {'int': 3374} |
| `hostPssKb` | {'int': 3374} |
| `initMode` | {'str': 3374} |
| `kind` | {'str': 3374} |
| `memAvailableKb` | {'int': 3374} |
| `memTotalKb` | {'int': 3374} |
| `memoryTuning` | {'bool': 3374} |
| `otherPssKb` | {'int': 3374} |
| `processes` | {'int': 3374} |
| `pssFallbackProcesses` | {'int': 3374} |
| `pssShmemKb` | {'int': 3374} |
| `shmemKb` | {'int': 3374} |
| `systemdProcesses` | {'int': 3374} |
| `systemdPssKb` | {'int': 3374} |
| `tmpfsDevShmKb` | {'int': 3374} |
| `tmpfsOtherKb` | {'int': 3374} |
| `tmpfsRunKb` | {'int': 3374} |
| `tmpfsRunUserKb` | {'int': 3374} |
| `tmpfsTailnetKb` | {'int': 3374} |
| `tmpfsTotalUsedKb` | {'int': 3374} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3374} |
| `boundedLogPssKb` | {'int': 3374} |
| `boxNodeOtherPssKb` | {'int': 3374} |
| `boxSystemPssKb` | {'int': 3374} |
| `cookiePersistPssKb` | {'int': 3374} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3374} |
| `desktopOtherPssKb` | {'int': 3374} |
| `egressTunnelPssKb` | {'int': 3374} |
| `execDaemonPrimaryPssKb` | {'int': 3374} |
| `execDaemonWindowProcesses` | {'int': 3374} |
| `execDaemonWindowPssKb` | {'int': 3374} |
| `exitWatchPssKb` | {'int': 3374} |
| `kind` | {'str': 3374} |
| `memoryTuning` | {'bool': 3374} |
| `memoryWatchPssKb` | {'int': 3374} |
| `picomPssKb` | {'int': 3374} |
| `playwrightServerPssKb` | {'int': 3374} |
| `playwrightWorkerPssKb` | {'int': 3374} |
| `sandHostPssKb` | {'int': 3374} |
| `sessionSyncPssKb` | {'int': 3374} |
| `storeFusePssKb` | {'int': 3374} |
| `supervisorPssKb` | {'int': 3374} |
| `systemdJournaldPssKb` | {'int': 3374} |
| `systemdOtherPssKb` | {'int': 3374} |
| `trustAnchorsPssKb` | {'int': 3374} |
| `uaGovernorPssKb` | {'int': 3374} |
| `unrecognizedNodeProcesses` | {'int': 3374} |
| `unrecognizedNodePssKb` | {'int': 3374} |
| `unrecognizedOtherPssKb` | {'int': 3374} |
| `webBotAuthPssKb` | {'int': 3374} |
| `websockifyPssKb` | {'int': 3374} |
| `windowRouterPssKb` | {'int': 3374} |
| `x11vncPssKb` | {'int': 3374} |
| `xfcePanelPssKb` | {'int': 3374} |
| `xfwm4PssKb` | {'int': 3374} |
| `xvfbPssKb` | {'int': 3374} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 700} |
| `kind` | {'str': 700} |
| `source` | {'str': 700} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3374 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
