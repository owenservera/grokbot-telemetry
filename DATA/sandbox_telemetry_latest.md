# sandbox_telemetry_parse — 2026-12-29 11:53:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1458485 lines=2078
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 941 |
| `process_role_sample` | 941 |
| `store_fuse_start` | 188 |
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
| `chromeBrowserPssKb` | {'int': 941} |
| `chromeGpuPssKb` | {'int': 941} |
| `chromeOtherPssKb` | {'int': 941} |
| `chromeProcesses` | {'int': 941} |
| `chromeProfiles` | {'int': 941} |
| `chromeRendererMaxPssKb` | {'int': 941} |
| `chromeRendererPssKb` | {'int': 941} |
| `chromeRenderers` | {'int': 941} |
| `chromeTabs` | {'int': 941} |
| `chromeTabsProbedProfiles` | {'int': 941} |
| `chromeUtilityPssKb` | {'int': 941} |
| `desktopPssKb` | {'int': 941} |
| `hostPssKb` | {'int': 941} |
| `initMode` | {'str': 941} |
| `kind` | {'str': 941} |
| `memAvailableKb` | {'int': 941} |
| `memTotalKb` | {'int': 941} |
| `memoryTuning` | {'bool': 941} |
| `otherPssKb` | {'int': 941} |
| `processes` | {'int': 941} |
| `pssFallbackProcesses` | {'int': 941} |
| `pssShmemKb` | {'int': 941} |
| `shmemKb` | {'int': 941} |
| `systemdProcesses` | {'int': 941} |
| `systemdPssKb` | {'int': 941} |
| `tmpfsDevShmKb` | {'int': 941} |
| `tmpfsOtherKb` | {'int': 941} |
| `tmpfsRunKb` | {'int': 941} |
| `tmpfsRunUserKb` | {'int': 941} |
| `tmpfsTailnetKb` | {'int': 941} |
| `tmpfsTotalUsedKb` | {'int': 941} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 941} |
| `boundedLogPssKb` | {'int': 941} |
| `boxNodeOtherPssKb` | {'int': 941} |
| `boxSystemPssKb` | {'int': 941} |
| `cookiePersistPssKb` | {'int': 941} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 941} |
| `desktopOtherPssKb` | {'int': 941} |
| `egressTunnelPssKb` | {'int': 941} |
| `execDaemonPrimaryPssKb` | {'int': 941} |
| `execDaemonWindowProcesses` | {'int': 941} |
| `execDaemonWindowPssKb` | {'int': 941} |
| `exitWatchPssKb` | {'int': 941} |
| `kind` | {'str': 941} |
| `memoryTuning` | {'bool': 941} |
| `memoryWatchPssKb` | {'int': 941} |
| `picomPssKb` | {'int': 941} |
| `playwrightServerPssKb` | {'int': 941} |
| `playwrightWorkerPssKb` | {'int': 941} |
| `sandHostPssKb` | {'int': 941} |
| `sessionSyncPssKb` | {'int': 941} |
| `storeFusePssKb` | {'int': 941} |
| `supervisorPssKb` | {'int': 941} |
| `systemdJournaldPssKb` | {'int': 941} |
| `systemdOtherPssKb` | {'int': 941} |
| `trustAnchorsPssKb` | {'int': 941} |
| `uaGovernorPssKb` | {'int': 941} |
| `unrecognizedNodeProcesses` | {'int': 941} |
| `unrecognizedNodePssKb` | {'int': 941} |
| `unrecognizedOtherPssKb` | {'int': 941} |
| `webBotAuthPssKb` | {'int': 941} |
| `websockifyPssKb` | {'int': 941} |
| `windowRouterPssKb` | {'int': 941} |
| `x11vncPssKb` | {'int': 941} |
| `xfcePanelPssKb` | {'int': 941} |
| `xfwm4PssKb` | {'int': 941} |
| `xvfbPssKb` | {'int': 941} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 188} |
| `kind` | {'str': 188} |
| `source` | {'str': 188} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=941 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
