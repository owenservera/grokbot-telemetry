# sandbox_telemetry_parse — 2026-12-30 11:53:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3051707 lines=4331
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1970 |
| `process_role_sample` | 1970 |
| `store_fuse_start` | 383 |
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
| `chromeBrowserPssKb` | {'int': 1970} |
| `chromeGpuPssKb` | {'int': 1970} |
| `chromeOtherPssKb` | {'int': 1970} |
| `chromeProcesses` | {'int': 1970} |
| `chromeProfiles` | {'int': 1970} |
| `chromeRendererMaxPssKb` | {'int': 1970} |
| `chromeRendererPssKb` | {'int': 1970} |
| `chromeRenderers` | {'int': 1970} |
| `chromeTabs` | {'int': 1970} |
| `chromeTabsProbedProfiles` | {'int': 1970} |
| `chromeUtilityPssKb` | {'int': 1970} |
| `desktopPssKb` | {'int': 1970} |
| `hostPssKb` | {'int': 1970} |
| `initMode` | {'str': 1970} |
| `kind` | {'str': 1970} |
| `memAvailableKb` | {'int': 1970} |
| `memTotalKb` | {'int': 1970} |
| `memoryTuning` | {'bool': 1970} |
| `otherPssKb` | {'int': 1970} |
| `processes` | {'int': 1970} |
| `pssFallbackProcesses` | {'int': 1970} |
| `pssShmemKb` | {'int': 1970} |
| `shmemKb` | {'int': 1970} |
| `systemdProcesses` | {'int': 1970} |
| `systemdPssKb` | {'int': 1970} |
| `tmpfsDevShmKb` | {'int': 1970} |
| `tmpfsOtherKb` | {'int': 1970} |
| `tmpfsRunKb` | {'int': 1970} |
| `tmpfsRunUserKb` | {'int': 1970} |
| `tmpfsTailnetKb` | {'int': 1970} |
| `tmpfsTotalUsedKb` | {'int': 1970} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1970} |
| `boundedLogPssKb` | {'int': 1970} |
| `boxNodeOtherPssKb` | {'int': 1970} |
| `boxSystemPssKb` | {'int': 1970} |
| `cookiePersistPssKb` | {'int': 1970} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1970} |
| `desktopOtherPssKb` | {'int': 1970} |
| `egressTunnelPssKb` | {'int': 1970} |
| `execDaemonPrimaryPssKb` | {'int': 1970} |
| `execDaemonWindowProcesses` | {'int': 1970} |
| `execDaemonWindowPssKb` | {'int': 1970} |
| `exitWatchPssKb` | {'int': 1970} |
| `kind` | {'str': 1970} |
| `memoryTuning` | {'bool': 1970} |
| `memoryWatchPssKb` | {'int': 1970} |
| `picomPssKb` | {'int': 1970} |
| `playwrightServerPssKb` | {'int': 1970} |
| `playwrightWorkerPssKb` | {'int': 1970} |
| `sandHostPssKb` | {'int': 1970} |
| `sessionSyncPssKb` | {'int': 1970} |
| `storeFusePssKb` | {'int': 1970} |
| `supervisorPssKb` | {'int': 1970} |
| `systemdJournaldPssKb` | {'int': 1970} |
| `systemdOtherPssKb` | {'int': 1970} |
| `trustAnchorsPssKb` | {'int': 1970} |
| `uaGovernorPssKb` | {'int': 1970} |
| `unrecognizedNodeProcesses` | {'int': 1970} |
| `unrecognizedNodePssKb` | {'int': 1970} |
| `unrecognizedOtherPssKb` | {'int': 1970} |
| `webBotAuthPssKb` | {'int': 1970} |
| `websockifyPssKb` | {'int': 1970} |
| `windowRouterPssKb` | {'int': 1970} |
| `x11vncPssKb` | {'int': 1970} |
| `xfcePanelPssKb` | {'int': 1970} |
| `xfwm4PssKb` | {'int': 1970} |
| `xvfbPssKb` | {'int': 1970} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 383} |
| `kind` | {'str': 383} |
| `source` | {'str': 383} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1970 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
