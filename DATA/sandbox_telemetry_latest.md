# sandbox_telemetry_parse — 2026-12-29 10:06:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1336000 lines=1902
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 862 |
| `process_role_sample` | 862 |
| `store_fuse_start` | 170 |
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
| `chromeBrowserPssKb` | {'int': 862} |
| `chromeGpuPssKb` | {'int': 862} |
| `chromeOtherPssKb` | {'int': 862} |
| `chromeProcesses` | {'int': 862} |
| `chromeProfiles` | {'int': 862} |
| `chromeRendererMaxPssKb` | {'int': 862} |
| `chromeRendererPssKb` | {'int': 862} |
| `chromeRenderers` | {'int': 862} |
| `chromeTabs` | {'int': 862} |
| `chromeTabsProbedProfiles` | {'int': 862} |
| `chromeUtilityPssKb` | {'int': 862} |
| `desktopPssKb` | {'int': 862} |
| `hostPssKb` | {'int': 862} |
| `initMode` | {'str': 862} |
| `kind` | {'str': 862} |
| `memAvailableKb` | {'int': 862} |
| `memTotalKb` | {'int': 862} |
| `memoryTuning` | {'bool': 862} |
| `otherPssKb` | {'int': 862} |
| `processes` | {'int': 862} |
| `pssFallbackProcesses` | {'int': 862} |
| `pssShmemKb` | {'int': 862} |
| `shmemKb` | {'int': 862} |
| `systemdProcesses` | {'int': 862} |
| `systemdPssKb` | {'int': 862} |
| `tmpfsDevShmKb` | {'int': 862} |
| `tmpfsOtherKb` | {'int': 862} |
| `tmpfsRunKb` | {'int': 862} |
| `tmpfsRunUserKb` | {'int': 862} |
| `tmpfsTailnetKb` | {'int': 862} |
| `tmpfsTotalUsedKb` | {'int': 862} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 862} |
| `boundedLogPssKb` | {'int': 862} |
| `boxNodeOtherPssKb` | {'int': 862} |
| `boxSystemPssKb` | {'int': 862} |
| `cookiePersistPssKb` | {'int': 862} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 862} |
| `desktopOtherPssKb` | {'int': 862} |
| `egressTunnelPssKb` | {'int': 862} |
| `execDaemonPrimaryPssKb` | {'int': 862} |
| `execDaemonWindowProcesses` | {'int': 862} |
| `execDaemonWindowPssKb` | {'int': 862} |
| `exitWatchPssKb` | {'int': 862} |
| `kind` | {'str': 862} |
| `memoryTuning` | {'bool': 862} |
| `memoryWatchPssKb` | {'int': 862} |
| `picomPssKb` | {'int': 862} |
| `playwrightServerPssKb` | {'int': 862} |
| `playwrightWorkerPssKb` | {'int': 862} |
| `sandHostPssKb` | {'int': 862} |
| `sessionSyncPssKb` | {'int': 862} |
| `storeFusePssKb` | {'int': 862} |
| `supervisorPssKb` | {'int': 862} |
| `systemdJournaldPssKb` | {'int': 862} |
| `systemdOtherPssKb` | {'int': 862} |
| `trustAnchorsPssKb` | {'int': 862} |
| `uaGovernorPssKb` | {'int': 862} |
| `unrecognizedNodeProcesses` | {'int': 862} |
| `unrecognizedNodePssKb` | {'int': 862} |
| `unrecognizedOtherPssKb` | {'int': 862} |
| `webBotAuthPssKb` | {'int': 862} |
| `websockifyPssKb` | {'int': 862} |
| `windowRouterPssKb` | {'int': 862} |
| `x11vncPssKb` | {'int': 862} |
| `xfcePanelPssKb` | {'int': 862} |
| `xfwm4PssKb` | {'int': 862} |
| `xvfbPssKb` | {'int': 862} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 170} |
| `kind` | {'str': 170} |
| `source` | {'str': 170} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=862 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
