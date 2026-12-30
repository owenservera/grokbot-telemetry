# sandbox_telemetry_parse — 2026-12-30 20:03:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3580354 lines=5087
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2311 |
| `process_role_sample` | 2311 |
| `store_fuse_start` | 457 |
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
| `chromeBrowserPssKb` | {'int': 2311} |
| `chromeGpuPssKb` | {'int': 2311} |
| `chromeOtherPssKb` | {'int': 2311} |
| `chromeProcesses` | {'int': 2311} |
| `chromeProfiles` | {'int': 2311} |
| `chromeRendererMaxPssKb` | {'int': 2311} |
| `chromeRendererPssKb` | {'int': 2311} |
| `chromeRenderers` | {'int': 2311} |
| `chromeTabs` | {'int': 2311} |
| `chromeTabsProbedProfiles` | {'int': 2311} |
| `chromeUtilityPssKb` | {'int': 2311} |
| `desktopPssKb` | {'int': 2311} |
| `hostPssKb` | {'int': 2311} |
| `initMode` | {'str': 2311} |
| `kind` | {'str': 2311} |
| `memAvailableKb` | {'int': 2311} |
| `memTotalKb` | {'int': 2311} |
| `memoryTuning` | {'bool': 2311} |
| `otherPssKb` | {'int': 2311} |
| `processes` | {'int': 2311} |
| `pssFallbackProcesses` | {'int': 2311} |
| `pssShmemKb` | {'int': 2311} |
| `shmemKb` | {'int': 2311} |
| `systemdProcesses` | {'int': 2311} |
| `systemdPssKb` | {'int': 2311} |
| `tmpfsDevShmKb` | {'int': 2311} |
| `tmpfsOtherKb` | {'int': 2311} |
| `tmpfsRunKb` | {'int': 2311} |
| `tmpfsRunUserKb` | {'int': 2311} |
| `tmpfsTailnetKb` | {'int': 2311} |
| `tmpfsTotalUsedKb` | {'int': 2311} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2311} |
| `boundedLogPssKb` | {'int': 2311} |
| `boxNodeOtherPssKb` | {'int': 2311} |
| `boxSystemPssKb` | {'int': 2311} |
| `cookiePersistPssKb` | {'int': 2311} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2311} |
| `desktopOtherPssKb` | {'int': 2311} |
| `egressTunnelPssKb` | {'int': 2311} |
| `execDaemonPrimaryPssKb` | {'int': 2311} |
| `execDaemonWindowProcesses` | {'int': 2311} |
| `execDaemonWindowPssKb` | {'int': 2311} |
| `exitWatchPssKb` | {'int': 2311} |
| `kind` | {'str': 2311} |
| `memoryTuning` | {'bool': 2311} |
| `memoryWatchPssKb` | {'int': 2311} |
| `picomPssKb` | {'int': 2311} |
| `playwrightServerPssKb` | {'int': 2311} |
| `playwrightWorkerPssKb` | {'int': 2311} |
| `sandHostPssKb` | {'int': 2311} |
| `sessionSyncPssKb` | {'int': 2311} |
| `storeFusePssKb` | {'int': 2311} |
| `supervisorPssKb` | {'int': 2311} |
| `systemdJournaldPssKb` | {'int': 2311} |
| `systemdOtherPssKb` | {'int': 2311} |
| `trustAnchorsPssKb` | {'int': 2311} |
| `uaGovernorPssKb` | {'int': 2311} |
| `unrecognizedNodeProcesses` | {'int': 2311} |
| `unrecognizedNodePssKb` | {'int': 2311} |
| `unrecognizedOtherPssKb` | {'int': 2311} |
| `webBotAuthPssKb` | {'int': 2311} |
| `websockifyPssKb` | {'int': 2311} |
| `windowRouterPssKb` | {'int': 2311} |
| `x11vncPssKb` | {'int': 2311} |
| `xfcePanelPssKb` | {'int': 2311} |
| `xfwm4PssKb` | {'int': 2311} |
| `xvfbPssKb` | {'int': 2311} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 457} |
| `kind` | {'str': 457} |
| `source` | {'str': 457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2311 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
