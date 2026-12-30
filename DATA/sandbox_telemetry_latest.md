# sandbox_telemetry_parse — 2026-12-30 13:12:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3143034 lines=4460
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2029 |
| `process_role_sample` | 2029 |
| `store_fuse_start` | 394 |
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
| `chromeBrowserPssKb` | {'int': 2029} |
| `chromeGpuPssKb` | {'int': 2029} |
| `chromeOtherPssKb` | {'int': 2029} |
| `chromeProcesses` | {'int': 2029} |
| `chromeProfiles` | {'int': 2029} |
| `chromeRendererMaxPssKb` | {'int': 2029} |
| `chromeRendererPssKb` | {'int': 2029} |
| `chromeRenderers` | {'int': 2029} |
| `chromeTabs` | {'int': 2029} |
| `chromeTabsProbedProfiles` | {'int': 2029} |
| `chromeUtilityPssKb` | {'int': 2029} |
| `desktopPssKb` | {'int': 2029} |
| `hostPssKb` | {'int': 2029} |
| `initMode` | {'str': 2029} |
| `kind` | {'str': 2029} |
| `memAvailableKb` | {'int': 2029} |
| `memTotalKb` | {'int': 2029} |
| `memoryTuning` | {'bool': 2029} |
| `otherPssKb` | {'int': 2029} |
| `processes` | {'int': 2029} |
| `pssFallbackProcesses` | {'int': 2029} |
| `pssShmemKb` | {'int': 2029} |
| `shmemKb` | {'int': 2029} |
| `systemdProcesses` | {'int': 2029} |
| `systemdPssKb` | {'int': 2029} |
| `tmpfsDevShmKb` | {'int': 2029} |
| `tmpfsOtherKb` | {'int': 2029} |
| `tmpfsRunKb` | {'int': 2029} |
| `tmpfsRunUserKb` | {'int': 2029} |
| `tmpfsTailnetKb` | {'int': 2029} |
| `tmpfsTotalUsedKb` | {'int': 2029} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2029} |
| `boundedLogPssKb` | {'int': 2029} |
| `boxNodeOtherPssKb` | {'int': 2029} |
| `boxSystemPssKb` | {'int': 2029} |
| `cookiePersistPssKb` | {'int': 2029} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2029} |
| `desktopOtherPssKb` | {'int': 2029} |
| `egressTunnelPssKb` | {'int': 2029} |
| `execDaemonPrimaryPssKb` | {'int': 2029} |
| `execDaemonWindowProcesses` | {'int': 2029} |
| `execDaemonWindowPssKb` | {'int': 2029} |
| `exitWatchPssKb` | {'int': 2029} |
| `kind` | {'str': 2029} |
| `memoryTuning` | {'bool': 2029} |
| `memoryWatchPssKb` | {'int': 2029} |
| `picomPssKb` | {'int': 2029} |
| `playwrightServerPssKb` | {'int': 2029} |
| `playwrightWorkerPssKb` | {'int': 2029} |
| `sandHostPssKb` | {'int': 2029} |
| `sessionSyncPssKb` | {'int': 2029} |
| `storeFusePssKb` | {'int': 2029} |
| `supervisorPssKb` | {'int': 2029} |
| `systemdJournaldPssKb` | {'int': 2029} |
| `systemdOtherPssKb` | {'int': 2029} |
| `trustAnchorsPssKb` | {'int': 2029} |
| `uaGovernorPssKb` | {'int': 2029} |
| `unrecognizedNodeProcesses` | {'int': 2029} |
| `unrecognizedNodePssKb` | {'int': 2029} |
| `unrecognizedOtherPssKb` | {'int': 2029} |
| `webBotAuthPssKb` | {'int': 2029} |
| `websockifyPssKb` | {'int': 2029} |
| `windowRouterPssKb` | {'int': 2029} |
| `x11vncPssKb` | {'int': 2029} |
| `xfcePanelPssKb` | {'int': 2029} |
| `xfwm4PssKb` | {'int': 2029} |
| `xvfbPssKb` | {'int': 2029} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 394} |
| `kind` | {'str': 394} |
| `source` | {'str': 394} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2029 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
