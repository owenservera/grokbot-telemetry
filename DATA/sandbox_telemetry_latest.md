# sandbox_telemetry_parse — 2026-12-28 16:22:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=138453 lines=202
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 89 |
| `process_role_sample` | 89 |
| `store_fuse_start` | 16 |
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
| `chromeBrowserPssKb` | {'int': 89} |
| `chromeGpuPssKb` | {'int': 89} |
| `chromeOtherPssKb` | {'int': 89} |
| `chromeProcesses` | {'int': 89} |
| `chromeProfiles` | {'int': 89} |
| `chromeRendererMaxPssKb` | {'int': 89} |
| `chromeRendererPssKb` | {'int': 89} |
| `chromeRenderers` | {'int': 89} |
| `chromeTabs` | {'int': 89} |
| `chromeTabsProbedProfiles` | {'int': 89} |
| `chromeUtilityPssKb` | {'int': 89} |
| `desktopPssKb` | {'int': 89} |
| `hostPssKb` | {'int': 89} |
| `initMode` | {'str': 89} |
| `kind` | {'str': 89} |
| `memAvailableKb` | {'int': 89} |
| `memTotalKb` | {'int': 89} |
| `memoryTuning` | {'bool': 89} |
| `otherPssKb` | {'int': 89} |
| `processes` | {'int': 89} |
| `pssFallbackProcesses` | {'int': 89} |
| `pssShmemKb` | {'int': 89} |
| `shmemKb` | {'int': 89} |
| `systemdProcesses` | {'int': 89} |
| `systemdPssKb` | {'int': 89} |
| `tmpfsDevShmKb` | {'int': 89} |
| `tmpfsOtherKb` | {'int': 89} |
| `tmpfsRunKb` | {'int': 89} |
| `tmpfsRunUserKb` | {'int': 89} |
| `tmpfsTailnetKb` | {'int': 89} |
| `tmpfsTotalUsedKb` | {'int': 89} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 89} |
| `boundedLogPssKb` | {'int': 89} |
| `boxNodeOtherPssKb` | {'int': 89} |
| `boxSystemPssKb` | {'int': 89} |
| `cookiePersistPssKb` | {'int': 89} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 89} |
| `desktopOtherPssKb` | {'int': 89} |
| `egressTunnelPssKb` | {'int': 89} |
| `execDaemonPrimaryPssKb` | {'int': 89} |
| `execDaemonWindowProcesses` | {'int': 89} |
| `execDaemonWindowPssKb` | {'int': 89} |
| `exitWatchPssKb` | {'int': 89} |
| `kind` | {'str': 89} |
| `memoryTuning` | {'bool': 89} |
| `memoryWatchPssKb` | {'int': 89} |
| `picomPssKb` | {'int': 89} |
| `playwrightServerPssKb` | {'int': 89} |
| `playwrightWorkerPssKb` | {'int': 89} |
| `sandHostPssKb` | {'int': 89} |
| `sessionSyncPssKb` | {'int': 89} |
| `storeFusePssKb` | {'int': 89} |
| `supervisorPssKb` | {'int': 89} |
| `systemdJournaldPssKb` | {'int': 89} |
| `systemdOtherPssKb` | {'int': 89} |
| `trustAnchorsPssKb` | {'int': 89} |
| `uaGovernorPssKb` | {'int': 89} |
| `unrecognizedNodeProcesses` | {'int': 89} |
| `unrecognizedNodePssKb` | {'int': 89} |
| `unrecognizedOtherPssKb` | {'int': 89} |
| `webBotAuthPssKb` | {'int': 89} |
| `websockifyPssKb` | {'int': 89} |
| `windowRouterPssKb` | {'int': 89} |
| `x11vncPssKb` | {'int': 89} |
| `xfcePanelPssKb` | {'int': 89} |
| `xfwm4PssKb` | {'int': 89} |
| `xvfbPssKb` | {'int': 89} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 16} |
| `kind` | {'str': 16} |
| `source` | {'str': 16} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=89 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
