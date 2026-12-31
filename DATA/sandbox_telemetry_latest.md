# sandbox_telemetry_parse — 2026-12-31 20:52:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5174050 lines=7381
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3338 |
| `process_role_sample` | 3338 |
| `store_fuse_start` | 693 |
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
| `chromeBrowserPssKb` | {'int': 3338} |
| `chromeGpuPssKb` | {'int': 3338} |
| `chromeOtherPssKb` | {'int': 3338} |
| `chromeProcesses` | {'int': 3338} |
| `chromeProfiles` | {'int': 3338} |
| `chromeRendererMaxPssKb` | {'int': 3338} |
| `chromeRendererPssKb` | {'int': 3338} |
| `chromeRenderers` | {'int': 3338} |
| `chromeTabs` | {'int': 3338} |
| `chromeTabsProbedProfiles` | {'int': 3338} |
| `chromeUtilityPssKb` | {'int': 3338} |
| `desktopPssKb` | {'int': 3338} |
| `hostPssKb` | {'int': 3338} |
| `initMode` | {'str': 3338} |
| `kind` | {'str': 3338} |
| `memAvailableKb` | {'int': 3338} |
| `memTotalKb` | {'int': 3338} |
| `memoryTuning` | {'bool': 3338} |
| `otherPssKb` | {'int': 3338} |
| `processes` | {'int': 3338} |
| `pssFallbackProcesses` | {'int': 3338} |
| `pssShmemKb` | {'int': 3338} |
| `shmemKb` | {'int': 3338} |
| `systemdProcesses` | {'int': 3338} |
| `systemdPssKb` | {'int': 3338} |
| `tmpfsDevShmKb` | {'int': 3338} |
| `tmpfsOtherKb` | {'int': 3338} |
| `tmpfsRunKb` | {'int': 3338} |
| `tmpfsRunUserKb` | {'int': 3338} |
| `tmpfsTailnetKb` | {'int': 3338} |
| `tmpfsTotalUsedKb` | {'int': 3338} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3338} |
| `boundedLogPssKb` | {'int': 3338} |
| `boxNodeOtherPssKb` | {'int': 3338} |
| `boxSystemPssKb` | {'int': 3338} |
| `cookiePersistPssKb` | {'int': 3338} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3338} |
| `desktopOtherPssKb` | {'int': 3338} |
| `egressTunnelPssKb` | {'int': 3338} |
| `execDaemonPrimaryPssKb` | {'int': 3338} |
| `execDaemonWindowProcesses` | {'int': 3338} |
| `execDaemonWindowPssKb` | {'int': 3338} |
| `exitWatchPssKb` | {'int': 3338} |
| `kind` | {'str': 3338} |
| `memoryTuning` | {'bool': 3338} |
| `memoryWatchPssKb` | {'int': 3338} |
| `picomPssKb` | {'int': 3338} |
| `playwrightServerPssKb` | {'int': 3338} |
| `playwrightWorkerPssKb` | {'int': 3338} |
| `sandHostPssKb` | {'int': 3338} |
| `sessionSyncPssKb` | {'int': 3338} |
| `storeFusePssKb` | {'int': 3338} |
| `supervisorPssKb` | {'int': 3338} |
| `systemdJournaldPssKb` | {'int': 3338} |
| `systemdOtherPssKb` | {'int': 3338} |
| `trustAnchorsPssKb` | {'int': 3338} |
| `uaGovernorPssKb` | {'int': 3338} |
| `unrecognizedNodeProcesses` | {'int': 3338} |
| `unrecognizedNodePssKb` | {'int': 3338} |
| `unrecognizedOtherPssKb` | {'int': 3338} |
| `webBotAuthPssKb` | {'int': 3338} |
| `websockifyPssKb` | {'int': 3338} |
| `windowRouterPssKb` | {'int': 3338} |
| `x11vncPssKb` | {'int': 3338} |
| `xfcePanelPssKb` | {'int': 3338} |
| `xfwm4PssKb` | {'int': 3338} |
| `xvfbPssKb` | {'int': 3338} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 693} |
| `kind` | {'str': 693} |
| `source` | {'str': 693} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3338 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
