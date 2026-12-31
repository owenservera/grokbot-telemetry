# sandbox_telemetry_parse — 2026-12-31 03:34:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4072309 lines=5795
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2628 |
| `process_role_sample` | 2628 |
| `store_fuse_start` | 527 |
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
| `chromeBrowserPssKb` | {'int': 2628} |
| `chromeGpuPssKb` | {'int': 2628} |
| `chromeOtherPssKb` | {'int': 2628} |
| `chromeProcesses` | {'int': 2628} |
| `chromeProfiles` | {'int': 2628} |
| `chromeRendererMaxPssKb` | {'int': 2628} |
| `chromeRendererPssKb` | {'int': 2628} |
| `chromeRenderers` | {'int': 2628} |
| `chromeTabs` | {'int': 2628} |
| `chromeTabsProbedProfiles` | {'int': 2628} |
| `chromeUtilityPssKb` | {'int': 2628} |
| `desktopPssKb` | {'int': 2628} |
| `hostPssKb` | {'int': 2628} |
| `initMode` | {'str': 2628} |
| `kind` | {'str': 2628} |
| `memAvailableKb` | {'int': 2628} |
| `memTotalKb` | {'int': 2628} |
| `memoryTuning` | {'bool': 2628} |
| `otherPssKb` | {'int': 2628} |
| `processes` | {'int': 2628} |
| `pssFallbackProcesses` | {'int': 2628} |
| `pssShmemKb` | {'int': 2628} |
| `shmemKb` | {'int': 2628} |
| `systemdProcesses` | {'int': 2628} |
| `systemdPssKb` | {'int': 2628} |
| `tmpfsDevShmKb` | {'int': 2628} |
| `tmpfsOtherKb` | {'int': 2628} |
| `tmpfsRunKb` | {'int': 2628} |
| `tmpfsRunUserKb` | {'int': 2628} |
| `tmpfsTailnetKb` | {'int': 2628} |
| `tmpfsTotalUsedKb` | {'int': 2628} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2628} |
| `boundedLogPssKb` | {'int': 2628} |
| `boxNodeOtherPssKb` | {'int': 2628} |
| `boxSystemPssKb` | {'int': 2628} |
| `cookiePersistPssKb` | {'int': 2628} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2628} |
| `desktopOtherPssKb` | {'int': 2628} |
| `egressTunnelPssKb` | {'int': 2628} |
| `execDaemonPrimaryPssKb` | {'int': 2628} |
| `execDaemonWindowProcesses` | {'int': 2628} |
| `execDaemonWindowPssKb` | {'int': 2628} |
| `exitWatchPssKb` | {'int': 2628} |
| `kind` | {'str': 2628} |
| `memoryTuning` | {'bool': 2628} |
| `memoryWatchPssKb` | {'int': 2628} |
| `picomPssKb` | {'int': 2628} |
| `playwrightServerPssKb` | {'int': 2628} |
| `playwrightWorkerPssKb` | {'int': 2628} |
| `sandHostPssKb` | {'int': 2628} |
| `sessionSyncPssKb` | {'int': 2628} |
| `storeFusePssKb` | {'int': 2628} |
| `supervisorPssKb` | {'int': 2628} |
| `systemdJournaldPssKb` | {'int': 2628} |
| `systemdOtherPssKb` | {'int': 2628} |
| `trustAnchorsPssKb` | {'int': 2628} |
| `uaGovernorPssKb` | {'int': 2628} |
| `unrecognizedNodeProcesses` | {'int': 2628} |
| `unrecognizedNodePssKb` | {'int': 2628} |
| `unrecognizedOtherPssKb` | {'int': 2628} |
| `webBotAuthPssKb` | {'int': 2628} |
| `websockifyPssKb` | {'int': 2628} |
| `windowRouterPssKb` | {'int': 2628} |
| `x11vncPssKb` | {'int': 2628} |
| `xfcePanelPssKb` | {'int': 2628} |
| `xfwm4PssKb` | {'int': 2628} |
| `xvfbPssKb` | {'int': 2628} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 527} |
| `kind` | {'str': 527} |
| `source` | {'str': 527} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2628 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
