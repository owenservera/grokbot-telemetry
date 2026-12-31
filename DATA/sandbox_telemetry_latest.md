# sandbox_telemetry_parse — 2026-12-31 10:17:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4497141 lines=6402
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2902 |
| `process_role_sample` | 2902 |
| `store_fuse_start` | 586 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2902} |
| `chromeGpuPssKb` | {'int': 2902} |
| `chromeOtherPssKb` | {'int': 2902} |
| `chromeProcesses` | {'int': 2902} |
| `chromeProfiles` | {'int': 2902} |
| `chromeRendererMaxPssKb` | {'int': 2902} |
| `chromeRendererPssKb` | {'int': 2902} |
| `chromeRenderers` | {'int': 2902} |
| `chromeTabs` | {'int': 2902} |
| `chromeTabsProbedProfiles` | {'int': 2902} |
| `chromeUtilityPssKb` | {'int': 2902} |
| `desktopPssKb` | {'int': 2902} |
| `hostPssKb` | {'int': 2902} |
| `initMode` | {'str': 2902} |
| `kind` | {'str': 2902} |
| `memAvailableKb` | {'int': 2902} |
| `memTotalKb` | {'int': 2902} |
| `memoryTuning` | {'bool': 2902} |
| `otherPssKb` | {'int': 2902} |
| `processes` | {'int': 2902} |
| `pssFallbackProcesses` | {'int': 2902} |
| `pssShmemKb` | {'int': 2902} |
| `shmemKb` | {'int': 2902} |
| `systemdProcesses` | {'int': 2902} |
| `systemdPssKb` | {'int': 2902} |
| `tmpfsDevShmKb` | {'int': 2902} |
| `tmpfsOtherKb` | {'int': 2902} |
| `tmpfsRunKb` | {'int': 2902} |
| `tmpfsRunUserKb` | {'int': 2902} |
| `tmpfsTailnetKb` | {'int': 2902} |
| `tmpfsTotalUsedKb` | {'int': 2902} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2902} |
| `boundedLogPssKb` | {'int': 2902} |
| `boxNodeOtherPssKb` | {'int': 2902} |
| `boxSystemPssKb` | {'int': 2902} |
| `cookiePersistPssKb` | {'int': 2902} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2902} |
| `desktopOtherPssKb` | {'int': 2902} |
| `egressTunnelPssKb` | {'int': 2902} |
| `execDaemonPrimaryPssKb` | {'int': 2902} |
| `execDaemonWindowProcesses` | {'int': 2902} |
| `execDaemonWindowPssKb` | {'int': 2902} |
| `exitWatchPssKb` | {'int': 2902} |
| `kind` | {'str': 2902} |
| `memoryTuning` | {'bool': 2902} |
| `memoryWatchPssKb` | {'int': 2902} |
| `picomPssKb` | {'int': 2902} |
| `playwrightServerPssKb` | {'int': 2902} |
| `playwrightWorkerPssKb` | {'int': 2902} |
| `sandHostPssKb` | {'int': 2902} |
| `sessionSyncPssKb` | {'int': 2902} |
| `storeFusePssKb` | {'int': 2902} |
| `supervisorPssKb` | {'int': 2902} |
| `systemdJournaldPssKb` | {'int': 2902} |
| `systemdOtherPssKb` | {'int': 2902} |
| `trustAnchorsPssKb` | {'int': 2902} |
| `uaGovernorPssKb` | {'int': 2902} |
| `unrecognizedNodeProcesses` | {'int': 2902} |
| `unrecognizedNodePssKb` | {'int': 2902} |
| `unrecognizedOtherPssKb` | {'int': 2902} |
| `webBotAuthPssKb` | {'int': 2902} |
| `websockifyPssKb` | {'int': 2902} |
| `windowRouterPssKb` | {'int': 2902} |
| `x11vncPssKb` | {'int': 2902} |
| `xfcePanelPssKb` | {'int': 2902} |
| `xfwm4PssKb` | {'int': 2902} |
| `xvfbPssKb` | {'int': 2902} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 586} |
| `kind` | {'str': 586} |
| `source` | {'str': 586} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2902 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
