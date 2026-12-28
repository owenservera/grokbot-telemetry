# sandbox_telemetry_parse — 2026-12-28 23:12:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=606486 lines=870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 391 |
| `process_role_sample` | 391 |
| `store_fuse_start` | 80 |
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
| `chromeBrowserPssKb` | {'int': 391} |
| `chromeGpuPssKb` | {'int': 391} |
| `chromeOtherPssKb` | {'int': 391} |
| `chromeProcesses` | {'int': 391} |
| `chromeProfiles` | {'int': 391} |
| `chromeRendererMaxPssKb` | {'int': 391} |
| `chromeRendererPssKb` | {'int': 391} |
| `chromeRenderers` | {'int': 391} |
| `chromeTabs` | {'int': 391} |
| `chromeTabsProbedProfiles` | {'int': 391} |
| `chromeUtilityPssKb` | {'int': 391} |
| `desktopPssKb` | {'int': 391} |
| `hostPssKb` | {'int': 391} |
| `initMode` | {'str': 391} |
| `kind` | {'str': 391} |
| `memAvailableKb` | {'int': 391} |
| `memTotalKb` | {'int': 391} |
| `memoryTuning` | {'bool': 391} |
| `otherPssKb` | {'int': 391} |
| `processes` | {'int': 391} |
| `pssFallbackProcesses` | {'int': 391} |
| `pssShmemKb` | {'int': 391} |
| `shmemKb` | {'int': 391} |
| `systemdProcesses` | {'int': 391} |
| `systemdPssKb` | {'int': 391} |
| `tmpfsDevShmKb` | {'int': 391} |
| `tmpfsOtherKb` | {'int': 391} |
| `tmpfsRunKb` | {'int': 391} |
| `tmpfsRunUserKb` | {'int': 391} |
| `tmpfsTailnetKb` | {'int': 391} |
| `tmpfsTotalUsedKb` | {'int': 391} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 391} |
| `boundedLogPssKb` | {'int': 391} |
| `boxNodeOtherPssKb` | {'int': 391} |
| `boxSystemPssKb` | {'int': 391} |
| `cookiePersistPssKb` | {'int': 391} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 391} |
| `desktopOtherPssKb` | {'int': 391} |
| `egressTunnelPssKb` | {'int': 391} |
| `execDaemonPrimaryPssKb` | {'int': 391} |
| `execDaemonWindowProcesses` | {'int': 391} |
| `execDaemonWindowPssKb` | {'int': 391} |
| `exitWatchPssKb` | {'int': 391} |
| `kind` | {'str': 391} |
| `memoryTuning` | {'bool': 391} |
| `memoryWatchPssKb` | {'int': 391} |
| `picomPssKb` | {'int': 391} |
| `playwrightServerPssKb` | {'int': 391} |
| `playwrightWorkerPssKb` | {'int': 391} |
| `sandHostPssKb` | {'int': 391} |
| `sessionSyncPssKb` | {'int': 391} |
| `storeFusePssKb` | {'int': 391} |
| `supervisorPssKb` | {'int': 391} |
| `systemdJournaldPssKb` | {'int': 391} |
| `systemdOtherPssKb` | {'int': 391} |
| `trustAnchorsPssKb` | {'int': 391} |
| `uaGovernorPssKb` | {'int': 391} |
| `unrecognizedNodeProcesses` | {'int': 391} |
| `unrecognizedNodePssKb` | {'int': 391} |
| `unrecognizedOtherPssKb` | {'int': 391} |
| `webBotAuthPssKb` | {'int': 391} |
| `websockifyPssKb` | {'int': 391} |
| `windowRouterPssKb` | {'int': 391} |
| `x11vncPssKb` | {'int': 391} |
| `xfcePanelPssKb` | {'int': 391} |
| `xfwm4PssKb` | {'int': 391} |
| `xvfbPssKb` | {'int': 391} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 80} |
| `kind` | {'str': 80} |
| `source` | {'str': 80} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=391 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
