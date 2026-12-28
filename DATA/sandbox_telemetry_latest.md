# sandbox_telemetry_parse — 2026-12-28 14:33:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=19133 lines=33
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 12 |
| `process_role_sample` | 12 |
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
| `chromeBrowserPssKb` | {'int': 12} |
| `chromeGpuPssKb` | {'int': 12} |
| `chromeOtherPssKb` | {'int': 12} |
| `chromeProcesses` | {'int': 12} |
| `chromeProfiles` | {'int': 12} |
| `chromeRendererMaxPssKb` | {'int': 12} |
| `chromeRendererPssKb` | {'int': 12} |
| `chromeRenderers` | {'int': 12} |
| `chromeTabs` | {'int': 12} |
| `chromeTabsProbedProfiles` | {'int': 12} |
| `chromeUtilityPssKb` | {'int': 12} |
| `desktopPssKb` | {'int': 12} |
| `hostPssKb` | {'int': 12} |
| `initMode` | {'str': 12} |
| `kind` | {'str': 12} |
| `memAvailableKb` | {'int': 12} |
| `memTotalKb` | {'int': 12} |
| `memoryTuning` | {'bool': 12} |
| `otherPssKb` | {'int': 12} |
| `processes` | {'int': 12} |
| `pssFallbackProcesses` | {'int': 12} |
| `pssShmemKb` | {'int': 12} |
| `shmemKb` | {'int': 12} |
| `systemdProcesses` | {'int': 12} |
| `systemdPssKb` | {'int': 12} |
| `tmpfsDevShmKb` | {'int': 12} |
| `tmpfsOtherKb` | {'int': 12} |
| `tmpfsRunKb` | {'int': 12} |
| `tmpfsRunUserKb` | {'int': 12} |
| `tmpfsTailnetKb` | {'int': 12} |
| `tmpfsTotalUsedKb` | {'int': 12} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 12} |
| `boundedLogPssKb` | {'int': 12} |
| `boxNodeOtherPssKb` | {'int': 12} |
| `boxSystemPssKb` | {'int': 12} |
| `cookiePersistPssKb` | {'int': 12} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 12} |
| `desktopOtherPssKb` | {'int': 12} |
| `egressTunnelPssKb` | {'int': 12} |
| `execDaemonPrimaryPssKb` | {'int': 12} |
| `execDaemonWindowProcesses` | {'int': 12} |
| `execDaemonWindowPssKb` | {'int': 12} |
| `exitWatchPssKb` | {'int': 12} |
| `kind` | {'str': 12} |
| `memoryTuning` | {'bool': 12} |
| `memoryWatchPssKb` | {'int': 12} |
| `picomPssKb` | {'int': 12} |
| `playwrightServerPssKb` | {'int': 12} |
| `playwrightWorkerPssKb` | {'int': 12} |
| `sandHostPssKb` | {'int': 12} |
| `sessionSyncPssKb` | {'int': 12} |
| `storeFusePssKb` | {'int': 12} |
| `supervisorPssKb` | {'int': 12} |
| `systemdJournaldPssKb` | {'int': 12} |
| `systemdOtherPssKb` | {'int': 12} |
| `trustAnchorsPssKb` | {'int': 12} |
| `uaGovernorPssKb` | {'int': 12} |
| `unrecognizedNodeProcesses` | {'int': 12} |
| `unrecognizedNodePssKb` | {'int': 12} |
| `unrecognizedOtherPssKb` | {'int': 12} |
| `webBotAuthPssKb` | {'int': 12} |
| `websockifyPssKb` | {'int': 12} |
| `windowRouterPssKb` | {'int': 12} |
| `x11vncPssKb` | {'int': 12} |
| `xfcePanelPssKb` | {'int': 12} |
| `xfwm4PssKb` | {'int': 12} |
| `xvfbPssKb` | {'int': 12} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=12 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
