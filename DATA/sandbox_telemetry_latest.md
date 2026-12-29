# sandbox_telemetry_parse — 2026-12-29 16:28:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1743713 lines=2488
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1125 |
| `process_role_sample` | 1125 |
| `store_fuse_start` | 230 |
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
| `chromeBrowserPssKb` | {'int': 1125} |
| `chromeGpuPssKb` | {'int': 1125} |
| `chromeOtherPssKb` | {'int': 1125} |
| `chromeProcesses` | {'int': 1125} |
| `chromeProfiles` | {'int': 1125} |
| `chromeRendererMaxPssKb` | {'int': 1125} |
| `chromeRendererPssKb` | {'int': 1125} |
| `chromeRenderers` | {'int': 1125} |
| `chromeTabs` | {'int': 1125} |
| `chromeTabsProbedProfiles` | {'int': 1125} |
| `chromeUtilityPssKb` | {'int': 1125} |
| `desktopPssKb` | {'int': 1125} |
| `hostPssKb` | {'int': 1125} |
| `initMode` | {'str': 1125} |
| `kind` | {'str': 1125} |
| `memAvailableKb` | {'int': 1125} |
| `memTotalKb` | {'int': 1125} |
| `memoryTuning` | {'bool': 1125} |
| `otherPssKb` | {'int': 1125} |
| `processes` | {'int': 1125} |
| `pssFallbackProcesses` | {'int': 1125} |
| `pssShmemKb` | {'int': 1125} |
| `shmemKb` | {'int': 1125} |
| `systemdProcesses` | {'int': 1125} |
| `systemdPssKb` | {'int': 1125} |
| `tmpfsDevShmKb` | {'int': 1125} |
| `tmpfsOtherKb` | {'int': 1125} |
| `tmpfsRunKb` | {'int': 1125} |
| `tmpfsRunUserKb` | {'int': 1125} |
| `tmpfsTailnetKb` | {'int': 1125} |
| `tmpfsTotalUsedKb` | {'int': 1125} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1125} |
| `boundedLogPssKb` | {'int': 1125} |
| `boxNodeOtherPssKb` | {'int': 1125} |
| `boxSystemPssKb` | {'int': 1125} |
| `cookiePersistPssKb` | {'int': 1125} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1125} |
| `desktopOtherPssKb` | {'int': 1125} |
| `egressTunnelPssKb` | {'int': 1125} |
| `execDaemonPrimaryPssKb` | {'int': 1125} |
| `execDaemonWindowProcesses` | {'int': 1125} |
| `execDaemonWindowPssKb` | {'int': 1125} |
| `exitWatchPssKb` | {'int': 1125} |
| `kind` | {'str': 1125} |
| `memoryTuning` | {'bool': 1125} |
| `memoryWatchPssKb` | {'int': 1125} |
| `picomPssKb` | {'int': 1125} |
| `playwrightServerPssKb` | {'int': 1125} |
| `playwrightWorkerPssKb` | {'int': 1125} |
| `sandHostPssKb` | {'int': 1125} |
| `sessionSyncPssKb` | {'int': 1125} |
| `storeFusePssKb` | {'int': 1125} |
| `supervisorPssKb` | {'int': 1125} |
| `systemdJournaldPssKb` | {'int': 1125} |
| `systemdOtherPssKb` | {'int': 1125} |
| `trustAnchorsPssKb` | {'int': 1125} |
| `uaGovernorPssKb` | {'int': 1125} |
| `unrecognizedNodeProcesses` | {'int': 1125} |
| `unrecognizedNodePssKb` | {'int': 1125} |
| `unrecognizedOtherPssKb` | {'int': 1125} |
| `webBotAuthPssKb` | {'int': 1125} |
| `websockifyPssKb` | {'int': 1125} |
| `windowRouterPssKb` | {'int': 1125} |
| `x11vncPssKb` | {'int': 1125} |
| `xfcePanelPssKb` | {'int': 1125} |
| `xfwm4PssKb` | {'int': 1125} |
| `xvfbPssKb` | {'int': 1125} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 230} |
| `kind` | {'str': 230} |
| `source` | {'str': 230} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1125 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
