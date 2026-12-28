# sandbox_telemetry_parse — 2026-12-28 16:36:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=155467 lines=226
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 100 |
| `process_role_sample` | 100 |
| `store_fuse_start` | 18 |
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
| `chromeBrowserPssKb` | {'int': 100} |
| `chromeGpuPssKb` | {'int': 100} |
| `chromeOtherPssKb` | {'int': 100} |
| `chromeProcesses` | {'int': 100} |
| `chromeProfiles` | {'int': 100} |
| `chromeRendererMaxPssKb` | {'int': 100} |
| `chromeRendererPssKb` | {'int': 100} |
| `chromeRenderers` | {'int': 100} |
| `chromeTabs` | {'int': 100} |
| `chromeTabsProbedProfiles` | {'int': 100} |
| `chromeUtilityPssKb` | {'int': 100} |
| `desktopPssKb` | {'int': 100} |
| `hostPssKb` | {'int': 100} |
| `initMode` | {'str': 100} |
| `kind` | {'str': 100} |
| `memAvailableKb` | {'int': 100} |
| `memTotalKb` | {'int': 100} |
| `memoryTuning` | {'bool': 100} |
| `otherPssKb` | {'int': 100} |
| `processes` | {'int': 100} |
| `pssFallbackProcesses` | {'int': 100} |
| `pssShmemKb` | {'int': 100} |
| `shmemKb` | {'int': 100} |
| `systemdProcesses` | {'int': 100} |
| `systemdPssKb` | {'int': 100} |
| `tmpfsDevShmKb` | {'int': 100} |
| `tmpfsOtherKb` | {'int': 100} |
| `tmpfsRunKb` | {'int': 100} |
| `tmpfsRunUserKb` | {'int': 100} |
| `tmpfsTailnetKb` | {'int': 100} |
| `tmpfsTotalUsedKb` | {'int': 100} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 100} |
| `boundedLogPssKb` | {'int': 100} |
| `boxNodeOtherPssKb` | {'int': 100} |
| `boxSystemPssKb` | {'int': 100} |
| `cookiePersistPssKb` | {'int': 100} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 100} |
| `desktopOtherPssKb` | {'int': 100} |
| `egressTunnelPssKb` | {'int': 100} |
| `execDaemonPrimaryPssKb` | {'int': 100} |
| `execDaemonWindowProcesses` | {'int': 100} |
| `execDaemonWindowPssKb` | {'int': 100} |
| `exitWatchPssKb` | {'int': 100} |
| `kind` | {'str': 100} |
| `memoryTuning` | {'bool': 100} |
| `memoryWatchPssKb` | {'int': 100} |
| `picomPssKb` | {'int': 100} |
| `playwrightServerPssKb` | {'int': 100} |
| `playwrightWorkerPssKb` | {'int': 100} |
| `sandHostPssKb` | {'int': 100} |
| `sessionSyncPssKb` | {'int': 100} |
| `storeFusePssKb` | {'int': 100} |
| `supervisorPssKb` | {'int': 100} |
| `systemdJournaldPssKb` | {'int': 100} |
| `systemdOtherPssKb` | {'int': 100} |
| `trustAnchorsPssKb` | {'int': 100} |
| `uaGovernorPssKb` | {'int': 100} |
| `unrecognizedNodeProcesses` | {'int': 100} |
| `unrecognizedNodePssKb` | {'int': 100} |
| `unrecognizedOtherPssKb` | {'int': 100} |
| `webBotAuthPssKb` | {'int': 100} |
| `websockifyPssKb` | {'int': 100} |
| `windowRouterPssKb` | {'int': 100} |
| `x11vncPssKb` | {'int': 100} |
| `xfcePanelPssKb` | {'int': 100} |
| `xfwm4PssKb` | {'int': 100} |
| `xvfbPssKb` | {'int': 100} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 18} |
| `kind` | {'str': 18} |
| `source` | {'str': 18} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=100 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
