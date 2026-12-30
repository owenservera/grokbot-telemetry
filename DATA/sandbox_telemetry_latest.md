# sandbox_telemetry_parse — 2026-12-30 04:33:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2550341 lines=3626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1646 |
| `process_role_sample` | 1646 |
| `store_fuse_start` | 326 |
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
| `chromeBrowserPssKb` | {'int': 1646} |
| `chromeGpuPssKb` | {'int': 1646} |
| `chromeOtherPssKb` | {'int': 1646} |
| `chromeProcesses` | {'int': 1646} |
| `chromeProfiles` | {'int': 1646} |
| `chromeRendererMaxPssKb` | {'int': 1646} |
| `chromeRendererPssKb` | {'int': 1646} |
| `chromeRenderers` | {'int': 1646} |
| `chromeTabs` | {'int': 1646} |
| `chromeTabsProbedProfiles` | {'int': 1646} |
| `chromeUtilityPssKb` | {'int': 1646} |
| `desktopPssKb` | {'int': 1646} |
| `hostPssKb` | {'int': 1646} |
| `initMode` | {'str': 1646} |
| `kind` | {'str': 1646} |
| `memAvailableKb` | {'int': 1646} |
| `memTotalKb` | {'int': 1646} |
| `memoryTuning` | {'bool': 1646} |
| `otherPssKb` | {'int': 1646} |
| `processes` | {'int': 1646} |
| `pssFallbackProcesses` | {'int': 1646} |
| `pssShmemKb` | {'int': 1646} |
| `shmemKb` | {'int': 1646} |
| `systemdProcesses` | {'int': 1646} |
| `systemdPssKb` | {'int': 1646} |
| `tmpfsDevShmKb` | {'int': 1646} |
| `tmpfsOtherKb` | {'int': 1646} |
| `tmpfsRunKb` | {'int': 1646} |
| `tmpfsRunUserKb` | {'int': 1646} |
| `tmpfsTailnetKb` | {'int': 1646} |
| `tmpfsTotalUsedKb` | {'int': 1646} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1646} |
| `boundedLogPssKb` | {'int': 1646} |
| `boxNodeOtherPssKb` | {'int': 1646} |
| `boxSystemPssKb` | {'int': 1646} |
| `cookiePersistPssKb` | {'int': 1646} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1646} |
| `desktopOtherPssKb` | {'int': 1646} |
| `egressTunnelPssKb` | {'int': 1646} |
| `execDaemonPrimaryPssKb` | {'int': 1646} |
| `execDaemonWindowProcesses` | {'int': 1646} |
| `execDaemonWindowPssKb` | {'int': 1646} |
| `exitWatchPssKb` | {'int': 1646} |
| `kind` | {'str': 1646} |
| `memoryTuning` | {'bool': 1646} |
| `memoryWatchPssKb` | {'int': 1646} |
| `picomPssKb` | {'int': 1646} |
| `playwrightServerPssKb` | {'int': 1646} |
| `playwrightWorkerPssKb` | {'int': 1646} |
| `sandHostPssKb` | {'int': 1646} |
| `sessionSyncPssKb` | {'int': 1646} |
| `storeFusePssKb` | {'int': 1646} |
| `supervisorPssKb` | {'int': 1646} |
| `systemdJournaldPssKb` | {'int': 1646} |
| `systemdOtherPssKb` | {'int': 1646} |
| `trustAnchorsPssKb` | {'int': 1646} |
| `uaGovernorPssKb` | {'int': 1646} |
| `unrecognizedNodeProcesses` | {'int': 1646} |
| `unrecognizedNodePssKb` | {'int': 1646} |
| `unrecognizedOtherPssKb` | {'int': 1646} |
| `webBotAuthPssKb` | {'int': 1646} |
| `websockifyPssKb` | {'int': 1646} |
| `windowRouterPssKb` | {'int': 1646} |
| `x11vncPssKb` | {'int': 1646} |
| `xfcePanelPssKb` | {'int': 1646} |
| `xfwm4PssKb` | {'int': 1646} |
| `xvfbPssKb` | {'int': 1646} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 326} |
| `kind` | {'str': 326} |
| `source` | {'str': 326} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1646 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
