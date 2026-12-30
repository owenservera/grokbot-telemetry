# sandbox_telemetry_parse — 2026-12-30 09:20:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2884307 lines=4093
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1862 |
| `process_role_sample` | 1862 |
| `store_fuse_start` | 361 |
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
| `chromeBrowserPssKb` | {'int': 1862} |
| `chromeGpuPssKb` | {'int': 1862} |
| `chromeOtherPssKb` | {'int': 1862} |
| `chromeProcesses` | {'int': 1862} |
| `chromeProfiles` | {'int': 1862} |
| `chromeRendererMaxPssKb` | {'int': 1862} |
| `chromeRendererPssKb` | {'int': 1862} |
| `chromeRenderers` | {'int': 1862} |
| `chromeTabs` | {'int': 1862} |
| `chromeTabsProbedProfiles` | {'int': 1862} |
| `chromeUtilityPssKb` | {'int': 1862} |
| `desktopPssKb` | {'int': 1862} |
| `hostPssKb` | {'int': 1862} |
| `initMode` | {'str': 1862} |
| `kind` | {'str': 1862} |
| `memAvailableKb` | {'int': 1862} |
| `memTotalKb` | {'int': 1862} |
| `memoryTuning` | {'bool': 1862} |
| `otherPssKb` | {'int': 1862} |
| `processes` | {'int': 1862} |
| `pssFallbackProcesses` | {'int': 1862} |
| `pssShmemKb` | {'int': 1862} |
| `shmemKb` | {'int': 1862} |
| `systemdProcesses` | {'int': 1862} |
| `systemdPssKb` | {'int': 1862} |
| `tmpfsDevShmKb` | {'int': 1862} |
| `tmpfsOtherKb` | {'int': 1862} |
| `tmpfsRunKb` | {'int': 1862} |
| `tmpfsRunUserKb` | {'int': 1862} |
| `tmpfsTailnetKb` | {'int': 1862} |
| `tmpfsTotalUsedKb` | {'int': 1862} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1862} |
| `boundedLogPssKb` | {'int': 1862} |
| `boxNodeOtherPssKb` | {'int': 1862} |
| `boxSystemPssKb` | {'int': 1862} |
| `cookiePersistPssKb` | {'int': 1862} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1862} |
| `desktopOtherPssKb` | {'int': 1862} |
| `egressTunnelPssKb` | {'int': 1862} |
| `execDaemonPrimaryPssKb` | {'int': 1862} |
| `execDaemonWindowProcesses` | {'int': 1862} |
| `execDaemonWindowPssKb` | {'int': 1862} |
| `exitWatchPssKb` | {'int': 1862} |
| `kind` | {'str': 1862} |
| `memoryTuning` | {'bool': 1862} |
| `memoryWatchPssKb` | {'int': 1862} |
| `picomPssKb` | {'int': 1862} |
| `playwrightServerPssKb` | {'int': 1862} |
| `playwrightWorkerPssKb` | {'int': 1862} |
| `sandHostPssKb` | {'int': 1862} |
| `sessionSyncPssKb` | {'int': 1862} |
| `storeFusePssKb` | {'int': 1862} |
| `supervisorPssKb` | {'int': 1862} |
| `systemdJournaldPssKb` | {'int': 1862} |
| `systemdOtherPssKb` | {'int': 1862} |
| `trustAnchorsPssKb` | {'int': 1862} |
| `uaGovernorPssKb` | {'int': 1862} |
| `unrecognizedNodeProcesses` | {'int': 1862} |
| `unrecognizedNodePssKb` | {'int': 1862} |
| `unrecognizedOtherPssKb` | {'int': 1862} |
| `webBotAuthPssKb` | {'int': 1862} |
| `websockifyPssKb` | {'int': 1862} |
| `windowRouterPssKb` | {'int': 1862} |
| `x11vncPssKb` | {'int': 1862} |
| `xfcePanelPssKb` | {'int': 1862} |
| `xfwm4PssKb` | {'int': 1862} |
| `xvfbPssKb` | {'int': 1862} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 361} |
| `kind` | {'str': 361} |
| `source` | {'str': 361} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1862 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
