# sandbox_telemetry_parse — 2026-12-28 17:42:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=231430 lines=335
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 149 |
| `process_role_sample` | 149 |
| `store_fuse_start` | 29 |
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
| `chromeBrowserPssKb` | {'int': 149} |
| `chromeGpuPssKb` | {'int': 149} |
| `chromeOtherPssKb` | {'int': 149} |
| `chromeProcesses` | {'int': 149} |
| `chromeProfiles` | {'int': 149} |
| `chromeRendererMaxPssKb` | {'int': 149} |
| `chromeRendererPssKb` | {'int': 149} |
| `chromeRenderers` | {'int': 149} |
| `chromeTabs` | {'int': 149} |
| `chromeTabsProbedProfiles` | {'int': 149} |
| `chromeUtilityPssKb` | {'int': 149} |
| `desktopPssKb` | {'int': 149} |
| `hostPssKb` | {'int': 149} |
| `initMode` | {'str': 149} |
| `kind` | {'str': 149} |
| `memAvailableKb` | {'int': 149} |
| `memTotalKb` | {'int': 149} |
| `memoryTuning` | {'bool': 149} |
| `otherPssKb` | {'int': 149} |
| `processes` | {'int': 149} |
| `pssFallbackProcesses` | {'int': 149} |
| `pssShmemKb` | {'int': 149} |
| `shmemKb` | {'int': 149} |
| `systemdProcesses` | {'int': 149} |
| `systemdPssKb` | {'int': 149} |
| `tmpfsDevShmKb` | {'int': 149} |
| `tmpfsOtherKb` | {'int': 149} |
| `tmpfsRunKb` | {'int': 149} |
| `tmpfsRunUserKb` | {'int': 149} |
| `tmpfsTailnetKb` | {'int': 149} |
| `tmpfsTotalUsedKb` | {'int': 149} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 149} |
| `boundedLogPssKb` | {'int': 149} |
| `boxNodeOtherPssKb` | {'int': 149} |
| `boxSystemPssKb` | {'int': 149} |
| `cookiePersistPssKb` | {'int': 149} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 149} |
| `desktopOtherPssKb` | {'int': 149} |
| `egressTunnelPssKb` | {'int': 149} |
| `execDaemonPrimaryPssKb` | {'int': 149} |
| `execDaemonWindowProcesses` | {'int': 149} |
| `execDaemonWindowPssKb` | {'int': 149} |
| `exitWatchPssKb` | {'int': 149} |
| `kind` | {'str': 149} |
| `memoryTuning` | {'bool': 149} |
| `memoryWatchPssKb` | {'int': 149} |
| `picomPssKb` | {'int': 149} |
| `playwrightServerPssKb` | {'int': 149} |
| `playwrightWorkerPssKb` | {'int': 149} |
| `sandHostPssKb` | {'int': 149} |
| `sessionSyncPssKb` | {'int': 149} |
| `storeFusePssKb` | {'int': 149} |
| `supervisorPssKb` | {'int': 149} |
| `systemdJournaldPssKb` | {'int': 149} |
| `systemdOtherPssKb` | {'int': 149} |
| `trustAnchorsPssKb` | {'int': 149} |
| `uaGovernorPssKb` | {'int': 149} |
| `unrecognizedNodeProcesses` | {'int': 149} |
| `unrecognizedNodePssKb` | {'int': 149} |
| `unrecognizedOtherPssKb` | {'int': 149} |
| `webBotAuthPssKb` | {'int': 149} |
| `websockifyPssKb` | {'int': 149} |
| `windowRouterPssKb` | {'int': 149} |
| `x11vncPssKb` | {'int': 149} |
| `xfcePanelPssKb` | {'int': 149} |
| `xfwm4PssKb` | {'int': 149} |
| `xvfbPssKb` | {'int': 149} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 29} |
| `kind` | {'str': 29} |
| `source` | {'str': 29} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=149 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
