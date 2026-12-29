# sandbox_telemetry_parse — 2026-12-29 13:25:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1548453 lines=2208
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 999 |
| `process_role_sample` | 999 |
| `store_fuse_start` | 202 |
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
| `chromeBrowserPssKb` | {'int': 999} |
| `chromeGpuPssKb` | {'int': 999} |
| `chromeOtherPssKb` | {'int': 999} |
| `chromeProcesses` | {'int': 999} |
| `chromeProfiles` | {'int': 999} |
| `chromeRendererMaxPssKb` | {'int': 999} |
| `chromeRendererPssKb` | {'int': 999} |
| `chromeRenderers` | {'int': 999} |
| `chromeTabs` | {'int': 999} |
| `chromeTabsProbedProfiles` | {'int': 999} |
| `chromeUtilityPssKb` | {'int': 999} |
| `desktopPssKb` | {'int': 999} |
| `hostPssKb` | {'int': 999} |
| `initMode` | {'str': 999} |
| `kind` | {'str': 999} |
| `memAvailableKb` | {'int': 999} |
| `memTotalKb` | {'int': 999} |
| `memoryTuning` | {'bool': 999} |
| `otherPssKb` | {'int': 999} |
| `processes` | {'int': 999} |
| `pssFallbackProcesses` | {'int': 999} |
| `pssShmemKb` | {'int': 999} |
| `shmemKb` | {'int': 999} |
| `systemdProcesses` | {'int': 999} |
| `systemdPssKb` | {'int': 999} |
| `tmpfsDevShmKb` | {'int': 999} |
| `tmpfsOtherKb` | {'int': 999} |
| `tmpfsRunKb` | {'int': 999} |
| `tmpfsRunUserKb` | {'int': 999} |
| `tmpfsTailnetKb` | {'int': 999} |
| `tmpfsTotalUsedKb` | {'int': 999} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 999} |
| `boundedLogPssKb` | {'int': 999} |
| `boxNodeOtherPssKb` | {'int': 999} |
| `boxSystemPssKb` | {'int': 999} |
| `cookiePersistPssKb` | {'int': 999} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 999} |
| `desktopOtherPssKb` | {'int': 999} |
| `egressTunnelPssKb` | {'int': 999} |
| `execDaemonPrimaryPssKb` | {'int': 999} |
| `execDaemonWindowProcesses` | {'int': 999} |
| `execDaemonWindowPssKb` | {'int': 999} |
| `exitWatchPssKb` | {'int': 999} |
| `kind` | {'str': 999} |
| `memoryTuning` | {'bool': 999} |
| `memoryWatchPssKb` | {'int': 999} |
| `picomPssKb` | {'int': 999} |
| `playwrightServerPssKb` | {'int': 999} |
| `playwrightWorkerPssKb` | {'int': 999} |
| `sandHostPssKb` | {'int': 999} |
| `sessionSyncPssKb` | {'int': 999} |
| `storeFusePssKb` | {'int': 999} |
| `supervisorPssKb` | {'int': 999} |
| `systemdJournaldPssKb` | {'int': 999} |
| `systemdOtherPssKb` | {'int': 999} |
| `trustAnchorsPssKb` | {'int': 999} |
| `uaGovernorPssKb` | {'int': 999} |
| `unrecognizedNodeProcesses` | {'int': 999} |
| `unrecognizedNodePssKb` | {'int': 999} |
| `unrecognizedOtherPssKb` | {'int': 999} |
| `webBotAuthPssKb` | {'int': 999} |
| `websockifyPssKb` | {'int': 999} |
| `windowRouterPssKb` | {'int': 999} |
| `x11vncPssKb` | {'int': 999} |
| `xfcePanelPssKb` | {'int': 999} |
| `xfwm4PssKb` | {'int': 999} |
| `xvfbPssKb` | {'int': 999} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 202} |
| `kind` | {'str': 202} |
| `source` | {'str': 202} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=999 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
