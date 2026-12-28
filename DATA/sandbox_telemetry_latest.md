# sandbox_telemetry_parse — 2026-12-28 19:02:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=318396 lines=462
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 205 |
| `process_role_sample` | 205 |
| `store_fuse_start` | 44 |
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
| `chromeBrowserPssKb` | {'int': 205} |
| `chromeGpuPssKb` | {'int': 205} |
| `chromeOtherPssKb` | {'int': 205} |
| `chromeProcesses` | {'int': 205} |
| `chromeProfiles` | {'int': 205} |
| `chromeRendererMaxPssKb` | {'int': 205} |
| `chromeRendererPssKb` | {'int': 205} |
| `chromeRenderers` | {'int': 205} |
| `chromeTabs` | {'int': 205} |
| `chromeTabsProbedProfiles` | {'int': 205} |
| `chromeUtilityPssKb` | {'int': 205} |
| `desktopPssKb` | {'int': 205} |
| `hostPssKb` | {'int': 205} |
| `initMode` | {'str': 205} |
| `kind` | {'str': 205} |
| `memAvailableKb` | {'int': 205} |
| `memTotalKb` | {'int': 205} |
| `memoryTuning` | {'bool': 205} |
| `otherPssKb` | {'int': 205} |
| `processes` | {'int': 205} |
| `pssFallbackProcesses` | {'int': 205} |
| `pssShmemKb` | {'int': 205} |
| `shmemKb` | {'int': 205} |
| `systemdProcesses` | {'int': 205} |
| `systemdPssKb` | {'int': 205} |
| `tmpfsDevShmKb` | {'int': 205} |
| `tmpfsOtherKb` | {'int': 205} |
| `tmpfsRunKb` | {'int': 205} |
| `tmpfsRunUserKb` | {'int': 205} |
| `tmpfsTailnetKb` | {'int': 205} |
| `tmpfsTotalUsedKb` | {'int': 205} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 205} |
| `boundedLogPssKb` | {'int': 205} |
| `boxNodeOtherPssKb` | {'int': 205} |
| `boxSystemPssKb` | {'int': 205} |
| `cookiePersistPssKb` | {'int': 205} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 205} |
| `desktopOtherPssKb` | {'int': 205} |
| `egressTunnelPssKb` | {'int': 205} |
| `execDaemonPrimaryPssKb` | {'int': 205} |
| `execDaemonWindowProcesses` | {'int': 205} |
| `execDaemonWindowPssKb` | {'int': 205} |
| `exitWatchPssKb` | {'int': 205} |
| `kind` | {'str': 205} |
| `memoryTuning` | {'bool': 205} |
| `memoryWatchPssKb` | {'int': 205} |
| `picomPssKb` | {'int': 205} |
| `playwrightServerPssKb` | {'int': 205} |
| `playwrightWorkerPssKb` | {'int': 205} |
| `sandHostPssKb` | {'int': 205} |
| `sessionSyncPssKb` | {'int': 205} |
| `storeFusePssKb` | {'int': 205} |
| `supervisorPssKb` | {'int': 205} |
| `systemdJournaldPssKb` | {'int': 205} |
| `systemdOtherPssKb` | {'int': 205} |
| `trustAnchorsPssKb` | {'int': 205} |
| `uaGovernorPssKb` | {'int': 205} |
| `unrecognizedNodeProcesses` | {'int': 205} |
| `unrecognizedNodePssKb` | {'int': 205} |
| `unrecognizedOtherPssKb` | {'int': 205} |
| `webBotAuthPssKb` | {'int': 205} |
| `websockifyPssKb` | {'int': 205} |
| `windowRouterPssKb` | {'int': 205} |
| `x11vncPssKb` | {'int': 205} |
| `xfcePanelPssKb` | {'int': 205} |
| `xfwm4PssKb` | {'int': 205} |
| `xvfbPssKb` | {'int': 205} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 44} |
| `kind` | {'str': 44} |
| `source` | {'str': 44} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=205 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
