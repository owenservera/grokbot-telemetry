# sandbox_telemetry_parse — 2026-12-30 19:23:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3533889 lines=5021
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2281 |
| `process_role_sample` | 2281 |
| `store_fuse_start` | 451 |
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
| `chromeBrowserPssKb` | {'int': 2281} |
| `chromeGpuPssKb` | {'int': 2281} |
| `chromeOtherPssKb` | {'int': 2281} |
| `chromeProcesses` | {'int': 2281} |
| `chromeProfiles` | {'int': 2281} |
| `chromeRendererMaxPssKb` | {'int': 2281} |
| `chromeRendererPssKb` | {'int': 2281} |
| `chromeRenderers` | {'int': 2281} |
| `chromeTabs` | {'int': 2281} |
| `chromeTabsProbedProfiles` | {'int': 2281} |
| `chromeUtilityPssKb` | {'int': 2281} |
| `desktopPssKb` | {'int': 2281} |
| `hostPssKb` | {'int': 2281} |
| `initMode` | {'str': 2281} |
| `kind` | {'str': 2281} |
| `memAvailableKb` | {'int': 2281} |
| `memTotalKb` | {'int': 2281} |
| `memoryTuning` | {'bool': 2281} |
| `otherPssKb` | {'int': 2281} |
| `processes` | {'int': 2281} |
| `pssFallbackProcesses` | {'int': 2281} |
| `pssShmemKb` | {'int': 2281} |
| `shmemKb` | {'int': 2281} |
| `systemdProcesses` | {'int': 2281} |
| `systemdPssKb` | {'int': 2281} |
| `tmpfsDevShmKb` | {'int': 2281} |
| `tmpfsOtherKb` | {'int': 2281} |
| `tmpfsRunKb` | {'int': 2281} |
| `tmpfsRunUserKb` | {'int': 2281} |
| `tmpfsTailnetKb` | {'int': 2281} |
| `tmpfsTotalUsedKb` | {'int': 2281} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2281} |
| `boundedLogPssKb` | {'int': 2281} |
| `boxNodeOtherPssKb` | {'int': 2281} |
| `boxSystemPssKb` | {'int': 2281} |
| `cookiePersistPssKb` | {'int': 2281} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2281} |
| `desktopOtherPssKb` | {'int': 2281} |
| `egressTunnelPssKb` | {'int': 2281} |
| `execDaemonPrimaryPssKb` | {'int': 2281} |
| `execDaemonWindowProcesses` | {'int': 2281} |
| `execDaemonWindowPssKb` | {'int': 2281} |
| `exitWatchPssKb` | {'int': 2281} |
| `kind` | {'str': 2281} |
| `memoryTuning` | {'bool': 2281} |
| `memoryWatchPssKb` | {'int': 2281} |
| `picomPssKb` | {'int': 2281} |
| `playwrightServerPssKb` | {'int': 2281} |
| `playwrightWorkerPssKb` | {'int': 2281} |
| `sandHostPssKb` | {'int': 2281} |
| `sessionSyncPssKb` | {'int': 2281} |
| `storeFusePssKb` | {'int': 2281} |
| `supervisorPssKb` | {'int': 2281} |
| `systemdJournaldPssKb` | {'int': 2281} |
| `systemdOtherPssKb` | {'int': 2281} |
| `trustAnchorsPssKb` | {'int': 2281} |
| `uaGovernorPssKb` | {'int': 2281} |
| `unrecognizedNodeProcesses` | {'int': 2281} |
| `unrecognizedNodePssKb` | {'int': 2281} |
| `unrecognizedOtherPssKb` | {'int': 2281} |
| `webBotAuthPssKb` | {'int': 2281} |
| `websockifyPssKb` | {'int': 2281} |
| `windowRouterPssKb` | {'int': 2281} |
| `x11vncPssKb` | {'int': 2281} |
| `xfcePanelPssKb` | {'int': 2281} |
| `xfwm4PssKb` | {'int': 2281} |
| `xvfbPssKb` | {'int': 2281} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 451} |
| `kind` | {'str': 451} |
| `source` | {'str': 451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2281 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
