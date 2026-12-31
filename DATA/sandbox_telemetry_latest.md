# sandbox_telemetry_parse — 2026-12-31 01:44:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3954309 lines=5624
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2552 |
| `process_role_sample` | 2552 |
| `store_fuse_start` | 508 |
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
| `chromeBrowserPssKb` | {'int': 2552} |
| `chromeGpuPssKb` | {'int': 2552} |
| `chromeOtherPssKb` | {'int': 2552} |
| `chromeProcesses` | {'int': 2552} |
| `chromeProfiles` | {'int': 2552} |
| `chromeRendererMaxPssKb` | {'int': 2552} |
| `chromeRendererPssKb` | {'int': 2552} |
| `chromeRenderers` | {'int': 2552} |
| `chromeTabs` | {'int': 2552} |
| `chromeTabsProbedProfiles` | {'int': 2552} |
| `chromeUtilityPssKb` | {'int': 2552} |
| `desktopPssKb` | {'int': 2552} |
| `hostPssKb` | {'int': 2552} |
| `initMode` | {'str': 2552} |
| `kind` | {'str': 2552} |
| `memAvailableKb` | {'int': 2552} |
| `memTotalKb` | {'int': 2552} |
| `memoryTuning` | {'bool': 2552} |
| `otherPssKb` | {'int': 2552} |
| `processes` | {'int': 2552} |
| `pssFallbackProcesses` | {'int': 2552} |
| `pssShmemKb` | {'int': 2552} |
| `shmemKb` | {'int': 2552} |
| `systemdProcesses` | {'int': 2552} |
| `systemdPssKb` | {'int': 2552} |
| `tmpfsDevShmKb` | {'int': 2552} |
| `tmpfsOtherKb` | {'int': 2552} |
| `tmpfsRunKb` | {'int': 2552} |
| `tmpfsRunUserKb` | {'int': 2552} |
| `tmpfsTailnetKb` | {'int': 2552} |
| `tmpfsTotalUsedKb` | {'int': 2552} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2552} |
| `boundedLogPssKb` | {'int': 2552} |
| `boxNodeOtherPssKb` | {'int': 2552} |
| `boxSystemPssKb` | {'int': 2552} |
| `cookiePersistPssKb` | {'int': 2552} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2552} |
| `desktopOtherPssKb` | {'int': 2552} |
| `egressTunnelPssKb` | {'int': 2552} |
| `execDaemonPrimaryPssKb` | {'int': 2552} |
| `execDaemonWindowProcesses` | {'int': 2552} |
| `execDaemonWindowPssKb` | {'int': 2552} |
| `exitWatchPssKb` | {'int': 2552} |
| `kind` | {'str': 2552} |
| `memoryTuning` | {'bool': 2552} |
| `memoryWatchPssKb` | {'int': 2552} |
| `picomPssKb` | {'int': 2552} |
| `playwrightServerPssKb` | {'int': 2552} |
| `playwrightWorkerPssKb` | {'int': 2552} |
| `sandHostPssKb` | {'int': 2552} |
| `sessionSyncPssKb` | {'int': 2552} |
| `storeFusePssKb` | {'int': 2552} |
| `supervisorPssKb` | {'int': 2552} |
| `systemdJournaldPssKb` | {'int': 2552} |
| `systemdOtherPssKb` | {'int': 2552} |
| `trustAnchorsPssKb` | {'int': 2552} |
| `uaGovernorPssKb` | {'int': 2552} |
| `unrecognizedNodeProcesses` | {'int': 2552} |
| `unrecognizedNodePssKb` | {'int': 2552} |
| `unrecognizedOtherPssKb` | {'int': 2552} |
| `webBotAuthPssKb` | {'int': 2552} |
| `websockifyPssKb` | {'int': 2552} |
| `windowRouterPssKb` | {'int': 2552} |
| `x11vncPssKb` | {'int': 2552} |
| `xfcePanelPssKb` | {'int': 2552} |
| `xfwm4PssKb` | {'int': 2552} |
| `xvfbPssKb` | {'int': 2552} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 508} |
| `kind` | {'str': 508} |
| `source` | {'str': 508} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2552 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
