# sandbox_telemetry_parse — 2026-12-30 05:30:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2618379 lines=3721
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1690 |
| `process_role_sample` | 1690 |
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
| `chromeBrowserPssKb` | {'int': 1690} |
| `chromeGpuPssKb` | {'int': 1690} |
| `chromeOtherPssKb` | {'int': 1690} |
| `chromeProcesses` | {'int': 1690} |
| `chromeProfiles` | {'int': 1690} |
| `chromeRendererMaxPssKb` | {'int': 1690} |
| `chromeRendererPssKb` | {'int': 1690} |
| `chromeRenderers` | {'int': 1690} |
| `chromeTabs` | {'int': 1690} |
| `chromeTabsProbedProfiles` | {'int': 1690} |
| `chromeUtilityPssKb` | {'int': 1690} |
| `desktopPssKb` | {'int': 1690} |
| `hostPssKb` | {'int': 1690} |
| `initMode` | {'str': 1690} |
| `kind` | {'str': 1690} |
| `memAvailableKb` | {'int': 1690} |
| `memTotalKb` | {'int': 1690} |
| `memoryTuning` | {'bool': 1690} |
| `otherPssKb` | {'int': 1690} |
| `processes` | {'int': 1690} |
| `pssFallbackProcesses` | {'int': 1690} |
| `pssShmemKb` | {'int': 1690} |
| `shmemKb` | {'int': 1690} |
| `systemdProcesses` | {'int': 1690} |
| `systemdPssKb` | {'int': 1690} |
| `tmpfsDevShmKb` | {'int': 1690} |
| `tmpfsOtherKb` | {'int': 1690} |
| `tmpfsRunKb` | {'int': 1690} |
| `tmpfsRunUserKb` | {'int': 1690} |
| `tmpfsTailnetKb` | {'int': 1690} |
| `tmpfsTotalUsedKb` | {'int': 1690} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1690} |
| `boundedLogPssKb` | {'int': 1690} |
| `boxNodeOtherPssKb` | {'int': 1690} |
| `boxSystemPssKb` | {'int': 1690} |
| `cookiePersistPssKb` | {'int': 1690} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1690} |
| `desktopOtherPssKb` | {'int': 1690} |
| `egressTunnelPssKb` | {'int': 1690} |
| `execDaemonPrimaryPssKb` | {'int': 1690} |
| `execDaemonWindowProcesses` | {'int': 1690} |
| `execDaemonWindowPssKb` | {'int': 1690} |
| `exitWatchPssKb` | {'int': 1690} |
| `kind` | {'str': 1690} |
| `memoryTuning` | {'bool': 1690} |
| `memoryWatchPssKb` | {'int': 1690} |
| `picomPssKb` | {'int': 1690} |
| `playwrightServerPssKb` | {'int': 1690} |
| `playwrightWorkerPssKb` | {'int': 1690} |
| `sandHostPssKb` | {'int': 1690} |
| `sessionSyncPssKb` | {'int': 1690} |
| `storeFusePssKb` | {'int': 1690} |
| `supervisorPssKb` | {'int': 1690} |
| `systemdJournaldPssKb` | {'int': 1690} |
| `systemdOtherPssKb` | {'int': 1690} |
| `trustAnchorsPssKb` | {'int': 1690} |
| `uaGovernorPssKb` | {'int': 1690} |
| `unrecognizedNodeProcesses` | {'int': 1690} |
| `unrecognizedNodePssKb` | {'int': 1690} |
| `unrecognizedOtherPssKb` | {'int': 1690} |
| `webBotAuthPssKb` | {'int': 1690} |
| `websockifyPssKb` | {'int': 1690} |
| `windowRouterPssKb` | {'int': 1690} |
| `x11vncPssKb` | {'int': 1690} |
| `xfcePanelPssKb` | {'int': 1690} |
| `xfwm4PssKb` | {'int': 1690} |
| `xvfbPssKb` | {'int': 1690} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1690 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
