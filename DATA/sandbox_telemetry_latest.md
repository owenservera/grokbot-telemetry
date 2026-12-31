# sandbox_telemetry_parse — 2026-12-31 20:29:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5150652 lines=7346
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3323 |
| `process_role_sample` | 3323 |
| `store_fuse_start` | 688 |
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
| `chromeBrowserPssKb` | {'int': 3323} |
| `chromeGpuPssKb` | {'int': 3323} |
| `chromeOtherPssKb` | {'int': 3323} |
| `chromeProcesses` | {'int': 3323} |
| `chromeProfiles` | {'int': 3323} |
| `chromeRendererMaxPssKb` | {'int': 3323} |
| `chromeRendererPssKb` | {'int': 3323} |
| `chromeRenderers` | {'int': 3323} |
| `chromeTabs` | {'int': 3323} |
| `chromeTabsProbedProfiles` | {'int': 3323} |
| `chromeUtilityPssKb` | {'int': 3323} |
| `desktopPssKb` | {'int': 3323} |
| `hostPssKb` | {'int': 3323} |
| `initMode` | {'str': 3323} |
| `kind` | {'str': 3323} |
| `memAvailableKb` | {'int': 3323} |
| `memTotalKb` | {'int': 3323} |
| `memoryTuning` | {'bool': 3323} |
| `otherPssKb` | {'int': 3323} |
| `processes` | {'int': 3323} |
| `pssFallbackProcesses` | {'int': 3323} |
| `pssShmemKb` | {'int': 3323} |
| `shmemKb` | {'int': 3323} |
| `systemdProcesses` | {'int': 3323} |
| `systemdPssKb` | {'int': 3323} |
| `tmpfsDevShmKb` | {'int': 3323} |
| `tmpfsOtherKb` | {'int': 3323} |
| `tmpfsRunKb` | {'int': 3323} |
| `tmpfsRunUserKb` | {'int': 3323} |
| `tmpfsTailnetKb` | {'int': 3323} |
| `tmpfsTotalUsedKb` | {'int': 3323} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3323} |
| `boundedLogPssKb` | {'int': 3323} |
| `boxNodeOtherPssKb` | {'int': 3323} |
| `boxSystemPssKb` | {'int': 3323} |
| `cookiePersistPssKb` | {'int': 3323} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3323} |
| `desktopOtherPssKb` | {'int': 3323} |
| `egressTunnelPssKb` | {'int': 3323} |
| `execDaemonPrimaryPssKb` | {'int': 3323} |
| `execDaemonWindowProcesses` | {'int': 3323} |
| `execDaemonWindowPssKb` | {'int': 3323} |
| `exitWatchPssKb` | {'int': 3323} |
| `kind` | {'str': 3323} |
| `memoryTuning` | {'bool': 3323} |
| `memoryWatchPssKb` | {'int': 3323} |
| `picomPssKb` | {'int': 3323} |
| `playwrightServerPssKb` | {'int': 3323} |
| `playwrightWorkerPssKb` | {'int': 3323} |
| `sandHostPssKb` | {'int': 3323} |
| `sessionSyncPssKb` | {'int': 3323} |
| `storeFusePssKb` | {'int': 3323} |
| `supervisorPssKb` | {'int': 3323} |
| `systemdJournaldPssKb` | {'int': 3323} |
| `systemdOtherPssKb` | {'int': 3323} |
| `trustAnchorsPssKb` | {'int': 3323} |
| `uaGovernorPssKb` | {'int': 3323} |
| `unrecognizedNodeProcesses` | {'int': 3323} |
| `unrecognizedNodePssKb` | {'int': 3323} |
| `unrecognizedOtherPssKb` | {'int': 3323} |
| `webBotAuthPssKb` | {'int': 3323} |
| `websockifyPssKb` | {'int': 3323} |
| `windowRouterPssKb` | {'int': 3323} |
| `x11vncPssKb` | {'int': 3323} |
| `xfcePanelPssKb` | {'int': 3323} |
| `xfwm4PssKb` | {'int': 3323} |
| `xvfbPssKb` | {'int': 3323} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 688} |
| `kind` | {'str': 688} |
| `source` | {'str': 688} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3323 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
