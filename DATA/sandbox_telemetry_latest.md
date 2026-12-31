# sandbox_telemetry_parse — 2026-12-31 23:19:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5329145 lines=7604
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3438 |
| `process_role_sample` | 3438 |
| `store_fuse_start` | 716 |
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
| `chromeBrowserPssKb` | {'int': 3438} |
| `chromeGpuPssKb` | {'int': 3438} |
| `chromeOtherPssKb` | {'int': 3438} |
| `chromeProcesses` | {'int': 3438} |
| `chromeProfiles` | {'int': 3438} |
| `chromeRendererMaxPssKb` | {'int': 3438} |
| `chromeRendererPssKb` | {'int': 3438} |
| `chromeRenderers` | {'int': 3438} |
| `chromeTabs` | {'int': 3438} |
| `chromeTabsProbedProfiles` | {'int': 3438} |
| `chromeUtilityPssKb` | {'int': 3438} |
| `desktopPssKb` | {'int': 3438} |
| `hostPssKb` | {'int': 3438} |
| `initMode` | {'str': 3438} |
| `kind` | {'str': 3438} |
| `memAvailableKb` | {'int': 3438} |
| `memTotalKb` | {'int': 3438} |
| `memoryTuning` | {'bool': 3438} |
| `otherPssKb` | {'int': 3438} |
| `processes` | {'int': 3438} |
| `pssFallbackProcesses` | {'int': 3438} |
| `pssShmemKb` | {'int': 3438} |
| `shmemKb` | {'int': 3438} |
| `systemdProcesses` | {'int': 3438} |
| `systemdPssKb` | {'int': 3438} |
| `tmpfsDevShmKb` | {'int': 3438} |
| `tmpfsOtherKb` | {'int': 3438} |
| `tmpfsRunKb` | {'int': 3438} |
| `tmpfsRunUserKb` | {'int': 3438} |
| `tmpfsTailnetKb` | {'int': 3438} |
| `tmpfsTotalUsedKb` | {'int': 3438} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3438} |
| `boundedLogPssKb` | {'int': 3438} |
| `boxNodeOtherPssKb` | {'int': 3438} |
| `boxSystemPssKb` | {'int': 3438} |
| `cookiePersistPssKb` | {'int': 3438} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3438} |
| `desktopOtherPssKb` | {'int': 3438} |
| `egressTunnelPssKb` | {'int': 3438} |
| `execDaemonPrimaryPssKb` | {'int': 3438} |
| `execDaemonWindowProcesses` | {'int': 3438} |
| `execDaemonWindowPssKb` | {'int': 3438} |
| `exitWatchPssKb` | {'int': 3438} |
| `kind` | {'str': 3438} |
| `memoryTuning` | {'bool': 3438} |
| `memoryWatchPssKb` | {'int': 3438} |
| `picomPssKb` | {'int': 3438} |
| `playwrightServerPssKb` | {'int': 3438} |
| `playwrightWorkerPssKb` | {'int': 3438} |
| `sandHostPssKb` | {'int': 3438} |
| `sessionSyncPssKb` | {'int': 3438} |
| `storeFusePssKb` | {'int': 3438} |
| `supervisorPssKb` | {'int': 3438} |
| `systemdJournaldPssKb` | {'int': 3438} |
| `systemdOtherPssKb` | {'int': 3438} |
| `trustAnchorsPssKb` | {'int': 3438} |
| `uaGovernorPssKb` | {'int': 3438} |
| `unrecognizedNodeProcesses` | {'int': 3438} |
| `unrecognizedNodePssKb` | {'int': 3438} |
| `unrecognizedOtherPssKb` | {'int': 3438} |
| `webBotAuthPssKb` | {'int': 3438} |
| `websockifyPssKb` | {'int': 3438} |
| `windowRouterPssKb` | {'int': 3438} |
| `x11vncPssKb` | {'int': 3438} |
| `xfcePanelPssKb` | {'int': 3438} |
| `xfwm4PssKb` | {'int': 3438} |
| `xvfbPssKb` | {'int': 3438} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 716} |
| `kind` | {'str': 716} |
| `source` | {'str': 716} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3438 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
