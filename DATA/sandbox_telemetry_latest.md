# sandbox_telemetry_parse — 2026-12-28 21:51:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=502867 lines=725
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 324 |
| `process_role_sample` | 324 |
| `store_fuse_start` | 69 |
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
| `chromeBrowserPssKb` | {'int': 324} |
| `chromeGpuPssKb` | {'int': 324} |
| `chromeOtherPssKb` | {'int': 324} |
| `chromeProcesses` | {'int': 324} |
| `chromeProfiles` | {'int': 324} |
| `chromeRendererMaxPssKb` | {'int': 324} |
| `chromeRendererPssKb` | {'int': 324} |
| `chromeRenderers` | {'int': 324} |
| `chromeTabs` | {'int': 324} |
| `chromeTabsProbedProfiles` | {'int': 324} |
| `chromeUtilityPssKb` | {'int': 324} |
| `desktopPssKb` | {'int': 324} |
| `hostPssKb` | {'int': 324} |
| `initMode` | {'str': 324} |
| `kind` | {'str': 324} |
| `memAvailableKb` | {'int': 324} |
| `memTotalKb` | {'int': 324} |
| `memoryTuning` | {'bool': 324} |
| `otherPssKb` | {'int': 324} |
| `processes` | {'int': 324} |
| `pssFallbackProcesses` | {'int': 324} |
| `pssShmemKb` | {'int': 324} |
| `shmemKb` | {'int': 324} |
| `systemdProcesses` | {'int': 324} |
| `systemdPssKb` | {'int': 324} |
| `tmpfsDevShmKb` | {'int': 324} |
| `tmpfsOtherKb` | {'int': 324} |
| `tmpfsRunKb` | {'int': 324} |
| `tmpfsRunUserKb` | {'int': 324} |
| `tmpfsTailnetKb` | {'int': 324} |
| `tmpfsTotalUsedKb` | {'int': 324} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 324} |
| `boundedLogPssKb` | {'int': 324} |
| `boxNodeOtherPssKb` | {'int': 324} |
| `boxSystemPssKb` | {'int': 324} |
| `cookiePersistPssKb` | {'int': 324} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 324} |
| `desktopOtherPssKb` | {'int': 324} |
| `egressTunnelPssKb` | {'int': 324} |
| `execDaemonPrimaryPssKb` | {'int': 324} |
| `execDaemonWindowProcesses` | {'int': 324} |
| `execDaemonWindowPssKb` | {'int': 324} |
| `exitWatchPssKb` | {'int': 324} |
| `kind` | {'str': 324} |
| `memoryTuning` | {'bool': 324} |
| `memoryWatchPssKb` | {'int': 324} |
| `picomPssKb` | {'int': 324} |
| `playwrightServerPssKb` | {'int': 324} |
| `playwrightWorkerPssKb` | {'int': 324} |
| `sandHostPssKb` | {'int': 324} |
| `sessionSyncPssKb` | {'int': 324} |
| `storeFusePssKb` | {'int': 324} |
| `supervisorPssKb` | {'int': 324} |
| `systemdJournaldPssKb` | {'int': 324} |
| `systemdOtherPssKb` | {'int': 324} |
| `trustAnchorsPssKb` | {'int': 324} |
| `uaGovernorPssKb` | {'int': 324} |
| `unrecognizedNodeProcesses` | {'int': 324} |
| `unrecognizedNodePssKb` | {'int': 324} |
| `unrecognizedOtherPssKb` | {'int': 324} |
| `webBotAuthPssKb` | {'int': 324} |
| `websockifyPssKb` | {'int': 324} |
| `windowRouterPssKb` | {'int': 324} |
| `x11vncPssKb` | {'int': 324} |
| `xfcePanelPssKb` | {'int': 324} |
| `xfwm4PssKb` | {'int': 324} |
| `xvfbPssKb` | {'int': 324} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 69} |
| `kind` | {'str': 69} |
| `source` | {'str': 69} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=324 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
