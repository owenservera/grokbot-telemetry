# sandbox_telemetry_parse — 2026-12-30 04:06:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2525423 lines=3589
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1630 |
| `process_role_sample` | 1630 |
| `store_fuse_start` | 321 |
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
| `chromeBrowserPssKb` | {'int': 1630} |
| `chromeGpuPssKb` | {'int': 1630} |
| `chromeOtherPssKb` | {'int': 1630} |
| `chromeProcesses` | {'int': 1630} |
| `chromeProfiles` | {'int': 1630} |
| `chromeRendererMaxPssKb` | {'int': 1630} |
| `chromeRendererPssKb` | {'int': 1630} |
| `chromeRenderers` | {'int': 1630} |
| `chromeTabs` | {'int': 1630} |
| `chromeTabsProbedProfiles` | {'int': 1630} |
| `chromeUtilityPssKb` | {'int': 1630} |
| `desktopPssKb` | {'int': 1630} |
| `hostPssKb` | {'int': 1630} |
| `initMode` | {'str': 1630} |
| `kind` | {'str': 1630} |
| `memAvailableKb` | {'int': 1630} |
| `memTotalKb` | {'int': 1630} |
| `memoryTuning` | {'bool': 1630} |
| `otherPssKb` | {'int': 1630} |
| `processes` | {'int': 1630} |
| `pssFallbackProcesses` | {'int': 1630} |
| `pssShmemKb` | {'int': 1630} |
| `shmemKb` | {'int': 1630} |
| `systemdProcesses` | {'int': 1630} |
| `systemdPssKb` | {'int': 1630} |
| `tmpfsDevShmKb` | {'int': 1630} |
| `tmpfsOtherKb` | {'int': 1630} |
| `tmpfsRunKb` | {'int': 1630} |
| `tmpfsRunUserKb` | {'int': 1630} |
| `tmpfsTailnetKb` | {'int': 1630} |
| `tmpfsTotalUsedKb` | {'int': 1630} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1630} |
| `boundedLogPssKb` | {'int': 1630} |
| `boxNodeOtherPssKb` | {'int': 1630} |
| `boxSystemPssKb` | {'int': 1630} |
| `cookiePersistPssKb` | {'int': 1630} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1630} |
| `desktopOtherPssKb` | {'int': 1630} |
| `egressTunnelPssKb` | {'int': 1630} |
| `execDaemonPrimaryPssKb` | {'int': 1630} |
| `execDaemonWindowProcesses` | {'int': 1630} |
| `execDaemonWindowPssKb` | {'int': 1630} |
| `exitWatchPssKb` | {'int': 1630} |
| `kind` | {'str': 1630} |
| `memoryTuning` | {'bool': 1630} |
| `memoryWatchPssKb` | {'int': 1630} |
| `picomPssKb` | {'int': 1630} |
| `playwrightServerPssKb` | {'int': 1630} |
| `playwrightWorkerPssKb` | {'int': 1630} |
| `sandHostPssKb` | {'int': 1630} |
| `sessionSyncPssKb` | {'int': 1630} |
| `storeFusePssKb` | {'int': 1630} |
| `supervisorPssKb` | {'int': 1630} |
| `systemdJournaldPssKb` | {'int': 1630} |
| `systemdOtherPssKb` | {'int': 1630} |
| `trustAnchorsPssKb` | {'int': 1630} |
| `uaGovernorPssKb` | {'int': 1630} |
| `unrecognizedNodeProcesses` | {'int': 1630} |
| `unrecognizedNodePssKb` | {'int': 1630} |
| `unrecognizedOtherPssKb` | {'int': 1630} |
| `webBotAuthPssKb` | {'int': 1630} |
| `websockifyPssKb` | {'int': 1630} |
| `windowRouterPssKb` | {'int': 1630} |
| `x11vncPssKb` | {'int': 1630} |
| `xfcePanelPssKb` | {'int': 1630} |
| `xfwm4PssKb` | {'int': 1630} |
| `xvfbPssKb` | {'int': 1630} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 321} |
| `kind` | {'str': 321} |
| `source` | {'str': 321} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1630 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
