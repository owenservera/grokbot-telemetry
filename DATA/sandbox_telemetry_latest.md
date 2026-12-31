# sandbox_telemetry_parse — 2026-12-31 16:32:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4915760 lines=7001
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3172 |
| `process_role_sample` | 3172 |
| `store_fuse_start` | 645 |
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
| `chromeBrowserPssKb` | {'int': 3172} |
| `chromeGpuPssKb` | {'int': 3172} |
| `chromeOtherPssKb` | {'int': 3172} |
| `chromeProcesses` | {'int': 3172} |
| `chromeProfiles` | {'int': 3172} |
| `chromeRendererMaxPssKb` | {'int': 3172} |
| `chromeRendererPssKb` | {'int': 3172} |
| `chromeRenderers` | {'int': 3172} |
| `chromeTabs` | {'int': 3172} |
| `chromeTabsProbedProfiles` | {'int': 3172} |
| `chromeUtilityPssKb` | {'int': 3172} |
| `desktopPssKb` | {'int': 3172} |
| `hostPssKb` | {'int': 3172} |
| `initMode` | {'str': 3172} |
| `kind` | {'str': 3172} |
| `memAvailableKb` | {'int': 3172} |
| `memTotalKb` | {'int': 3172} |
| `memoryTuning` | {'bool': 3172} |
| `otherPssKb` | {'int': 3172} |
| `processes` | {'int': 3172} |
| `pssFallbackProcesses` | {'int': 3172} |
| `pssShmemKb` | {'int': 3172} |
| `shmemKb` | {'int': 3172} |
| `systemdProcesses` | {'int': 3172} |
| `systemdPssKb` | {'int': 3172} |
| `tmpfsDevShmKb` | {'int': 3172} |
| `tmpfsOtherKb` | {'int': 3172} |
| `tmpfsRunKb` | {'int': 3172} |
| `tmpfsRunUserKb` | {'int': 3172} |
| `tmpfsTailnetKb` | {'int': 3172} |
| `tmpfsTotalUsedKb` | {'int': 3172} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3172} |
| `boundedLogPssKb` | {'int': 3172} |
| `boxNodeOtherPssKb` | {'int': 3172} |
| `boxSystemPssKb` | {'int': 3172} |
| `cookiePersistPssKb` | {'int': 3172} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3172} |
| `desktopOtherPssKb` | {'int': 3172} |
| `egressTunnelPssKb` | {'int': 3172} |
| `execDaemonPrimaryPssKb` | {'int': 3172} |
| `execDaemonWindowProcesses` | {'int': 3172} |
| `execDaemonWindowPssKb` | {'int': 3172} |
| `exitWatchPssKb` | {'int': 3172} |
| `kind` | {'str': 3172} |
| `memoryTuning` | {'bool': 3172} |
| `memoryWatchPssKb` | {'int': 3172} |
| `picomPssKb` | {'int': 3172} |
| `playwrightServerPssKb` | {'int': 3172} |
| `playwrightWorkerPssKb` | {'int': 3172} |
| `sandHostPssKb` | {'int': 3172} |
| `sessionSyncPssKb` | {'int': 3172} |
| `storeFusePssKb` | {'int': 3172} |
| `supervisorPssKb` | {'int': 3172} |
| `systemdJournaldPssKb` | {'int': 3172} |
| `systemdOtherPssKb` | {'int': 3172} |
| `trustAnchorsPssKb` | {'int': 3172} |
| `uaGovernorPssKb` | {'int': 3172} |
| `unrecognizedNodeProcesses` | {'int': 3172} |
| `unrecognizedNodePssKb` | {'int': 3172} |
| `unrecognizedOtherPssKb` | {'int': 3172} |
| `webBotAuthPssKb` | {'int': 3172} |
| `websockifyPssKb` | {'int': 3172} |
| `windowRouterPssKb` | {'int': 3172} |
| `x11vncPssKb` | {'int': 3172} |
| `xfcePanelPssKb` | {'int': 3172} |
| `xfwm4PssKb` | {'int': 3172} |
| `xvfbPssKb` | {'int': 3172} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 645} |
| `kind` | {'str': 645} |
| `source` | {'str': 645} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3172 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
