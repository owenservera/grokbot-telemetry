# sandbox_telemetry_parse — 2026-12-28 20:09:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=389729 lines=564
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 251 |
| `process_role_sample` | 251 |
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
| `chromeBrowserPssKb` | {'int': 251} |
| `chromeGpuPssKb` | {'int': 251} |
| `chromeOtherPssKb` | {'int': 251} |
| `chromeProcesses` | {'int': 251} |
| `chromeProfiles` | {'int': 251} |
| `chromeRendererMaxPssKb` | {'int': 251} |
| `chromeRendererPssKb` | {'int': 251} |
| `chromeRenderers` | {'int': 251} |
| `chromeTabs` | {'int': 251} |
| `chromeTabsProbedProfiles` | {'int': 251} |
| `chromeUtilityPssKb` | {'int': 251} |
| `desktopPssKb` | {'int': 251} |
| `hostPssKb` | {'int': 251} |
| `initMode` | {'str': 251} |
| `kind` | {'str': 251} |
| `memAvailableKb` | {'int': 251} |
| `memTotalKb` | {'int': 251} |
| `memoryTuning` | {'bool': 251} |
| `otherPssKb` | {'int': 251} |
| `processes` | {'int': 251} |
| `pssFallbackProcesses` | {'int': 251} |
| `pssShmemKb` | {'int': 251} |
| `shmemKb` | {'int': 251} |
| `systemdProcesses` | {'int': 251} |
| `systemdPssKb` | {'int': 251} |
| `tmpfsDevShmKb` | {'int': 251} |
| `tmpfsOtherKb` | {'int': 251} |
| `tmpfsRunKb` | {'int': 251} |
| `tmpfsRunUserKb` | {'int': 251} |
| `tmpfsTailnetKb` | {'int': 251} |
| `tmpfsTotalUsedKb` | {'int': 251} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 251} |
| `boundedLogPssKb` | {'int': 251} |
| `boxNodeOtherPssKb` | {'int': 251} |
| `boxSystemPssKb` | {'int': 251} |
| `cookiePersistPssKb` | {'int': 251} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 251} |
| `desktopOtherPssKb` | {'int': 251} |
| `egressTunnelPssKb` | {'int': 251} |
| `execDaemonPrimaryPssKb` | {'int': 251} |
| `execDaemonWindowProcesses` | {'int': 251} |
| `execDaemonWindowPssKb` | {'int': 251} |
| `exitWatchPssKb` | {'int': 251} |
| `kind` | {'str': 251} |
| `memoryTuning` | {'bool': 251} |
| `memoryWatchPssKb` | {'int': 251} |
| `picomPssKb` | {'int': 251} |
| `playwrightServerPssKb` | {'int': 251} |
| `playwrightWorkerPssKb` | {'int': 251} |
| `sandHostPssKb` | {'int': 251} |
| `sessionSyncPssKb` | {'int': 251} |
| `storeFusePssKb` | {'int': 251} |
| `supervisorPssKb` | {'int': 251} |
| `systemdJournaldPssKb` | {'int': 251} |
| `systemdOtherPssKb` | {'int': 251} |
| `trustAnchorsPssKb` | {'int': 251} |
| `uaGovernorPssKb` | {'int': 251} |
| `unrecognizedNodeProcesses` | {'int': 251} |
| `unrecognizedNodePssKb` | {'int': 251} |
| `unrecognizedOtherPssKb` | {'int': 251} |
| `webBotAuthPssKb` | {'int': 251} |
| `websockifyPssKb` | {'int': 251} |
| `windowRouterPssKb` | {'int': 251} |
| `x11vncPssKb` | {'int': 251} |
| `xfcePanelPssKb` | {'int': 251} |
| `xfwm4PssKb` | {'int': 251} |
| `xvfbPssKb` | {'int': 251} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 54} |
| `kind` | {'str': 54} |
| `source` | {'str': 54} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=251 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
