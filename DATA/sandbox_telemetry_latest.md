# sandbox_telemetry_parse — 2026-12-29 04:34:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=970751 lines=1387
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 626 |
| `process_role_sample` | 626 |
| `store_fuse_start` | 127 |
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
| `chromeBrowserPssKb` | {'int': 626} |
| `chromeGpuPssKb` | {'int': 626} |
| `chromeOtherPssKb` | {'int': 626} |
| `chromeProcesses` | {'int': 626} |
| `chromeProfiles` | {'int': 626} |
| `chromeRendererMaxPssKb` | {'int': 626} |
| `chromeRendererPssKb` | {'int': 626} |
| `chromeRenderers` | {'int': 626} |
| `chromeTabs` | {'int': 626} |
| `chromeTabsProbedProfiles` | {'int': 626} |
| `chromeUtilityPssKb` | {'int': 626} |
| `desktopPssKb` | {'int': 626} |
| `hostPssKb` | {'int': 626} |
| `initMode` | {'str': 626} |
| `kind` | {'str': 626} |
| `memAvailableKb` | {'int': 626} |
| `memTotalKb` | {'int': 626} |
| `memoryTuning` | {'bool': 626} |
| `otherPssKb` | {'int': 626} |
| `processes` | {'int': 626} |
| `pssFallbackProcesses` | {'int': 626} |
| `pssShmemKb` | {'int': 626} |
| `shmemKb` | {'int': 626} |
| `systemdProcesses` | {'int': 626} |
| `systemdPssKb` | {'int': 626} |
| `tmpfsDevShmKb` | {'int': 626} |
| `tmpfsOtherKb` | {'int': 626} |
| `tmpfsRunKb` | {'int': 626} |
| `tmpfsRunUserKb` | {'int': 626} |
| `tmpfsTailnetKb` | {'int': 626} |
| `tmpfsTotalUsedKb` | {'int': 626} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 626} |
| `boundedLogPssKb` | {'int': 626} |
| `boxNodeOtherPssKb` | {'int': 626} |
| `boxSystemPssKb` | {'int': 626} |
| `cookiePersistPssKb` | {'int': 626} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 626} |
| `desktopOtherPssKb` | {'int': 626} |
| `egressTunnelPssKb` | {'int': 626} |
| `execDaemonPrimaryPssKb` | {'int': 626} |
| `execDaemonWindowProcesses` | {'int': 626} |
| `execDaemonWindowPssKb` | {'int': 626} |
| `exitWatchPssKb` | {'int': 626} |
| `kind` | {'str': 626} |
| `memoryTuning` | {'bool': 626} |
| `memoryWatchPssKb` | {'int': 626} |
| `picomPssKb` | {'int': 626} |
| `playwrightServerPssKb` | {'int': 626} |
| `playwrightWorkerPssKb` | {'int': 626} |
| `sandHostPssKb` | {'int': 626} |
| `sessionSyncPssKb` | {'int': 626} |
| `storeFusePssKb` | {'int': 626} |
| `supervisorPssKb` | {'int': 626} |
| `systemdJournaldPssKb` | {'int': 626} |
| `systemdOtherPssKb` | {'int': 626} |
| `trustAnchorsPssKb` | {'int': 626} |
| `uaGovernorPssKb` | {'int': 626} |
| `unrecognizedNodeProcesses` | {'int': 626} |
| `unrecognizedNodePssKb` | {'int': 626} |
| `unrecognizedOtherPssKb` | {'int': 626} |
| `webBotAuthPssKb` | {'int': 626} |
| `websockifyPssKb` | {'int': 626} |
| `windowRouterPssKb` | {'int': 626} |
| `x11vncPssKb` | {'int': 626} |
| `xfcePanelPssKb` | {'int': 626} |
| `xfwm4PssKb` | {'int': 626} |
| `xvfbPssKb` | {'int': 626} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=626 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
