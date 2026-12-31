# sandbox_telemetry_parse — 2026-12-31 23:05:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5318177 lines=7587
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3431 |
| `process_role_sample` | 3431 |
| `store_fuse_start` | 713 |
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
| `chromeBrowserPssKb` | {'int': 3431} |
| `chromeGpuPssKb` | {'int': 3431} |
| `chromeOtherPssKb` | {'int': 3431} |
| `chromeProcesses` | {'int': 3431} |
| `chromeProfiles` | {'int': 3431} |
| `chromeRendererMaxPssKb` | {'int': 3431} |
| `chromeRendererPssKb` | {'int': 3431} |
| `chromeRenderers` | {'int': 3431} |
| `chromeTabs` | {'int': 3431} |
| `chromeTabsProbedProfiles` | {'int': 3431} |
| `chromeUtilityPssKb` | {'int': 3431} |
| `desktopPssKb` | {'int': 3431} |
| `hostPssKb` | {'int': 3431} |
| `initMode` | {'str': 3431} |
| `kind` | {'str': 3431} |
| `memAvailableKb` | {'int': 3431} |
| `memTotalKb` | {'int': 3431} |
| `memoryTuning` | {'bool': 3431} |
| `otherPssKb` | {'int': 3431} |
| `processes` | {'int': 3431} |
| `pssFallbackProcesses` | {'int': 3431} |
| `pssShmemKb` | {'int': 3431} |
| `shmemKb` | {'int': 3431} |
| `systemdProcesses` | {'int': 3431} |
| `systemdPssKb` | {'int': 3431} |
| `tmpfsDevShmKb` | {'int': 3431} |
| `tmpfsOtherKb` | {'int': 3431} |
| `tmpfsRunKb` | {'int': 3431} |
| `tmpfsRunUserKb` | {'int': 3431} |
| `tmpfsTailnetKb` | {'int': 3431} |
| `tmpfsTotalUsedKb` | {'int': 3431} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3431} |
| `boundedLogPssKb` | {'int': 3431} |
| `boxNodeOtherPssKb` | {'int': 3431} |
| `boxSystemPssKb` | {'int': 3431} |
| `cookiePersistPssKb` | {'int': 3431} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3431} |
| `desktopOtherPssKb` | {'int': 3431} |
| `egressTunnelPssKb` | {'int': 3431} |
| `execDaemonPrimaryPssKb` | {'int': 3431} |
| `execDaemonWindowProcesses` | {'int': 3431} |
| `execDaemonWindowPssKb` | {'int': 3431} |
| `exitWatchPssKb` | {'int': 3431} |
| `kind` | {'str': 3431} |
| `memoryTuning` | {'bool': 3431} |
| `memoryWatchPssKb` | {'int': 3431} |
| `picomPssKb` | {'int': 3431} |
| `playwrightServerPssKb` | {'int': 3431} |
| `playwrightWorkerPssKb` | {'int': 3431} |
| `sandHostPssKb` | {'int': 3431} |
| `sessionSyncPssKb` | {'int': 3431} |
| `storeFusePssKb` | {'int': 3431} |
| `supervisorPssKb` | {'int': 3431} |
| `systemdJournaldPssKb` | {'int': 3431} |
| `systemdOtherPssKb` | {'int': 3431} |
| `trustAnchorsPssKb` | {'int': 3431} |
| `uaGovernorPssKb` | {'int': 3431} |
| `unrecognizedNodeProcesses` | {'int': 3431} |
| `unrecognizedNodePssKb` | {'int': 3431} |
| `unrecognizedOtherPssKb` | {'int': 3431} |
| `webBotAuthPssKb` | {'int': 3431} |
| `websockifyPssKb` | {'int': 3431} |
| `windowRouterPssKb` | {'int': 3431} |
| `x11vncPssKb` | {'int': 3431} |
| `xfcePanelPssKb` | {'int': 3431} |
| `xfwm4PssKb` | {'int': 3431} |
| `xvfbPssKb` | {'int': 3431} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 713} |
| `kind` | {'str': 713} |
| `source` | {'str': 713} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3431 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
