# sandbox_telemetry_parse — 2026-12-30 00:29:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2286874 lines=3251
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1476 |
| `process_role_sample` | 1476 |
| `store_fuse_start` | 291 |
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
| `chromeBrowserPssKb` | {'int': 1476} |
| `chromeGpuPssKb` | {'int': 1476} |
| `chromeOtherPssKb` | {'int': 1476} |
| `chromeProcesses` | {'int': 1476} |
| `chromeProfiles` | {'int': 1476} |
| `chromeRendererMaxPssKb` | {'int': 1476} |
| `chromeRendererPssKb` | {'int': 1476} |
| `chromeRenderers` | {'int': 1476} |
| `chromeTabs` | {'int': 1476} |
| `chromeTabsProbedProfiles` | {'int': 1476} |
| `chromeUtilityPssKb` | {'int': 1476} |
| `desktopPssKb` | {'int': 1476} |
| `hostPssKb` | {'int': 1476} |
| `initMode` | {'str': 1476} |
| `kind` | {'str': 1476} |
| `memAvailableKb` | {'int': 1476} |
| `memTotalKb` | {'int': 1476} |
| `memoryTuning` | {'bool': 1476} |
| `otherPssKb` | {'int': 1476} |
| `processes` | {'int': 1476} |
| `pssFallbackProcesses` | {'int': 1476} |
| `pssShmemKb` | {'int': 1476} |
| `shmemKb` | {'int': 1476} |
| `systemdProcesses` | {'int': 1476} |
| `systemdPssKb` | {'int': 1476} |
| `tmpfsDevShmKb` | {'int': 1476} |
| `tmpfsOtherKb` | {'int': 1476} |
| `tmpfsRunKb` | {'int': 1476} |
| `tmpfsRunUserKb` | {'int': 1476} |
| `tmpfsTailnetKb` | {'int': 1476} |
| `tmpfsTotalUsedKb` | {'int': 1476} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1476} |
| `boundedLogPssKb` | {'int': 1476} |
| `boxNodeOtherPssKb` | {'int': 1476} |
| `boxSystemPssKb` | {'int': 1476} |
| `cookiePersistPssKb` | {'int': 1476} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1476} |
| `desktopOtherPssKb` | {'int': 1476} |
| `egressTunnelPssKb` | {'int': 1476} |
| `execDaemonPrimaryPssKb` | {'int': 1476} |
| `execDaemonWindowProcesses` | {'int': 1476} |
| `execDaemonWindowPssKb` | {'int': 1476} |
| `exitWatchPssKb` | {'int': 1476} |
| `kind` | {'str': 1476} |
| `memoryTuning` | {'bool': 1476} |
| `memoryWatchPssKb` | {'int': 1476} |
| `picomPssKb` | {'int': 1476} |
| `playwrightServerPssKb` | {'int': 1476} |
| `playwrightWorkerPssKb` | {'int': 1476} |
| `sandHostPssKb` | {'int': 1476} |
| `sessionSyncPssKb` | {'int': 1476} |
| `storeFusePssKb` | {'int': 1476} |
| `supervisorPssKb` | {'int': 1476} |
| `systemdJournaldPssKb` | {'int': 1476} |
| `systemdOtherPssKb` | {'int': 1476} |
| `trustAnchorsPssKb` | {'int': 1476} |
| `uaGovernorPssKb` | {'int': 1476} |
| `unrecognizedNodeProcesses` | {'int': 1476} |
| `unrecognizedNodePssKb` | {'int': 1476} |
| `unrecognizedOtherPssKb` | {'int': 1476} |
| `webBotAuthPssKb` | {'int': 1476} |
| `websockifyPssKb` | {'int': 1476} |
| `windowRouterPssKb` | {'int': 1476} |
| `x11vncPssKb` | {'int': 1476} |
| `xfcePanelPssKb` | {'int': 1476} |
| `xfwm4PssKb` | {'int': 1476} |
| `xvfbPssKb` | {'int': 1476} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 291} |
| `kind` | {'str': 291} |
| `source` | {'str': 291} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1476 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
