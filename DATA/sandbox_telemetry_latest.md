# sandbox_telemetry_parse — 2026-12-30 12:34:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3102643 lines=4401
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2003 |
| `process_role_sample` | 2003 |
| `store_fuse_start` | 387 |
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
| `chromeBrowserPssKb` | {'int': 2003} |
| `chromeGpuPssKb` | {'int': 2003} |
| `chromeOtherPssKb` | {'int': 2003} |
| `chromeProcesses` | {'int': 2003} |
| `chromeProfiles` | {'int': 2003} |
| `chromeRendererMaxPssKb` | {'int': 2003} |
| `chromeRendererPssKb` | {'int': 2003} |
| `chromeRenderers` | {'int': 2003} |
| `chromeTabs` | {'int': 2003} |
| `chromeTabsProbedProfiles` | {'int': 2003} |
| `chromeUtilityPssKb` | {'int': 2003} |
| `desktopPssKb` | {'int': 2003} |
| `hostPssKb` | {'int': 2003} |
| `initMode` | {'str': 2003} |
| `kind` | {'str': 2003} |
| `memAvailableKb` | {'int': 2003} |
| `memTotalKb` | {'int': 2003} |
| `memoryTuning` | {'bool': 2003} |
| `otherPssKb` | {'int': 2003} |
| `processes` | {'int': 2003} |
| `pssFallbackProcesses` | {'int': 2003} |
| `pssShmemKb` | {'int': 2003} |
| `shmemKb` | {'int': 2003} |
| `systemdProcesses` | {'int': 2003} |
| `systemdPssKb` | {'int': 2003} |
| `tmpfsDevShmKb` | {'int': 2003} |
| `tmpfsOtherKb` | {'int': 2003} |
| `tmpfsRunKb` | {'int': 2003} |
| `tmpfsRunUserKb` | {'int': 2003} |
| `tmpfsTailnetKb` | {'int': 2003} |
| `tmpfsTotalUsedKb` | {'int': 2003} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2003} |
| `boundedLogPssKb` | {'int': 2003} |
| `boxNodeOtherPssKb` | {'int': 2003} |
| `boxSystemPssKb` | {'int': 2003} |
| `cookiePersistPssKb` | {'int': 2003} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2003} |
| `desktopOtherPssKb` | {'int': 2003} |
| `egressTunnelPssKb` | {'int': 2003} |
| `execDaemonPrimaryPssKb` | {'int': 2003} |
| `execDaemonWindowProcesses` | {'int': 2003} |
| `execDaemonWindowPssKb` | {'int': 2003} |
| `exitWatchPssKb` | {'int': 2003} |
| `kind` | {'str': 2003} |
| `memoryTuning` | {'bool': 2003} |
| `memoryWatchPssKb` | {'int': 2003} |
| `picomPssKb` | {'int': 2003} |
| `playwrightServerPssKb` | {'int': 2003} |
| `playwrightWorkerPssKb` | {'int': 2003} |
| `sandHostPssKb` | {'int': 2003} |
| `sessionSyncPssKb` | {'int': 2003} |
| `storeFusePssKb` | {'int': 2003} |
| `supervisorPssKb` | {'int': 2003} |
| `systemdJournaldPssKb` | {'int': 2003} |
| `systemdOtherPssKb` | {'int': 2003} |
| `trustAnchorsPssKb` | {'int': 2003} |
| `uaGovernorPssKb` | {'int': 2003} |
| `unrecognizedNodeProcesses` | {'int': 2003} |
| `unrecognizedNodePssKb` | {'int': 2003} |
| `unrecognizedOtherPssKb` | {'int': 2003} |
| `webBotAuthPssKb` | {'int': 2003} |
| `websockifyPssKb` | {'int': 2003} |
| `windowRouterPssKb` | {'int': 2003} |
| `x11vncPssKb` | {'int': 2003} |
| `xfcePanelPssKb` | {'int': 2003} |
| `xfwm4PssKb` | {'int': 2003} |
| `xvfbPssKb` | {'int': 2003} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 387} |
| `kind` | {'str': 387} |
| `source` | {'str': 387} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2003 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
