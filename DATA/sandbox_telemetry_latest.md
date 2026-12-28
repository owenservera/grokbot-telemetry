# sandbox_telemetry_parse — 2026-12-28 21:14:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=459513 lines=664
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 296 |
| `process_role_sample` | 296 |
| `store_fuse_start` | 64 |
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
| `chromeBrowserPssKb` | {'int': 296} |
| `chromeGpuPssKb` | {'int': 296} |
| `chromeOtherPssKb` | {'int': 296} |
| `chromeProcesses` | {'int': 296} |
| `chromeProfiles` | {'int': 296} |
| `chromeRendererMaxPssKb` | {'int': 296} |
| `chromeRendererPssKb` | {'int': 296} |
| `chromeRenderers` | {'int': 296} |
| `chromeTabs` | {'int': 296} |
| `chromeTabsProbedProfiles` | {'int': 296} |
| `chromeUtilityPssKb` | {'int': 296} |
| `desktopPssKb` | {'int': 296} |
| `hostPssKb` | {'int': 296} |
| `initMode` | {'str': 296} |
| `kind` | {'str': 296} |
| `memAvailableKb` | {'int': 296} |
| `memTotalKb` | {'int': 296} |
| `memoryTuning` | {'bool': 296} |
| `otherPssKb` | {'int': 296} |
| `processes` | {'int': 296} |
| `pssFallbackProcesses` | {'int': 296} |
| `pssShmemKb` | {'int': 296} |
| `shmemKb` | {'int': 296} |
| `systemdProcesses` | {'int': 296} |
| `systemdPssKb` | {'int': 296} |
| `tmpfsDevShmKb` | {'int': 296} |
| `tmpfsOtherKb` | {'int': 296} |
| `tmpfsRunKb` | {'int': 296} |
| `tmpfsRunUserKb` | {'int': 296} |
| `tmpfsTailnetKb` | {'int': 296} |
| `tmpfsTotalUsedKb` | {'int': 296} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 296} |
| `boundedLogPssKb` | {'int': 296} |
| `boxNodeOtherPssKb` | {'int': 296} |
| `boxSystemPssKb` | {'int': 296} |
| `cookiePersistPssKb` | {'int': 296} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 296} |
| `desktopOtherPssKb` | {'int': 296} |
| `egressTunnelPssKb` | {'int': 296} |
| `execDaemonPrimaryPssKb` | {'int': 296} |
| `execDaemonWindowProcesses` | {'int': 296} |
| `execDaemonWindowPssKb` | {'int': 296} |
| `exitWatchPssKb` | {'int': 296} |
| `kind` | {'str': 296} |
| `memoryTuning` | {'bool': 296} |
| `memoryWatchPssKb` | {'int': 296} |
| `picomPssKb` | {'int': 296} |
| `playwrightServerPssKb` | {'int': 296} |
| `playwrightWorkerPssKb` | {'int': 296} |
| `sandHostPssKb` | {'int': 296} |
| `sessionSyncPssKb` | {'int': 296} |
| `storeFusePssKb` | {'int': 296} |
| `supervisorPssKb` | {'int': 296} |
| `systemdJournaldPssKb` | {'int': 296} |
| `systemdOtherPssKb` | {'int': 296} |
| `trustAnchorsPssKb` | {'int': 296} |
| `uaGovernorPssKb` | {'int': 296} |
| `unrecognizedNodeProcesses` | {'int': 296} |
| `unrecognizedNodePssKb` | {'int': 296} |
| `unrecognizedOtherPssKb` | {'int': 296} |
| `webBotAuthPssKb` | {'int': 296} |
| `websockifyPssKb` | {'int': 296} |
| `windowRouterPssKb` | {'int': 296} |
| `x11vncPssKb` | {'int': 296} |
| `xfcePanelPssKb` | {'int': 296} |
| `xfwm4PssKb` | {'int': 296} |
| `xvfbPssKb` | {'int': 296} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 64} |
| `kind` | {'str': 64} |
| `source` | {'str': 64} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=296 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
