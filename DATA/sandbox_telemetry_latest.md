# sandbox_telemetry_parse — 2026-12-30 16:03:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3324525 lines=4720
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2146 |
| `process_role_sample` | 2146 |
| `store_fuse_start` | 420 |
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
| `chromeBrowserPssKb` | {'int': 2146} |
| `chromeGpuPssKb` | {'int': 2146} |
| `chromeOtherPssKb` | {'int': 2146} |
| `chromeProcesses` | {'int': 2146} |
| `chromeProfiles` | {'int': 2146} |
| `chromeRendererMaxPssKb` | {'int': 2146} |
| `chromeRendererPssKb` | {'int': 2146} |
| `chromeRenderers` | {'int': 2146} |
| `chromeTabs` | {'int': 2146} |
| `chromeTabsProbedProfiles` | {'int': 2146} |
| `chromeUtilityPssKb` | {'int': 2146} |
| `desktopPssKb` | {'int': 2146} |
| `hostPssKb` | {'int': 2146} |
| `initMode` | {'str': 2146} |
| `kind` | {'str': 2146} |
| `memAvailableKb` | {'int': 2146} |
| `memTotalKb` | {'int': 2146} |
| `memoryTuning` | {'bool': 2146} |
| `otherPssKb` | {'int': 2146} |
| `processes` | {'int': 2146} |
| `pssFallbackProcesses` | {'int': 2146} |
| `pssShmemKb` | {'int': 2146} |
| `shmemKb` | {'int': 2146} |
| `systemdProcesses` | {'int': 2146} |
| `systemdPssKb` | {'int': 2146} |
| `tmpfsDevShmKb` | {'int': 2146} |
| `tmpfsOtherKb` | {'int': 2146} |
| `tmpfsRunKb` | {'int': 2146} |
| `tmpfsRunUserKb` | {'int': 2146} |
| `tmpfsTailnetKb` | {'int': 2146} |
| `tmpfsTotalUsedKb` | {'int': 2146} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2146} |
| `boundedLogPssKb` | {'int': 2146} |
| `boxNodeOtherPssKb` | {'int': 2146} |
| `boxSystemPssKb` | {'int': 2146} |
| `cookiePersistPssKb` | {'int': 2146} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2146} |
| `desktopOtherPssKb` | {'int': 2146} |
| `egressTunnelPssKb` | {'int': 2146} |
| `execDaemonPrimaryPssKb` | {'int': 2146} |
| `execDaemonWindowProcesses` | {'int': 2146} |
| `execDaemonWindowPssKb` | {'int': 2146} |
| `exitWatchPssKb` | {'int': 2146} |
| `kind` | {'str': 2146} |
| `memoryTuning` | {'bool': 2146} |
| `memoryWatchPssKb` | {'int': 2146} |
| `picomPssKb` | {'int': 2146} |
| `playwrightServerPssKb` | {'int': 2146} |
| `playwrightWorkerPssKb` | {'int': 2146} |
| `sandHostPssKb` | {'int': 2146} |
| `sessionSyncPssKb` | {'int': 2146} |
| `storeFusePssKb` | {'int': 2146} |
| `supervisorPssKb` | {'int': 2146} |
| `systemdJournaldPssKb` | {'int': 2146} |
| `systemdOtherPssKb` | {'int': 2146} |
| `trustAnchorsPssKb` | {'int': 2146} |
| `uaGovernorPssKb` | {'int': 2146} |
| `unrecognizedNodeProcesses` | {'int': 2146} |
| `unrecognizedNodePssKb` | {'int': 2146} |
| `unrecognizedOtherPssKb` | {'int': 2146} |
| `webBotAuthPssKb` | {'int': 2146} |
| `websockifyPssKb` | {'int': 2146} |
| `windowRouterPssKb` | {'int': 2146} |
| `x11vncPssKb` | {'int': 2146} |
| `xfcePanelPssKb` | {'int': 2146} |
| `xfwm4PssKb` | {'int': 2146} |
| `xvfbPssKb` | {'int': 2146} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 420} |
| `kind` | {'str': 420} |
| `source` | {'str': 420} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2146 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
