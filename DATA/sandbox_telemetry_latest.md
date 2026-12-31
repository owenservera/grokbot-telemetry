# sandbox_telemetry_parse — 2026-12-31 10:41:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4532494 lines=6449
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2925 |
| `process_role_sample` | 2925 |
| `store_fuse_start` | 587 |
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
| `chromeBrowserPssKb` | {'int': 2925} |
| `chromeGpuPssKb` | {'int': 2925} |
| `chromeOtherPssKb` | {'int': 2925} |
| `chromeProcesses` | {'int': 2925} |
| `chromeProfiles` | {'int': 2925} |
| `chromeRendererMaxPssKb` | {'int': 2925} |
| `chromeRendererPssKb` | {'int': 2925} |
| `chromeRenderers` | {'int': 2925} |
| `chromeTabs` | {'int': 2925} |
| `chromeTabsProbedProfiles` | {'int': 2925} |
| `chromeUtilityPssKb` | {'int': 2925} |
| `desktopPssKb` | {'int': 2925} |
| `hostPssKb` | {'int': 2925} |
| `initMode` | {'str': 2925} |
| `kind` | {'str': 2925} |
| `memAvailableKb` | {'int': 2925} |
| `memTotalKb` | {'int': 2925} |
| `memoryTuning` | {'bool': 2925} |
| `otherPssKb` | {'int': 2925} |
| `processes` | {'int': 2925} |
| `pssFallbackProcesses` | {'int': 2925} |
| `pssShmemKb` | {'int': 2925} |
| `shmemKb` | {'int': 2925} |
| `systemdProcesses` | {'int': 2925} |
| `systemdPssKb` | {'int': 2925} |
| `tmpfsDevShmKb` | {'int': 2925} |
| `tmpfsOtherKb` | {'int': 2925} |
| `tmpfsRunKb` | {'int': 2925} |
| `tmpfsRunUserKb` | {'int': 2925} |
| `tmpfsTailnetKb` | {'int': 2925} |
| `tmpfsTotalUsedKb` | {'int': 2925} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2925} |
| `boundedLogPssKb` | {'int': 2925} |
| `boxNodeOtherPssKb` | {'int': 2925} |
| `boxSystemPssKb` | {'int': 2925} |
| `cookiePersistPssKb` | {'int': 2925} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2925} |
| `desktopOtherPssKb` | {'int': 2925} |
| `egressTunnelPssKb` | {'int': 2925} |
| `execDaemonPrimaryPssKb` | {'int': 2925} |
| `execDaemonWindowProcesses` | {'int': 2925} |
| `execDaemonWindowPssKb` | {'int': 2925} |
| `exitWatchPssKb` | {'int': 2925} |
| `kind` | {'str': 2925} |
| `memoryTuning` | {'bool': 2925} |
| `memoryWatchPssKb` | {'int': 2925} |
| `picomPssKb` | {'int': 2925} |
| `playwrightServerPssKb` | {'int': 2925} |
| `playwrightWorkerPssKb` | {'int': 2925} |
| `sandHostPssKb` | {'int': 2925} |
| `sessionSyncPssKb` | {'int': 2925} |
| `storeFusePssKb` | {'int': 2925} |
| `supervisorPssKb` | {'int': 2925} |
| `systemdJournaldPssKb` | {'int': 2925} |
| `systemdOtherPssKb` | {'int': 2925} |
| `trustAnchorsPssKb` | {'int': 2925} |
| `uaGovernorPssKb` | {'int': 2925} |
| `unrecognizedNodeProcesses` | {'int': 2925} |
| `unrecognizedNodePssKb` | {'int': 2925} |
| `unrecognizedOtherPssKb` | {'int': 2925} |
| `webBotAuthPssKb` | {'int': 2925} |
| `websockifyPssKb` | {'int': 2925} |
| `windowRouterPssKb` | {'int': 2925} |
| `x11vncPssKb` | {'int': 2925} |
| `xfcePanelPssKb` | {'int': 2925} |
| `xfwm4PssKb` | {'int': 2925} |
| `xvfbPssKb` | {'int': 2925} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 587} |
| `kind` | {'str': 587} |
| `source` | {'str': 587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2925 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
