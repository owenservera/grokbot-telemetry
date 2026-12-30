# sandbox_telemetry_parse — 2026-12-30 07:47:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2788156 lines=3955
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1800 |
| `process_role_sample` | 1800 |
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
| `chromeBrowserPssKb` | {'int': 1800} |
| `chromeGpuPssKb` | {'int': 1800} |
| `chromeOtherPssKb` | {'int': 1800} |
| `chromeProcesses` | {'int': 1800} |
| `chromeProfiles` | {'int': 1800} |
| `chromeRendererMaxPssKb` | {'int': 1800} |
| `chromeRendererPssKb` | {'int': 1800} |
| `chromeRenderers` | {'int': 1800} |
| `chromeTabs` | {'int': 1800} |
| `chromeTabsProbedProfiles` | {'int': 1800} |
| `chromeUtilityPssKb` | {'int': 1800} |
| `desktopPssKb` | {'int': 1800} |
| `hostPssKb` | {'int': 1800} |
| `initMode` | {'str': 1800} |
| `kind` | {'str': 1800} |
| `memAvailableKb` | {'int': 1800} |
| `memTotalKb` | {'int': 1800} |
| `memoryTuning` | {'bool': 1800} |
| `otherPssKb` | {'int': 1800} |
| `processes` | {'int': 1800} |
| `pssFallbackProcesses` | {'int': 1800} |
| `pssShmemKb` | {'int': 1800} |
| `shmemKb` | {'int': 1800} |
| `systemdProcesses` | {'int': 1800} |
| `systemdPssKb` | {'int': 1800} |
| `tmpfsDevShmKb` | {'int': 1800} |
| `tmpfsOtherKb` | {'int': 1800} |
| `tmpfsRunKb` | {'int': 1800} |
| `tmpfsRunUserKb` | {'int': 1800} |
| `tmpfsTailnetKb` | {'int': 1800} |
| `tmpfsTotalUsedKb` | {'int': 1800} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1800} |
| `boundedLogPssKb` | {'int': 1800} |
| `boxNodeOtherPssKb` | {'int': 1800} |
| `boxSystemPssKb` | {'int': 1800} |
| `cookiePersistPssKb` | {'int': 1800} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1800} |
| `desktopOtherPssKb` | {'int': 1800} |
| `egressTunnelPssKb` | {'int': 1800} |
| `execDaemonPrimaryPssKb` | {'int': 1800} |
| `execDaemonWindowProcesses` | {'int': 1800} |
| `execDaemonWindowPssKb` | {'int': 1800} |
| `exitWatchPssKb` | {'int': 1800} |
| `kind` | {'str': 1800} |
| `memoryTuning` | {'bool': 1800} |
| `memoryWatchPssKb` | {'int': 1800} |
| `picomPssKb` | {'int': 1800} |
| `playwrightServerPssKb` | {'int': 1800} |
| `playwrightWorkerPssKb` | {'int': 1800} |
| `sandHostPssKb` | {'int': 1800} |
| `sessionSyncPssKb` | {'int': 1800} |
| `storeFusePssKb` | {'int': 1800} |
| `supervisorPssKb` | {'int': 1800} |
| `systemdJournaldPssKb` | {'int': 1800} |
| `systemdOtherPssKb` | {'int': 1800} |
| `trustAnchorsPssKb` | {'int': 1800} |
| `uaGovernorPssKb` | {'int': 1800} |
| `unrecognizedNodeProcesses` | {'int': 1800} |
| `unrecognizedNodePssKb` | {'int': 1800} |
| `unrecognizedOtherPssKb` | {'int': 1800} |
| `webBotAuthPssKb` | {'int': 1800} |
| `websockifyPssKb` | {'int': 1800} |
| `windowRouterPssKb` | {'int': 1800} |
| `x11vncPssKb` | {'int': 1800} |
| `xfcePanelPssKb` | {'int': 1800} |
| `xfwm4PssKb` | {'int': 1800} |
| `xvfbPssKb` | {'int': 1800} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 347} |
| `kind` | {'str': 347} |
| `source` | {'str': 347} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1800 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
