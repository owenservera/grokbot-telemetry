# sandbox_telemetry_parse — 2026-12-28 20:13:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=395867 lines=572
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 255 |
| `process_role_sample` | 255 |
| `store_fuse_start` | 54 |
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
| `chromeBrowserPssKb` | {'int': 255} |
| `chromeGpuPssKb` | {'int': 255} |
| `chromeOtherPssKb` | {'int': 255} |
| `chromeProcesses` | {'int': 255} |
| `chromeProfiles` | {'int': 255} |
| `chromeRendererMaxPssKb` | {'int': 255} |
| `chromeRendererPssKb` | {'int': 255} |
| `chromeRenderers` | {'int': 255} |
| `chromeTabs` | {'int': 255} |
| `chromeTabsProbedProfiles` | {'int': 255} |
| `chromeUtilityPssKb` | {'int': 255} |
| `desktopPssKb` | {'int': 255} |
| `hostPssKb` | {'int': 255} |
| `initMode` | {'str': 255} |
| `kind` | {'str': 255} |
| `memAvailableKb` | {'int': 255} |
| `memTotalKb` | {'int': 255} |
| `memoryTuning` | {'bool': 255} |
| `otherPssKb` | {'int': 255} |
| `processes` | {'int': 255} |
| `pssFallbackProcesses` | {'int': 255} |
| `pssShmemKb` | {'int': 255} |
| `shmemKb` | {'int': 255} |
| `systemdProcesses` | {'int': 255} |
| `systemdPssKb` | {'int': 255} |
| `tmpfsDevShmKb` | {'int': 255} |
| `tmpfsOtherKb` | {'int': 255} |
| `tmpfsRunKb` | {'int': 255} |
| `tmpfsRunUserKb` | {'int': 255} |
| `tmpfsTailnetKb` | {'int': 255} |
| `tmpfsTotalUsedKb` | {'int': 255} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 255} |
| `boundedLogPssKb` | {'int': 255} |
| `boxNodeOtherPssKb` | {'int': 255} |
| `boxSystemPssKb` | {'int': 255} |
| `cookiePersistPssKb` | {'int': 255} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 255} |
| `desktopOtherPssKb` | {'int': 255} |
| `egressTunnelPssKb` | {'int': 255} |
| `execDaemonPrimaryPssKb` | {'int': 255} |
| `execDaemonWindowProcesses` | {'int': 255} |
| `execDaemonWindowPssKb` | {'int': 255} |
| `exitWatchPssKb` | {'int': 255} |
| `kind` | {'str': 255} |
| `memoryTuning` | {'bool': 255} |
| `memoryWatchPssKb` | {'int': 255} |
| `picomPssKb` | {'int': 255} |
| `playwrightServerPssKb` | {'int': 255} |
| `playwrightWorkerPssKb` | {'int': 255} |
| `sandHostPssKb` | {'int': 255} |
| `sessionSyncPssKb` | {'int': 255} |
| `storeFusePssKb` | {'int': 255} |
| `supervisorPssKb` | {'int': 255} |
| `systemdJournaldPssKb` | {'int': 255} |
| `systemdOtherPssKb` | {'int': 255} |
| `trustAnchorsPssKb` | {'int': 255} |
| `uaGovernorPssKb` | {'int': 255} |
| `unrecognizedNodeProcesses` | {'int': 255} |
| `unrecognizedNodePssKb` | {'int': 255} |
| `unrecognizedOtherPssKb` | {'int': 255} |
| `webBotAuthPssKb` | {'int': 255} |
| `websockifyPssKb` | {'int': 255} |
| `windowRouterPssKb` | {'int': 255} |
| `x11vncPssKb` | {'int': 255} |
| `xfcePanelPssKb` | {'int': 255} |
| `xfwm4PssKb` | {'int': 255} |
| `xvfbPssKb` | {'int': 255} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 54} |
| `kind` | {'str': 54} |
| `source` | {'str': 54} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=255 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
