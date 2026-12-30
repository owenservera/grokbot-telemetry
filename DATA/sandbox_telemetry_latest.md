# sandbox_telemetry_parse — 2026-12-30 19:00:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3509121 lines=4986
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2265 |
| `process_role_sample` | 2265 |
| `store_fuse_start` | 448 |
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
| `chromeBrowserPssKb` | {'int': 2265} |
| `chromeGpuPssKb` | {'int': 2265} |
| `chromeOtherPssKb` | {'int': 2265} |
| `chromeProcesses` | {'int': 2265} |
| `chromeProfiles` | {'int': 2265} |
| `chromeRendererMaxPssKb` | {'int': 2265} |
| `chromeRendererPssKb` | {'int': 2265} |
| `chromeRenderers` | {'int': 2265} |
| `chromeTabs` | {'int': 2265} |
| `chromeTabsProbedProfiles` | {'int': 2265} |
| `chromeUtilityPssKb` | {'int': 2265} |
| `desktopPssKb` | {'int': 2265} |
| `hostPssKb` | {'int': 2265} |
| `initMode` | {'str': 2265} |
| `kind` | {'str': 2265} |
| `memAvailableKb` | {'int': 2265} |
| `memTotalKb` | {'int': 2265} |
| `memoryTuning` | {'bool': 2265} |
| `otherPssKb` | {'int': 2265} |
| `processes` | {'int': 2265} |
| `pssFallbackProcesses` | {'int': 2265} |
| `pssShmemKb` | {'int': 2265} |
| `shmemKb` | {'int': 2265} |
| `systemdProcesses` | {'int': 2265} |
| `systemdPssKb` | {'int': 2265} |
| `tmpfsDevShmKb` | {'int': 2265} |
| `tmpfsOtherKb` | {'int': 2265} |
| `tmpfsRunKb` | {'int': 2265} |
| `tmpfsRunUserKb` | {'int': 2265} |
| `tmpfsTailnetKb` | {'int': 2265} |
| `tmpfsTotalUsedKb` | {'int': 2265} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2265} |
| `boundedLogPssKb` | {'int': 2265} |
| `boxNodeOtherPssKb` | {'int': 2265} |
| `boxSystemPssKb` | {'int': 2265} |
| `cookiePersistPssKb` | {'int': 2265} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2265} |
| `desktopOtherPssKb` | {'int': 2265} |
| `egressTunnelPssKb` | {'int': 2265} |
| `execDaemonPrimaryPssKb` | {'int': 2265} |
| `execDaemonWindowProcesses` | {'int': 2265} |
| `execDaemonWindowPssKb` | {'int': 2265} |
| `exitWatchPssKb` | {'int': 2265} |
| `kind` | {'str': 2265} |
| `memoryTuning` | {'bool': 2265} |
| `memoryWatchPssKb` | {'int': 2265} |
| `picomPssKb` | {'int': 2265} |
| `playwrightServerPssKb` | {'int': 2265} |
| `playwrightWorkerPssKb` | {'int': 2265} |
| `sandHostPssKb` | {'int': 2265} |
| `sessionSyncPssKb` | {'int': 2265} |
| `storeFusePssKb` | {'int': 2265} |
| `supervisorPssKb` | {'int': 2265} |
| `systemdJournaldPssKb` | {'int': 2265} |
| `systemdOtherPssKb` | {'int': 2265} |
| `trustAnchorsPssKb` | {'int': 2265} |
| `uaGovernorPssKb` | {'int': 2265} |
| `unrecognizedNodeProcesses` | {'int': 2265} |
| `unrecognizedNodePssKb` | {'int': 2265} |
| `unrecognizedOtherPssKb` | {'int': 2265} |
| `webBotAuthPssKb` | {'int': 2265} |
| `websockifyPssKb` | {'int': 2265} |
| `windowRouterPssKb` | {'int': 2265} |
| `x11vncPssKb` | {'int': 2265} |
| `xfcePanelPssKb` | {'int': 2265} |
| `xfwm4PssKb` | {'int': 2265} |
| `xvfbPssKb` | {'int': 2265} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 448} |
| `kind` | {'str': 448} |
| `source` | {'str': 448} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2265 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
