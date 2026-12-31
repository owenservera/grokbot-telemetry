# sandbox_telemetry_parse — 2026-12-31 21:51:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5237605 lines=7472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3379 |
| `process_role_sample` | 3379 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 3379} |
| `chromeGpuPssKb` | {'int': 3379} |
| `chromeOtherPssKb` | {'int': 3379} |
| `chromeProcesses` | {'int': 3379} |
| `chromeProfiles` | {'int': 3379} |
| `chromeRendererMaxPssKb` | {'int': 3379} |
| `chromeRendererPssKb` | {'int': 3379} |
| `chromeRenderers` | {'int': 3379} |
| `chromeTabs` | {'int': 3379} |
| `chromeTabsProbedProfiles` | {'int': 3379} |
| `chromeUtilityPssKb` | {'int': 3379} |
| `desktopPssKb` | {'int': 3379} |
| `hostPssKb` | {'int': 3379} |
| `initMode` | {'str': 3379} |
| `kind` | {'str': 3379} |
| `memAvailableKb` | {'int': 3379} |
| `memTotalKb` | {'int': 3379} |
| `memoryTuning` | {'bool': 3379} |
| `otherPssKb` | {'int': 3379} |
| `processes` | {'int': 3379} |
| `pssFallbackProcesses` | {'int': 3379} |
| `pssShmemKb` | {'int': 3379} |
| `shmemKb` | {'int': 3379} |
| `systemdProcesses` | {'int': 3379} |
| `systemdPssKb` | {'int': 3379} |
| `tmpfsDevShmKb` | {'int': 3379} |
| `tmpfsOtherKb` | {'int': 3379} |
| `tmpfsRunKb` | {'int': 3379} |
| `tmpfsRunUserKb` | {'int': 3379} |
| `tmpfsTailnetKb` | {'int': 3379} |
| `tmpfsTotalUsedKb` | {'int': 3379} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3379} |
| `boundedLogPssKb` | {'int': 3379} |
| `boxNodeOtherPssKb` | {'int': 3379} |
| `boxSystemPssKb` | {'int': 3379} |
| `cookiePersistPssKb` | {'int': 3379} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3379} |
| `desktopOtherPssKb` | {'int': 3379} |
| `egressTunnelPssKb` | {'int': 3379} |
| `execDaemonPrimaryPssKb` | {'int': 3379} |
| `execDaemonWindowProcesses` | {'int': 3379} |
| `execDaemonWindowPssKb` | {'int': 3379} |
| `exitWatchPssKb` | {'int': 3379} |
| `kind` | {'str': 3379} |
| `memoryTuning` | {'bool': 3379} |
| `memoryWatchPssKb` | {'int': 3379} |
| `picomPssKb` | {'int': 3379} |
| `playwrightServerPssKb` | {'int': 3379} |
| `playwrightWorkerPssKb` | {'int': 3379} |
| `sandHostPssKb` | {'int': 3379} |
| `sessionSyncPssKb` | {'int': 3379} |
| `storeFusePssKb` | {'int': 3379} |
| `supervisorPssKb` | {'int': 3379} |
| `systemdJournaldPssKb` | {'int': 3379} |
| `systemdOtherPssKb` | {'int': 3379} |
| `trustAnchorsPssKb` | {'int': 3379} |
| `uaGovernorPssKb` | {'int': 3379} |
| `unrecognizedNodeProcesses` | {'int': 3379} |
| `unrecognizedNodePssKb` | {'int': 3379} |
| `unrecognizedOtherPssKb` | {'int': 3379} |
| `webBotAuthPssKb` | {'int': 3379} |
| `websockifyPssKb` | {'int': 3379} |
| `windowRouterPssKb` | {'int': 3379} |
| `x11vncPssKb` | {'int': 3379} |
| `xfcePanelPssKb` | {'int': 3379} |
| `xfwm4PssKb` | {'int': 3379} |
| `xvfbPssKb` | {'int': 3379} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3379 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
