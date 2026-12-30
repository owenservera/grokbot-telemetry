# sandbox_telemetry_parse — 2026-12-31 00:13:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3864300 lines=5494
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2494 |
| `process_role_sample` | 2494 |
| `store_fuse_start` | 494 |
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
| `chromeBrowserPssKb` | {'int': 2494} |
| `chromeGpuPssKb` | {'int': 2494} |
| `chromeOtherPssKb` | {'int': 2494} |
| `chromeProcesses` | {'int': 2494} |
| `chromeProfiles` | {'int': 2494} |
| `chromeRendererMaxPssKb` | {'int': 2494} |
| `chromeRendererPssKb` | {'int': 2494} |
| `chromeRenderers` | {'int': 2494} |
| `chromeTabs` | {'int': 2494} |
| `chromeTabsProbedProfiles` | {'int': 2494} |
| `chromeUtilityPssKb` | {'int': 2494} |
| `desktopPssKb` | {'int': 2494} |
| `hostPssKb` | {'int': 2494} |
| `initMode` | {'str': 2494} |
| `kind` | {'str': 2494} |
| `memAvailableKb` | {'int': 2494} |
| `memTotalKb` | {'int': 2494} |
| `memoryTuning` | {'bool': 2494} |
| `otherPssKb` | {'int': 2494} |
| `processes` | {'int': 2494} |
| `pssFallbackProcesses` | {'int': 2494} |
| `pssShmemKb` | {'int': 2494} |
| `shmemKb` | {'int': 2494} |
| `systemdProcesses` | {'int': 2494} |
| `systemdPssKb` | {'int': 2494} |
| `tmpfsDevShmKb` | {'int': 2494} |
| `tmpfsOtherKb` | {'int': 2494} |
| `tmpfsRunKb` | {'int': 2494} |
| `tmpfsRunUserKb` | {'int': 2494} |
| `tmpfsTailnetKb` | {'int': 2494} |
| `tmpfsTotalUsedKb` | {'int': 2494} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2494} |
| `boundedLogPssKb` | {'int': 2494} |
| `boxNodeOtherPssKb` | {'int': 2494} |
| `boxSystemPssKb` | {'int': 2494} |
| `cookiePersistPssKb` | {'int': 2494} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2494} |
| `desktopOtherPssKb` | {'int': 2494} |
| `egressTunnelPssKb` | {'int': 2494} |
| `execDaemonPrimaryPssKb` | {'int': 2494} |
| `execDaemonWindowProcesses` | {'int': 2494} |
| `execDaemonWindowPssKb` | {'int': 2494} |
| `exitWatchPssKb` | {'int': 2494} |
| `kind` | {'str': 2494} |
| `memoryTuning` | {'bool': 2494} |
| `memoryWatchPssKb` | {'int': 2494} |
| `picomPssKb` | {'int': 2494} |
| `playwrightServerPssKb` | {'int': 2494} |
| `playwrightWorkerPssKb` | {'int': 2494} |
| `sandHostPssKb` | {'int': 2494} |
| `sessionSyncPssKb` | {'int': 2494} |
| `storeFusePssKb` | {'int': 2494} |
| `supervisorPssKb` | {'int': 2494} |
| `systemdJournaldPssKb` | {'int': 2494} |
| `systemdOtherPssKb` | {'int': 2494} |
| `trustAnchorsPssKb` | {'int': 2494} |
| `uaGovernorPssKb` | {'int': 2494} |
| `unrecognizedNodeProcesses` | {'int': 2494} |
| `unrecognizedNodePssKb` | {'int': 2494} |
| `unrecognizedOtherPssKb` | {'int': 2494} |
| `webBotAuthPssKb` | {'int': 2494} |
| `websockifyPssKb` | {'int': 2494} |
| `windowRouterPssKb` | {'int': 2494} |
| `x11vncPssKb` | {'int': 2494} |
| `xfcePanelPssKb` | {'int': 2494} |
| `xfwm4PssKb` | {'int': 2494} |
| `xvfbPssKb` | {'int': 2494} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 494} |
| `kind` | {'str': 494} |
| `source` | {'str': 494} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2494 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
