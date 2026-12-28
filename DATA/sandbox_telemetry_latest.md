# sandbox_telemetry_parse — 2026-12-28 15:27:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=75049 lines=113
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 48 |
| `process_role_sample` | 48 |
| `store_fuse_start` | 9 |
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
| `chromeBrowserPssKb` | {'int': 48} |
| `chromeGpuPssKb` | {'int': 48} |
| `chromeOtherPssKb` | {'int': 48} |
| `chromeProcesses` | {'int': 48} |
| `chromeProfiles` | {'int': 48} |
| `chromeRendererMaxPssKb` | {'int': 48} |
| `chromeRendererPssKb` | {'int': 48} |
| `chromeRenderers` | {'int': 48} |
| `chromeTabs` | {'int': 48} |
| `chromeTabsProbedProfiles` | {'int': 48} |
| `chromeUtilityPssKb` | {'int': 48} |
| `desktopPssKb` | {'int': 48} |
| `hostPssKb` | {'int': 48} |
| `initMode` | {'str': 48} |
| `kind` | {'str': 48} |
| `memAvailableKb` | {'int': 48} |
| `memTotalKb` | {'int': 48} |
| `memoryTuning` | {'bool': 48} |
| `otherPssKb` | {'int': 48} |
| `processes` | {'int': 48} |
| `pssFallbackProcesses` | {'int': 48} |
| `pssShmemKb` | {'int': 48} |
| `shmemKb` | {'int': 48} |
| `systemdProcesses` | {'int': 48} |
| `systemdPssKb` | {'int': 48} |
| `tmpfsDevShmKb` | {'int': 48} |
| `tmpfsOtherKb` | {'int': 48} |
| `tmpfsRunKb` | {'int': 48} |
| `tmpfsRunUserKb` | {'int': 48} |
| `tmpfsTailnetKb` | {'int': 48} |
| `tmpfsTotalUsedKb` | {'int': 48} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 48} |
| `boundedLogPssKb` | {'int': 48} |
| `boxNodeOtherPssKb` | {'int': 48} |
| `boxSystemPssKb` | {'int': 48} |
| `cookiePersistPssKb` | {'int': 48} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 48} |
| `desktopOtherPssKb` | {'int': 48} |
| `egressTunnelPssKb` | {'int': 48} |
| `execDaemonPrimaryPssKb` | {'int': 48} |
| `execDaemonWindowProcesses` | {'int': 48} |
| `execDaemonWindowPssKb` | {'int': 48} |
| `exitWatchPssKb` | {'int': 48} |
| `kind` | {'str': 48} |
| `memoryTuning` | {'bool': 48} |
| `memoryWatchPssKb` | {'int': 48} |
| `picomPssKb` | {'int': 48} |
| `playwrightServerPssKb` | {'int': 48} |
| `playwrightWorkerPssKb` | {'int': 48} |
| `sandHostPssKb` | {'int': 48} |
| `sessionSyncPssKb` | {'int': 48} |
| `storeFusePssKb` | {'int': 48} |
| `supervisorPssKb` | {'int': 48} |
| `systemdJournaldPssKb` | {'int': 48} |
| `systemdOtherPssKb` | {'int': 48} |
| `trustAnchorsPssKb` | {'int': 48} |
| `uaGovernorPssKb` | {'int': 48} |
| `unrecognizedNodeProcesses` | {'int': 48} |
| `unrecognizedNodePssKb` | {'int': 48} |
| `unrecognizedOtherPssKb` | {'int': 48} |
| `webBotAuthPssKb` | {'int': 48} |
| `websockifyPssKb` | {'int': 48} |
| `windowRouterPssKb` | {'int': 48} |
| `x11vncPssKb` | {'int': 48} |
| `xfcePanelPssKb` | {'int': 48} |
| `xfwm4PssKb` | {'int': 48} |
| `xvfbPssKb` | {'int': 48} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 9} |
| `kind` | {'str': 9} |
| `source` | {'str': 9} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=48 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
