# sandbox_telemetry_parse — 2026-12-28 19:00:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=315329 lines=458
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 203 |
| `process_role_sample` | 203 |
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
| `chromeBrowserPssKb` | {'int': 203} |
| `chromeGpuPssKb` | {'int': 203} |
| `chromeOtherPssKb` | {'int': 203} |
| `chromeProcesses` | {'int': 203} |
| `chromeProfiles` | {'int': 203} |
| `chromeRendererMaxPssKb` | {'int': 203} |
| `chromeRendererPssKb` | {'int': 203} |
| `chromeRenderers` | {'int': 203} |
| `chromeTabs` | {'int': 203} |
| `chromeTabsProbedProfiles` | {'int': 203} |
| `chromeUtilityPssKb` | {'int': 203} |
| `desktopPssKb` | {'int': 203} |
| `hostPssKb` | {'int': 203} |
| `initMode` | {'str': 203} |
| `kind` | {'str': 203} |
| `memAvailableKb` | {'int': 203} |
| `memTotalKb` | {'int': 203} |
| `memoryTuning` | {'bool': 203} |
| `otherPssKb` | {'int': 203} |
| `processes` | {'int': 203} |
| `pssFallbackProcesses` | {'int': 203} |
| `pssShmemKb` | {'int': 203} |
| `shmemKb` | {'int': 203} |
| `systemdProcesses` | {'int': 203} |
| `systemdPssKb` | {'int': 203} |
| `tmpfsDevShmKb` | {'int': 203} |
| `tmpfsOtherKb` | {'int': 203} |
| `tmpfsRunKb` | {'int': 203} |
| `tmpfsRunUserKb` | {'int': 203} |
| `tmpfsTailnetKb` | {'int': 203} |
| `tmpfsTotalUsedKb` | {'int': 203} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 203} |
| `boundedLogPssKb` | {'int': 203} |
| `boxNodeOtherPssKb` | {'int': 203} |
| `boxSystemPssKb` | {'int': 203} |
| `cookiePersistPssKb` | {'int': 203} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 203} |
| `desktopOtherPssKb` | {'int': 203} |
| `egressTunnelPssKb` | {'int': 203} |
| `execDaemonPrimaryPssKb` | {'int': 203} |
| `execDaemonWindowProcesses` | {'int': 203} |
| `execDaemonWindowPssKb` | {'int': 203} |
| `exitWatchPssKb` | {'int': 203} |
| `kind` | {'str': 203} |
| `memoryTuning` | {'bool': 203} |
| `memoryWatchPssKb` | {'int': 203} |
| `picomPssKb` | {'int': 203} |
| `playwrightServerPssKb` | {'int': 203} |
| `playwrightWorkerPssKb` | {'int': 203} |
| `sandHostPssKb` | {'int': 203} |
| `sessionSyncPssKb` | {'int': 203} |
| `storeFusePssKb` | {'int': 203} |
| `supervisorPssKb` | {'int': 203} |
| `systemdJournaldPssKb` | {'int': 203} |
| `systemdOtherPssKb` | {'int': 203} |
| `trustAnchorsPssKb` | {'int': 203} |
| `uaGovernorPssKb` | {'int': 203} |
| `unrecognizedNodeProcesses` | {'int': 203} |
| `unrecognizedNodePssKb` | {'int': 203} |
| `unrecognizedOtherPssKb` | {'int': 203} |
| `webBotAuthPssKb` | {'int': 203} |
| `websockifyPssKb` | {'int': 203} |
| `windowRouterPssKb` | {'int': 203} |
| `x11vncPssKb` | {'int': 203} |
| `xfcePanelPssKb` | {'int': 203} |
| `xfwm4PssKb` | {'int': 203} |
| `xvfbPssKb` | {'int': 203} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 44} |
| `kind` | {'str': 44} |
| `source` | {'str': 44} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=203 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
