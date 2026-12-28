# sandbox_telemetry_parse — 2026-12-28 23:00:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=589530 lines=847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 380 |
| `process_role_sample` | 380 |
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
| `chromeBrowserPssKb` | {'int': 380} |
| `chromeGpuPssKb` | {'int': 380} |
| `chromeOtherPssKb` | {'int': 380} |
| `chromeProcesses` | {'int': 380} |
| `chromeProfiles` | {'int': 380} |
| `chromeRendererMaxPssKb` | {'int': 380} |
| `chromeRendererPssKb` | {'int': 380} |
| `chromeRenderers` | {'int': 380} |
| `chromeTabs` | {'int': 380} |
| `chromeTabsProbedProfiles` | {'int': 380} |
| `chromeUtilityPssKb` | {'int': 380} |
| `desktopPssKb` | {'int': 380} |
| `hostPssKb` | {'int': 380} |
| `initMode` | {'str': 380} |
| `kind` | {'str': 380} |
| `memAvailableKb` | {'int': 380} |
| `memTotalKb` | {'int': 380} |
| `memoryTuning` | {'bool': 380} |
| `otherPssKb` | {'int': 380} |
| `processes` | {'int': 380} |
| `pssFallbackProcesses` | {'int': 380} |
| `pssShmemKb` | {'int': 380} |
| `shmemKb` | {'int': 380} |
| `systemdProcesses` | {'int': 380} |
| `systemdPssKb` | {'int': 380} |
| `tmpfsDevShmKb` | {'int': 380} |
| `tmpfsOtherKb` | {'int': 380} |
| `tmpfsRunKb` | {'int': 380} |
| `tmpfsRunUserKb` | {'int': 380} |
| `tmpfsTailnetKb` | {'int': 380} |
| `tmpfsTotalUsedKb` | {'int': 380} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 380} |
| `boundedLogPssKb` | {'int': 380} |
| `boxNodeOtherPssKb` | {'int': 380} |
| `boxSystemPssKb` | {'int': 380} |
| `cookiePersistPssKb` | {'int': 380} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 380} |
| `desktopOtherPssKb` | {'int': 380} |
| `egressTunnelPssKb` | {'int': 380} |
| `execDaemonPrimaryPssKb` | {'int': 380} |
| `execDaemonWindowProcesses` | {'int': 380} |
| `execDaemonWindowPssKb` | {'int': 380} |
| `exitWatchPssKb` | {'int': 380} |
| `kind` | {'str': 380} |
| `memoryTuning` | {'bool': 380} |
| `memoryWatchPssKb` | {'int': 380} |
| `picomPssKb` | {'int': 380} |
| `playwrightServerPssKb` | {'int': 380} |
| `playwrightWorkerPssKb` | {'int': 380} |
| `sandHostPssKb` | {'int': 380} |
| `sessionSyncPssKb` | {'int': 380} |
| `storeFusePssKb` | {'int': 380} |
| `supervisorPssKb` | {'int': 380} |
| `systemdJournaldPssKb` | {'int': 380} |
| `systemdOtherPssKb` | {'int': 380} |
| `trustAnchorsPssKb` | {'int': 380} |
| `uaGovernorPssKb` | {'int': 380} |
| `unrecognizedNodeProcesses` | {'int': 380} |
| `unrecognizedNodePssKb` | {'int': 380} |
| `unrecognizedOtherPssKb` | {'int': 380} |
| `webBotAuthPssKb` | {'int': 380} |
| `websockifyPssKb` | {'int': 380} |
| `windowRouterPssKb` | {'int': 380} |
| `x11vncPssKb` | {'int': 380} |
| `xfcePanelPssKb` | {'int': 380} |
| `xfwm4PssKb` | {'int': 380} |
| `xvfbPssKb` | {'int': 380} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 79} |
| `kind` | {'str': 79} |
| `source` | {'str': 79} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=380 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
