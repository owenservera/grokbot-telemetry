# sandbox_telemetry_parse — 2026-12-28 22:57:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=584932 lines=841
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 377 |
| `process_role_sample` | 377 |
| `store_fuse_start` | 79 |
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
| `chromeBrowserPssKb` | {'int': 377} |
| `chromeGpuPssKb` | {'int': 377} |
| `chromeOtherPssKb` | {'int': 377} |
| `chromeProcesses` | {'int': 377} |
| `chromeProfiles` | {'int': 377} |
| `chromeRendererMaxPssKb` | {'int': 377} |
| `chromeRendererPssKb` | {'int': 377} |
| `chromeRenderers` | {'int': 377} |
| `chromeTabs` | {'int': 377} |
| `chromeTabsProbedProfiles` | {'int': 377} |
| `chromeUtilityPssKb` | {'int': 377} |
| `desktopPssKb` | {'int': 377} |
| `hostPssKb` | {'int': 377} |
| `initMode` | {'str': 377} |
| `kind` | {'str': 377} |
| `memAvailableKb` | {'int': 377} |
| `memTotalKb` | {'int': 377} |
| `memoryTuning` | {'bool': 377} |
| `otherPssKb` | {'int': 377} |
| `processes` | {'int': 377} |
| `pssFallbackProcesses` | {'int': 377} |
| `pssShmemKb` | {'int': 377} |
| `shmemKb` | {'int': 377} |
| `systemdProcesses` | {'int': 377} |
| `systemdPssKb` | {'int': 377} |
| `tmpfsDevShmKb` | {'int': 377} |
| `tmpfsOtherKb` | {'int': 377} |
| `tmpfsRunKb` | {'int': 377} |
| `tmpfsRunUserKb` | {'int': 377} |
| `tmpfsTailnetKb` | {'int': 377} |
| `tmpfsTotalUsedKb` | {'int': 377} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 377} |
| `boundedLogPssKb` | {'int': 377} |
| `boxNodeOtherPssKb` | {'int': 377} |
| `boxSystemPssKb` | {'int': 377} |
| `cookiePersistPssKb` | {'int': 377} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 377} |
| `desktopOtherPssKb` | {'int': 377} |
| `egressTunnelPssKb` | {'int': 377} |
| `execDaemonPrimaryPssKb` | {'int': 377} |
| `execDaemonWindowProcesses` | {'int': 377} |
| `execDaemonWindowPssKb` | {'int': 377} |
| `exitWatchPssKb` | {'int': 377} |
| `kind` | {'str': 377} |
| `memoryTuning` | {'bool': 377} |
| `memoryWatchPssKb` | {'int': 377} |
| `picomPssKb` | {'int': 377} |
| `playwrightServerPssKb` | {'int': 377} |
| `playwrightWorkerPssKb` | {'int': 377} |
| `sandHostPssKb` | {'int': 377} |
| `sessionSyncPssKb` | {'int': 377} |
| `storeFusePssKb` | {'int': 377} |
| `supervisorPssKb` | {'int': 377} |
| `systemdJournaldPssKb` | {'int': 377} |
| `systemdOtherPssKb` | {'int': 377} |
| `trustAnchorsPssKb` | {'int': 377} |
| `uaGovernorPssKb` | {'int': 377} |
| `unrecognizedNodeProcesses` | {'int': 377} |
| `unrecognizedNodePssKb` | {'int': 377} |
| `unrecognizedOtherPssKb` | {'int': 377} |
| `webBotAuthPssKb` | {'int': 377} |
| `websockifyPssKb` | {'int': 377} |
| `windowRouterPssKb` | {'int': 377} |
| `x11vncPssKb` | {'int': 377} |
| `xfcePanelPssKb` | {'int': 377} |
| `xfwm4PssKb` | {'int': 377} |
| `xvfbPssKb` | {'int': 377} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 79} |
| `kind` | {'str': 79} |
| `source` | {'str': 79} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=377 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
