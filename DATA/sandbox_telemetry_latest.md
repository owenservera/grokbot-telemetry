# sandbox_telemetry_parse — 2026-12-30 07:53:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2797360 lines=3967
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1806 |
| `process_role_sample` | 1806 |
| `store_fuse_start` | 347 |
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
| `chromeBrowserPssKb` | {'int': 1806} |
| `chromeGpuPssKb` | {'int': 1806} |
| `chromeOtherPssKb` | {'int': 1806} |
| `chromeProcesses` | {'int': 1806} |
| `chromeProfiles` | {'int': 1806} |
| `chromeRendererMaxPssKb` | {'int': 1806} |
| `chromeRendererPssKb` | {'int': 1806} |
| `chromeRenderers` | {'int': 1806} |
| `chromeTabs` | {'int': 1806} |
| `chromeTabsProbedProfiles` | {'int': 1806} |
| `chromeUtilityPssKb` | {'int': 1806} |
| `desktopPssKb` | {'int': 1806} |
| `hostPssKb` | {'int': 1806} |
| `initMode` | {'str': 1806} |
| `kind` | {'str': 1806} |
| `memAvailableKb` | {'int': 1806} |
| `memTotalKb` | {'int': 1806} |
| `memoryTuning` | {'bool': 1806} |
| `otherPssKb` | {'int': 1806} |
| `processes` | {'int': 1806} |
| `pssFallbackProcesses` | {'int': 1806} |
| `pssShmemKb` | {'int': 1806} |
| `shmemKb` | {'int': 1806} |
| `systemdProcesses` | {'int': 1806} |
| `systemdPssKb` | {'int': 1806} |
| `tmpfsDevShmKb` | {'int': 1806} |
| `tmpfsOtherKb` | {'int': 1806} |
| `tmpfsRunKb` | {'int': 1806} |
| `tmpfsRunUserKb` | {'int': 1806} |
| `tmpfsTailnetKb` | {'int': 1806} |
| `tmpfsTotalUsedKb` | {'int': 1806} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1806} |
| `boundedLogPssKb` | {'int': 1806} |
| `boxNodeOtherPssKb` | {'int': 1806} |
| `boxSystemPssKb` | {'int': 1806} |
| `cookiePersistPssKb` | {'int': 1806} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1806} |
| `desktopOtherPssKb` | {'int': 1806} |
| `egressTunnelPssKb` | {'int': 1806} |
| `execDaemonPrimaryPssKb` | {'int': 1806} |
| `execDaemonWindowProcesses` | {'int': 1806} |
| `execDaemonWindowPssKb` | {'int': 1806} |
| `exitWatchPssKb` | {'int': 1806} |
| `kind` | {'str': 1806} |
| `memoryTuning` | {'bool': 1806} |
| `memoryWatchPssKb` | {'int': 1806} |
| `picomPssKb` | {'int': 1806} |
| `playwrightServerPssKb` | {'int': 1806} |
| `playwrightWorkerPssKb` | {'int': 1806} |
| `sandHostPssKb` | {'int': 1806} |
| `sessionSyncPssKb` | {'int': 1806} |
| `storeFusePssKb` | {'int': 1806} |
| `supervisorPssKb` | {'int': 1806} |
| `systemdJournaldPssKb` | {'int': 1806} |
| `systemdOtherPssKb` | {'int': 1806} |
| `trustAnchorsPssKb` | {'int': 1806} |
| `uaGovernorPssKb` | {'int': 1806} |
| `unrecognizedNodeProcesses` | {'int': 1806} |
| `unrecognizedNodePssKb` | {'int': 1806} |
| `unrecognizedOtherPssKb` | {'int': 1806} |
| `webBotAuthPssKb` | {'int': 1806} |
| `websockifyPssKb` | {'int': 1806} |
| `windowRouterPssKb` | {'int': 1806} |
| `x11vncPssKb` | {'int': 1806} |
| `xfcePanelPssKb` | {'int': 1806} |
| `xfwm4PssKb` | {'int': 1806} |
| `xvfbPssKb` | {'int': 1806} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 347} |
| `kind` | {'str': 347} |
| `source` | {'str': 347} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1806 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
