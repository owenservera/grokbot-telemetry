# sandbox_telemetry_parse — 2026-12-31 12:02:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4628462 lines=6584
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2987 |
| `process_role_sample` | 2987 |
| `store_fuse_start` | 598 |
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
| `chromeBrowserPssKb` | {'int': 2987} |
| `chromeGpuPssKb` | {'int': 2987} |
| `chromeOtherPssKb` | {'int': 2987} |
| `chromeProcesses` | {'int': 2987} |
| `chromeProfiles` | {'int': 2987} |
| `chromeRendererMaxPssKb` | {'int': 2987} |
| `chromeRendererPssKb` | {'int': 2987} |
| `chromeRenderers` | {'int': 2987} |
| `chromeTabs` | {'int': 2987} |
| `chromeTabsProbedProfiles` | {'int': 2987} |
| `chromeUtilityPssKb` | {'int': 2987} |
| `desktopPssKb` | {'int': 2987} |
| `hostPssKb` | {'int': 2987} |
| `initMode` | {'str': 2987} |
| `kind` | {'str': 2987} |
| `memAvailableKb` | {'int': 2987} |
| `memTotalKb` | {'int': 2987} |
| `memoryTuning` | {'bool': 2987} |
| `otherPssKb` | {'int': 2987} |
| `processes` | {'int': 2987} |
| `pssFallbackProcesses` | {'int': 2987} |
| `pssShmemKb` | {'int': 2987} |
| `shmemKb` | {'int': 2987} |
| `systemdProcesses` | {'int': 2987} |
| `systemdPssKb` | {'int': 2987} |
| `tmpfsDevShmKb` | {'int': 2987} |
| `tmpfsOtherKb` | {'int': 2987} |
| `tmpfsRunKb` | {'int': 2987} |
| `tmpfsRunUserKb` | {'int': 2987} |
| `tmpfsTailnetKb` | {'int': 2987} |
| `tmpfsTotalUsedKb` | {'int': 2987} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2987} |
| `boundedLogPssKb` | {'int': 2987} |
| `boxNodeOtherPssKb` | {'int': 2987} |
| `boxSystemPssKb` | {'int': 2987} |
| `cookiePersistPssKb` | {'int': 2987} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2987} |
| `desktopOtherPssKb` | {'int': 2987} |
| `egressTunnelPssKb` | {'int': 2987} |
| `execDaemonPrimaryPssKb` | {'int': 2987} |
| `execDaemonWindowProcesses` | {'int': 2987} |
| `execDaemonWindowPssKb` | {'int': 2987} |
| `exitWatchPssKb` | {'int': 2987} |
| `kind` | {'str': 2987} |
| `memoryTuning` | {'bool': 2987} |
| `memoryWatchPssKb` | {'int': 2987} |
| `picomPssKb` | {'int': 2987} |
| `playwrightServerPssKb` | {'int': 2987} |
| `playwrightWorkerPssKb` | {'int': 2987} |
| `sandHostPssKb` | {'int': 2987} |
| `sessionSyncPssKb` | {'int': 2987} |
| `storeFusePssKb` | {'int': 2987} |
| `supervisorPssKb` | {'int': 2987} |
| `systemdJournaldPssKb` | {'int': 2987} |
| `systemdOtherPssKb` | {'int': 2987} |
| `trustAnchorsPssKb` | {'int': 2987} |
| `uaGovernorPssKb` | {'int': 2987} |
| `unrecognizedNodeProcesses` | {'int': 2987} |
| `unrecognizedNodePssKb` | {'int': 2987} |
| `unrecognizedOtherPssKb` | {'int': 2987} |
| `webBotAuthPssKb` | {'int': 2987} |
| `websockifyPssKb` | {'int': 2987} |
| `windowRouterPssKb` | {'int': 2987} |
| `x11vncPssKb` | {'int': 2987} |
| `xfcePanelPssKb` | {'int': 2987} |
| `xfwm4PssKb` | {'int': 2987} |
| `xvfbPssKb` | {'int': 2987} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 598} |
| `kind` | {'str': 598} |
| `source` | {'str': 598} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2987 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
