# sandbox_telemetry_parse — 2026-12-29 10:15:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1345350 lines=1916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 868 |
| `process_role_sample` | 868 |
| `store_fuse_start` | 172 |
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
| `chromeBrowserPssKb` | {'int': 868} |
| `chromeGpuPssKb` | {'int': 868} |
| `chromeOtherPssKb` | {'int': 868} |
| `chromeProcesses` | {'int': 868} |
| `chromeProfiles` | {'int': 868} |
| `chromeRendererMaxPssKb` | {'int': 868} |
| `chromeRendererPssKb` | {'int': 868} |
| `chromeRenderers` | {'int': 868} |
| `chromeTabs` | {'int': 868} |
| `chromeTabsProbedProfiles` | {'int': 868} |
| `chromeUtilityPssKb` | {'int': 868} |
| `desktopPssKb` | {'int': 868} |
| `hostPssKb` | {'int': 868} |
| `initMode` | {'str': 868} |
| `kind` | {'str': 868} |
| `memAvailableKb` | {'int': 868} |
| `memTotalKb` | {'int': 868} |
| `memoryTuning` | {'bool': 868} |
| `otherPssKb` | {'int': 868} |
| `processes` | {'int': 868} |
| `pssFallbackProcesses` | {'int': 868} |
| `pssShmemKb` | {'int': 868} |
| `shmemKb` | {'int': 868} |
| `systemdProcesses` | {'int': 868} |
| `systemdPssKb` | {'int': 868} |
| `tmpfsDevShmKb` | {'int': 868} |
| `tmpfsOtherKb` | {'int': 868} |
| `tmpfsRunKb` | {'int': 868} |
| `tmpfsRunUserKb` | {'int': 868} |
| `tmpfsTailnetKb` | {'int': 868} |
| `tmpfsTotalUsedKb` | {'int': 868} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 868} |
| `boundedLogPssKb` | {'int': 868} |
| `boxNodeOtherPssKb` | {'int': 868} |
| `boxSystemPssKb` | {'int': 868} |
| `cookiePersistPssKb` | {'int': 868} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 868} |
| `desktopOtherPssKb` | {'int': 868} |
| `egressTunnelPssKb` | {'int': 868} |
| `execDaemonPrimaryPssKb` | {'int': 868} |
| `execDaemonWindowProcesses` | {'int': 868} |
| `execDaemonWindowPssKb` | {'int': 868} |
| `exitWatchPssKb` | {'int': 868} |
| `kind` | {'str': 868} |
| `memoryTuning` | {'bool': 868} |
| `memoryWatchPssKb` | {'int': 868} |
| `picomPssKb` | {'int': 868} |
| `playwrightServerPssKb` | {'int': 868} |
| `playwrightWorkerPssKb` | {'int': 868} |
| `sandHostPssKb` | {'int': 868} |
| `sessionSyncPssKb` | {'int': 868} |
| `storeFusePssKb` | {'int': 868} |
| `supervisorPssKb` | {'int': 868} |
| `systemdJournaldPssKb` | {'int': 868} |
| `systemdOtherPssKb` | {'int': 868} |
| `trustAnchorsPssKb` | {'int': 868} |
| `uaGovernorPssKb` | {'int': 868} |
| `unrecognizedNodeProcesses` | {'int': 868} |
| `unrecognizedNodePssKb` | {'int': 868} |
| `unrecognizedOtherPssKb` | {'int': 868} |
| `webBotAuthPssKb` | {'int': 868} |
| `websockifyPssKb` | {'int': 868} |
| `windowRouterPssKb` | {'int': 868} |
| `x11vncPssKb` | {'int': 868} |
| `xfcePanelPssKb` | {'int': 868} |
| `xfwm4PssKb` | {'int': 868} |
| `xvfbPssKb` | {'int': 868} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 172} |
| `kind` | {'str': 172} |
| `source` | {'str': 172} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=868 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
