# sandbox_telemetry_parse — 2026-12-28 16:08:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=124437 lines=181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 80 |
| `process_role_sample` | 80 |
| `store_fuse_start` | 13 |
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
| `chromeBrowserPssKb` | {'int': 80} |
| `chromeGpuPssKb` | {'int': 80} |
| `chromeOtherPssKb` | {'int': 80} |
| `chromeProcesses` | {'int': 80} |
| `chromeProfiles` | {'int': 80} |
| `chromeRendererMaxPssKb` | {'int': 80} |
| `chromeRendererPssKb` | {'int': 80} |
| `chromeRenderers` | {'int': 80} |
| `chromeTabs` | {'int': 80} |
| `chromeTabsProbedProfiles` | {'int': 80} |
| `chromeUtilityPssKb` | {'int': 80} |
| `desktopPssKb` | {'int': 80} |
| `hostPssKb` | {'int': 80} |
| `initMode` | {'str': 80} |
| `kind` | {'str': 80} |
| `memAvailableKb` | {'int': 80} |
| `memTotalKb` | {'int': 80} |
| `memoryTuning` | {'bool': 80} |
| `otherPssKb` | {'int': 80} |
| `processes` | {'int': 80} |
| `pssFallbackProcesses` | {'int': 80} |
| `pssShmemKb` | {'int': 80} |
| `shmemKb` | {'int': 80} |
| `systemdProcesses` | {'int': 80} |
| `systemdPssKb` | {'int': 80} |
| `tmpfsDevShmKb` | {'int': 80} |
| `tmpfsOtherKb` | {'int': 80} |
| `tmpfsRunKb` | {'int': 80} |
| `tmpfsRunUserKb` | {'int': 80} |
| `tmpfsTailnetKb` | {'int': 80} |
| `tmpfsTotalUsedKb` | {'int': 80} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 80} |
| `boundedLogPssKb` | {'int': 80} |
| `boxNodeOtherPssKb` | {'int': 80} |
| `boxSystemPssKb` | {'int': 80} |
| `cookiePersistPssKb` | {'int': 80} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 80} |
| `desktopOtherPssKb` | {'int': 80} |
| `egressTunnelPssKb` | {'int': 80} |
| `execDaemonPrimaryPssKb` | {'int': 80} |
| `execDaemonWindowProcesses` | {'int': 80} |
| `execDaemonWindowPssKb` | {'int': 80} |
| `exitWatchPssKb` | {'int': 80} |
| `kind` | {'str': 80} |
| `memoryTuning` | {'bool': 80} |
| `memoryWatchPssKb` | {'int': 80} |
| `picomPssKb` | {'int': 80} |
| `playwrightServerPssKb` | {'int': 80} |
| `playwrightWorkerPssKb` | {'int': 80} |
| `sandHostPssKb` | {'int': 80} |
| `sessionSyncPssKb` | {'int': 80} |
| `storeFusePssKb` | {'int': 80} |
| `supervisorPssKb` | {'int': 80} |
| `systemdJournaldPssKb` | {'int': 80} |
| `systemdOtherPssKb` | {'int': 80} |
| `trustAnchorsPssKb` | {'int': 80} |
| `uaGovernorPssKb` | {'int': 80} |
| `unrecognizedNodeProcesses` | {'int': 80} |
| `unrecognizedNodePssKb` | {'int': 80} |
| `unrecognizedOtherPssKb` | {'int': 80} |
| `webBotAuthPssKb` | {'int': 80} |
| `websockifyPssKb` | {'int': 80} |
| `windowRouterPssKb` | {'int': 80} |
| `x11vncPssKb` | {'int': 80} |
| `xfcePanelPssKb` | {'int': 80} |
| `xfwm4PssKb` | {'int': 80} |
| `xvfbPssKb` | {'int': 80} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 13} |
| `kind` | {'str': 13} |
| `source` | {'str': 13} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=80 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
