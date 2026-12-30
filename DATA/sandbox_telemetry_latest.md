# sandbox_telemetry_parse — 2026-12-30 04:05:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2523890 lines=3587
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1629 |
| `process_role_sample` | 1629 |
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
| `chromeBrowserPssKb` | {'int': 1629} |
| `chromeGpuPssKb` | {'int': 1629} |
| `chromeOtherPssKb` | {'int': 1629} |
| `chromeProcesses` | {'int': 1629} |
| `chromeProfiles` | {'int': 1629} |
| `chromeRendererMaxPssKb` | {'int': 1629} |
| `chromeRendererPssKb` | {'int': 1629} |
| `chromeRenderers` | {'int': 1629} |
| `chromeTabs` | {'int': 1629} |
| `chromeTabsProbedProfiles` | {'int': 1629} |
| `chromeUtilityPssKb` | {'int': 1629} |
| `desktopPssKb` | {'int': 1629} |
| `hostPssKb` | {'int': 1629} |
| `initMode` | {'str': 1629} |
| `kind` | {'str': 1629} |
| `memAvailableKb` | {'int': 1629} |
| `memTotalKb` | {'int': 1629} |
| `memoryTuning` | {'bool': 1629} |
| `otherPssKb` | {'int': 1629} |
| `processes` | {'int': 1629} |
| `pssFallbackProcesses` | {'int': 1629} |
| `pssShmemKb` | {'int': 1629} |
| `shmemKb` | {'int': 1629} |
| `systemdProcesses` | {'int': 1629} |
| `systemdPssKb` | {'int': 1629} |
| `tmpfsDevShmKb` | {'int': 1629} |
| `tmpfsOtherKb` | {'int': 1629} |
| `tmpfsRunKb` | {'int': 1629} |
| `tmpfsRunUserKb` | {'int': 1629} |
| `tmpfsTailnetKb` | {'int': 1629} |
| `tmpfsTotalUsedKb` | {'int': 1629} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1629} |
| `boundedLogPssKb` | {'int': 1629} |
| `boxNodeOtherPssKb` | {'int': 1629} |
| `boxSystemPssKb` | {'int': 1629} |
| `cookiePersistPssKb` | {'int': 1629} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1629} |
| `desktopOtherPssKb` | {'int': 1629} |
| `egressTunnelPssKb` | {'int': 1629} |
| `execDaemonPrimaryPssKb` | {'int': 1629} |
| `execDaemonWindowProcesses` | {'int': 1629} |
| `execDaemonWindowPssKb` | {'int': 1629} |
| `exitWatchPssKb` | {'int': 1629} |
| `kind` | {'str': 1629} |
| `memoryTuning` | {'bool': 1629} |
| `memoryWatchPssKb` | {'int': 1629} |
| `picomPssKb` | {'int': 1629} |
| `playwrightServerPssKb` | {'int': 1629} |
| `playwrightWorkerPssKb` | {'int': 1629} |
| `sandHostPssKb` | {'int': 1629} |
| `sessionSyncPssKb` | {'int': 1629} |
| `storeFusePssKb` | {'int': 1629} |
| `supervisorPssKb` | {'int': 1629} |
| `systemdJournaldPssKb` | {'int': 1629} |
| `systemdOtherPssKb` | {'int': 1629} |
| `trustAnchorsPssKb` | {'int': 1629} |
| `uaGovernorPssKb` | {'int': 1629} |
| `unrecognizedNodeProcesses` | {'int': 1629} |
| `unrecognizedNodePssKb` | {'int': 1629} |
| `unrecognizedOtherPssKb` | {'int': 1629} |
| `webBotAuthPssKb` | {'int': 1629} |
| `websockifyPssKb` | {'int': 1629} |
| `windowRouterPssKb` | {'int': 1629} |
| `x11vncPssKb` | {'int': 1629} |
| `xfcePanelPssKb` | {'int': 1629} |
| `xfwm4PssKb` | {'int': 1629} |
| `xvfbPssKb` | {'int': 1629} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 321} |
| `kind` | {'str': 321} |
| `source` | {'str': 321} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1629 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
