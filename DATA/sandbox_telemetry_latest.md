# sandbox_telemetry_parse — 2026-12-31 20:31:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5153798 lines=7351
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3325 |
| `process_role_sample` | 3325 |
| `store_fuse_start` | 689 |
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
| `chromeBrowserPssKb` | {'int': 3325} |
| `chromeGpuPssKb` | {'int': 3325} |
| `chromeOtherPssKb` | {'int': 3325} |
| `chromeProcesses` | {'int': 3325} |
| `chromeProfiles` | {'int': 3325} |
| `chromeRendererMaxPssKb` | {'int': 3325} |
| `chromeRendererPssKb` | {'int': 3325} |
| `chromeRenderers` | {'int': 3325} |
| `chromeTabs` | {'int': 3325} |
| `chromeTabsProbedProfiles` | {'int': 3325} |
| `chromeUtilityPssKb` | {'int': 3325} |
| `desktopPssKb` | {'int': 3325} |
| `hostPssKb` | {'int': 3325} |
| `initMode` | {'str': 3325} |
| `kind` | {'str': 3325} |
| `memAvailableKb` | {'int': 3325} |
| `memTotalKb` | {'int': 3325} |
| `memoryTuning` | {'bool': 3325} |
| `otherPssKb` | {'int': 3325} |
| `processes` | {'int': 3325} |
| `pssFallbackProcesses` | {'int': 3325} |
| `pssShmemKb` | {'int': 3325} |
| `shmemKb` | {'int': 3325} |
| `systemdProcesses` | {'int': 3325} |
| `systemdPssKb` | {'int': 3325} |
| `tmpfsDevShmKb` | {'int': 3325} |
| `tmpfsOtherKb` | {'int': 3325} |
| `tmpfsRunKb` | {'int': 3325} |
| `tmpfsRunUserKb` | {'int': 3325} |
| `tmpfsTailnetKb` | {'int': 3325} |
| `tmpfsTotalUsedKb` | {'int': 3325} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3325} |
| `boundedLogPssKb` | {'int': 3325} |
| `boxNodeOtherPssKb` | {'int': 3325} |
| `boxSystemPssKb` | {'int': 3325} |
| `cookiePersistPssKb` | {'int': 3325} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3325} |
| `desktopOtherPssKb` | {'int': 3325} |
| `egressTunnelPssKb` | {'int': 3325} |
| `execDaemonPrimaryPssKb` | {'int': 3325} |
| `execDaemonWindowProcesses` | {'int': 3325} |
| `execDaemonWindowPssKb` | {'int': 3325} |
| `exitWatchPssKb` | {'int': 3325} |
| `kind` | {'str': 3325} |
| `memoryTuning` | {'bool': 3325} |
| `memoryWatchPssKb` | {'int': 3325} |
| `picomPssKb` | {'int': 3325} |
| `playwrightServerPssKb` | {'int': 3325} |
| `playwrightWorkerPssKb` | {'int': 3325} |
| `sandHostPssKb` | {'int': 3325} |
| `sessionSyncPssKb` | {'int': 3325} |
| `storeFusePssKb` | {'int': 3325} |
| `supervisorPssKb` | {'int': 3325} |
| `systemdJournaldPssKb` | {'int': 3325} |
| `systemdOtherPssKb` | {'int': 3325} |
| `trustAnchorsPssKb` | {'int': 3325} |
| `uaGovernorPssKb` | {'int': 3325} |
| `unrecognizedNodeProcesses` | {'int': 3325} |
| `unrecognizedNodePssKb` | {'int': 3325} |
| `unrecognizedOtherPssKb` | {'int': 3325} |
| `webBotAuthPssKb` | {'int': 3325} |
| `websockifyPssKb` | {'int': 3325} |
| `windowRouterPssKb` | {'int': 3325} |
| `x11vncPssKb` | {'int': 3325} |
| `xfcePanelPssKb` | {'int': 3325} |
| `xfwm4PssKb` | {'int': 3325} |
| `xvfbPssKb` | {'int': 3325} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 689} |
| `kind` | {'str': 689} |
| `source` | {'str': 689} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3325 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
