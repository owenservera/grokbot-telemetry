# sandbox_telemetry_parse — 2026-12-29 18:01:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1856336 lines=2642
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1198 |
| `process_role_sample` | 1198 |
| `store_fuse_start` | 238 |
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
| `chromeBrowserPssKb` | {'int': 1198} |
| `chromeGpuPssKb` | {'int': 1198} |
| `chromeOtherPssKb` | {'int': 1198} |
| `chromeProcesses` | {'int': 1198} |
| `chromeProfiles` | {'int': 1198} |
| `chromeRendererMaxPssKb` | {'int': 1198} |
| `chromeRendererPssKb` | {'int': 1198} |
| `chromeRenderers` | {'int': 1198} |
| `chromeTabs` | {'int': 1198} |
| `chromeTabsProbedProfiles` | {'int': 1198} |
| `chromeUtilityPssKb` | {'int': 1198} |
| `desktopPssKb` | {'int': 1198} |
| `hostPssKb` | {'int': 1198} |
| `initMode` | {'str': 1198} |
| `kind` | {'str': 1198} |
| `memAvailableKb` | {'int': 1198} |
| `memTotalKb` | {'int': 1198} |
| `memoryTuning` | {'bool': 1198} |
| `otherPssKb` | {'int': 1198} |
| `processes` | {'int': 1198} |
| `pssFallbackProcesses` | {'int': 1198} |
| `pssShmemKb` | {'int': 1198} |
| `shmemKb` | {'int': 1198} |
| `systemdProcesses` | {'int': 1198} |
| `systemdPssKb` | {'int': 1198} |
| `tmpfsDevShmKb` | {'int': 1198} |
| `tmpfsOtherKb` | {'int': 1198} |
| `tmpfsRunKb` | {'int': 1198} |
| `tmpfsRunUserKb` | {'int': 1198} |
| `tmpfsTailnetKb` | {'int': 1198} |
| `tmpfsTotalUsedKb` | {'int': 1198} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1198} |
| `boundedLogPssKb` | {'int': 1198} |
| `boxNodeOtherPssKb` | {'int': 1198} |
| `boxSystemPssKb` | {'int': 1198} |
| `cookiePersistPssKb` | {'int': 1198} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1198} |
| `desktopOtherPssKb` | {'int': 1198} |
| `egressTunnelPssKb` | {'int': 1198} |
| `execDaemonPrimaryPssKb` | {'int': 1198} |
| `execDaemonWindowProcesses` | {'int': 1198} |
| `execDaemonWindowPssKb` | {'int': 1198} |
| `exitWatchPssKb` | {'int': 1198} |
| `kind` | {'str': 1198} |
| `memoryTuning` | {'bool': 1198} |
| `memoryWatchPssKb` | {'int': 1198} |
| `picomPssKb` | {'int': 1198} |
| `playwrightServerPssKb` | {'int': 1198} |
| `playwrightWorkerPssKb` | {'int': 1198} |
| `sandHostPssKb` | {'int': 1198} |
| `sessionSyncPssKb` | {'int': 1198} |
| `storeFusePssKb` | {'int': 1198} |
| `supervisorPssKb` | {'int': 1198} |
| `systemdJournaldPssKb` | {'int': 1198} |
| `systemdOtherPssKb` | {'int': 1198} |
| `trustAnchorsPssKb` | {'int': 1198} |
| `uaGovernorPssKb` | {'int': 1198} |
| `unrecognizedNodeProcesses` | {'int': 1198} |
| `unrecognizedNodePssKb` | {'int': 1198} |
| `unrecognizedOtherPssKb` | {'int': 1198} |
| `webBotAuthPssKb` | {'int': 1198} |
| `websockifyPssKb` | {'int': 1198} |
| `windowRouterPssKb` | {'int': 1198} |
| `x11vncPssKb` | {'int': 1198} |
| `xfcePanelPssKb` | {'int': 1198} |
| `xfwm4PssKb` | {'int': 1198} |
| `xvfbPssKb` | {'int': 1198} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 238} |
| `kind` | {'str': 238} |
| `source` | {'str': 238} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1198 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
