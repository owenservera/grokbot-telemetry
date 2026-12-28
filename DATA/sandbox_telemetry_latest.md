# sandbox_telemetry_parse — 2026-12-28 22:33:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=554032 lines=798
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 357 |
| `process_role_sample` | 357 |
| `store_fuse_start` | 76 |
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
| `chromeBrowserPssKb` | {'int': 357} |
| `chromeGpuPssKb` | {'int': 357} |
| `chromeOtherPssKb` | {'int': 357} |
| `chromeProcesses` | {'int': 357} |
| `chromeProfiles` | {'int': 357} |
| `chromeRendererMaxPssKb` | {'int': 357} |
| `chromeRendererPssKb` | {'int': 357} |
| `chromeRenderers` | {'int': 357} |
| `chromeTabs` | {'int': 357} |
| `chromeTabsProbedProfiles` | {'int': 357} |
| `chromeUtilityPssKb` | {'int': 357} |
| `desktopPssKb` | {'int': 357} |
| `hostPssKb` | {'int': 357} |
| `initMode` | {'str': 357} |
| `kind` | {'str': 357} |
| `memAvailableKb` | {'int': 357} |
| `memTotalKb` | {'int': 357} |
| `memoryTuning` | {'bool': 357} |
| `otherPssKb` | {'int': 357} |
| `processes` | {'int': 357} |
| `pssFallbackProcesses` | {'int': 357} |
| `pssShmemKb` | {'int': 357} |
| `shmemKb` | {'int': 357} |
| `systemdProcesses` | {'int': 357} |
| `systemdPssKb` | {'int': 357} |
| `tmpfsDevShmKb` | {'int': 357} |
| `tmpfsOtherKb` | {'int': 357} |
| `tmpfsRunKb` | {'int': 357} |
| `tmpfsRunUserKb` | {'int': 357} |
| `tmpfsTailnetKb` | {'int': 357} |
| `tmpfsTotalUsedKb` | {'int': 357} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 357} |
| `boundedLogPssKb` | {'int': 357} |
| `boxNodeOtherPssKb` | {'int': 357} |
| `boxSystemPssKb` | {'int': 357} |
| `cookiePersistPssKb` | {'int': 357} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 357} |
| `desktopOtherPssKb` | {'int': 357} |
| `egressTunnelPssKb` | {'int': 357} |
| `execDaemonPrimaryPssKb` | {'int': 357} |
| `execDaemonWindowProcesses` | {'int': 357} |
| `execDaemonWindowPssKb` | {'int': 357} |
| `exitWatchPssKb` | {'int': 357} |
| `kind` | {'str': 357} |
| `memoryTuning` | {'bool': 357} |
| `memoryWatchPssKb` | {'int': 357} |
| `picomPssKb` | {'int': 357} |
| `playwrightServerPssKb` | {'int': 357} |
| `playwrightWorkerPssKb` | {'int': 357} |
| `sandHostPssKb` | {'int': 357} |
| `sessionSyncPssKb` | {'int': 357} |
| `storeFusePssKb` | {'int': 357} |
| `supervisorPssKb` | {'int': 357} |
| `systemdJournaldPssKb` | {'int': 357} |
| `systemdOtherPssKb` | {'int': 357} |
| `trustAnchorsPssKb` | {'int': 357} |
| `uaGovernorPssKb` | {'int': 357} |
| `unrecognizedNodeProcesses` | {'int': 357} |
| `unrecognizedNodePssKb` | {'int': 357} |
| `unrecognizedOtherPssKb` | {'int': 357} |
| `webBotAuthPssKb` | {'int': 357} |
| `websockifyPssKb` | {'int': 357} |
| `windowRouterPssKb` | {'int': 357} |
| `x11vncPssKb` | {'int': 357} |
| `xfcePanelPssKb` | {'int': 357} |
| `xfwm4PssKb` | {'int': 357} |
| `xvfbPssKb` | {'int': 357} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 76} |
| `kind` | {'str': 76} |
| `source` | {'str': 76} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=357 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
